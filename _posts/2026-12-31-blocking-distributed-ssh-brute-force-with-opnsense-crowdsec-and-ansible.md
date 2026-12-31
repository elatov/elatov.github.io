---
published: true
layout: post
title: "Blocking Distributed SSH Brute-Force Attacks with OPNsense, Centralized CrowdSec, /24 Subnet Bans, and Ansible"
categories: [security, networking]
tags: [opnsense, crowdsec, ansible, ssh, pf, nftables, firewall, security]
---

Exposing SSH on non-standard ports cuts down opportunistic port-22 noise, but it does not stop modern distributed botnets. Recently, I noticed two things happening at the same time on my homelab:

1. A sudden storm of host-level **CrowdSec** alert emails (`crowdsecurity/ssh-bf`) from dozens of rotating IPs inside the same `/24` subnets.
2. Daily Linux `aureports` digests revealing an even sneakier pattern: **distributed, low-and-slow SSH username spraying**—hundreds of failed logins spread across 140+ distinct IPs inside a handful of `/24` ranges, with each individual IP making only 1–3 attempts so it stayed *below* CrowdSec's default 6-attempt per-IP threshold.

At the same time, my **OPNsense** edge firewall was simply port-forwarding inbound TCP traffic straight to the internal Linux hosts without any edge threat intelligence or connection rate limiting. Worse, its Destination NAT (DNAT) rules were using `associated_rule: pass` (`rdr pass`), which in FreeBSD's `pf` bypasses filter rules entirely.

This post walks through how I turned OPNsense and two internal Linux hosts into a **multi-layered, centralized, defense-in-depth SSH defense** managed completely with **Ansible**:

- **Edge Threat Intelligence (`os-crowdsec` on OPNsense):** Kernel-level `pf` blocking of 23,000+ community and local malicious IPs/ranges before traffic reaches the internal host.
- **Native `pf` Connection Rate-Limiting:** Automatic `<virusprot>` bans for any IP opening more than 6 new SSH connections per 60 seconds (or >10 concurrent connections) on port `2222`.
- **Custom `/24` Subnet Banning (`local/ssh-bf-subnet24`):** A CrowdSec leaky-bucket scenario that bans an entire `/24` range as soon as **3 distinct IPs** in that subnet fail SSH authentication within 5 minutes.
- **Centralized OPNsense LAPI + Dual Enforcement:** LAN-accessible Linux hosts push both single-IP and `/24` subnet alerts to OPNsense's CrowdSec LAPI (`192.0.2.1:8080`)—immediately dropping attackers at the WAN edge—while *also* keeping their local `nftables` bouncers synced for defense-in-depth.

*(All IP addresses, hostnames, ports, and domains below are anonymized using RFC 5737 / RFC 2544 documentation ranges: `192.0.2.0/24` for the internal LAN, `203.0.113.10` for the WAN interface, `198.51.100.0/24` / `198.51.101.0/24` / `198.18.21.0/24` for example attacker subnets, and `2222` for the forwarded SSH port.)*

---

## Goal and Architecture

Because OPNsense only forwards SSH TCP streams to the internal Linux hosts (`host-a` and `host-b`), **OPNsense never sees the `sshd` authentication logs** on those hosts. Running CrowdSec independently on OPNsense and on each Linux host meant OPNsense could only block known CAPI (Community API) scanners and port scans—never the new SSH brute-forcers hitting `host-a` or `host-b`.

By promoting OPNsense to the **centralized CrowdSec LAPI** for the LAN (`192.0.2.1:8080`), an attack detected on *either* Linux host is enforced **everywhere** within seconds:

![Multi-Layer SSH Defense Architecture](https://res.cloudinary.com/elatov/image/upload/v1798693033/blog-pics/opnsense-crowdsec/crowdsec-opnsense-architecture.png)

### Traffic & Enforcement Flow

| Layer | Component | What It Catches & Enforces |
| --- | --- | --- |
| **1. WAN NAT (`pf`)** | OPNsense plain `rdr` (no `rdr pass`) | Translates WAN `2222` to `192.0.2.10:22` and hands packets to `pf` filter rules instead of bypassing them. |
| **2. Edge Blocklists (`pf`)** | `<virusprot>` + `<crowdsec_blocklists>` | Immediately drops packets from rate-limit violators, 23,000+ CrowdSec CAPI IPs, and any `Ip` or `/24 Range` banned by `fw`, `host-a`, or `host-b`. Logs drops to `filterlog`. |
| **3. Edge Rate-Limit (`pf`)** | `SSH_TO_HOST_A_RATELIMIT` | Caps the SSH port forward (`2222` → `192.0.2.10:22`) at `max-src-conn 10` and `max-src-conn-rate 6/60`; violators are flushed and added to `<virusprot>`. |
| **4. Host Log Analysis** | CrowdSec Agent on `host-a` & `host-b` | Parses `sshd` logs with `crowdsecurity/ssh-bf` (6 failures/IP) **and** custom `local/ssh-bf-subnet24` (3 distinct IPs in a `/24` within 5m). Pushes alerts to OPNsense LAPI (`192.0.2.1:8080`). |
| **5. Host Defense-in-Depth** | Local `nftables` Bouncer on `host-a` & `host-b` | Pulls all shared decisions back from OPNsense's LAPI into local `nftables` sets, ensuring local enforcement even for lateral/LAN traffic. |

> **Why CrowdSec + `pf` instead of Suricata IPS or Zenarmor?**
> My OPNsense box runs on a low-power dual-core embedded CPU with Realtek NICs. Inline deep-packet inspection (Suricata IPS / Zenarmor) uses `netmap` and saturates small CPUs quickly—and still cannot inspect encrypted SSH payloads. Kernel `pf` table lookups (`<crowdsec_blocklists>` and `<virusprot>`) add virtually zero CPU overhead.

---

## Step 1: Install and Configure `os-crowdsec` on OPNsense via Ansible

In `playbooks/fw.yaml`, install `os-crowdsec`, enable the CrowdSec agent, LAPI (bound to the LAN IP `192.0.2.1`), firewall bouncer, and rule logging (`rules_log: '1'`), deploy `profiles.yaml` with both `Range` and `Ip` remediation, open LAN TCP `8080` to the LAPI, and restart CrowdSec:

```yaml
- name: Install os-crowdsec plugin
  tags: [crowdsec]
  oxlorg.opnsense.package:
    name: 'os-crowdsec'
    action: 'install'

- name: Configure CrowdSec (agent, LAPI on LAN, firewall bouncer)
  tags: [crowdsec]
  oxlorg.opnsense.raw:
    url: 'crowdsec/general/set'
    action: post
    data:
      general:
        agent_enabled: '1'
        lapi_enabled: '1'
        lapi_listen_address: '192.0.2.1'
        firewall_bouncer_enabled: '1'
        rules_log: '1'
  register: crowdsec_config_result

- name: Configure CrowdSec profiles (Range + IP remediation) on OPNsense
  tags: [crowdsec]
  ansible.builtin.copy:
    content: |
      name: default_range_remediation
      filters:
        - Alert.Remediation == true && Alert.GetScope() == "Range"
      decisions:
        - type: ban
          duration: 4h
      on_success: break
      ---
      name: default_ip_remediation
      filters:
        - Alert.Remediation == true && Alert.GetScope() == "Ip"
      decisions:
        - type: ban
          duration: 4h
      on_success: break
    dest: /usr/local/etc/crowdsec/profiles.yaml
    owner: root
    group: wheel
    mode: '0644'
  register: crowdsec_profiles_result
  connection: ssh
  become: true

- name: Allow LAN hosts to reach CrowdSec LAPI on fw
  tags: [crowdsec]
  oxlorg.opnsense.rule:
    description: 'ALLOW_LAN_TO_CROWDSEC_LAPI'
    interface: ['lan']
    direction: 'in'
    action: 'pass'
    ip_protocol: 'inet'
    protocol: 'TCP'
    source_net: '192.0.2.0/24'
    destination_net: '192.0.2.1'
    destination_port: '8080'
    sequence: 500
    match_fields: ['description']
    reload: true

- name: Restart CrowdSec service
  tags: [crowdsec]
  oxlorg.opnsense.service:
    name: 'crowdsec'
    action: 'restart'
  when: crowdsec_config_result is changed or crowdsec_profiles_result is changed
```

### Verify Step 1

On OPNsense (`fw`), confirm both services are running, LAPI is bound to `192.0.2.1:8080` (not `127.0.0.1`), CAPI is connected, and `<crowdsec_blocklists>` is populated:

```sh
service crowdsec status
service crowdsec_firewall status
sockstat -l4 | grep 8080
cscli capi status
cscli bouncers list
pfctl -s Tables | grep -E "crowdsec|virusprot"
pfctl -t crowdsec_blocklists -T show | wc -l
```

Expected output confirms:
- `crowdsec` and `crowdsec_firewall` running
- `sockstat -l4` showing `tcp4 192.0.2.1:8080 *:*`
- `You can successfully interact with Central API (CAPI)` and `Pulling community blocklist is enabled`
- `pfctl -t crowdsec_blocklists -T show | wc -l` returning ~20,000+ entries after the first CAPI pull

---

## Step 2: Replace `rdr pass` with Explicit WAN Filter Rules + SSH Rate-Limiting

By default, OPNsense port forwards created with `associated_rule: 'pass'` render in FreeBSD `pf` as:

```text
rdr pass on re0 inet proto tcp from any to (re0) port = 2222 -> 192.0.2.10 port 22
```

In `pf`, `rdr pass` **skips all filter rules**, which means inbound SSH traffic on port `2222` would bypass `<crowdsec_blocklists>` and `<virusprot>` completely!

To ensure port `2222` is evaluated against both CrowdSec and connection rate limits, we:

1. Create an explicit WAN `pass` filter rule **first** and reload it (so active SSH traffic is never dropped mid-apply).
2. Switch the DNAT rule to `associated_rule: ''` (plain `rdr`) and reload NAT.

```yaml
- name: Configure WAN filter rule for SSH port forward
  oxlorg.opnsense.rule:
    description: 'SSH_TO_HOST_A_RATELIMIT'
    interface: ['wan']
    direction: 'in'
    action: 'pass'
    ip_protocol: 'inet'
    protocol: 'TCP'
    source_net: 'any'
    destination_net: '192.0.2.10'
    destination_port: '22'
    state_type: 'keep'
    max_src_conn: 10
    max_src_conn_rate: 6
    max_src_conn_rates: 60
    overload: 'virusprot'
    log: true
    sequence: 100
    match_fields: ['description']
    reload: false
  register: wan_filter_rules_result

- name: Reload firewall filter rules
  oxlorg.opnsense.reload:
    target: rule
  when: wan_filter_rules_result is changed

- name: Configure Destination NAT rule for SSH
  oxlorg.opnsense.nat_destination:
    description: 'SSH_TO_HOST_A'
    interface: ['wan']
    ip_protocol: 'inet'
    protocol: 'TCP'
    source_net: ''
    destination_net: 'wanip'
    destination_port: '2222'
    target: '192.0.2.10'
    local_port: '22'
    associated_rule: ''
    log: false
    match_fields: ['description']
    sequence: 100
    reload: false
  register: nat_dnat_result

- name: Reload Destination NAT rules
  oxlorg.opnsense.reload:
    target: nat_destination
  when: nat_dnat_result is changed
```

### Verify Step 2

Check both the NAT table and the filter rules on OPNsense:

```sh
pfctl -s nat | grep 2222
pfctl -sr | grep -E "crowdsec|virusprot|max-src-conn|192\.0\.2\.10"
```

Confirm:
1. The DNAT rule starts with plain **`rdr on re0`** (no `rdr pass`).
2. Both `<virusprot>` and `<crowdsec_blocklists>` rules include **`log quick`** so drops are written to `/var/log/filter/latest.log`.
3. The SSH pass rule shows `keep state (source-track rule, max-src-conn 10, max-src-conn-rate 6/60, overload <virusprot> flush global, src.track 60)`:

```text
block drop in log quick from <virusprot> to any label "add09fc915886757c300419fc2ecc1e6"
block drop in log quick inet from <crowdsec_blocklists> to any label "2907bb72cee7566da8c1b72d71991687"
pass in log quick on re0 reply-to (re0 203.0.113.1) inet proto tcp from any to 192.0.2.10 port = ssh flags S/SA keep state (source-track rule, max-src-conn 10, max-src-conn-rate 6/60, overload <virusprot> flush global, src.track 60)
```

---

## Step 3: Add a Custom CrowdSec `/24` Subnet Scenario (`local/ssh-bf-subnet24`)

Standard `crowdsecurity/ssh-bf` uses a per-IP leaky bucket (`capacity: 5` → bans on the 6th failure from the same IP). Distributed botnets defeat this by rotating across dozens of IPs in the same `/24`, sending only 1–3 login attempts per IP.

To catch subnet-wide sprays without breaking single-IP bans, I added a custom scenario and templated `profiles.yaml` to my Ansible `crowdsec` role.

### 1. Role Defaults (`roles/crowdsec/defaults/main.yaml`)

```yaml
crowdsec_ssh_subnet24_ban: true
crowdsec_ssh_subnet24_capacity: 2      # capacity 2 = triggers on 3rd distinct IP in /24
crowdsec_ssh_subnet24_leakspeed: "5m"
crowdsec_ssh_subnet24_blackhole: "10m"
crowdsec_range_ban_duration: "4h"
crowdsec_ip_ban_duration: "4h"
enable_sync_to_fw: false
crowdsec_fw_lapi_host: "fw.lan"
crowdsec_fw_lapi_url: "http://192.0.2.1:8080"
```

### 2. Custom Scenario (`roles/crowdsec/templates/ssh-bf-subnet24.yaml.j2`)

Using CrowdSec's built-in `IpToRange()` and `IsIPV6()` expr helpers works uniformly across CrowdSec `v1.4.6` (Debian stable) through `v1.7+`:

```yaml
# Managed by Ansible (crowdsec role)
# Ban a /24 subnet when {{ (crowdsec_ssh_subnet24_capacity | int) + 1 }} distinct IPs fail SSH auth
type: leaky
name: local/ssh-bf-subnet24
description: "Detect distributed SSH brute-force from a /24 subnet"
filter: "evt.Meta.log_type == 'ssh_failed-auth' && !IsIPV6(evt.Meta.source_ip)"
groupby: "IpToRange(evt.Meta.source_ip, '/24')"
distinct: evt.Meta.source_ip
leakspeed: "{{ crowdsec_ssh_subnet24_leakspeed }}"
capacity: {{ crowdsec_ssh_subnet24_capacity }}
blackhole: "{{ crowdsec_ssh_subnet24_blackhole }}"
scope:
  type: Range
  expression: "IpToRange(evt.Meta.source_ip, '/24')"
labels:
  service: ssh
  type: bruteforce
  remediation: true
```

### 3. Profiles Template (`roles/crowdsec/templates/profiles.yaml.j2`)

Placing `default_range_remediation` above `default_ip_remediation` ensures `/24` alerts emit `Range` bans while normal single-IP alerts (`crowdsecurity/ssh-bf`, etc.) continue working unchanged:

```yaml
{% if crowdsec_ssh_subnet24_ban | bool %}
name: default_range_remediation
filters:
 - Alert.Remediation == true && Alert.GetScope() == "Range"
decisions:
 - type: ban
   duration: {{ crowdsec_range_ban_duration }}
notifications:
  - email_default
on_success: break
---
{% endif %}
name: default_ip_remediation
filters:
 - Alert.Remediation == true && Alert.GetScope() == "Ip"
decisions:
 - type: ban
   duration: {{ crowdsec_ip_ban_duration }}
notifications:
  - email_default
on_success: break
```

### Verify Step 3

On any Linux host after deploying the role, confirm the scenario loaded cleanly:

```bash
sudo cscli scenarios list | grep ssh-bf-subnet24
sudo systemctl status crowdsec --no-pager
```

---

## Step 4: Centralize LAN Hosts to OPNsense's LAPI (`enable_sync_to_fw`)

For LAN hosts behind OPNsense (`host-a` and `host-b`), I set `enable_sync_to_fw: true` in their playbooks.

When `enable_sync_to_fw: true`, `roles/crowdsec/tasks/sync_to_fw.yaml`:
1. Disables the host's local LAPI server (`api.server.enable: false` in `/etc/crowdsec/config.yaml`).
2. Registers the host's CrowdSec agent against `http://192.0.2.1:8080` and automatically validates the machine on `fw.lan` via `delegate_to`.
3. Generates a dedicated bouncer API key on `fw.lan` and points the host's local `crowdsec-firewall-bouncer` (`nftables`) at `http://192.0.2.1:8080/` for defense-in-depth.

```yaml
---
- name: Disable local CrowdSec LAPI when syncing to fw
  ansible.builtin.lineinfile:
    path: /etc/crowdsec/config.yaml
    insertafter: '^\s*server:\s*$'
    regexp: '^\s*enable:\s*'
    line: '    enable: false'
  notify: restart crowdsec

- name: Check if CrowdSec agent is already registered with fw LAPI
  ansible.builtin.command:
    cmd: "grep -q '{{ crowdsec_fw_lapi_url }}' /etc/crowdsec/local_api_credentials.yaml"
  register: crowdsec_lapi_registered
  failed_when: false
  changed_when: false

- name: Register CrowdSec agent with fw LAPI
  ansible.builtin.command:
    cmd: "cscli lapi register --machine {{ inventory_hostname }} -u {{ crowdsec_fw_lapi_url }}"
  when: crowdsec_lapi_registered.rc != 0
  notify: restart crowdsec

- name: Validate CrowdSec agent machine on fw LAPI
  ansible.builtin.command:
    cmd: "/usr/local/bin/cscli machines validate {{ inventory_hostname }}"
  delegate_to: "{{ crowdsec_fw_lapi_host }}"
  connection: ssh
  become: true
  vars:
    ansible_python_interpreter: /usr/local/bin/python3
  when: crowdsec_lapi_registered.rc != 0
  notify: restart crowdsec

- name: Check if CrowdSec firewall bouncer is already pointed to fw LAPI
  ansible.builtin.command:
    cmd: "grep -q '{{ crowdsec_fw_lapi_url }}' /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml"
  register: crowdsec_bouncer_synced
  failed_when: false
  changed_when: false

- name: Create CrowdSec firewall bouncer API key on fw LAPI
  ansible.builtin.shell:
    cmd: >-
      /usr/local/bin/cscli bouncers delete {{ inventory_hostname }}-bouncer >/dev/null 2>&1 || true;
      /usr/local/bin/cscli bouncers add {{ inventory_hostname }}-bouncer -o raw
  delegate_to: "{{ crowdsec_fw_lapi_host }}"
  connection: ssh
  become: true
  vars:
    ansible_python_interpreter: /usr/local/bin/python3
  register: fw_bouncer_key
  no_log: true
  when: crowdsec_bouncer_synced.rc != 0

- name: Point local crowdsec-firewall-bouncer api_url to fw LAPI
  ansible.builtin.lineinfile:
    path: /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml
    regexp: '^api_url:'
    line: "api_url: {{ crowdsec_fw_lapi_url }}/"
  when: crowdsec_bouncer_synced.rc != 0
  notify: restart crowdsec-firewall-bouncer

- name: Set local crowdsec-firewall-bouncer api_key from fw LAPI
  ansible.builtin.lineinfile:
    path: /etc/crowdsec/bouncers/crowdsec-firewall-bouncer.yaml
    regexp: '^api_key:'
    line: "api_key: {{ fw_bouncer_key.stdout | trim }}"
  no_log: true
  when: crowdsec_bouncer_synced.rc != 0
  notify: restart crowdsec-firewall-bouncer
```

On first-time bootstrap, run `fw.yaml` with `--tags crowdsec` first so `192.0.2.1:8080` is listening before the Linux hosts register:

```bash
ansible-playbook playbooks/fw.yaml --tags crowdsec
ansible-playbook site.yaml --tags crowdsec
```

### Verify Step 4

1. From `host-a` or `host-b`, verify TCP reachability to OPNsense's LAPI and confirm the local `nftables` bouncer is active:

   ```bash
   timeout 2 bash -c "cat < /dev/null > /dev/tcp/192.0.2.1/8080" && echo "LAPI reachable"
   sudo systemctl status crowdsec crowdsec-firewall-bouncer --no-pager
   sudo nft list chain ip crowdsec crowdsec-chain
   ```

2. On OPNsense (`fw`), confirm all machines and bouncers are registered and actively pulling:

   ```sh
   cscli machines list
   cscli bouncers list
   ```

---

## Example of It Working

Within a few hours of going live, the centralized stack proved itself immediately:

1. **Both LAN hosts synced to OPNsense's LAPI** (`host-a.lan-bouncer` and `host-b.lan-bouncer` alongside OPNsense's own `pf` bouncer).
2. **`local/ssh-bf-subnet24` caught and banned four separate `/24` botnet subnets** on the 3rd distinct attacking IP—immediately dropping the rest of each `/24` at the OPNsense WAN edge while `crowdsecurity/ssh-bf` and `firewallservices/pf-scan-multi_ports` continued banning individual scanners:

![Live CrowdSec Bouncers and /24 Subnet Decisions on OPNsense](https://res.cloudinary.com/elatov/image/upload/v1798693033/blog-pics/opnsense-crowdsec/crowdsec-live-decisions.png)

3. **Edge `pf` enforcement loaded 23,594 active entries** into `<crowdsec_blocklists>` and dropped over 1,300 unique scanning and brute-forcing IPs at the WAN edge within the first day (`pfctl -t crowdsec_blocklists -T show | wc -l`).

---

## Issues We Ran Into and How We Fixed Them

### 1. `rdr pass` Silently Bypassed CrowdSec & `<virusprot>`

During post-deploy verification, `pfctl -s nat` showed that port forwards created with `associated_rule: 'pass'` render as **`rdr pass`**. In FreeBSD `pf`, `rdr pass` skips filter evaluation entirely—meaning `<crowdsec_blocklists>` and `<virusprot>` are completely bypassed.

- **Fix:** Switched the DNAT rule to `associated_rule: ''` (plain `rdr`) and added an explicit WAN `pass` filter rule **before** reloading NAT so all inbound traffic on port `2222` is evaluated against CrowdSec and the SSH rate-limit rule.

### 2. Two-Layered OPNsense LAPI `i/o timeout` on `192.0.2.1:8080`

When `host-a` ran `cscli lapi register -u http://192.0.2.1:8080`, it failed with `dial tcp 192.0.2.1:8080: i/o timeout`—even *after* adding the `ALLOW_LAN_TO_CROWDSEC_LAPI` LAN pass rule!

Digging in with `sockstat -l4` and `sysctl` revealed two issues stacked on top of each other:
1. Even though `/usr/local/etc/crowdsec/config.yaml` had `listen_uri: 192.0.2.1:8080`, OPNsense's `action: 'reload'` on the `crowdsec` service **does not rebind the listening socket**, leaving CrowdSec stuck on `127.0.0.1:8080`.
2. FreeBSD on OPNsense had `net.inet.tcp.blackhole=2`, which silently drops SYNs to closed ports instead of sending TCP `RST`—making an unbound port look like a firewall timeout instead of `connection refused`.

- **Fix:** Added the `ALLOW_LAN_TO_CROWDSEC_LAPI` rule **and** changed `oxlorg.opnsense.service` (`crowdsec`) from `action: 'reload'` to **`action: 'restart'`**. Immediately after restart, `sockstat -l4` showed `192.0.2.1:8080` listening and `cscli lapi register` succeeded.

### 3. CrowdSec `v1.4.6` Scenario Crash (`unknown func Split`)

My first draft of `ssh-bf-subnet24.yaml.j2` used `Split()` / `Sprintf()` to compute the `/24` prefix because an initial `strings /usr/bin/crowdsec | grep -E "^(IpToRange|IsIPV6)$"` check missed the full Go symbol path. On Debian's CrowdSec `v1.4.6`, the service failed to start with `invalid filter ... unknown func Split`.

- **Fix:** Checking `strings /usr/bin/crowdsec | grep -iE "exprhelpers\."` confirmed `exprhelpers.IpToRange` and `exprhelpers.IsIPV6` are compiled natively into `v1.4.6` (and all newer versions `v1.6`/`v1.7+`). Switching to `!IsIPV6(evt.Meta.source_ip)` and `IpToRange(evt.Meta.source_ip, '/24')` worked across every host with zero version branching.

### 4. Async `os-crowdsec` Install Race & Unsupported `reload` Target

Two OPNsense API quirks surfaced during Ansible automation:
- `POST /api/core/firmware/install/os-crowdsec` returns immediately while `pkg` installs in the background, causing subsequent `crowdsec/general/get` calls to fail. **Fix:** Added a polling `until` task against `/api/core/firmware/info` (`retries: 30, delay: 10`).
- `oxlorg.opnsense.reload` does not support `crowdsec` as a target. **Fix:** Used `oxlorg.opnsense.service` (`name: 'crowdsec'`, `action: 'restart'`).

### 5. CrowdSec Drops Weren't Logged by Default (`rules_log: '0'`)

Initial `pfctl -sr` output showed `block drop in quick inet from <crowdsec_blocklists>` without the `log` keyword, so `/var/log/filter/latest.log` and OPNsense Firewall Live View never recorded CrowdSec drops.

- **Fix:** Set `rules_log: '1'` in `crowdsec/general/set` so every `<crowdsec_blocklists>` block is logged.

---

## Next Steps (Hardening Reminder)

With edge CrowdSec, `/24` subnet banning, and `pf` rate-limiting in place, the final SSH hardening step on the backend Linux hosts is disabling `PasswordAuthentication` in `/etc/ssh/sshd_config` (`PasswordAuthentication no`, `PubkeyAuthentication yes`) so even the very first 1–2 probes before a ban can never succeed against a password.
