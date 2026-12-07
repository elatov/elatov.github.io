---
published: true
layout: post
title: "AI friendly workflows with Dify, Ollama, Qdrant, and MCP on Kubernetes"
categories: [ai, containers]
tags: [kubernetes, argocd, dify, ollama, qdrant, mcp, gmail, n8n]
---

In a [previous post](/2026/11/managing-email-with-n8n-workflows/), I built an automated Gmail triage and human-in-the-loop learning pipeline using **n8n**, **Ollama**, **Qdrant**, and **Open WebUI**. That setup worked well for deterministic orchestration, but I wanted to evaluate [**Dify**](https://dify.ai/) as a unified alternative—one where the workflow engine, multi-step AI agents, MCP tool integration, and human-in-the-loop chat UI (**Dify Explore**) all live under a single platform.

Everything below is deployed **100% declaratively via ArgoCD + Kustomize + Helm** on a home Kubernetes cluster, with an idempotent Python bootstrap job that configures Ollama models, installs Dify plugins, registers the MCP server, and imports/publishes all workflows on startup.

## Goal and Architecture

The goal is the same human-in-the-loop email triage cycle, re-implemented natively in Dify:

1. **Scheduled & manual inbox polling (`Workflow D`)**: Poll Gmail for unread messages every 4 hours (or on demand via webhook), deduplicate against PostgreSQL so unread emails are never re-triaged twice, and trigger one **Dify Explore** conversation per new email.
2. **Thread naming**: Automatically rename each Explore chat thread to match the email's subject line.
3. **Memory recall & classification (`Workflow A`)**: Recall relevant sender/domain/global rules from Qdrant, classify the email, and pick an action (`summarize_only`, `draft`, `auto_trash`, or `suppress`).
4. **Multi-step agent diagnostics (`Workflow A`)**: When an email contains error logs or infrastructure alerts, run a `function_calling` agent loop via an MCP server to verify live cluster/host state and distinguish **ACTIVE** issues from **HISTORICAL/RESOLVED** noise.
5. **Inline chat feedback & learning (`Workflow A` / `Workflow B`)**: Reply directly inside any Explore thread to fix labels, revise drafts, or teach new triage rules—which are deduplicated and stored back in Qdrant for future runs.

![dify-architecture-diagram.jpg](https://res.cloudinary.com/elatov/image/upload/v1796612795/blog-pics/dify-with-mcp/dify-architecture-diagram.jpg)

![dify-workflow-flow.jpg](https://res.cloudinary.com/elatov/image/upload/v1796612795/blog-pics/dify-with-mcp/dify-workflow-flow.jpg)

### Component Layout in Kubernetes

| Component      | Namespace  | Internal Endpoint                                  | Role                                                           |
| -------------- | ---------- | -------------------------------------------------- | -------------------------------------------------------------- |
| **Ollama**     | `ollama`   | `http://ollama.ollama.svc.cluster.local:11434`     | GPU inference (`gemma4:31b` + `nomic-embed-text:v1.5`)         |
| **Qdrant**     | `qdrant`   | `http://qdrant.qdrant.svc.cluster.local:6333`      | Vector store (`email_draft_memory`, 768-dim)                   |
| **PostgreSQL** | `postgres` | `postgresql.postgres.svc.cluster.local:5432`       | Dify metadata DB + `email_draft_sessions` state DB             |
| **MCP Server** | `mcp`      | `http://mcp-server.mcp.svc.cluster.local:8080/mcp` | High-level tool gateway (Gmail, Qdrant, Postgres, diagnostics) |
| **Dify**       | `dify`     | `http://dify-api-svc.dify.svc.cluster.local:5001`  | Workflow engine, Agent runtime, Plugin daemon, and Explore UI  |

---

## Step 1: Ollama on the GPU Node

Dify's agent loops (`classify_email`, `triage_agent`, `apply_actions`) send the email body, recalled Qdrant rules, and tool definitions in each prompt, so a 32K context window with quantized KV cache (`q8_0`) and Flash Attention is essential. Setting `OLLAMA_NUM_PARALLEL: "1"` avoids allocating a 2x KV cache since Workflow D processes emails sequentially.

```yaml
# k8s-ollama/overlays/home/values.yaml
ollama:
  gpu:
    enabled: true
    type: amd
    number: "0"
  models:
    pull:
      - "gemma4:31b"
      - "nomic-embed-text:v1.5"
nodeSelector:
  kubernetes.io/hostname: gpu-node
securityContext:
  privileged: true
extraEnv:
  - name: OLLAMA_MAX_LOADED_MODELS
    value: "2"
  - name: OLLAMA_NUM_PARALLEL
    value: "1"
  - name: OLLAMA_FLASH_ATTENTION
    value: "1"
  - name: OLLAMA_KV_CACHE_TYPE
    value: "q8_0"
  - name: OLLAMA_KEEP_ALIVE
    value: "-1"
  - name: OLLAMA_CONTEXT_LENGTH
    value: "32768"
resources:
  requests:
    memory: 8Gi
  limits:
    memory: 42Gi
```

### Verify Step 1

```shell
$ kubectl get pods -n ollama
NAME                      READY   STATUS    RESTARTS   AGE
ollama-68b55d7985-abcde   1/1     Running   0          10m

$ kubectl exec -n ollama deploy/ollama -- ollama list
NAME                     ID              SIZE      MODIFIED
nomic-embed-text:v1.5    0a109f422b47    274 MB    10 minutes ago
gemma4:31b               6114515d63c1    20 GB     10 minutes ago
```

---

## Step 2: PostgreSQL and Qdrant

Both **PostgreSQL** and **Qdrant** are reused from the existing stack:

- **PostgreSQL** hosts a dedicated `dify` database (used by Dify API, workers, and the plugin daemon) alongside the `email_draft_sessions` table that tracks `gmail_message_id`, `gmail_thread_id`, `status`, and the Explore `conversation_id` (`openwebui_chat_id` column reused as the thread ID).
- **Qdrant** stores the `email_draft_memory` collection (768-dimensional Cosine vectors embedded via `nomic-embed-text:v1.5`) containing learned triage policies, known-issue signatures, and drafting preferences.

### Verify Step 2

```shell
$ kubectl get pods -n qdrant
NAME       READY   STATUS    RESTARTS   AGE
qdrant-0   1/1     Running   0          5d

$ kubectl exec -n postgres statefulset/postgresql -- psql -U postgres -d dify -c "\dt" | head -n 10
```

---

## Step 3: High-Level MCP Server

Instead of embedding Gmail OAuth logic, Qdrant HTTP calls, and diagnostic commands inside dozens of workflow nodes, Dify talks to a custom, lightweight **Go-based Streamable HTTP MCP server** (`http://mcp-server.mcp.svc.cluster.local:8080/mcp`) built with the official [Model Context Protocol Go SDK](https://github.com/modelcontextprotocol/go-sdk). Each tool is registered as a typed Go handler with a JSON Schema input contract, compiled into a single static binary, and deployed as a minimal Deployment in the `mcp` namespace.

At a high level, the MCP server exposes four tool interfaces:

| Tool            | Purpose                                                                                       |
| --------------- | --------------------------------------------------------------------------------------------- |
| `gmail_action`  | Read unread/single messages, modify labels, create/update drafts, trash/untrash               |
| `qdrant_memory` | Semantic search (`search`) and rule persistence (`upsert` / `delete`) in `email_draft_memory` |
| `pg_state`      | Session lookup (`get_session`) and upsert (`upsert_session`) in `email_draft_sessions`        |
| `ssh_triage`    | Strictly read-only diagnostic wrapper over allowlisted targets and read-only subcommands      |

Keeping these behind an MCP boundary lets Dify's `function_calling` agent nodes invoke them uniformly without handling OAuth tokens or raw credentials inside the workflow DSL.

### Verify Step 3

```shell
$ kubectl get pods,svc -n mcp
NAME                              READY   STATUS    RESTARTS   AGE
pod/mcp-server-7d9c8b6f4c-xyz12   1/1     Running   0          2h

NAME                 TYPE        CLUSTER-IP     PORT(S)    AGE
service/mcp-server   ClusterIP   10.233.42.10   8080/TCP   2h
```

---

## Step 4: Deploying Dify on Kubernetes

Dify is deployed using Kustomize + Helm (`langgenius/dify`). By default, the Helm chart spins up 16 pods—including Enterprise/Beta Agent sandboxes, a plugin connector, and a 4-pod Redis replication cluster—only 8 of which are needed for this setup.

### Dify Components Breakdown

| Component                                   | Status          | Role in This Setup                                                   |
| ------------------------------------------- | --------------- | -------------------------------------------------------------------- |
| `dify-api`                                  | **Active**      | Core REST/SSE API, auth, Studio & Explore backend                    |
| `dify-web`                                  | **Active**      | Next.js web UI (Studio + Explore)                                    |
| `dify-worker`                               | **Active**      | Celery worker executing workflows and chatflows                      |
| `dify-worker-beat`                          | **Active**      | Celery Beat scheduler (`Every 4 Hours` cron)                         |
| `dify-trigger-worker`                       | **Active**      | Dispatches schedule and webhook triggers for `Workflow D`            |
| `dify-plugin-daemon`                        | **Active**      | Runs `langgenius/ollama` and `langgenius/agent` (`function_calling`) |
| `dify-sandbox`                              | **Active**      | Executes Python `code` nodes (`format_email`, `format_rules`, etc.)  |
| `dify-redis-master`                         | **Active**      | Standalone Redis broker, cache, and session store                    |
| `dify-crd-controller`                       | Optional        | CRD controller for Enterprise plugin management                      |
| `dify-agent-backend` / `dify-agent-runtime` | **Disabled**    | Beta standalone Agents runtime (not used by `langgenius/agent`)      |
| `dify-agent-sandbox-ssrf-proxy`             | **Scaled to 0** | Squid proxy for Beta Agent sandboxes                                 |
| `dify-plugin-connector`                     | **Scaled to 0** | Remote/serverless plugin connector (unused with `PLATFORM: local`)   |
| `dify-redis-replicas` (3 pods)              | **Disabled**    | Redis read replicas (removed via `redis.architecture: standalone`)   |

![dify-components-diagram.jpg](https://res.cloudinary.com/elatov/image/upload/v1796612795/blog-pics/dify-with-mcp/dify-components-diagram.jpg)

A few tuning details made a major difference in stability on a small homelab cluster:

1. **Point `plugin_daemon` to local storage (`PLATFORM: local`)** and bump `pluginExecuteTimeout` to `900` seconds so long local LLM agent loops don't time out mid-stream.
2. **Disable unused components** (`ssrfProxy`, `agentBackend`, `plugin_connector.replicas: 0`, `redis.architecture: standalone`, plus a Kustomize JSON patch scaling `dify-agent-sandbox-ssrf-proxy` to `0`).
3. **Set `triggerDomain` (`TRIGGER_URL`)** to your external Dify URL so schedule and webhook triggers resolve properly.
4. **Tune `api` probes and Celery workers**: increase `readinessProbe` / `livenessProbe` timeouts and set `celeryWorkerAmount: 4` so background workflow runs don't starve schedule triggers.

```yaml
# k8s-dify/overlays/home/values.yaml (excerpt)
triggerDomain: "dify.domain.com"

ssrfProxy:
  enabled: false
agentBackend:
  enabled: false
plugin_connector:
  enabled: false
  replicas: 0

redis:
  enabled: true
  architecture: standalone

api:
  serverWorkerAmount: 2
  extraEnv:
    - name: SERVER_WORKER_CONNECTIONS
      value: "1000"
  readinessProbe:
    timeoutSeconds: 10
    failureThreshold: 6
  livenessProbe:
    timeoutSeconds: 10
    failureThreshold: 6

plugin_daemon:
  image:
    repository: langgenius/dify-plugin-daemon
    tag: "0.6.16-local"
  pluginExecuteTimeout: "900"

worker:
  celeryWorkerAmount: 4
```

In `kustomization.yaml`, patch `ConfigMap/dify-plugin-daemon-config` to set `PLATFORM: local`, patch `Deployment/dify-agent-sandbox-ssrf-proxy` to `replicas: 0`, mount your workflow YAML files into a `dify-workflows` ConfigMap, and run a Kubernetes `Job` (`dify-bootstrap`) as an ArgoCD `PostSync` hook.

### Verify Step 4

```shell
$ kubectl kustomize --enable-helm k8s-dify/overlays/home > /dev/null
$ kubectl get pods -n dify
NAME                                   READY   STATUS    RESTARTS   AGE
dify-api-5b46fc6bff-4qk65              1/1     Running   0          15m
dify-crd-controller-75cd7c98d8-drbnc   1/1     Running   0          15m
dify-plugin-daemon-8554dc5c4-v69rx     1/1     Running   0          15m
dify-redis-master-0                    1/1     Running   0          15m
dify-sandbox-86c59d85b5-z6vxm          1/1     Running   0          15m
dify-trigger-worker-7d94d99975-7cttc   1/1     Running   0          15m
dify-web-7b66ccdbd4-ggj2t              1/1     Running   0          15m
dify-worker-6569f99c57-n868h           1/1     Running   0          15m
dify-worker-beat-65c4f75c59-hmgnz      1/1     Running   0          15m
```

---

## Step 5: Declarative Bootstrap Script

To keep Dify completely declarative across rebuilds, a `dify-bootstrap` Job runs `bootstrap.py` against the internal Dify Console API (`http://dify-api-svc.dify.svc.cluster.local:5001`) using an admin login + CSRF token:

1. **Wait for API & initialize admin** (`/console/api/setup` + `/console/api/login`).
2. **Install marketplace plugins** (`langgenius/ollama` and `langgenius/agent`) if not already installed.
3. **Configure Ollama model credentials** (`/models/credentials`) with `context_size: "32768"`, `function_call_support: "true"`, and `nomic-embed-text:v1.5`.
4. **Register & authorize the MCP server** (`/tools/mcp/provider` + `auth`).
5. **Import & publish every workflow YAML** in `/workflows/*.yml` (`/console/api/apps/imports` followed by `/console/api/apps/{app_id}/workflows/publish`).

> **Important:** Importing a workflow DSL in Dify only updates its **`draft`** version. Calling `POST /console/api/apps/{app_id}/workflows/publish` for *every* imported workflow (not only schedule workflows) ensures Explore and API callers immediately execute the latest version.

### Verify Step 5

```shell
$ kubectl logs -n dify job/dify-bootstrap
Logged in to Dify console API
Plugin already installed: langgenius/ollama
Plugin already installed: langgenius/agent
Ollama model already configured: gemma4:31b (llm)
MCP server ready: mcp-server
Updated workflow: Workflow A - Inbound Email Triage & Draft (status=completed)
Published workflow: Workflow A - Inbound Email Triage & Draft (...)
Updated workflow: Workflow D - Unread Email Batch Poller (status=completed)
Published workflow: Workflow D - Unread Email Batch Poller (...)
Dify bootstrap completed.
```

---

## Step 6: Workflow Design (`Workflow A` + `Workflow D`)

### Workflow A (`advanced-chat`): Triage + Inline Feedback

![dify-workflow-a-canvas.png](https://res.cloudinary.com/elatov/image/upload/v1796612795/blog-pics/dify-with-mcp//dify-workflow-a-canvas.png)

`Workflow A` runs in `advanced-chat` mode so every email gets its own interactive Explore thread:

1. **Classify Turn (`code`) + Route (`if-else`)**: If the user message is `triage` (sent by Workflow D), run the full triage pipeline; otherwise, route to `Feedback & Memory Agent`.
2. **Fetch & Format Email**: Call `gmail_action(list_unread)` / `gmail_action(get_message)` and cap the body at `18,000` characters so multi-host log digests are not truncated mid-email.
3. **Recall & Distill Qdrant Rules**: Call `qdrant_memory(search)` and pass the top 6 hits through a Python `Format Recalled Rules` node that extracts concise `[sender=...] [category=...] [action=...] <rule>` lines—cutting prompt noise significantly.
4. **Classify & Summarize (`llm`, `gemma4:31b`)**: Output structured JSON (`email_category`, `extra_labels`, `recommended_action`, `contains_error_logs`, `triage_reason`, `inbound_summary`), strictly obeying recalled Qdrant rules and avoiding ad-hoc labels or drafts on automated alerts.
5. **Multi-Step Triage Agent (`agent`, `function_calling`) + `Extract Triage Evidence` (`code`)**: Explicitly prompted with the allowlisted `ssh_triage` targets and tool names so it never guesses raw shell commands like `df -h` or `dmesg`. A downstream `Extract Triage Evidence` Python node pulls the raw `tool_response` outputs directly from `triage_agent.json` so live diagnostic results are never lost even if the agent's second round trims context.
6. **Apply Actions & Strip `<think>`**: Calls `gmail_action(modify_labels)` (and `create_draft` only when a human reply is expected), records the session in Postgres via `pg_state(upsert_session)`, and strips any `<think>...</think>` blocks using plain string slicing (avoiding `re` regex backtracking, which can segfault inside `dify-sandbox`'s restricted seccomp runtime) before sending the final Markdown answer.

### Workflow D (`workflow`): Batch Poller with Deduplication & Thread Naming

`Workflow D` runs on a 4-hour cron (`0 */4 * * *`) or manual webhook:

1. Fetch up to 10 unread message IDs via `gmail_action(list_unread)`.
2. Log into `/console/api/login`, extract `Cookie` + `X-CSRF-Token`, and resolve the `installed_app_id` for `Workflow A`.
3. Loop sequentially (`parallel_nums: 1`) over each unread message ID:
   - **`Check Session in Postgres` (`pg_state`)**: Look up `gmail_message_id` in `email_draft_sessions`.
   - **`Skip If Already Triaged` (`if-else`)**: If a session already exists, skip it—leaving the email `UNREAD` in Gmail until you read it manually, without duplicating Explore threads.
   - **`Get Email Subject` (`gmail_action`)** → **`Start Workflow A Thread` (`http-request`)** → **`Extract Conversation & Subject` (`code`)** → **`Rename Thread to Subject` (`http-request`)** via `POST /console/api/installed-apps/{id}/conversations/{cid}/name`.

### Verify Step 6

Check the Dify database or Studio Logs to confirm `Workflow D` iterates cleanly and `Workflow A` records sessions in `email_draft_sessions`:

```shell
$ kubectl exec -n postgres statefulset/postgresql -- psql -U postgres -d app_state -c \
  "SELECT gmail_message_id, status, left(subject, 50) AS subject, updated_at FROM email_draft_sessions ORDER BY updated_at DESC LIMIT 5;"
 gmail_message_id |  status  |                      subject                       |          updated_at
------------------+----------+----------------------------------------------------+-------------------------------
 19b4c1ea00000001 | ARCHIVED | Alert (firing): warning ()                         | 2026-12-06 21:17:14.511104+00
 19b4c27b00000002 | ARCHIVED | Loki Results on loki-kube-events-check             | 2026-12-06 21:10:32.790043+00
 19b4c35b00000003 | ARCHIVED | Application app-home sync status is 'Unknown'      | 2026-12-06 21:04:55.691948+00
 19b4c38800000004 | ARCHIVED | Falco Notice                                       | 2026-12-06 20:57:53.792530+00
 19b4c4a900000005 | ARCHIVED | apt updates on bastion.domain.com                  | 2026-12-06 20:46:00.427545+00
(5 rows)
```

---

## How It Works in Practice

### 1. Scheduled Batch Run & Subject-Named Threads

When `Workflow D` runs, each new unread email spawns a dedicated **Explore** conversation renamed to the email's subject (for example, `Alert (firing): warning ()` or `Loki Results on ...`), while previously triaged unread messages are skipped automatically.

![dify-workflow-d-logs.png](https://res.cloudinary.com/elatov/image/upload/v1796612795/blog-pics/dify-with-mcp/dify-workflow-d-logs.png)
*Screenshot: Dify Studio Workflow D execution log.*

### 2. Live Verification + Inline Feedback Learning

For an infrastructure alert email (`alerts@domain.com`), `Workflow A` recalls the matching Qdrant policy, invokes `ssh_triage` to inspect live cluster state, and posts a concise summary (without inventing placeholder drafts):

```markdown
### Email Processing Summary
- **From:** `alerts@domain.com`
- **Subject:** `Loki Results on loki-linux-error-check`
- **Applied Labels:** `lab-work-action`
- **Live Checks:** All nodes `Ready` (`DiskPressure=False`), pods `1/1 Running`
- **Status:** HISTORICAL / RESOLVED (no active pressure; stale terminated pod objects noted for cleanup)
- **Draft Created:** No (`summarize_only`)
```

Replying directly in that same Explore thread routes to `Feedback & Memory Agent`, which updates Gmail labels and upserts a deduplicated rule into Qdrant:

> *"For `apt updates` emails, label as `lab-work-action`, set `summarize_only`, and recommend using the web upgrade portal instead of running manual `apt` commands."*

![dify-explore-thread-example.png](https://res.cloudinary.com/elatov/image/upload/v1796612795/blog-pics/dify-with-mcp/dify-explore-thread-example.png)
*Screenshot: Dify Explore conversation showing the triage summary and inline feedback.*

---

## Dify vs. n8n: Practical Comparison

Having built the exact same pipeline in both **n8n** and **Dify**, here is how they compare in practice:

| Dimension                   | Dify                                                                                                                                   | n8n                                                                                                                |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Primary strength**        | AI-native orchestration: built-in `Agent` nodes (`function_calling` / ReAct), LLM prompt nodes, and **Explore** chat UI out of the box | Deterministic workflow plumbing: cron, webhooks, OAuth2 refresh, REST APIs, retries, and rich data transformations |
| **Human-in-the-loop UI**    | Native **Explore** chat threads per email (no separate Open WebUI Pipe needed)                                                         | Needs an external UI (e.g., Open WebUI + custom Pipe function)                                                     |
| **MCP integration**         | First-class MCP provider support inside Agent and Tool nodes                                                                           | Requires custom HTTP/MCP glue or community nodes                                                                   |
| **Operational footprint**   | Heavy (~9 pods: `api`, `worker`, `worker-beat`, `trigger-worker`, `plugin-daemon`, `plugin-connector`, `sandbox`, `web`, `redis`)      | Lightweight (1 main pod + Postgres)                                                                                |
| **Declarative GitOps**      | Needs a custom `bootstrap.py` Job (plugins, model credentials, MCP auth, import + explicit `/workflows/publish`)                       | Single CLI (`n8n import:workflow`) + credential JSON import                                                        |
| **Deterministic scripting** | Python `code` nodes run inside `dify-sandbox` (restricted stdlib/network)                                                              | Full JS/Python Code nodes with easy multi-item array/map handling                                                  |
| **Best fit**                | Multi-step agentic reasoning, tool loops, and built-in conversational UI                                                               | High-reliability batch ETL, strict state machines, and minimal cluster overhead                                    |

**Takeaway:** Dify shines when you want native multi-turn Explore threads and `function_calling` agent loops without maintaining a separate chat frontend. The trade-off is a noticeably larger Kubernetes footprint (`plugin-daemon`, Celery workers, sandbox) and stricter requirements around timeouts and explicit workflow publishing during GitOps syncs.
