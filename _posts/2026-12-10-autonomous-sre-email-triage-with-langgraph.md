---
published: true
layout: post
title: "Autonomous SRE & Email Triage with LangGraph"
categories: [ai, containers]
tags: [kubernetes, argocd, langgraph, ollama, qdrant, mcp, gmail, sre]
---

In two previous posts, I built an automated Gmail triage and human-in-the-loop learning pipeline using [**n8n**](/2026/11/managing-email-with-n8n-workflows/) and later re-implemented it natively in [**Dify**](/2026/12/ai-workflow-with-dify-and-mcp/). Both worked, but running a full visual workflow platform for a homelab SRE use case came with real friction: heavy multi-pod stacks, opaque JSON/YAML DSL exports, and limited control over when to skip the LLM versus when to run multi-step diagnostics.

To solve that, I replaced the orchestration layer with a lightweight, code-first **LangGraph** service (`lang-graph-agent`) deployed declaratively on Kubernetes via **ArgoCD + Kustomize**, paired with an **MCP Server** (`mcp-server`), **Ollama** (`qwen3:30b-a3b`), **Qdrant**, **PostgreSQL**, and a custom **React + Tailwind** dashboard.

---

## Goal and Architecture

The goal is a fast, verifiable, human-in-the-loop SRE and inbox triage pipeline that handles both routine homelab notifications and novel infrastructure alerts without burning GPU cycles unnecessarily:

1. **Hourly & on-demand inbox polling**: Poll Gmail for unread messages, deduplicate against PostgreSQL (`email_draft_sessions`), and process one unread email per `/triage` call (up to 10 per hourly CronJob run).
2. **Deterministic fast-path (`run_deterministic_rules`)**: Evaluate structured rules stored in PostgreSQL (and compiled dynamically from user feedback). Routine notifications—like `package-updates` or clean `aureports` baseline diffs—can set `skip_llm: true` and finish in ~1 second with 0 LLM tokens.
3. **Autonomous SRE investigation (`investigate_llm`)**: For novel alerts (Alertmanager, Loki digests, Cloud Logging, Ansible failures), run a LangGraph ReAct loop calling `ssh_triage` via the MCP server to inspect live Kubernetes, Linux, Proxmox, and OPNsense state before writing a Root Cause Analysis (RCA).
4. **Action & notification (`apply_actions`)**: Apply Gmail labels (`lab-work`, `lab-work-action`, `security`, etc.), create drafts only for human emails, post the structured Markdown report to **Open WebUI**, and record latency/token/tool metrics to PostgreSQL (`triage_run_metrics`).
5. **Conversational feedback loop (`graph_feedback`)**: Reply directly in Open WebUI or the LangGraph UI to correct labels, trigger Gmail actions, store a Qdrant memory, or compile a brand-new PostgreSQL triage rule.

![LangGraph Email Triage Architecture](https://res.cloudinary.com/elatov/image/upload/v1796961508/blog-pics/lang-graph-email/langgraph-architecture.jpg)

### Component Layout in Kubernetes

| Component                | Namespace  | Endpoint                                               | Role                                                                                       |
| ------------------------ | ---------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| **Ollama**               | `ollama`   | `http://ollama.ollama.svc.cluster.local:11434`         | GPU inference (`qwen3:30b-a3b` + `nomic-embed-text:v1.5`)                                  |
| **Qdrant**               | `qdrant`   | `http://qdrant.qdrant.svc.cluster.local:6333`          | Vector memory (`email_draft_memory`)                                                       |
| **PostgreSQL**           | `postgres` | `postgresql.postgres.svc.cluster.local:5432`           | `email_draft_sessions`, dynamic rules, `triage_run_metrics`, LangGraph checkpoints         |
| **MCP Server**           | `mcp`      | `http://mcp-server.mcp.svc.cluster.local:8080/mcp`     | Tool gateway (`gmail_action`, `pg_state`, `qdrant_memory`, `openwebui_chat`, `ssh_triage`) |
| **LangGraph Agent + UI** | `agent`    | `http://lang-graph-agent.agent.svc.cluster.local:8000` | FastAPI + LangGraph state machines + React SPA                                             |

---

## Step 1: Read-Only Diagnostic Wrapper and MCP Server

Instead of giving the LLM raw SSH access, every infrastructure check goes through `mcp-server` (`ssh_triage`), which connects as a restricted `devops-read` user and executes a single allowlisted wrapper script (`/usr/local/bin/devops-read-tool`):

```json
{
  "ssh_user": "devops-read",
  "remote_command": "sudo /usr/local/bin/devops-read-tool",
  "targets": {
    "k8s-ctrl": { "host": "k8s-ctrl.example.internal", "port": "22" },
    "gcp-node": { "host": "gcp-node", "port": "22", "gcp_zone": "us-central1-a", "gcp_instance": "gcp-node" },
    "node-1": { "host": "node-1.example.internal", "port": "22" },
    "node-2": { "host": "node-2.example.internal", "port": "22" },
    "node-3": { "host": "node-3.example.internal", "port": "22" },
    "hypervisor": { "host": "hypervisor.example.internal", "port": "22" },
    "firewall": { "host": "firewall.example.internal", "port": "22" }
  },
  "allowed_tools": [
    "linux_journal", "linux_dmesg", "linux_disk_usage", "linux_perf",
    "linux_systemd_failed", "linux_crowdsec",
    "freebsd_net_traffic", "freebsd_logs",
    "k8s_cluster_health", "k8s_list_ns", "k8s_describe", "k8s_pod_logs",
    "k8s_netflow_top", "k8s_node_disk", "k8s_storage_health"
  ]
}
```

Each subcommand validates inputs (`validate_host`, `validate_ident`) and caps output length so a noisy log dump never blows out the LLM's context window.

### Verify Step 1

Test `mcp-server` directly or via `devops-read-tool` on a target host:

```bash
kubectl -n mcp get pods
sudo /usr/local/bin/devops-read-tool linux_disk_usage /
```

---

## Step 2: Ollama, Qdrant, and PostgreSQL

`lang-graph-agent` uses three backing services already running in the cluster:

- **Ollama**: Serves `qwen3:30b-a3b` for tool-calling + structured output and `nomic-embed-text:v1.5` for 768-dim Qdrant embeddings.
- **Qdrant**: Stores learned triage notes and noise-suppression context in `email_draft_memory`.
- **PostgreSQL**: Stores `email_draft_sessions`, `triage_rules` (dynamic rules), `triage_run_metrics` (latency, tokens, SSH calls, retries), and LangGraph's `PostgresSaver` checkpoints for multi-turn `/feedback` threads.

### Verify Step 2

```bash
kubectl -n ollama exec deploy/ollama -- ollama list
kubectl -n agent exec deploy/lang-graph-agent -- curl -fsS http://qdrant.qdrant.svc.cluster.local:6333/collections/email_draft_memory | jq .status
```

---

## Step 3: LangGraph State Machines (`graph_triage.py` & `graph_feedback.py`)

The core triage workflow is a 4-node `StateGraph`:

![LangGraph StateGraph Triage Flow](https://res.cloudinary.com/elatov/image/upload/v1796961508/blog-pics/lang-graph-email/langgraph-stategraph.jpg)

Key design choices that made local 30B inference reliable:

- **Log burst compaction (`extractor.py`)**: Compresses repetitive Loki/Kubernetes lines and summarizes multi-host Ansible playbook output (`_compact_ansible_output`), keeping `PLAY [...]`, `changed:`, `fatal:`, and `PLAY RECAP` while collapsing `ok:`/`skipping:` noise.
- **Per-turn token cap (`OLLAMA_NUM_PREDICT: "4096"`)**: Passed to `ChatOllama` (`num_predict`) so a runaway thinking loop can never hang the GPU for 30+ minutes and time out the hourly CronJob.
- **Single retry + graceful fallback (`_invoke_with_retry`)**: Transient LLM timeouts retry once; if both fail, the agent still records a `FALLBACK` summary noting the failed step rather than silently dropping the email.
- **Output sanitization**: Strips accidental `<response>` XML or JSON wrappers before writing `root_cause` and `possible_fixes`.

### Verify Step 3

Run the unit test suite locally (`pytest`) before pushing:

```bash
cd lang-graph-agent/app && .venv/bin/pytest -v
```

---

## Step 4: Kubernetes Deployment, Dual HTTPRoutes, and Hourly CronJob

The application and React UI are packaged in a single multi-stage container image (`example/lang-graph-agent`) and deployed into the `agent` namespace via Kustomize (`k8s/overlays/prod/`).

### Configuration (`k8s/overlays/prod/configmap.yaml`)

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: lang-graph-agent-config
  namespace: agent
data:
  OLLAMA_URL: "http://ollama.ollama.svc.cluster.local:11434"
  OLLAMA_MODEL: "qwen3:30b-a3b"
  MCP_SERVER_URL: "http://mcp-server.mcp.svc.cluster.local:8080/mcp"
  QDRANT_URL: "http://qdrant.qdrant.svc.cluster.local:6333"
  MAX_AGENT_ITERATIONS: "10"
  REQUEST_TIMEOUT_S: "120"
  OLLAMA_NUM_PREDICT: "4096"
  OIDC_ENABLED: "true"
  OIDC_PROVIDER_TITLE: "OIDC SSO"
```

### Dual HTTPRoutes (Internal Open, External OIDC)

Two Gateway API `HTTPRoute` resources expose the same service:

- `langgraph.example.internal` (`http-int`): Internal network access with OIDC bypassed by host header.
- `langgraph.example.com` (`https-ext`): External access gated by OIDC login and signed session cookies (`auth.py`).

### Hourly Triage CronJob (`k8s/base/cronjob.yaml`)

A lightweight `python:3.12-alpine` CronJob runs at minute `0` every hour (`"0 * * * *"`), calling `POST http://lang-graph-agent.agent.svc.cluster.local:8000/triage` in a loop (up to 10 emails) until `no_unread: true` is returned.

### Verify Step 4

```bash
kubectl -n agent get deploy,pods,cj,httproute
kubectl -n agent exec deploy/lang-graph-agent -- curl -fsS http://127.0.0.1:8000/api/status | jq .
```

Check both routes:

```bash
curl -fsS http://langgraph.example.internal/healthz
curl -i https://langgraph.example.com/rules   # Expect 401 when unauthenticated externally
```

---

## Step 5: React UI and Inline Feedback

The built-in React + Vite + Tailwind UI exposes five views:

1. **Overview**: Live service health (Ollama, Postgres, Qdrant, MCP) in the sidebar, unread count, recent triaged emails from Postgres, and a **"Run Triage Now"** button (with optional `message_id` override).
2. **Triaged Emails**: Full Markdown report, `Inspect / Feedback` drawer, and direct `/feedback` submission.
3. **Rules**: Active Postgres triage rules (deterministic + dynamic) with delete/toggle controls.
4. **Qdrant Memory**: Searchable view of learned memories in `email_draft_memory`.
5. **Insights**: Triage duration, LLM-free rule percentage, token usage (`input`/`output`), SSH tool call counts, and retry/fallback rates.

---

## Example: Live Triage in Action

### 1. Real Alertmanager Investigation (`CephNodeDiskspaceWarning` on `node-2`)

When Prometheus fired `CephNodeDiskspaceWarning` (`Mountpoint / on node-2 will be full in less than 5 days based on the 48 hour trailing fill rate`), `investigate_llm` automatically executed `[node-2 / linux_disk_usage ['/']]` and `[k8s-ctrl / k8s_node_disk ['node-2']]`, correlated the 67% `nodeFs` usage (`38.70 GiB / 57.77 GiB`) with unused container images left over after removing `dify`, and produced:

```markdown
### Email Summary
- **Subject:** Alert (firing): warning  (CephNodeDiskspaceWarning)
- **Sender:** alertmanager@example.com
- **Action:** `summarize_only` | **Labels:** lab-work
- **Status:** **ACTIVE**

### Verified Live Checks
- [node-2 / linux_disk_usage ['/']]
- [k8s-ctrl / k8s_node_disk ['node-2']]

### Root Cause
The CephNodeDiskspaceWarning alert on host node-2.example.internal (node 'node-2') was triggered by unused container images (`dify-ee-api:3.14.0`, `dify-plugin-daemon:0.6.16-local`, `rook/ceph:v1.21.2`, `dify-ee-sandbox:3.14.0`, `grafana/alloy:v1.22.0`).

### Possible Fixes
Run `crictl rmi --prune` on node node-2.example.internal to remove unused container images.
```

Running `sudo crictl rmi --prune` on `node-2` immediately reclaimed 10 GB (`71%` → `53%`).

### 2. Dashboard Insights

![LangGraph Insights Tab](https://res.cloudinary.com/elatov/image/upload/v1796961508/blog-pics/lang-graph-email/langgraph-ui-insights.jpg)

---

## Comparison: LangGraph vs. n8n, Dify, and Other Open-Source Tools

### LangGraph vs. n8n vs. Dify

| Dimension                   | **n8n**                       | **Dify**                                                                  | **LangGraph (`lang-graph-agent`)**                               |
| --------------------------- | ----------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **Deployment Footprint**    | App + Postgres + Redis        | 8+ pods (API, Worker, Beat, Plugin Daemon, Sandbox, Redis, Postgres, Web) | **1 Python pod** (FastAPI + React UI) + existing Postgres/Qdrant |
| **GitOps / Diffability**    | Large exported JSON workflows | Complex DSL YAML + Python bootstrap script                                | **Standard Python + pytest**; clean Git diffs                    |
| **Deterministic Fast Path** | Manual `If`/`Switch` nodes    | Separate workflow branches                                                | **`skip_llm: true` rules** in Postgres (~1s, 0 tokens)           |
| **State & Checkpointing**   | Execution history only        | Internal conversation DB                                                  | **Native `PostgresSaver`** for multi-turn `/feedback` threads    |
| **Observability**           | Node run logs                 | Per-run trace logs                                                        | **Custom Insights API** (tokens, latency, SSH calls, LLM-free %) |

**Why LangGraph won for this use case:** After running both n8n and Dify in production, most of the real triage accuracy came from **better data and deterministic pre-checks** (like passing exact UTC timestamps to `k8s_netflow_top`, compacting Ansible/Loki bursts, and capping `num_predict`), not from dragging boxes in a visual canvas. Writing the state machine in Python lets me unit-test every edge case in `pytest` in under a second.

### Other Open-Source SRE & Agent Tools Considered

- **HolmesGPT (Robusta):** Purpose-built open-source SRE investigation agent with strong Kubernetes, Prometheus, and Loki runbooks. However, it is designed around K8s/Alertmanager webhooks rather than Gmail inbox triage, `aureports` security baselines, Proxmox/OPNsense SSH diagnostics, or an inline Open WebUI/React feedback loop.
- **kagent:** Great for Kubernetes-native agent CRDs and declarative toolservers ([previous post](/2026/08/trying-out-kagent/)), but adding a full controller + CRD layer was heavier than needed when a single Python `StateGraph` calling an existing Go MCP server could handle everything.
- **CrewAI / AutoGen:** Role-based multi-agent frameworks shine when distinct personas debate or collaborate on open-ended tasks. For email triage on a local 30B Ollama model, multi-agent chatter adds latency and token overhead compared to LangGraph's explicit state-machine routing (`extract` → `rules` → `investigate` → `apply`).
- **Keep (`keephq/keep`):** Strong open-source alert correlation and deduplication platform if you want to suppress alerts *before* they ever generate an email, though it introduces another full platform to operate alongside Prometheus/Alertmanager.

---

## Summary

Moving from n8n and Dify to a dedicated **LangGraph + MCP** service cut the deployment footprint down to a single pod, gave me sub-second unit tests for every regression, and let deterministic Postgres rules handle routine notifications with zero LLM tokens while reserving `qwen3:30b-a3b` + `ssh_triage` for real investigations.
