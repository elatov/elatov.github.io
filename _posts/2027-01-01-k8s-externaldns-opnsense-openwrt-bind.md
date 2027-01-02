---
published: true
layout: post
title: "Automated High-Availability Internal DNS with OPNsense BIND, OpenWrt BIND Secondary, Ansible, and Kubernetes ExternalDNS"
categories: [networking, kubernetes]
tags: [opnsense, openwrt, bind, dns, rfc2136, external-dns, kubernetes, metallb, ansible, gateway-api]
---

Managing internal DNS in a homelab usually starts simple: a list of static host overrides in **OPNsense Unbound** and a mirrored `/etc/hosts` file in **OpenWrt `dnsmasq`** pushed via Ansible. That works fine for physical servers and VMs, but once you run a Kubernetes cluster with **Gateway API** (`HTTPRoute`, `TLSRoute`, `TCPRoute`) and **MetalLB** `LoadBalancer` services, static DNS quickly becomes a chore—every new service means editing an Ansible YAML file, re-running playbooks against both routers, and keeping aliases in sync by hand.

This post walks through how I replaced manual dual-router static host overrides with a **single authoritative internal zone (`home.internal`)** that is:

- **Highly Available:** OPNsense runs **BIND (`os-bind`)** as the Primary authoritative server on port `53530`, and OpenWrt runs **BIND (`bind-server`)** as a Secondary on port `53530`, automatically replicating changes via TSIG-authenticated `AXFR`/`IXFR` and persisting the zone to flash. Both routers continue serving `home.internal` locally even if the other router or the Kubernetes cluster goes down.
- **Automated for Kubernetes:** **ExternalDNS** (`--provider=rfc2136`) watches Gateway API routes and annotated MetalLB `LoadBalancer` services across all namespaces and dynamically updates OPNsense BIND using a TSIG key pulled from HashiCorp Vault.
- **Automated for Static LAN Hosts:** Ansible continues managing non-Kubernetes hosts (`group_vars/all/dns.yml`) in the *same* `home.internal` zone via `community.general.nsupdate`, while ExternalDNS tracks its own records with `TXT` ownership records so the two never clobber each other.

*(All IP addresses, hostnames, domains, and repository URLs below are anonymized using RFC 5737 documentation ranges: `192.0.2.0/24` for the internal LAN, `192.0.2.1` for OPNsense `fw`, `192.0.2.2` for OpenWrt `wrt`, `192.0.2.200` for MetalLB TCP/UDP services, `192.0.2.204` for the Istio Gateway, and `home.internal` for the internal DNS zone.)*

---

## Goal and Architecture

Instead of duplicating static DNS records into two different resolver configs (OPNsense Unbound and OpenWrt `dnsmasq`), both routers keep their existing caching resolvers on port `53` and simply forward `home.internal` to their own local authoritative BIND instance on port `53530`:

![Automated Internal DNS Architecture](https://res.cloudinary.com/elatov/image/upload/v1798855903/blog-pics/k8s-external-dns-with-bind/architecture.jpg)

### Component Roles

| Component | Address / Port | Role |
| --- | --- | --- |
| **OPNsense Unbound** | `192.0.2.1:53` | Primary client-facing caching resolver; forwards `home.internal` → `127.0.0.1:53530`. |
| **OPNsense BIND (`os-bind`)** | `192.0.2.1:53530` | Authoritative **Primary** for `home.internal`. Accepts TSIG-authenticated RFC2136 updates and AXFR/IXFR transfers (`rndc-key`, `hmac-sha256`). |
| **OpenWrt `dnsmasq`** | `192.0.2.2:53` | Secondary client-facing caching resolver; forwards `/home.internal/127.0.0.1#53530` with `rebind_domain` enabled. |
| **OpenWrt BIND (`bind-server`)** | `192.0.2.2:53530` | Authoritative **Secondary** for `home.internal`. Pulls incremental updates (`IXFR`) every 60s and persists `/etc/bind/zones/home.internal.db` to `/overlay`. |
| **Kubernetes `external-dns-int`** | `dns` namespace | Watches `gateway-httproute`, `gateway-tcproute`, `gateway-tlsroute`, and `LoadBalancer` `service` resources for `home.internal` and syncs them via RFC2136 (`txtOwnerId: home-int`). |
| **Ansible (`nsupdate`)** | Control node | Pushes static LAN hosts and CNAME aliases (`group_vars/all/dns.yml`) to `192.0.2.1:53530` via TSIG RFC2136. |

> **Why BIND on OpenWrt instead of forwarding `home.internal` from OpenWrt to OPNsense?**
> Forwarding from OpenWrt to OPNsense creates a single point of failure—if OPNsense reboots for a firmware upgrade, internal name resolution breaks across the LAN. Modern OpenWrt routers (like an ARM64 GL.iNet MT6000 with 1 GB RAM and 8 GB eMMC) run `bind-server` effortlessly (~30 MB RAM), keeping a live, disk-persisted Secondary copy of `home.internal` at all times.

---

## Step 1: Create a Shared TSIG Key in Vault

Generate a 32-byte `hmac-sha256` TSIG secret and store it in HashiCorp Vault. OPNsense's `os-bind` plugin names its built-in RNDC TSIG key `rndc-key`, so using that key name lets OPNsense, OpenWrt, Ansible, and ExternalDNS share a single credential cleanly:

```bash
SECRET=$(openssl rand -base64 32)
vault kv put apps/lab-infra/bind \
  tsig_key_name=rndc-key \
  tsig_algorithm=hmac-sha256 \
  tsig_secret="$SECRET"
unset SECRET
```

### Verify Step 1

Confirm the keys exist without printing the secret value:

```bash
vault kv get -format=json apps/lab-infra/bind | \
  jq '{keys: (.data.data | keys), tsig_key_name: .data.data.tsig_key_name, tsig_algorithm: .data.data.tsig_algorithm}'
```

Expected output:

```json
{
  "keys": [
    "tsig_algorithm",
    "tsig_key_name",
    "tsig_secret"
  ],
  "tsig_key_name": "rndc-key",
  "tsig_algorithm": "hmac-sha256"
}
```

---

## Step 2: Configure OPNsense BIND Primary via Ansible

In `playbooks/fw.yaml` (using the `oxlorg.opnsense` collection), configure `os-bind` on port `53530` as the Primary for `home.internal`.

To ensure **zero downtime** during the cutover, keep the task ordering strictly in this sequence:
1. Install `os-bind` and configure the `LAN` ACL, general settings (`port: 53530`, `listen_ipv4: ['127.0.0.1', '192.0.2.1']`), and RNDC TSIG key (`hmac-sha256`).
2. Create the `home.internal` primary zone (`ttl: 300`, `refresh: 60`, `retry: 60`, `negative: 60`) with `allowrndcupdate: '1'` and `allowrndctransfer: '1'`.
3. Add the bootstrap `@ NS fw.home.internal.` and `fw A 192.0.2.1` records so BIND accepts the zone.
4. Reload BIND, open LAN TCP/UDP `53530`, add the Unbound domain forwarder (`home.internal` → `127.0.0.1:53530`), and push static records via `community.general.nsupdate`.
5. Only **after** BIND is populated and forwarding is active, remove the legacy static Unbound host/alias overrides.

```yaml
# BIND general settings + RNDC TSIG key
- name: Configure BIND general settings
  oxlorg.opnsense.bind_general:
    enabled: true
    port: 53530
    listen_ipv4: ['127.0.0.1', '192.0.2.1']
    query_acl: ['LAN']
    dnssec_validation: 'no'

- name: Set BIND RNDC TSIG key (from Vault)
  oxlorg.opnsense.raw:
    url: 'bind/general/set'
    action: post
    data:
      general:
        rndcalgo: 'hmac-sha256'
        rndcsecret: "{{ bind_tsig_secret }}"

# Primary zone + RFC2136 / TSIG transfer + bootstrap NS/A records
- name: Configure primary zone home.internal
  oxlorg.opnsense.bind_domain:
    name: 'home.internal'
    mode: 'primary'
    server: 'fw.home.internal'
    admin_mail: 'admin.home.internal'
    ttl: 300
    refresh: 60
    retry: 60
    negative: 60
    query_acl: ['LAN']

- name: Enable RFC2136 updates & TSIG transfers on home.internal
  oxlorg.opnsense.raw:
    url: "bind/domain/setDomain/{{ bind_zone_uuid }}"
    action: post
    data:
      domain:
        allowrndcupdate: '1'
        allowrndctransfer: '1'

- name: Add bootstrap NS and glue A records
  oxlorg.opnsense.bind_record:
    domain: 'home.internal'
    name: "{{ item.name }}"
    type: "{{ item.type }}"
    value: "{{ item.value }}"
  loop:
    - { name: '@', type: 'NS', value: 'fw.home.internal.' }
    - { name: 'fw', type: 'A', value: '192.0.2.1' }

# Forward home.internal from Unbound -> local BIND and push static records
- name: Forward home.internal from Unbound to local BIND
  oxlorg.opnsense.unbound_forward:
    domain: 'home.internal'
    target: '127.0.0.1'
    port: 53530

- name: Push static A records to BIND via RFC2136
  community.general.nsupdate:
    server: '192.0.2.1'
    port: 53530
    key_name: 'rndc-key'
    key_algorithm: 'hmac-sha256'
    key_secret: "{{ bind_tsig_secret }}"
    zone: 'home.internal.'
    record: "{{ item.host }}"
    type: 'A'
    ttl: 300
    value: "{{ item.value }}"
  loop: "{{ internal_dns_hosts }}"
```

### Verify Step 2

Run the playbook and verify BIND is listening on `53530` and Unbound is forwarding `home.internal` cleanly:

```bash
ansible-playbook playbooks/fw.yaml --tags dns

# Query BIND directly for the SOA
dig @192.0.2.1 -p 53530 home.internal SOA +short
# fw.home.internal. admin.home.internal. 2612311926 60 60 604800 60

# Query Unbound on port 53 for a static LAN host
dig @192.0.2.1 host-a.home.internal +short
# 192.0.2.10
```

---

## Step 3: Configure OpenWrt BIND Secondary via Ansible

In `playbooks/wrt.yaml` (using `community.openwrt`), install `bind-server` and `libopenssl3`, configure `/etc/bind/named.conf` as a Secondary for `home.internal`, wait for the initial TSIG `AXFR` to populate `/etc/bind/zones/home.internal.db`, and only *then* remove the legacy `/etc/hosts.internal` file and point `dnsmasq` at `127.0.0.1#53530`.

```yaml
- name: Install bind-server and libopenssl3
  community.openwrt.apk:
    name: [bind-server, libopenssl3]
    state: present

- name: Configure BIND secondary (/etc/bind/named.conf)
  community.openwrt.copy:
    dest: /etc/bind/named.conf
    content: |
      key "rndc-key" {
          algorithm hmac-sha256;
          secret "{{ bind_tsig_secret }}";
      };
      options {
          directory "/tmp";
          listen-on port 53530 { 127.0.0.1; 192.0.2.2; };
          allow-query { 127.0.0.1; 192.0.2.0/24; };
          recursion no;
      };
      zone "home.internal" {
          type secondary;
          file "/etc/bind/zones/home.internal.db";
          primaries { 192.0.2.1 port 53530 key "rndc-key"; };
          allow-notify { 192.0.2.1; key "rndc-key"; };
          allow-transfer { key "rndc-key"; };
          allow-update-forwarding { key "rndc-key"; };
      };
  notify: Restart named

- name: Wait for initial AXFR before switching dnsmasq
  community.openwrt.stat:
    path: /etc/bind/zones/home.internal.db
  register: zone_file
  until: zone_file.stat.exists and zone_file.stat.size > 0
  retries: 20
  delay: 3

- name: Forward home.internal from dnsmasq to local BIND
  community.openwrt.uci:
    autocommit: true
    operations:
      - { command: set, key: dhcp.@dnsmasq[0].server, value: ['/home.internal/127.0.0.1#53530', '192.0.2.1', '1.1.1.1'] }
      - { command: set, key: dhcp.@dnsmasq[0].rebind_domain, value: ['home.internal'] }
      - { command: set, key: dhcp.@dnsmasq[0].addnhosts, value: [] }
  notify: Restart dnsmasq
```

### Verify Step 3

Run the OpenWrt playbook and verify the zone transferred over TSIG and resolves via `dnsmasq` on port `53`:

```bash
ansible-playbook playbooks/wrt.yaml --tags dns

# On OpenWrt, check the BIND transfer log
logread | grep -i named | tail -n 5
# transfer of 'home.internal/IN' from 192.0.2.1#53530: connected using TSIG rndc-key
# zone home.internal/IN: transferred serial 2612311926: TSIG 'rndc-key'
# Transfer status: success

# Verify identical answers from both routers
dig @192.0.2.1 host-a.home.internal +short
dig @192.0.2.2 host-a.home.internal +short
```

---

## Step 4: Deploy Kubernetes `external-dns-int` with RFC2136

In the `k8s-external-dns` GitOps repository (`overlays/home/int/`), deploy ExternalDNS into the `dns` namespace using Kustomize + Helm (`external-dns` chart `1.24.0`), pulling the TSIG key (`tsigKeyName`, `tsigAlgorithm`, `tsigSecret`) from Vault (`lab-infra/bind`) into the `external-dns-int-secrets` Kubernetes Secret via External Secrets Operator.

**`overlays/home/int/values.yaml`:**

```yaml
fullnameOverride: "external-dns-int"

serviceAccount:
  create: true

rbac:
  create: true

deploymentStrategy:
  type: Recreate

logLevel: info

sources:
  - gateway-httproute
  - gateway-tcproute
  - gateway-tlsroute
  - service

policy: sync
txtOwnerId: "home-int"

domainFilters:
  - "home.internal"

provider:
  name: rfc2136

env:
  - name: EXTERNAL_DNS_RFC2136_TSIG_KEYNAME
    valueFrom:
      secretKeyRef:
        name: external-dns-int-secrets
        key: tsigKeyName
  - name: EXTERNAL_DNS_RFC2136_TSIG_SECRET_ALG
    valueFrom:
      secretKeyRef:
        name: external-dns-int-secrets
        key: tsigAlgorithm
  - name: EXTERNAL_DNS_RFC2136_TSIG_SECRET
    valueFrom:
      secretKeyRef:
        name: external-dns-int-secrets
        key: tsigSecret

extraArgs:
  - --rfc2136-host=192.0.2.1
  - --rfc2136-port=53530
  - --rfc2136-zone=home.internal
  - --rfc2136-tsig-axfr
  - --service-type-filter=LoadBalancer
```

**`overlays/home/int/kustomization.yaml`:**

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
- externalsecret.yaml

helmCharts:
- name: external-dns
  repo: https://kubernetes-sigs.github.io/external-dns/
  version: "1.24.0"
  releaseName: external-dns-int
  namespace: dns
  valuesFile: values.yaml
```

### Verify Step 4

Confirm the `ExternalSecret` synced, the pod is healthy, and the Helm chart generated RBAC rules for `gateways`, `httproutes`, `tcproutes`, `tlsroutes`, `services`, and `namespaces`:

```bash
kubectl get externalsecret,po -n dns
kubectl logs -n dns deploy/external-dns-int --tail=20
```

Any `HTTPRoute` or `TLSRoute` attached to `default/web-gateway` (`192.0.2.204`) with a `*.home.internal` hostname immediately gets an `A` record (`192.0.2.204`) plus a companion `a-<host>.home.internal` `TXT` ownership record. Likewise, any `LoadBalancer` service annotated with `external-dns.kubernetes.io/hostname: <host>.home.internal` automatically gets an `A` record pointing to its MetalLB IP.

---

## Step 5: Hand Over Existing Static Kubernetes Records to ExternalDNS

With `--registry=txt` and `txtOwnerId: home-int`, ExternalDNS safely refuses to overwrite pre-existing unmanaged records in BIND. To hand over records that were previously static in `group_vars/all/dns.yml`:

1. Remove the Kubernetes-managed hostnames from `group_vars/all/dns.yml` so future Ansible runs don't re-add them.
2. Delete the old unmanaged records from OPNsense BIND via `nsupdate`:

```bash
nsupdate -y "hmac-sha256:rndc-key:$(vault kv get -field=tsig_secret apps/lab-infra/bind)" <<'EOF'
server 192.0.2.1 53530
zone home.internal.
update delete syslog.home.internal. A
update delete smtp.home.internal. CNAME
update delete ntp.home.internal. CNAME
update delete netflow.home.internal. CNAME
update delete media.home.internal. A
send
EOF
```

3. Trigger an immediate sync (or wait up to 60 seconds):

```bash
kubectl rollout restart deploy/external-dns-int -n dns
```

---

## Example: End-to-End Working Verification

Once ExternalDNS creates or updates a record on OPNsense BIND (`192.0.2.1:53530`), OpenWrt BIND (`192.0.2.2:53530`) pulls the incremental `IXFR` transfer within 60 seconds, and both routers serve identical answers on port `53`:

![Live Verification Output](https://res.cloudinary.com/elatov/image/upload/v1798855903/blog-pics/k8s-external-dns-with-bind/verification-terminal.jpg)

You can also inspect the `TXT` ownership records directly on OPNsense BIND to verify ExternalDNS owns each Kubernetes record while leaving Ansible's static hosts untouched:

```bash
dig @192.0.2.1 -p 53530 a-app.home.internal TXT +short
# "heritage=external-dns,external-dns/owner=home-int,external-dns/resource=httproute/app/app-int"

dig @192.0.2.1 -p 53530 a-syslog.home.internal TXT +short
# "heritage=external-dns,external-dns/owner=home-int,external-dns/resource=service/syslog/syslog-ng"

# Static host managed by Ansible (no TXT ownership record — untouched by ExternalDNS)
dig @192.0.2.1 -p 53530 host-a.home.internal A +short
# 192.0.2.10
```

---

## Issues Encountered and How They Were Fixed

1. **`os-bind` rejected `retry: 30` during domain creation**
   - **Symptom:** `Value of field 'retry' is not valid - Must be greater than or equal to 60!`
   - **Fix:** OPNsense's `os-bind` `Domain.xml` schema enforces a 60-second minimum on `refresh`, `retry`, and `negative`. Setting `retry: 60` resolved it immediately.

2. **`nsupdate` returned `SERVFAIL` (`rc: 2`) on a brand-new `os-bind` primary zone**
   - **Symptom:** Every `community.general.nsupdate` call failed with `SERVFAIL`. Running `named-checkzone` on OPNsense showed `zone home.internal/IN: has no NS records — not loaded due to errors.`
   - **Fix:** `os-bind` generates a new primary zone file with only an `SOA` record. Adding bootstrap `@ NS fw.home.internal.` and `fw A 192.0.2.1` records via `oxlorg.opnsense.bind_record` before reloading BIND fixed zone loading.

3. **Stale `.jnl` journal caused `SERVFAIL` after updating SOA `negative` TTL**
   - **Symptom:** Lowering `negative: 300` → `60` caused `os-bind` to regenerate `/usr/local/etc/namedb/primary/home.internal.db` while leaving the older `home.internal.db.jnl` journal on disk, causing BIND to reject the out-of-sync journal on reload.
   - **Fix:** Added an Ansible task to remove `home.internal.db.jnl` before reloading BIND whenever `bind_domain` or the bootstrap records change, followed immediately by the `nsupdate` static sync and ExternalDNS's next 1-minute reconciliation.

4. **OpenWrt `bind-server` crashed in a `procd` loop on startup**
   - **Symptom:** `procd` reported `Instance named::instance1 is in a crash loop`, and running `named -g` manually printed `Error loading shared library libcrypto.so.3: No such file or directory`.
   - **Fix:** OpenWrt 25.12's `bind-server` package did not automatically pull in `libopenssl3`. Adding `libopenssl3` alongside `bind-server` in `wrt.yaml` fixed startup immediately.

5. **OpenWrt `dnsmasq` negative caching and `/etc/bind/zones` mode drift**
   - **Symptom:** Querying a newly created hostname right before OpenWrt's 60s refresh cached `NXDOMAIN` for 5 minutes; also Ansible kept reporting `changed` on `/etc/bind/zones` because OpenWrt's `/etc/init.d/named` sets `0775` while the task had `0755`.
   - **Fix:** Lowered the `home.internal` SOA `negative` TTL to `60` seconds (which propagates to both routers via IXFR), added `rebind_domain: [home.internal]` so `dnsmasq` doesn't drop RFC1918 replies from local BIND, and updated `/etc/bind/zones` to `mode: "0775"`.

6. **ExternalDNS `v0.24` chart schema and annotation prefix changes**
   - **Symptom:** `kustomize build --enable-helm` rejected `logLevel: trace` against the chart's JSON schema, and `v0.24` disables the legacy `external-dns.alpha.kubernetes.io/` annotation prefix by default.
   - **Fix:** Set `logLevel: info` and used `external-dns.kubernetes.io/hostname` on all `LoadBalancer` services.

7. **Ansible `nsupdate` `CNAME` vs. ExternalDNS `A` record loop**
   - **Symptom:** After ExternalDNS claimed Kubernetes routes as `A` records, Ansible kept reporting `changed` for legacy `CNAME` aliases of those same hostnames (since BIND refuses to add a `CNAME` alongside an existing `A` record).
   - **Fix:** Removed the Kubernetes-managed entries from `group_vars/all/dns.yml` so Ansible owns only static LAN hosts and ExternalDNS owns all Kubernetes routes and services.
