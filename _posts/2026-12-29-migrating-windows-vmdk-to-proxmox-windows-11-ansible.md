---
published: true
layout: post
title: "Migrating a Legacy Windows VM to Proxmox VE, Upgrading to Windows 11, and Automating Updates with Ansible over OpenSSH"
categories: [proxmox, windows]
tags: [proxmox, windows-11, kvm, virtio, ansible, openssh, nixos, remmina, qcow2]
---

I had an older Windows 10 virtual machine disk (`/data/vms/rd/rd.vmdk`, last booted in VMware Player 16 back in December 2021) sitting on my NixOS workstation (`workstation`). I wanted to bring it back online as a persistent static VM (`win.example.internal`), upgrade it to **Windows 11 Pro**, access it cleanly over RDP with clipboard support from NixOS, and automate Windows Updates and maintenance using **Ansible over OpenSSH**.

I briefly evaluated **`dockur/windows`** (which wraps QEMU/KVM inside a Docker container), but running it in my home Kubernetes cluster would have meant **nested virtualization** since those Kubernetes nodes are themselves Proxmox VMs on the hypervisor (`pve-host`). Instead, migrating directly to a native **Proxmox VE** VM on `pve-host` gave me bare-metal KVM performance, straightforward SATA-to-VirtIO driver migration, and clean storage isolation.

---

## Goal and Architecture

To avoid putting write-heavy Windows I/O onto the shared NAS iSCSI LUN (`iscsi-lvm`) used by my Kubernetes `etcd` VM, the VM disk is converted to a thin-provisioned **`qcow2`** image on the NAS NFS share (`198.51.100.6:/data` → `/mnt/pve/isos`).

![Windows 11 Proxmox Architecture](https://res.cloudinary.com/elatov/image/upload/v1798590735/blog-pics/win-proxmox/win-proxmox-architecture.png)

### Key Design Choices

| Component         | Choice                                       | Why                                                                             |
| ----------------- | -------------------------------------------- | ------------------------------------------------------------------------------- |
| **Hypervisor**    | Proxmox VM on `pve-host`                     | Native KVM without nested virtualization                                        |
| **Storage**       | `qcow2` on NFS (`isos`)                      | Thin-provisioned, supports snapshots, isolates Windows writes from iSCSI `etcd` |
| **Network / DNS** | Static `192.0.2.61` (`win.example.internal`) | Static IP + local DNS host override                                             |
| **Remote Access** | Remmina (RDP) + Win32-OpenSSH                | Native clipboard over Wayland + passwordless key auth for SSH & Ansible         |

---

## Step 1: Inspect and Transfer the Legacy VMDK

First, I checked the legacy VM configs (`/data/vms/vmware/win10/win10.vmx` and `/data/vms/rd/rd.vmdk`) to verify firmware and disk controller settings:

- **OS & Firmware:** Windows 10 64-bit (`windows9-64`) booted with **UEFI** (`firmware = "efi"`).
- **Disk Layout:** `rd.vmdk` (881-byte `vmfs` descriptor) pointing to `rd-flat.vmdk` (`58,552,483,840` bytes / 54.5 GiB).
- **Controller:** Attached as **IDE** (`ide0:0`) in VMware and **SATA** in VirtualBox—meaning **VirtIO drivers were not installed**.

Since the workstation already mounts `nas:/data` at `/mnt/nfs`, I copied both VMDK files directly to the NFS share (avoiding an extra SSH hop through `pve-host`, whose root `/` only had 53 GiB free):

```bash
mkdir -p /mnt/nfs/import
rsync -avP /data/vms/rd/rd.vmdk /data/vms/rd/rd-flat.vmdk /mnt/nfs/import/
```

### Verify Step 1

On `pve-host`, confirm both files appear under `/mnt/pve/isos/import/`:

```bash
ls -lh /mnt/pve/isos/import/
```

---

## Step 2: Create the Proxmox VM and Import the Disk as `qcow2`

On `pve-host`, I created a new Windows VM with **8 GiB RAM**, **OVMF (UEFI)**, **`q35`**, **`swtpm` (TPM 2.0)**, and an **`e1000` NIC** (so Windows has built-in network drivers on first boot), then imported and converted `rd.vmdk` to `qcow2` on `sata0` (replacing `<VMID>` with your Proxmox VM ID):

```bash
sudo qm create <VMID> \
  --name win \
  --memory 8192 \
  --cores 4 \
  --sockets 1 \
  --cpu host \
  --machine q35 \
  --bios ovmf \
  --ostype win11 \
  --scsihw virtio-scsi-single \
  --vga std \
  --net0 e1000,bridge=vmbr0 \
  --efidisk0 isos:1,efitype=4m,pre-enrolled-keys=0,format=qcow2 \
  --tpmstate0 isos:1,version=v2.0

sudo qm importdisk <VMID> /mnt/pve/isos/import/rd.vmdk isos --format qcow2
sudo qm set <VMID> --sata0 isos:<VMID>/vm-<VMID>-disk-1.qcow2 --boot order=sata0
sudo qm start <VMID>
```

### Verify Step 2

Monitor the import throughput on `pve-host` with `nfsiostat 2 /mnt/pve/isos` (it saturated the 1 Gbps link at ~102–115 MB/s) and verify the VM boots to the Windows 10 desktop in Proxmox's **noVNC** console.

---

## Step 3: Static IP, DNS, and Remmina RDP

Inside an **Administrator Command Prompt** in Windows, I set the static IP permanently via `netsh`, enabled Remote Desktop, and added a local DNS record for `win.example.internal` → `192.0.2.61`:

```cmd
netsh interface ip set address name="Ethernet" static 192.0.2.61 255.255.255.0 192.0.2.1
netsh interface ip set dns name="Ethernet" static 192.0.2.1
```

On NixOS, I added `remmina` to `/etc/nixos/packages.nix` and rebuilt (`sudo nixos-rebuild switch`).

### Verify Step 3

Confirm DNS resolution and connect via Remmina (`192.0.2.61` or `win.example.internal`) with working bidirectional clipboard:

```bash
dig +short win.example.internal
```

![Remmina RDP session from NixOS](https://res.cloudinary.com/elatov/image/upload/v1798590735/blog-pics/win-proxmox/remmina-rdp-session.png)

---

## Step 4: Install VirtIO Drivers and Switch Disk + NIC

To get optimal disk and network performance (and enable QEMU Guest Agent), I downloaded and ran Fedora's [`virtio-win-guest-tools.exe`](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win-guest-tools.exe) inside Windows.

Because Windows hadn't seen a VirtIO SCSI controller yet, switching `sata0` → `scsi0` directly causes a `0x7B` (`INACCESSIBLE_BOOT_DEVICE`) stop error. To force Windows to activate `vioscsi` as a boot-start driver, I attached a temporary 1 GB dummy `scsi1` disk while still booting on `sata0`:

```bash
sudo qm shutdown <VMID>
sudo qm set <VMID> --net0 virtio,bridge=vmbr0
sudo qm set <VMID> --scsi1 isos:1,format=qcow2
sudo qm start <VMID>
```

After logging in and confirming **Red Hat VirtIO SCSI pass-through controller** appeared in **Device Manager**, I switched the OS disk to `scsi0` (`discard=on,iothread=1,ssd=1`) and enabled the QEMU Guest Agent:

```bash
sudo qm shutdown <VMID>
sudo qm set <VMID> --delete sata0 --delete scsi1
sudo qm set <VMID> --scsi0 isos:<VMID>/vm-<VMID>-disk-1.qcow2,discard=on,iothread=1,ssd=1 --boot order=scsi0
sudo qm set <VMID> --agent enabled=1
sudo qm start <VMID>
```

Once Windows booted cleanly on `scsi0`, I verified `sudo qm config <VMID> | grep unused` and removed the 1 GB dummy disk (`unused1`), then re-applied `192.0.2.61` to the new VirtIO adapter (`"Ethernet 2"`).

### Verify Step 4

Confirm `Red Hat VirtIO SCSI pass-through controller` is active in Device Manager and `scsi0` is configured in `qm config <VMID>`:

![Device Manager showing Red Hat VirtIO SCSI pass-through controller](https://res.cloudinary.com/elatov/image/upload/v1798590735/blog-pics/win-proxmox/device-manager-virtio.png)

---

## Step 5: Expand the Disk and Shift Partitions for Windows 11

Initially, PC Health Check flagged that TPM 2.0 was missing (resolved by adding `tpmstate0`), and then Windows 11 Setup requested additional free space on `C:` beyond the original 53.8 GiB partition.

![PC Health Check missing TPM 2.0](https://res.cloudinary.com/elatov/image/upload/v1798590735/blog-pics/win-proxmox/pc-health-tpm-missing.png)

After expanding the virtual disk by `+30G` on `pve-host`:

```bash
sudo qm resize <VMID> scsi0 +30G
```

Windows' built-in `Resize-Partition` could not extend `C:` (`sda2`) because the **EFI System Partition (`sda3`, 100 MiB)** and **Recovery Partition (`sda4`, 507 MiB)** sat between `C:` and the unallocated space. I booted `systemrescue-12.02-amd64.iso` once to shift them in **GParted**:

```bash
sudo qm shutdown <VMID>
sudo qm set <VMID> --ide2 isos:iso/systemrescue-12.02-amd64.iso,media=cdrom --boot order="ide2;scsi0"
sudo qm start <VMID>
```

In GParted (`startx`), I fixed the GPT backup header, moved `sda4` and `sda3` to the right end of the disk, expanded `sda2` to `85,852 MiB`, and clicked **Apply**:

![GParted partition layout with 30 GiB unallocated](https://res.cloudinary.com/elatov/image/upload/v1798590735/blog-pics/win-proxmox/gparted-partition-layout.png)

After powering off `systemrescue`, detaching the ISO, and running `chkdsk C: /f` on next boot to clear the NTFS dirty bit (`Scan Needed`), PC Health Check passed all Windows 11 checks:

![PC Health Check passing all Windows 11 requirements](https://res.cloudinary.com/elatov/image/upload/v1798590735/blog-pics/win-proxmox/pc-health-win11-ready.png)

### Verify Step 5

```powershell
Get-Volume C
```

Confirm `HealthStatus` is `Healthy`, `OperationalStatus` is `OK`, and `Size` is `82.95 GB`.

---

## Step 6: Upgrade to Windows 11 Pro

With the Windows 11 ISO (`Win11_x64.iso`) attached on `ide2`:

```bash
sudo qm shutdown <VMID>
sudo qm set <VMID> --ide2 isos:iso/Win11_x64.iso,media=cdrom
sudo qm start <VMID>
```

Inside Windows, I ran `setup.exe` from the mounted DVD drive, clicked **"Change how Setup downloads updates" → "Not right now"**, and kept personal files and apps. Once the upgrade completed and installed `KB5143899` (`26300.10253`), I detached the ISO (`sudo qm set <VMID> --delete ide2 --boot order=scsi0`).

### Verify Step 6

Check the Windows 11 build via `cmd` or PowerShell:

```cmd
ver
```

Output: `Microsoft Windows [Version 10.0.26300.10253]`.

---

## Step 7: Configure Microsoft Win32-OpenSSH with Key Auth

I installed the official **Win32-OpenSSH** `.msi` from GitHub in an Administrator PowerShell and set `sshd` to start automatically:

```powershell
$url = (Invoke-RestMethod "https://api.github.com/repos/PowerShell/Win32-OpenSSH/releases/latest").assets |
  Where-Object name -match "Win64.*\.msi$" | Select-Object -First 1 -ExpandProperty browser_download_url
Invoke-WebRequest $url -OutFile "$env:TEMP\OpenSSH-Win64.msi"
msiexec /i "$env:TEMP\OpenSSH-Win64.msi" /qn

Set-Service -Name sshd -StartupType Automatic
Start-Service sshd
```

For Administrator accounts, Windows OpenSSH reads `C:\ProgramData\ssh\administrators_authorized_keys` instead of `~/.ssh/authorized_keys`. I appended the public keys from my workstation and laptop and locked down the ACLs:

```bash
cat ~/.ssh/id_ed25519.pub | ssh win 'powershell -Command "$input | Out-File -FilePath C:\ProgramData\ssh\administrators_authorized_keys -Encoding ascii -Append"'
ssh win 'icacls C:\ProgramData\ssh\administrators_authorized_keys /inheritance:r /grant "Administrators:F" /grant "SYSTEM:F"'
```

### Verify Step 7

```bash
ssh win hostname
```

Returns `RD` without a password prompt.

---

## Step 8: Automate Windows Updates & SDelete with Ansible

I added `ansible.windows` to `collections/requirements.yml`, added `win.example.internal` to `hosts` using SSH:

```ini
[windows]
win.example.internal

[windows:vars]
ansible_user=admin
ansible_connection=ssh
ansible_shell_type=cmd
```

And created `playbooks/win.yaml`:

```yaml
- hosts: win.example.internal
  gather_facts: true
  tasks:
    - name: Check for and install Windows updates
      tags: [updates]
      ansible.windows.win_updates:
        category_names:
          - SecurityUpdates
          - CriticalUpdates
          - UpdateRollups
          - Updates
          - DefinitionUpdates
        reboot: true
        reboot_timeout: 1200
      register: win_updates_result

    - name: Show update results
      tags: [updates]
      ansible.builtin.debug:
        var: win_updates_result

    - name: Download Sysinternals SDelete
      tags: [tools, sdelete]
      ansible.windows.win_get_url:
        url: https://download.sysinternals.com/files/SDelete.zip
        dest: C:\Windows\Temp\SDelete.zip
      register: sdelete_zip

    - name: Extract sdelete64.exe to System32
      tags: [tools, sdelete]
      ansible.windows.win_powershell:
        script: |
          Expand-Archive -Path C:\Windows\Temp\SDelete.zip -DestinationPath C:\Windows\System32 -Force
      when: sdelete_zip.changed
```

### Verify Step 8

Install the collection and run the playbook from `ansible-ctrl`:

```bash
ansible-galaxy collection install -r collections/requirements.yml
ansible-playbook /etc/ansible/playbooks/win.yaml -D
```

Output:

```text
PLAY [win.example.internal] ****************************************************

TASK [Check for and install Windows updates] ***********************************
ok: [win.example.internal]

PLAY RECAP *********************************************************************
win.example.internal       : ok=2    changed=0    unreachable=0    failed=0
```

---

## Step 9: Post-Upgrade Disk Cleanup

After the Windows 11 upgrade, `C:` had `22.38 GB` in `C:\Windows.old`, `5.22 GB` in Delivery Optimization cache, and an orphaned `0.44 GB` Debian WSL `ext4.vhdx`.

In **Settings → System → Storage → Temporary files**, clicking **Cleanup system files** reveals **Previous Windows installation(s)** (`Windows.old`) alongside Delivery Optimization Files:

![Windows 11 Storage Temporary Files cleanup](https://res.cloudinary.com/elatov/image/upload/v1798590735/blog-pics/win-proxmox/win11-storage-cleanup.png)

If `Windows.old` remains after cleanup, it can be removed directly from an Admin `cmd` prompt:

```cmd
takeown /F C:\Windows.old /R /A /D Y >nul
icacls C:\Windows.old /grant Administrators:F /T /C /Q >nul
rmdir /S /Q C:\Windows.old
```

Finally, running `sdelete64.exe -z C:` zeroes free space so an offline `qemu-img convert` can compact `vm-<VMID>-disk-1.qcow2` on NFS.

### Final VM Configuration (`qm config <VMID>`)

```text
agent: enabled=1
bios: ovmf
boot: order=scsi0
cores: 4
cpu: host
efidisk0: isos:<VMID>/vm-<VMID>-disk-0.qcow2,efitype=4m,pre-enrolled-keys=0,size=528K
machine: pc-q35-11.1
memory: 8192
name: win
net0: virtio=BC:24:11:2C:B2:63,bridge=vmbr0
ostype: win11
scsi0: isos:<VMID>/vm-<VMID>-disk-1.qcow2,discard=on,iothread=1,size=86560M,ssd=1
scsihw: virtio-scsi-single
sockets: 1
tpmstate0: isos:<VMID>/vm-<VMID>-disk-0.raw,size=4M,version=v2.0
vga: std
```

---

## Issues Encountered & Fixes

1. **`Stop code: INACCESSIBLE_BOOT_DEVICE (0x7B)` after switching to `scsi0`:** Installing `virtio-win-guest-tools.exe` places `vioscsi` in the driver store but doesn't mark it boot-start until Windows actually detects a VirtIO SCSI controller. Booting once on `sata0` with a 1 GB dummy `scsi1` disk activated `vioscsi`, after which switching the OS disk to `scsi0` worked cleanly.
2. **Deleting `unused0` accidentally removed the OS disk:** Detaching `sata0` and `scsi1` in one command placed `sata0` (`vm-<VMID>-disk-1.qcow2`) at `unused0` and the dummy disk at `unused1`. Always re-attach `scsi0` and confirm `qm config` before deleting any `unused*` volume.
3. **Windows 11 Installation Assistant failed with `0xc06d007f`:** Upgrading from Windows 10 `21H1` (`19043`) crashed `setuphost.exe` during dynamic updates. Using the full Windows 11 ISO (`setup.exe`) and selecting **"Not right now"** for updates bypassed the crash.
4. **Microsoft ISO download dropped in Chrome & `curl` (`(18)` / `(52)`):** Microsoft's CDN dropped long HTTP/2 streams and rejected HTTP/2 `Range` resumes. Copying the signed URL from Chrome and running `curl --http1.1 -L -C - --retry 20 --retry-delay 5 --retry-all-errors` resumed and completed the 8.42 GiB download cleanly.
5. **CD-ROM (`ide2`) not appearing in Windows:** IDE devices don't hot-plug on running QEMU VMs, and a guest reboot keeps the same QEMU process. Running `qm shutdown <VMID>` followed by `qm start <VMID>` applied the pending hardware change.
6. **`Add-WindowsCapability` hung for 47 minutes on `OpenSSH.Server`:** `dism.log` stalled at `CBS session options=0x40100` waiting on Windows Update. Installing the official `OpenSSH-Win64-v*.msi` from `PowerShell/Win32-OpenSSH` bypassed Windows Update and finished in seconds.
7. **`ssh-copy-id` failed & key auth didn't work for Administrators:** `ssh-copy-id` uses POSIX `exec`/`[` syntax, and Windows OpenSSH reads `C:\ProgramData\ssh\administrators_authorized_keys` (with strict `Administrators` + `SYSTEM` ACLs) for Admin accounts.
8. **`sshd` didn't start after reboot (`Connection timed out`):** The MSI defaults `OpenSSH SSH Server` to `Manual`. Running `Set-Service -Name sshd -StartupType Automatic` resolved it.
9. **`wuauserv` wedged on `Check for updates`:** `Restart-Service wuauserv -Force` hung stopping the service. Force-killing `wuauserv`'s `svchost` PID + `MoUsoCoreWorker` and starting `wuauserv` unblocked it.
10. **OneDrive Uninstall button in Settings did nothing:** Two stuck `OneDriveSetup.exe` processes were already running in the background. Killing them with `taskkill` and running `C:\Windows\System32\OneDriveSetup.exe /uninstall` removed OneDrive.
11. **`Optimize-Volume -ReTrim` returned `Not Supported` & `qcow2` stayed 64 GB after `sdelete64`:** Adding `ssd=1` changed `MediaType` to `SSD`, though `vioscsi` + `qcow2` over NFS still doesn't shrink the host file in-place. Running an offline `qemu-img convert -O qcow2` after `sdelete64 -z C:` compacts the file on NFS.
