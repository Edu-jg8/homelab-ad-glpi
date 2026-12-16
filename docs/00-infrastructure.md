# 00 — Infrastructure (Phase F0)

Goal: prepare the KVM host, the lab network and the three virtual machines used in the rest of the project.

## Lab overview

| VM | OS | vCPU | RAM | Disk | Firmware | IP address |
|---|---|---|---|---|---|---|
| Host | Pop!_OS 24.04 | — | — | — | — | 10.10.10.1 (gateway + temporary DNS) |
| DC01 | Windows Server 2025 Standard (Evaluation) | 2 | 4 GiB | 60 GiB (`C:`) + 20 GiB (`D:`) | BIOS | 10.10.10.10 (static) |
| CLI01 | Windows 11 Enterprise (Evaluation) | 2 | 4 GiB | 60 GiB | UEFI + Secure Boot + TPM 2.0 | DHCP (from F1) |
| GLPI01 | Debian 13, no desktop | 1 | 2 GiB | 20 GiB | BIOS | 10.10.10.20 (static) |

Common settings for all VMs:

- Network `lab`, SATA disk and e1000e network card. Windows includes the e1000e driver; VirtIO would need extra drivers.
- Time zone: Europe/Madrid.
- Total RAM assigned: 10 GiB out of the host's 30 GiB.

---

## 1. Host checks

### 1.1 Resources and hardware virtualization

Before creating any VM, check that the host has enough RAM and disk space and that the CPU supports hardware virtualization.

```bash
free -h                               # RAM and swap
df -h                                 # free disk space
grep -E -c "vmx|svm" /proc/cpuinfo    # Intel VT-x (vmx) / AMD-V (svm) flags
ls /dev/kvm                           # KVM device exposed by the kernel
```

![Host resources and virtualization support](../img/f0-01-host-resources.png)

- **RAM and disk:** 30 GiB of RAM (17 GiB available) and 675 GiB free on `/`. That is enough for the three VMs.
- **Virtualization flag:** 16 matching lines. `/proc/cpuinfo` has one `flags` line per logical CPU, so all 16 logical CPUs report the flag.
- **KVM:** `/dev/kvm` exists, so the KVM kernel module is loaded.

### 1.2 Packages, groups and libvirt service

```bash
sudo apt install qemu-system-x86 libvirt-daemon-system virt-manager ovmf swtpm-tools
sudo usermod -aG libvirt,kvm $USER    # log out and back in to apply
```

| Package | Purpose |
|---|---|
| `qemu-system-x86` | Emulates the VM hardware and uses KVM for acceleration |
| `libvirt-daemon-system` | libvirt daemon and system-wide configuration (`qemu:///system`) |
| `virt-manager` | Graphical VM manager |
| `ovmf` | UEFI firmware for VMs, including Secure Boot builds |
| `swtpm-tools` | Software TPM 2.0, required by Windows 11 |

The user was added to two groups:

- `libvirt`, to manage system VMs without `sudo`;
- `kvm`, for access to `/dev/kvm`.

```bash
apt list --installed qemu-system-x86 libvirt-daemon-system virt-manager ovmf swtpm-tools
groups
systemctl status libvirtd
```

![Installed packages, user groups and libvirtd status](../img/f0-02-host-packages-libvirtd.png)

> **Note:** `libvirtd` shows `inactive (dead)`, and that is expected. The daemon is socket-activated: the `libvirtd*.socket` units (active, green dot) start it on demand, and it exits by itself after a period of inactivity with no running VMs.

---

## 2. Lab network

### Design

- **Type:** NAT network `10.10.10.0/24` on bridge `virbr10`.
- **Host (10.10.10.1):** default gateway and temporary DNS server. libvirt's dnsmasq does the DNS.
- **No libvirt DHCP:** DC01 will provide DHCP and DNS in F1. Two DHCP servers on the same network would compete with each other.

`lab.xml` (libvirt network XML format):

```xml
<network>
  <name>lab</name>
  <forward mode='nat'/>
  <bridge name='virbr10' stp='on' delay='0'/>
  <ip address='10.10.10.1' netmask='255.255.255.0'/>
</network>
```

```bash
sudo virsh net-define lab.xml     # register the network (persistent)
sudo virsh net-start lab          # start it now
sudo virsh net-autostart lab      # start it at boot
```

Verification:

```bash
virsh net-list
virsh net-dumpxml lab
ip -br a
```

![Lab network defined and active](../img/f0-03-lab-network.png)

- **Network state:** `lab` is active, autostarted and persistent.
- **What libvirt added:** the UUID, the bridge MAC address and the NAT port range. These are not in `lab.xml`.
- **Bridge:** `virbr10` has `10.10.10.1/24`. It shows `DOWN` because no VM was running: an empty bridge has no carrier.

---

## 3. Installation media

| ISO | Source | Integrity check |
|---|---|---|
| Windows Server 2025 Evaluation (180 days) | Microsoft Evaluation Center | Official source over HTTPS. No checksum is published there. |
| Windows 11 Enterprise Evaluation (90 days) | Microsoft Evaluation Center | Same as above. Enterprise is required: Home cannot join a domain. |
| Debian 13 netinst | debian.org | `SHA512SUMS` checksum, plus the GPG signature of that file |

- **The checksum** proves that the file arrived intact.
- **The GPG signature** proves that the checksum list really comes from Debian.

---

## 4. Virtual machines

### 4.1 DC01 — Domain controller (Windows Server 2025)

**Configuration:**

- 2 vCPU, 4 GiB of RAM.
- Two disks:
  - `C:`, 60 GiB, for the system;
  - `D:`, 20 GiB, for data (used in F3).
- Static IP `10.10.10.10/24`, gateway `10.10.10.1`.
- DNS `10.10.10.1` for now. In F1, DC01 will point to itself.

```powershell
ipconfig
hostname
Get-Disk
Get-TimeZone
```

![DC01: IP configuration, hostname, disks and time zone](../img/f0-04-dc01-config.png)

Connectivity, from the closest hop to the farthest:

```powershell
ping -n 1 10.10.10.1        # 1. gateway (host)
ping -n 1 8.8.8.8           # 2. Internet through NAT
nslookup www.google.com     # 3. name resolution through 10.10.10.1
```

![DC01: gateway, Internet and DNS checks](../img/f0-05-dc01-connectivity.png)

All three steps succeed. If one failed, the order would point to the cause:

| Fails | Points to |
|---|---|
| Step 1 | The local network |
| Step 2 | NAT or routing |
| Step 3 only | DNS |

### 4.2 CLI01 — Employee workstation (Windows 11 Enterprise)

**Configuration:**

- 2 vCPU, 4 GiB of RAM.
- 60 GiB disk (≈ 64.4 GB).
- UEFI firmware with Secure Boot and Microsoft keys (`ovmf`).
- Emulated TPM 2.0 (`swtpm`).
- Local account `admin-local`, for emergency access.
- BitLocker disabled.

```powershell
hostname
manage-bde -status C:
Confirm-SecureBootUEFI
Get-LocalUser
Get-Disk
ipconfig
Get-TimeZone
Get-WindowsEdition -Online
```

![CLI01: BitLocker, Secure Boot, local users and disk](../img/f0-06-cli01-security.png)
![CLI01: network, time zone and Windows edition](../img/f0-07-cli01-network-edition.png)

- **BitLocker:** fully decrypted, protection off.
- **Secure Boot:** `True`.
- **Local accounts:** `admin-local` is enabled; the built-in `Administrador` account is disabled.
- **Edition:** `EnterpriseEval`.
- **IP address:** `169.254.166.250`. This is an APIPA address, and it is expected: Windows assigns it to itself when no DHCP server answers. CLI01 will get a real address from DC01 in F1.

#### Issue found and fixed: Secure Boot disabled

- **Symptom:** `Confirm-SecureBootUEFI` returned `False`.
- **Cause:** the firmware supported Secure Boot, but the VM's NVRAM had been created from a template without the Microsoft keys enrolled. The keys live in the VARS template, not in the CODE firmware file.
- **Fix:**
  1. Back up the domain XML: `virsh dumpxml CLI01 > CLI01-backup.xml`.
  2. Enable these firmware features in the domain XML:
     ```xml
     <firmware>
       <feature enabled='yes' name='enrolled-keys'/>
       <feature enabled='yes' name='secure-boot'/>
     </firmware>
     ```
  3. Delete the VM's NVRAM file, so libvirt recreates it from the template with the keys enrolled.
- **Result:** `Confirm-SecureBootUEFI` returns `True`.

### 4.3 GLPI01 — GLPI server (Debian 13)

**Configuration:**

- 1 vCPU, 2 GiB of RAM, 20 GiB disk.
- Only "SSH server" and "standard system utilities" installed. With no desktop it needs fewer resources, and it is managed remotely over SSH.
- Static IP `10.10.10.20/24`, gateway `10.10.10.1`, DNS `10.10.10.1`.
- FQDN: `glpi01.homelab.internal`.

**SSH key authentication:**

1. An ed25519 key pair was generated on the host.
2. Only the **public** key was copied to GLPI01 (`~/.ssh/authorized_keys`) with `ssh-copy-id`.
3. The private key never leaves the host and is not stored in this repository.

Result: login works without typing a password.

```bash
ssh cjimenez@10.10.10.20
ip -4 -h a
ip route
hostname
hostname -f
nslookup www.google.com
ping -c 2 10.10.10.1
timedatectl
```

![GLPI01: SSH login, IP address, route, hostname and DNS](../img/f0-08-glpi01-ssh-network.png)
![GLPI01: gateway check and time settings](../img/f0-09-glpi01-time.png)

- **SSH:** key-based login from the host works.
- **IP address:** `10.10.10.20/24` on `enp1s0`.
- **Default route:** via `10.10.10.1`.
- **Hostname:** `glpi01`; FQDN `glpi01.homelab.internal`.
- **DNS:** names resolve through `10.10.10.1`.
- **Gateway:** reachable.
- **Time:** time zone `Europe/Madrid`, clock synchronized with NTP.
