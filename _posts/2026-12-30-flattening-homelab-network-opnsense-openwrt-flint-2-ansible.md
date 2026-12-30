---
published: true
layout: post
title: "Flattening a Double-NAT Homelab Network with OPNsense, OpenWrt 25.12 on a GL.iNet Flint 2, and Ansible"
categories: [networking, home_lab]
tags: [opnsense, openwrt, ansible, wifi-6, dnsmasq, unbound, prometheus, metallb]
---

For over a decade, my homelab network carried forward a layered topology that originally grew out of running [custom `fwbuilder` `iptables` policies](/2013/04/use-fwbuilder-to-deploy-an-iptables-firewall-to-a-dd-wrt-router/) and [tagged VLAN trunks](/2014/04/tag-multiple-vlans-on-trunk-port-on-dd-wrt-router/) on an **ASUS RT-AC68U** ([later flashed to ASUSWRT-Merlin](/2017/04/revert-to-asus-wrt-from-dd-wrt-on-asus-rt-ac68u-router/)). Even after I [migrated my edge firewall from pfSense to OPNsense](/2026/01/switching-from-pfsense-to-opnsense-and-netflow/), the wireless router still sat behind OPNsense on an intermediate `198.51.100.0/24` transit subnet—performing a second layer of NAT for `192.0.2.0/24`, running custom `/jffs/scripts/nat-start` scripts, splitting DNS/DHCP duties across two routers, and maintaining a dedicated VLAN 10 DMZ (`172.16.10.0/24`) for a single Proxmox VM.

I wanted to retire that complexity once and for all: collapse the network into a **single flat `192.0.2.0/24` LAN** with **OPNsense** handling all Layer-3 routing, firewalling, NAT, Unbound DNS, and Dnsmasq DHCP; replace the 13-year-old RT-AC68U with a **GL.iNet Flint 2 (`GL-MT6000`)** flashed to vanilla **OpenWrt `25.12.7`** in **Layer-2 Dumb AP mode**; and manage both devices declaratively with **Ansible**, **Prometheus**, and **syslog-ng**.

*(All IP ranges below use RFC 5737 / RFC 2544 documentation blocks: `192.0.2.0/24` for the flat LAN, `198.51.100.0/24` for the retired transit subnet, `198.18.0.0/24` for the isolated storage link, and `203.0.113.10` for the WAN address.)*

---

## Goal and Architecture

The target design separates Layer-3 edge services cleanly from Layer-2 switching and Wi-Fi:

1. **Single Router & Single NAT (`fw`, `192.0.2.1`)**: OPNsense owns `192.0.2.1/24` directly on its LAN interface, serves as the sole default gateway, and forwards inbound WAN HTTPS (`443`) straight to the internal MetalLB ingress VIP without an intermediate router hop.
2. **Centralized DNS & DHCP**: OPNsense **Unbound** (`:53`) is the primary local resolver, while OPNsense **Dnsmasq** (`port=0`, DHCP-only) manages static appliance reservations (`.50–.99`) and the dynamic client pool (`.100–.199`).
3. **Pure Layer-2 Wi-Fi 6 Dumb AP (`wrt`, `192.0.2.2`)**: The GL.iNet Flint 2 runs vanilla OpenWrt 25.12 with `firewall` and `odhcpd` disabled, bridging Wi-Fi 6 (`sae-mixed` WPA2/WPA3) directly onto its MediaTek `MT7531` hardware switch (`lan1`–`lan5`), plus a lightweight DNS-only `dnsmasq` secondary resolver so internal DNS stays up during OPNsense reboots.
4. **Full GitOps & Observability**: Shared DNS records in Ansible (`group_vars/all/dns.yml`) drive both OPNsense (`oxlorg.opnsense`) and OpenWrt (`community.openwrt`), while remote syslog, `prometheus-node-exporter-lua`, and weekly `owut` update digests keep day-2 operations hands-off.

![Flattened Homelab Network Architecture](https://res.cloudinary.com/elatov/image/upload/v1798594543/blog-pics/openwrt-flat-lan/homelab-flat-lan-architecture.png)

### Standardized Address Plan

| Range / Subnet                   | Purpose                            | Notes                                                                                                    |
| -------------------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `192.0.2.1 – 192.0.2.49`         | **Static Infrastructure & Hosts**  | `.1` `fw` (OPNsense), `.2` `wrt` (Flint 2 AP), `.10` `admin-vm`, `.11` `pve-host`, `.21–.23` K8s VMs, `.30–.33` physical servers |
| `192.0.2.50 – 192.0.2.99`        | **Static DHCP Reservations**       | Client appliances managed via OPNsense Dnsmasq (`laptop-1`, `media-tv`, `iot-sensor-1`, `iot-sensor-2`)   |
| `192.0.2.100 – 192.0.2.199`      | **Dynamic Client DHCP Pool**       | Wired & wireless client leases (24h lease, gateway & primary DNS `192.0.2.1`)                             |
| `192.0.2.200 – 192.0.2.220`      | **MetalLB LoadBalancer VIPs**      | Kubernetes L2 `IPAddressPool` (`.200` NTP/services, `.202` syslog/SMTP/NetFlow, `.204` HTTPS ingress)     |
| `198.18.0.0/24` *(MTU 9000)*     | **Isolated Private Storage Link**  | Direct jumbo-frame link between `pve-host` (`198.18.0.10`) and `nas-priv` (`198.18.0.20`) for NFS & iSCSI |

---

## Step 1: Retire the VLAN DMZ and Standardize Host DNS

Previously, `admin-vm` (Proxmox VM `100`) lived on `172.16.10.2/24` (`tag=10` on `vmbr0`), forcing traffic between it and the Kubernetes nodes (`192.0.2.21–.23`) to hair-pin through the router CPU. Moving `admin-vm` onto untagged `vmbr0` at `192.0.2.10/24` eliminated the DMZ subnet and static routes completely.

On `pve-host`, remove the VLAN tag from the VM's VirtIO NIC and update its guest network config to `192.0.2.10/24` (gateway `192.0.2.1`):

```bash
sudo qm set 100 --net0 virtio=02:00:5E:10:00:10,bridge=vmbr0
```

At the same time, several Linux hosts and Kubespray nodes still carried the legacy `198.51.100.1` nameserver in `/etc/resolv.conf`. To standardize DNS everywhere:

1. **Kubespray (`inventory/lab/group_vars/k8s_cluster/k8s-cluster.yml` & `addons.yml`)**: Update `upstream_dns_servers` to `[192.0.2.1]` and set `metallb_config.address_pools.primary.ip_range` to `192.0.2.200-192.0.2.220`.
2. **Ansible Common Role (`roles/common/tasks/dns.yaml`)**: Manage `/etc/resolv.conf` (or `systemd-networkd` where enabled) across Debian/Ubuntu servers:

   ```yaml
   - name: common | configure /etc/resolv.conf
     ansible.builtin.copy:
       dest: /etc/resolv.conf
       owner: root
       group: root
       mode: "0644"
       content: |
         # Managed by Ansible (roles/common/tasks/dns.yaml)
         domain lan
         search lan
         nameserver 192.0.2.1
         nameserver 192.0.2.2
     when: not (common_dns_systemd_networkd | default(false) | bool)
     tags: [common, dns]
   ```

   *(Note: If you restrict a role task with `tags: [dns]` and import or gate the role in a playbook, make sure the playbook's role entry also carries `tags: [common, dns]` so `--tags dns` isn't silently skipped!)*

3. **Linux Workstation**: Point NetworkManager / static networking purely at `192.0.2.1`.

### Verify Step 1

Confirm every server resolves exclusively against `192.0.2.1` (with `192.0.2.2` secondary) and that zero `198.51.100.1` entries remain:

```bash
ansible all -m command -a "grep '^nameserver' /etc/resolv.conf"
```

---

## Step 2: Centralize DNS, DHCP, and Direct DNAT on OPNsense

To avoid maintaining duplicate host tables, all local A records and CNAME aliases live in a single Ansible inventory file (`group_vars/all/dns.yml`):

```yaml
lab_dns_hosts:
  - { host: "fw", value: "192.0.2.1" }
  - { host: "wrt", value: "192.0.2.2" }
  - { host: "admin-vm", value: "192.0.2.10" }
  - { host: "pve-host", value: "192.0.2.11" }
  - { host: "k8s-cp1", value: "192.0.2.21" }
  - { host: "k8s-w1", value: "192.0.2.22" }
  - { host: "k8s-w2", value: "192.0.2.23" }
  - { host: "workstation", value: "192.0.2.30" }
  - { host: "ansible-ctrl", value: "192.0.2.31" }
  - { host: "nas", value: "192.0.2.33" }
  - { host: "syslog", value: "192.0.2.202" }
  - { host: "https-ingress", value: "192.0.2.204" }

lab_dns_aliases:
  - { alias: "smtp", target: "syslog" }
  - { alias: "netflow", target: "syslog" }
  - { alias: "prom", target: "https-ingress" }
```

In `playbooks/fw.yaml` (using [`oxlorg.opnsense`](https://galaxy.ansible.com/ui/repo/published/oxlorg/opnsense/)), we configure **Dnsmasq** for DHCP (`192.0.2.100–.199` + static leases), **Unbound** for DNS overrides, and direct **WAN filter + Destination NAT** rules (removing the legacy `LAN_ROUTER` alias, `OPT1` interface, and `172.16.10.0/24` gateway/route):

```yaml
- hosts: fw
  connection: local
  module_defaults:
    group/oxlorg.opnsense.all:
      firewall: "{{ ansible_host }}"
      api_credential_file: /usr/local/etc/fw_apikey.txt
      ssl_verify: false
      timeout: 60
  tasks:
    - name: Configure static DHCP reservations in Dnsmasq
      oxlorg.opnsense.dnsmasq_host:
        description: "DHCP {{ item.host }}"
        host: "{{ item.host }}"
        domain: "lan"
        ip: "{{ item.ip }}"
        hardware_addr: "{{ item.mac }}"
        reload: false
      loop:
        - { host: "wrt", ip: "192.0.2.2", mac: "02:00:5e:10:00:02" }
        - { host: "laptop-1", ip: "192.0.2.51", mac: "02:00:5e:10:00:51" }
        - { host: "media-tv", ip: "192.0.2.52", mac: "02:00:5e:10:00:52" }
        - { host: "iot-sensor-1", ip: "192.0.2.53", mac: "02:00:5e:10:00:53" }
        - { host: "iot-sensor-2", ip: "192.0.2.54", mac: "02:00:5e:10:00:54" }
      register: dnsmasq_hosts_result

    - name: Configure dynamic LAN DHCP range
      oxlorg.opnsense.dnsmasq_range:
        description: LAN_DHCP_RANGE
        interface: LAN
        start_addr: 192.0.2.100
        end_addr: 192.0.2.199
        ra_mode: []
        reload: false
      register: dnsmasq_range_result

    - name: Reload Dnsmasq when DHCP config changes
      oxlorg.opnsense.reload:
        target: dnsmasq
      when: dnsmasq_hosts_result is changed or dnsmasq_range_result is changed

    - name: Sync Unbound DNS host overrides
      tags: [dns]
      oxlorg.opnsense.unbound_host:
        match_fields: ["hostname"]
        hostname: "{{ item.host }}"
        domain: "lan"
        value: "{{ item.value }}"
        reload: false
      loop: "{{ lab_dns_hosts }}"
      register: unbound_hosts_result

    - name: Reload Unbound
      tags: [dns]
      oxlorg.opnsense.reload:
        target: unbound
      when: unbound_hosts_result is changed

    - name: Configure WAN filter rule for HTTPS port forward
      oxlorg.opnsense.rule:
        description: "HTTPS_TO_METALLB_FILTER"
        interface: ["wan"]
        direction: "in"
        action: "pass"
        ip_protocol: "inet"
        protocol: "TCP"
        source_net: "any"
        destination_net: "192.0.2.204"
        destination_port: "443"
        state_type: "keep"
        sequence: 100
        match_fields: ["description"]
        reload: false
      register: wan_filter_rules_result

    - name: Configure Destination NAT rule for HTTPS
      oxlorg.opnsense.nat_destination:
        description: "HTTPS_TO_METALLB"
        interface: ["wan"]
        ip_protocol: "inet"
        protocol: "TCP"
        destination_net: "wanip"
        destination_port: "443"
        target: "192.0.2.204"
        local_port: "443"
        associated_rule: ""
        match_fields: ["description"]
        sequence: 100
        reload: false
      register: nat_dnat_result
```

### Zero-Lockout Subnet Cutover

When moving OPNsense's `LAN` interface from `198.51.100.1/24` to `192.0.2.1/24` across a flat Layer-2 switch from `workstation` (`192.0.2.30/24`), adding a temporary secondary IP on the workstation's NIC lets you talk directly to both `198.51.100.1` (before the flip) and `192.0.2.1` (immediately after) without unplugging cables:

```bash
# 1. Add temporary L2 alias on workstation to reach OPNsense at 198.51.100.1
sudo ip addr add 198.51.100.30/24 dev eth0

# 2. Switch OPNsense LAN from 198.51.100.1/24 -> 192.0.2.1/24 (and disable OPT1)
#    via Interfaces -> [LAN], then remove the temporary alias:
sudo ip addr del 198.51.100.30/24 dev eth0
```

### Verify Step 2

Verify OPNsense PF translation/filter rules, active Dnsmasq leases, and external WAN ingress from an outside host:

```bash
# On OPNsense (fw)
pfctl -sn | grep '192.0.2.204'
configctl dnsmasq list leases | jq

# From an external VM
curl -k https://203.0.113.10/readyz
```

Output: `ok`.

---

## Step 3: Flash Vanilla OpenWrt 25.12 onto the GL.iNet Flint 2

The **GL.iNet Flint 2 (`GL-MT6000`)** ships with GL.iNet's vendor firmware (at its factory IP `192.168.8.1`), and is officially supported upstream by vanilla OpenWrt (`mediatek/filogic`, `glinet_gl-mt6000`, which boots at OpenWrt's default `192.168.1.1`).

To pre-configure its target LAN IP (`192.0.2.2`) cleanly offline before connecting it to the lab switch:

1. **Verify the official sysupgrade image** on the workstation:

   ```bash
   sha256sum openwrt-25.12.7-mediatek-filogic-glinet_gl-mt6000-squashfs-sysupgrade.bin
   ```

2. **Connect a laptop directly to a LAN port on the Flint 2**, browse to `http://192.168.8.1` (**System → Upgrade → Local Upgrade**), upload `openwrt-25.12.7-mediatek-filogic-glinet_gl-mt6000-squashfs-sysupgrade.bin`, and **uncheck "Keep settings"** so no vendor UCI configs carry over.
3. **Bootstrap static IP `192.0.2.2` and SSH key access**: After the router boots vanilla OpenWrt at `192.168.1.1`, SSH in once over the isolated cable to move `br-lan` to `192.0.2.2/24` and install your admin SSH key before plugging it into the main switch:

   ```bash
   ssh root@192.168.1.1 '
     cat >> /etc/dropbear/authorized_keys << "EOF"
   ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... admin@ansible-ctrl
   EOF
     chmod 600 /etc/dropbear/authorized_keys
     uci set network.lan.ipaddr="192.0.2.2"
     uci set network.lan.netmask="255.255.255.0"
     uci set network.lan.gateway="192.0.2.1"
     uci set network.lan.dns="192.0.2.1"
     uci commit network
     /etc/init.d/network reload
   '
   ```

4. **Rack and cable into `lan1`–`lan5`**: Power down the old RT-AC68U and connect the main LAN switch and OPNsense LAN into the Flint 2's **`LAN 1`–`LAN 5`** ports (leaving the physical `WAN` port empty so all wired traffic switches natively inside the `MT7531` switch ASIC).

### Verify Step 3

From `ansible-ctrl`, verify SSH access and the OpenWrt 25.12 board target:

```bash
ssh root@192.0.2.2 "ubus call system board"
```

```json
{
  "kernel": "6.12.122",
  "hostname": "OpenWrt",
  "system": "ARMv8 Processor rev 4",
  "model": "GL.iNet GL-MT6000",
  "board_name": "glinet,gl-mt6000",
  "rootfs_type": "squashfs",
  "release": {
    "distribution": "OpenWrt",
    "version": "25.12.7",
    "revision": "r33553-be3d18fc70",
    "target": "mediatek/filogic"
  }
}
```

---

## Step 4: Automate the OpenWrt Dumb AP with Ansible (`community.openwrt`)

OpenWrt doesn't ship Python, and installing Python on flash storage just for Ansible wastes tens of megabytes. The [`community.openwrt`](https://github.com/ansible-collections/community.openwrt) collection solves this cleanly: its modules run natively on OpenWrt via POSIX `/bin/ash` and `ucode` (`gather_facts: false` with the `community.openwrt.init` role), and it already includes `community.openwrt.apk` for OpenWrt 25.12's new **`apk` package manager** (which replaced `opkg`).

Add `community.openwrt` to `collections/requirements.yml` and install it into your configured `collections_path`:

```yaml
---
collections:
  - name: oxlorg.opnsense
    version: ">=24.1.0"
  - name: community.openwrt
```

```bash
ansible-galaxy collection install -r collections/requirements.yml -p /etc/ansible/custom-collections
```

Add `wrt` to `hosts` as `root`:

```ini
[openwrt]
wrt ansible_host=192.0.2.2 ansible_user=root
```

Then create `playbooks/wrt.yaml` to configure:
- System hostname, timezone, NTP, and remote UDP syslog (`192.0.2.202:514`)
- Dumb AP static LAN (`192.0.2.2`), stopping and disabling `firewall` and `odhcpd`
- 2.4 GHz (`radio0`) and 5 GHz (`radio1`) Wi-Fi 6 (`sae-mixed` WPA2/WPA3) pulling `wifi_pass` from Vault
- DNS-only secondary `dnsmasq` (`dhcp.lan.ignore=1`) serving `/etc/hosts.lab` rendered from the same `lab_dns_hosts` list as OPNsense
- `prometheus-node-exporter-lua` (plus Wi-Fi station collectors) and `owut` via `community.openwrt.apk`

{% raw %}
```yaml
- hosts: wrt
  gather_facts: false
  vars:
    wrt_ipaddr: "192.0.2.2"
    wrt_netmask: "255.255.255.0"
    wrt_gateway: "192.0.2.1"
    wrt_dns_upstream:
      - "192.0.2.1"
      - "1.1.1.1"
    wrt_syslog_ip: "192.0.2.202"
    wrt_wifi_country: "US"
    wrt_wifi_2g_ssid: "WiFi"
    wrt_wifi_5g_ssid: "WiFi_5G"
    wrt_wifi_encryption: "sae-mixed"
    wrt_wifi_key: "{{ lookup('hashi_vault', 'secret=apps/data/wrt')['wifi_pass'] }}"

  roles:
    - community.openwrt.init

  tasks:
    - name: Configure system hostname, timezone, NTP, and remote syslog
      community.openwrt.uci:
        autocommit: true
        operations:
          - { command: set, key: "system.@system[0].hostname", value: "wrt" }
          - { command: set, key: "system.@system[0].zonename", value: "UTC" }
          - { command: set, key: "system.@system[0].timezone", value: "UTC0" }
          - { command: set, key: "system.@system[0].log_ip", value: "{{ wrt_syslog_ip }}" }
          - { command: set, key: "system.@system[0].log_port", value: "514" }
          - { command: set, key: "system.@system[0].log_proto", value: "udp" }
          - { command: set, key: "system.ntp.server", value: ["192.0.2.200"] }
      notify:
        - Restart system
        - Restart log

    - name: Configure Dumb AP LAN interface
      community.openwrt.uci:
        autocommit: true
        operations:
          - { command: set, key: "network.lan.proto", value: "static" }
          - { command: set, key: "network.lan.ipaddr", value: "{{ wrt_ipaddr }}" }
          - { command: set, key: "network.lan.netmask", value: "{{ wrt_netmask }}" }
          - { command: set, key: "network.lan.gateway", value: "{{ wrt_gateway }}" }
          - { command: set, key: "network.lan.dns", value: "{{ wrt_gateway }}" }
      notify: Reload network

    - name: Disable firewall and odhcpd on Dumb AP
      community.openwrt.service:
        name: "{{ item }}"
        enabled: false
        state: stopped
      loop:
        - firewall
        - odhcpd

    - name: Configure Wi-Fi radios and SSIDs (2.4 GHz and 5 GHz)
      community.openwrt.uci:
        autocommit: true
        operations:
          - { command: set, key: "wireless.radio0.disabled", value: "0" }
          - { command: set, key: "wireless.radio0.country", value: "{{ wrt_wifi_country }}" }
          - { command: set, key: "wireless.default_radio0.disabled", value: "0" }
          - { command: set, key: "wireless.default_radio0.network", value: "lan" }
          - { command: set, key: "wireless.default_radio0.mode", value: "ap" }
          - { command: set, key: "wireless.default_radio0.ssid", value: "{{ wrt_wifi_2g_ssid }}" }
          - { command: set, key: "wireless.default_radio0.encryption", value: "{{ wrt_wifi_encryption }}" }
          - { command: set, key: "wireless.default_radio0.key", value: "{{ wrt_wifi_key }}" }
          - { command: set, key: "wireless.radio1.disabled", value: "0" }
          - { command: set, key: "wireless.radio1.country", value: "{{ wrt_wifi_country }}" }
          - { command: set, key: "wireless.default_radio1.disabled", value: "0" }
          - { command: set, key: "wireless.default_radio1.network", value: "lan" }
          - { command: set, key: "wireless.default_radio1.mode", value: "ap" }
          - { command: set, key: "wireless.default_radio1.ssid", value: "{{ wrt_wifi_5g_ssid }}" }
          - { command: set, key: "wireless.default_radio1.encryption", value: "{{ wrt_wifi_encryption }}" }
          - { command: set, key: "wireless.default_radio1.key", value: "{{ wrt_wifi_key }}" }
      notify: Reload wifi

    - name: Write local hosts file for secondary DNS
      tags: [dns]
      community.openwrt.copy:
        dest: /etc/hosts.lab
        mode: "0644"
        content: |
          # Managed by Ansible (group_vars/all/dns.yml)
          {% for entry in lab_dns_hosts %}
          {{ entry.value }} {{ entry.host }}.lan {{ entry.host }}
          {% endfor %}
      notify: Restart dnsmasq

    - name: Configure dnsmasq as DNS-only secondary resolver (DHCP disabled)
      tags: [dns]
      community.openwrt.uci:
        autocommit: true
        operations:
          - { command: set, key: "dhcp.lan.ignore", value: "1" }
          - { command: set, key: "dhcp.@dnsmasq[0].domain", value: "lan" }
          - { command: set, key: "dhcp.@dnsmasq[0].expandhosts", value: "1" }
          - { command: set, key: "dhcp.@dnsmasq[0].noresolv", value: "1" }
          - { command: set, key: "dhcp.@dnsmasq[0].server", value: "{{ wrt_dns_upstream }}" }
          - { command: set, key: "dhcp.@dnsmasq[0].addnhosts", value: ["/etc/hosts.lab"] }
      notify: Restart dnsmasq

    - name: Install prometheus-node-exporter-lua, owut, and curl via apk
      community.openwrt.apk:
        name:
          - prometheus-node-exporter-lua
          - prometheus-node-exporter-lua-openwrt
          - prometheus-node-exporter-lua-netstat
          - prometheus-node-exporter-lua-wifi
          - prometheus-node-exporter-lua-wifi_stations
          - owut
          - curl
        state: present
        update_cache: true

    - name: Bind prometheus-node-exporter-lua to lan interface
      community.openwrt.uci:
        autocommit: true
        operations:
          - { command: set, key: "prometheus-node-exporter-lua.main.listen_interface", value: "lan" }
      notify: Restart node_exporter

    - name: Enable and start prometheus-node-exporter-lua
      community.openwrt.service:
        name: prometheus-node-exporter-lua
        enabled: true
        state: started

  handlers:
    - name: Restart system
      community.openwrt.service: { name: system, state: restarted }
    - name: Restart log
      community.openwrt.service: { name: log, state: restarted }
    - name: Reload network
      community.openwrt.service: { name: network, state: reloaded }
    - name: Reload wifi
      ansible.builtin.raw: wifi reload
    - name: Restart dnsmasq
      community.openwrt.service: { name: dnsmasq, state: restarted }
    - name: Restart node_exporter
      community.openwrt.service: { name: prometheus-node-exporter-lua, state: restarted }
```
{% endraw %}

### Verify Step 4

Apply the playbook and verify that `nftables` has zero active rules, both radios are broadcasting, and wireless stations associate cleanly:

```bash
ansible-playbook /etc/ansible/playbooks/wrt.yaml -D

ssh root@192.0.2.2 '
  nft list ruleset | wc -l
  iw dev | grep -E "Interface|ssid|channel"
  iw dev phy1-ap0 station dump | head -n 12
'
```

You can also inspect connected 2.4 GHz and 5 GHz clients structured as JSON via `ubus`:

```bash
ssh root@192.0.2.2 "ubus call hostapd.phy0-ap0 get_clients; ubus call hostapd.phy1-ap0 get_clients"
```

---

## Step 5: Syslog, Prometheus Scraping, and Weekly `owut` Update Checks

OpenWrt's **Attended Sysupgrade CLI (`owut`)** requests a custom firmware image from `https://sysupgrade.openwrt.org` with all user-installed `apk` packages baked directly into the squashfs image, while preserving files listed in `/etc/sysupgrade.conf`.

Because `/usr/local/bin` does not exist by default on OpenWrt, custom scripts live cleanly under `/root/bin/` and are preserved across sysupgrades via `/etc/sysupgrade.conf`:

```yaml
    - name: Ensure /root/bin exists and is preserved across sysupgrades
      community.openwrt.file:
        path: /root/bin
        state: directory
        mode: "0755"

    - name: Add /root/bin/ to /etc/sysupgrade.conf
      community.openwrt.lineinfile:
        path: /etc/sysupgrade.conf
        create: true
        mode: "0644"
        line: "/root/bin/"

    - name: Deploy OpenWrt update check script
      community.openwrt.copy:
        src: files/check-openwrt-updates.sh
        dest: /root/bin/check-openwrt-updates.sh
        mode: "0755"

    - name: Schedule weekly OpenWrt update check (Mon 05:00)
      community.openwrt.lineinfile:
        path: /etc/crontabs/root
        create: true
        mode: "0600"
        regexp: 'check-openwrt-updates\.sh'
        line: "0 5 * * 1 /root/bin/check-openwrt-updates.sh"
      notify: Restart cron
```

The `/root/bin/check-openwrt-updates.sh` script runs `owut check --verbose`, uses BusyBox `awk` to strip build-server boilerplate so the notification only lists the actual firmware or package version diffs, and sends the summary email via `curl` over SMTP. When an update notification arrives, running `ssh root@192.0.2.2 "owut upgrade"` builds and flashes the updated squashfs image with all user packages pre-installed.

Finally, add `192.0.2.2:9100` to Prometheus (`values.yaml`):

```yaml
      - job_name: "wrt"
        static_configs:
          - targets:
              - 192.0.2.2:9100
            labels:
              host: wrt
```

### Verify Step 5

Confirm metrics on `:9100`, verify both `fw` and `wrt` logs are landing in the Kubernetes `syslog` pod, and test `owut check --verbose`:

```bash
curl -s http://192.0.2.2:9100/metrics | grep -E '^node_uname_info|^wifi_network_' | head -n 5
ssh admin-vm "kubectl -n logging logs deploy/syslog --tail=30 | grep -E 'fw|wrt'"
```

---

## Working System Examples

### 1. Centralized DHCP Leases on OPNsense

Wireless clients bridging across `wrt` (`br-lan`) pull their leases directly from OPNsense Dnsmasq:

```json
root@fw:~ # configctl dnsmasq list leases | jq
{
  "records": [
    {
      "expire": 1798392676,
      "hwaddr": "02:00:5e:44:01:10",
      "address": "192.0.2.112",
      "hostname": "iot-cam-1",
      "if": "em1"
    },
    {
      "expire": 1798391904,
      "hwaddr": "02:00:5e:44:01:25",
      "address": "192.0.2.125",
      "hostname": "mobile-1",
      "if": "em1"
    }
  ]
}
```

### 2. `owut` Firmware & Package Update Check

Running `owut check --verbose` on `wrt` detects out-of-date packages against OpenWrt's Attended Sysupgrade server without touching local state:

```text
root@wrt:~# owut check --verbose
owut - OpenWrt Upgrade Tool 2026.11.26~66b7fee4-r1 (/usr/bin/owut)
ASU-Server     https://sysupgrade.openwrt.org
Target         mediatek/filogic
Profile        glinet_gl-mt6000 (glinet,gl-mt6000)
Version-from   25.12.7 r33553-be3d18fc70 (kernel 6.12.122)
Version-to     25.12.7 r33553-be3d18fc70 (kernel 6.12.122)

Package version changes:
  fit-check-sign                      2025.10-r2              2025.10-r3
  luci                                26.351.65177~4574ce5    26.360.27089~eb5f9cd
  luci-app-attendedsysupgrade         26.351.65177~4574ce5    26.360.27089~eb5f9cd
  luci-app-firewall                   26.351.65177~4574ce5    26.360.27089~eb5f9cd
  luci-base                           26.351.65177~4574ce5    26.360.27089~eb5f9cd
16 packages are out-of-date

It is safe to proceed with an upgrade
```

### 3. Prometheus Metrics & Throughput After the Switchover

In Grafana, `wrt` immediately reports CPU, memory, and per-port switch traffic (`lan1`, `lan2`, `eth0`) into **Node Exporter Full** (and Wi-Fi RSSI/station metrics for OpenWrt dashboards such as Grafana ID `21766`):

![Grafana Node Exporter Full scraping OpenWrt on wrt:9100](https://res.cloudinary.com/elatov/image/upload/v1798594543/blog-pics/openwrt-flat-lan/grafana-openwrt-node-exporter.png)

And running the official **Ookla `speedtest` CLI** from `workstation` after replacing a degraded cable and swapping in the Flint 2 showed clean, zero-loss throughput—with upload jumping to `446 Mbps` once double-NAT and software bridging were out of the path:

```text
$ speedtest

   Speedtest by Ookla

      Server: Regional Fiber ISP (id: 10001)
         ISP: Regional Fiber ISP
Idle Latency:     2.04 ms   (jitter: 0.13ms, low: 1.89ms, high: 2.10ms)
    Download:   361.96 Mbps (data used: 163.4 MB)
                  8.12 ms   (jitter: 0.79ms, low: 1.47ms, high: 9.33ms)
      Upload:   446.10 Mbps (data used: 201.2 MB)
                  7.21 ms   (jitter: 0.65ms, low: 2.00ms, high: 8.35ms)
 Packet Loss:     0.0%
```

---

## Issues Encountered & Fixes

### 1. Inbound HTTPS Port Forward Timed Out After Retiring `LAN_ROUTER`

Right after repointing OPNsense's Destination NAT (`nat_destination`) target from the old router (`198.51.100.2`) directly to the internal MetalLB ingress VIP (`192.0.2.204`), external `curl -k https://203.0.113.10/readyz` timed out and OPNsense's `filterlog` recorded `block in` on WAN.

The culprit was `associated_rule: ''` combined with a legacy manual WAN interface rule (`443`) that had never been managed by Ansible and still had its **Destination** set to the old `LAN_ROUTER` alias:

![Legacy manual WAN firewall rule still pointing at LAN_ROUTER](https://res.cloudinary.com/elatov/image/upload/v1798594543/blog-pics/openwrt-flat-lan/opnsense-legacy-wan-rules.png)

**Fix:** Either set `associated_rule: 'pass'` on `oxlorg.opnsense.nat_destination` (which compiles directly to `rdr pass` in `pf` without needing a separate filter rule), or delete the legacy manual rule and manage an explicit `oxlorg.opnsense.rule` WAN filter entry matching the new internal target (`192.0.2.204:443`).

### 2. Wi-Fi Clients Associated and Disconnected After 20 Seconds

During the L2 AP transition, wireless clients authenticated and associated cleanly in the AP logs (`Assoc ... Successful`), sat idle for ~20 seconds, and disconnected (`Disassoc`) without getting an IP.

Checking OPNsense revealed two issues:
1. Ansible had written the new `192.0.2.100–199` pool into `/conf/config.xml`, **but `/usr/local/etc/dnsmasq.conf` still contained `dhcp-range=lan,198.51.100.100,198.51.100.105`** because `reload: false` was set on the task without a follow-up reload handler. On OPNsense 26.7, `configctl dnsmasq reconfigure` returns `Action not allowed or missing`—the working CLI commands are:

   ```bash
   configctl template reload OPNsense/Dnsmasq
   configctl dnsmasq restart
   ```

   *(Similarly, listing leases from the CLI is `configctl dnsmasq list leases | jq`, not `list_leases`.)* Adding `oxlorg.opnsense.reload` with `target: dnsmasq` in `fw.yaml` fixed this permanently.
2. OPNsense also had an old `OPT1` interface still assigned an overlapping `192.0.2.99/24` address; disabling `OPT1` removed the duplicate subnet route (note that applying interface changes on OPNsense briefly reconfigures the LAN NIC, causing a normal 2–3 second link flap on the switch port).

### 3. Mystery Download Slowdown: `speedtest-cli` vs. Firewall CPU vs. a Pre-2001 Cat 5 Cable

After flattening the network, `speedtest-cli` on `workstation` reported only `214 Mbps` down / `156 Mbps` up—and later capped around `92 Mbps` (`11.5 MB/s`). Unraveling it uncovered **three separate factors**:

1. **Legacy Python `speedtest-cli` is unreliable on modern gigabit links:** It uses single-process Python HTTP threads and mis-geolocated the WAN IPv4 block to a server 1,300+ km away (`55.2 ms` ping). Replacing `speedtest-cli` with the official C++ **Ookla `speedtest` CLI** selected a local `1.5 ms` server right away.
2. **Firewall CPU ceiling (`vmstat 1` on OPNsense):** Running `vmstat 1` on OPNsense during a multi-stream download from `admin-vm` showed `us + sy + in = 99%` (`id = 1%` idle) and `~14,000` NIC interrupts/sec across the WAN/LAN interfaces. The fanless low-power dual-core x86 firewall CPU naturally tops out around `350–445 Mbps` of single-direction PF NAT throughput.
3. **A hidden 100 Mbps physical bottleneck on the workstation path:** While `admin-vm` hit `~340 Mbps`, `workstation` was hard-capped at `92 Mbps`. Checking the router's switch port state showed the uplink between the 1G switch and router had downshifted from `1000FD` to **`100FD`**. Inspecting the blue patch cord jacket revealed why—it was a 25-year-old **`BERK-TEK 24 AWG CM TIA/EIA-568-A CAT 5`** cable (pre-Cat 5e!).

**Fix:** Replacing that patch cord with a proper **24 AWG pure bare-copper Cat 6** cable immediately restored `1000FD` link negotiation and full throughput (`362 Mbps` down / `446 Mbps` up).

### 4. Plugging OPNsense into the Flint 2's `WAN` Port Failed in Dumb AP Mode

When I first racked the Flint 2, I plugged the firewall link into the port physically labeled **`WAN`** (`2.5G`), and connectivity kept dropping.

On the `GL-MT6000`, `lan1`–`lan5` are DSA switch ports hanging off the **MediaTek `MT7531` hardware switch** inside `br-lan` (backed by `eth0`), whereas the physical `WAN` port is a completely separate SoC MAC (`eth1`) that isn't part of `br-lan` (and sits `DOWN` once `wan` isn't used):

```text
eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
eth1: <BROADCAST,MULTICAST>                 # Standalone WAN MAC (DOWN, not in br-lan)
lan1@eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> master br-lan
lan2@eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> master br-lan
```

**Fix:** Leave `WAN` (`eth1`) unplugged and connect the firewall/switch into **`lan1`–`lan5`**. Bridging `eth1` into `br-lan` in software would force wired LAN-to-firewall packets through the Flint 2's ARM CPU, whereas keeping all wired links on `lan1`–`lan5` switches them at wire speed inside the `MT7531` ASIC at `0%` CPU.

### 5. Ansible + OpenWrt 25.12 Gotchas (SSH Host Keys, Dual `disabled` Flags, and `Restart log`)

Running `wrt.yaml` against a fresh OpenWrt 25.12 flash surfaced four subtle quirks:

- **SSH `Host key verification failed` in Ansible despite `ssh wrt` working interactively:** `~/.ssh/config` matched the short alias `Host wrt`, whereas Ansible connected to `192.0.2.2`, which still had the retired router's host key in `~/.ssh/known_hosts`. Clearing the stale entry with `ssh-keygen -R 192.0.2.2` fixed it.
- **Wi-Fi stayed disabled even after setting `wireless.radio0.disabled=0` and `radio1.disabled=0`:** In LuCI, both radios still appeared disabled right after the first Ansible run:

  ![OpenWrt LuCI showing Wireless is disabled when only radioX.disabled=0 was set](https://res.cloudinary.com/elatov/image/upload/v1798594543/blog-pics/openwrt-flat-lan/openwrt-luci-wifi-disabled.png)

  On fresh OpenWrt 25.12 builds, *both* the physical `wifi-device` (`wireless.radio0.disabled`) **and** the default `wifi-iface` (`wireless.default_radio0.disabled` / `wireless.default_radio1.disabled`) can carry `disabled='1'`. Explicitly setting `disabled='0'` on both `radioX` and `default_radioX` (plus `country='US'`) brought both bands online immediately.
- **160 MHz channel width prompt on 5 GHz:** `160 MHz` (`HE160`) requires overlapping **DFS radar channels** (`52–128`), which suffer mandatory 60-second CAC silent scans and unexpected channel-switch drops on false radar hits. Keeping 5 GHz at **`HE80` (80 MHz)** on non-DFS channels (`36` or `149`) easily delivers 700–900+ Mbps real-world Wi-Fi 6 speeds with rock-solid stability.
- **Remote syslog didn't start after `Restart system`:** Updating `system.@system[0].log_ip` requires restarting OpenWrt's **`log` service** (`/etc/init.d/log restart`), not just `/etc/init.d/system`. Adding a dedicated `Restart log` handler immediately started UDP `:514` forwarding.

### 6. macOS Refused to Join After Upgrading Wi-Fi Security to `sae-mixed`

After migrating the same SSID names from WPA2-only (`psk2`) on the old RT-AC68U to WPA2/WPA3 transitional mode (`sae-mixed`) on the Flint 2, phones and IoT devices connected immediately (`auth_alg=sae` / WPA3), while a MacBook failed to join until it was rebooted. Rebooting macOS cleared its cached BSSID/PMK security state for the SSID and allowed it to negotiate WPA3 cleanly.

### 7. LuCI Firewall UI Looks Active & Grafana Disk I/O Panels Show `No data`

Two visual quirks looked suspicious during verification but turned out to be completely expected:

- **LuCI → Network → Firewall still displays `lan ⇒ wan` zones:**

  ![OpenWrt LuCI Firewall Zone Settings rendering static /etc/config/firewall](https://res.cloudinary.com/elatov/image/upload/v1798594543/blog-pics/openwrt-flat-lan/openwrt-luci-firewall-zones.png)

  `luci-app-firewall` simply renders the static `/etc/config/firewall` file on disk; it does not check whether `/etc/init.d/firewall` (`fw4`) is actually running. Running `nft list ruleset` on `wrt` returns `0` lines, confirming zero firewall or NAT rules are loaded in the kernel.
- **Empty `Disk IOps` panels in Grafana's Node Exporter Full dashboard:** OpenWrt's lightweight `prometheus-node-exporter-lua` omits a `diskstats` collector by design because Dumb APs run from read-only `squashfs` + RAM-backed `tmpfs` with near-zero block I/O. Everything else (CPU, load, RAM, `MT7531` DSA port traffic, and `wifi_station_*` metrics) populates normally.
