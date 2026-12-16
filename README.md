# Homelab: Active Directory + GLPI

A home lab that reproduces the IT environment of a small company (an Active Directory domain, file shares, Group Policy and a GLPI)
> **Status:** Phase F0 (infrastructure) complete · work in progress.

## What has been built

**Virtualization host**
- Pop!_OS 24.04 host with KVM, libvirt and virt-manager. Checked hardware virtualization support (VT-x/AMD-V), available RAM and disk space before creating any VM.
- Installed UEFI firmware (OVMF) and a software TPM (swtpm) so the host can run Windows 11.

**Lab network**
- Defined a dedicated NAT network (`10.10.10.0/24`) from a libvirt XML file, with the host as gateway.
- Disabled libvirt's DHCP on purpose, so that the domain controller can be the only DHCP server on the network.

**Three virtual machines**
- **DC01:** Windows Server 2025 with a static IP and a separate data disk (`D:`), ready to become the domain controller.
- **CLI01:** Windows 11 Enterprise with UEFI, Secure Boot and TPM 2.0, a local emergency account and BitLocker disabled.
- **GLPI01:** Debian 13 without a desktop, with a static IP, its FQDN, NTP time sync and SSH key authentication (only the public key is on the server).

**Troubleshooting**
- Secure Boot reported `False` on CLI01. Cause: the VM's NVRAM had been created from a template without Microsoft's keys. Fix: enabled the enrolled-keys feature in the VM definition and let libvirt recreate the NVRAM. Result: `True`.

**Verification**
- Connectivity checked in layers on every VM: gateway → Internet → DNS, so that a failure points to its cause.
- Debian ISO verified with its SHA512 checksum and the GPG signature of the checksum file.
- Clean baseline snapshot (`00-limpio`) of each VM.

Full procedure, commands and screenshots: [docs/00-infrastructure.md](docs/00-infrastructure.md).

## Network

```mermaid
flowchart LR
    internet((Internet))

    subgraph host["Host: Pop!_OS 24.04 + KVM/libvirt"]
        gw["virbr10 · 10.10.10.1<br/>NAT gateway + DNS"]
    end

    subgraph lab["Network lab · 10.10.10.0/24"]
        dc["DC01 · 10.10.10.10<br/>Windows Server 2025"]
        glpi["GLPI01 · 10.10.10.20<br/>Debian 13"]
        cli["CLI01 · DHCP<br/>Windows 11 Enterprise"]
    end

    internet --- gw
    gw --- dc
    gw --- glpi
    gw --- cli
```

| Address | Device | Assignment |
|---|---|---|
| 10.10.10.1 | Host (bridge `virbr10`) | Gateway (NAT) |
| 10.10.10.10 | DC01 | Static |
| 10.10.10.20 | GLPI01 | Static |
| 10.10.10.100 – 10.10.10.150 | Clients (CLI01) | DHCP |

## Virtual machines

| VM | Role | OS | vCPU / RAM | Disk |
|---|---|---|---|---|
| DC01 | Domain controller and file server | Windows Server 2025 Standard (Evaluation) | 2 / 4 GiB | 60 GiB (`C:`) + 20 GiB (`D:`) |
| CLI01 | Employee workstation | Windows 11 Enterprise (Evaluation) · UEFI, Secure Boot, TPM 2.0 | 2 / 4 GiB | 60 GiB |
| GLPI01 | Help desk server (GLPI) | Debian 13, no desktop, managed over SSH | 1 / 2 GiB | 20 GiB |

## Lab decisions

- **Evaluation editions:** Windows Server 2025 and Windows 11 Enterprise. Enterprise because Windows 11 Home cannot join a domain.
- **Spanish Windows (es-ES)**, as in most companies in Spain. Built-in names in the screenshots appear in Spanish (for example, `Admins. del dominio` = Domain Admins).
- **SATA disks and e1000e network cards** instead of VirtIO, because Windows includes their drivers.
- **Snapshots with `qemu-img`**, with the VM powered off. The libvirt version in Pop!_OS 24.04 rejects internal snapshots of VMs with UEFI (pflash) firmware, so the same method is used for all three VMs. A snapshot is not a backup.

## Security

- No passwords, keys or personal data in this repository or its screenshots.
- The SSH private key never leaves the host.
- Before each push: `git grep -n -i -E "password|contrase|pwd"`.

## Repository structure

```
homelab-ad-glpi/
├── README.md
├── docs/
│   └── 00-infrastructure.md   # host, lab network and VMs
└── img/                       # screenshots
```
