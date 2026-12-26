# Lab Experiments, Hardware Additions and Planned Work

Updated 14 December 2026. Purchases, completed tests and proposals are recorded
separately so an experiment is not mistaken for a production lab dependency.

## Sophos firewall exercise — December 2026

The operator chose **VirtualBox on the Ubuntu administration laptop**, rather
than deploying Sophos on a Proxmox node. On 6 December, the Sophos welcome page
was reached from a Lubuntu client at `https://172.16.16.16:4444`. Login then
succeeded, and the operator confirmed that the client could reach `example.com`
through Sophos.

This records a working virtual firewall/client exercise. It does not mean
Sophos replaced the Raspberry Pi gateway for the physical Proxmox lab. The
complete VirtualBox adapter mappings, firewall rules and encrypted-backup
completion were not captured in the available record.

An earlier Proxmox deployment discussion ran into memory/storage sizing
questions. Those discussions are not proof of an installed Sophos VM on pve2.
The independent pve2 RAM repair is in [node troubleshooting](06-node-troubleshooting.md).

## Additional hardware

| Item | Confirmed progress | Still unverified |
|---|---|---|
| HP desktop (`pve4`) | Purchase reported 9 December; lscpu confirms Intel Core i5-4570S, 4 cores / 4 threads at 2.9 GHz. Reported 16 GB RAM; 15 GiB usable. Proxmox VE 9.3.1 and active vmdata verified | Exact chassis model, workload inventory, physical pool mapping, persistence and current cluster quorum |
| TP-Link Archer C7 | Purchased; hardware revision v5.0 identified; vendor admin panel reached | Final running Freifunk version and integration with this lab |
| Existing Gigabit switch | Remains the wired lab interconnect | No additional switch purchase or changed topology established |

For the Archer, the selected image was
`gluon-ffbo-22.1.4-f-2309-tp-link-archer-c7-v5.bin`. The available conversation
does not independently establish a completed flash or operational mesh/VPN
connection. This is separate from the successfully flashed Linksys WRT54GL.

HDDs, storage adapters, GPU upgrades and larger servers were discussed as
possible purchases. The pve4 storage milestone below is now verified through `pvesm status`;
no installed GPU or Ceph expansion is recorded as completed. Cluster membership alone does not provide replicated
guest storage or high availability.

## External Linksys management dashboard — proposed

The agreed direction is a lightweight webpage, optionally served by a Proxmox
LXC container, with forms that generate reviewed SSH/UCI commands and explain
each command. The first version would store no router password or private key.
An optional later backend could read status and execute reviewed changes over
SSH, keeping its credentials on the server.

No dashboard code, container or management service has been deployed. Merely
hosting LuCI files on another machine does not give them a connection to the
Linksys configuration backend. Its documented 19.07 dependencies include router
services and libraries. Current Linksys firmware remains Ethernet/SSH-only.

References:

- [OpenWrt 19.07 luci-base dependencies](https://openwrt.org/packages/pkgdata_owrt19_7/luci-base)
- [OpenWrt 19.07 LuCI backend package](https://openwrt.org/packages/pkgdata_owrt19_7/rpcd-mod-luci)

## Next work

- Complete the persistence and connectivity checks listed in each device guide.
- Capture the current Proxmox and Pi configuration before further topology changes.
- Build the command-generator dashboard after the documentation update.
- Treat WLAN support on the Linksys and Freifunk on the Archer as separate experiments.

## Active Directory lab on pve4

### Host preflight — 19 December 2026

The operator supplied terminal captures of `pveversion`, `pvesm status`,
`free -h`, `ip -br address`, `lsblk`, `vgs` and `lvs`. Observations at that
milestone were:

| Item | Observed value |
|---|---|
| Host | pve4, identified by the operator as the HP workstation |
| Proxmox VE manager | 9.3.1 |
| Running kernel | 7.0.14-30-pve |
| Network | vmbr0 UP at 192.168.100.14/24; nic0 UP |
| Memory | 15 GiB total, 5.9 GiB used, 9.6 GiB available |
| Swap | 8.0 GiB total, 0 B used |
| sda | 111.8 GiB; Proxmox root, swap and the original data thin pool |
| Existing VM disk | vm-101-disk-0, 25 GiB virtual size |
| sdb | 111.8 GiB; one NTFS partition, sdb1 |
| pve volume group | 13.75 GiB free before repurposing the second disk |

These memory and volume-group figures are dated measurements, not reservations
or a fresh reading of available resources before VM creation.

The operator mounted sdb1 at `/mnt/windows` and inspected its contents. The
capture showed only Windows metadata folders and an empty Recycle Bin, with
28 KiB reported by `du`. The operator authorized repurposing sdb. The prescribed
workflow was to unmount the partition, use pve4's Disks → Wipe Disk for sdb,
then Disks → LVM-Thin → Create: Thinpool, name `vmdata`, with Add Storage enabled.
Do not repeat destructive preparation on the now-registered storage.

### Completed storage verification — documented 26 December 2026

A later supplied `pvesm status` capture from pve4 confirms:

| Storage | Type | State | Total (KiB) | Used (KiB) | Available (KiB) |
|---|---|---|---:|---:|---:|
| local | dir | active | 38,593,904 | 5,388,248 | 31,212,952 |
| local-lvm | lvmthin | active | 51,736,576 | 6,746,449 | 44,990,126 |
| vmdata | lvmthin | active | 113,577,984 | 0 | 113,577,984 |

`vmdata` provides approximately **108.3 GiB** of thin-pool data capacity and
is empty at this capture. Existing local and local-lvm storage are active.
The screenshot verifies the registered storage, but does not independently
show its physical-volume mapping or reboot persistence.

The pve4 console was opened through the web interface at 192.168.100.11:8006.
The selected node and root prompt identify pve4; the address of the web entry
point does not identify the host running the selected shell. Fresh `pvecm`
output is still needed for a current cluster membership and quorum record.

### Selected AD design — installation pending

| VM | Intended operating system and role | Administration |
|---|---|---|
| dc01 (VM 104 created) | Windows Server 2025 Standard Core; AD DS and DNS installation pending | Remote PowerShell and Windows administration tools planned |
| admin01 (planned) | Windows 11 Pro; RSAT management tools | RDP from Ubuntu through the existing Tailscale subnet route |

The initial proposal was two vCPUs and 4 GiB RAM per VM. The dc01 Hardware
capture below confirms that allocation and a 40 GiB disk on vmdata. A 64 GiB
disk was proposed for admin01 so the two guest data disks would total 104 GiB;
EFI/TPM volumes, snapshots and future growth also consume pool space. Final
admin01 sizing and resource availability must be checked before creation.
Thin provisioning does not add physical capacity.

A firmware OEM Windows key reported by the operator does not by itself
establish licensing for admin01; the VM's license or evaluation entitlement
remains pending.

### dc01 hardware creation and disk correction — verified 26 December 2026

The operator supplied the Hardware view for Virtual Machine 104 (`dc01`)
on pve4, followed by a corrected Hardware screenshot. Those creation-stage
Hardware captures confirm:

| Setting | Observed value |
|---|---|
| VM ID / name | 104 / dc01 |
| Memory at creation | 4.00 GiB, balloon=0; later increased to 10 GiB as recorded below |
| CPU | One socket, two cores; x86-64-v2-AES |
| BIOS | OVMF (UEFI) |
| Machine | pc-q35-11.1 |
| SCSI controller | VirtIO SCSI single |
| Main disk | scsi0; vmdata:vm-104-disk-1; 40 GiB; discard=on; iothread=1 |
| CD/DVD | ide2; none; media=cdrom |
| Network | VirtIO, bridge vmbr0, firewall=1 |
| EFI disk | vmdata:vm-104-disk-0; 4 MiB; pre-enrolled keys; ms-cert=2023k |
| TPM state | vmdata:vm-104-disk-2; 4 MiB; version 2.0 |

The first screenshot showed the main disk on IDE (`ide0`). The prescribed
correction was to keep the VM stopped, select the existing 40 GiB disk, use
Disk Action → Detach, then select the resulting Unused Disk and Edit to
attach it as SCSI 0. Detach preserves the existing disk volume.

The operator confirmed the change succeeded. The follow-up screenshot shows
the same volume, `vmdata:vm-104-disk-1`, attached as `scsi0`, with Discard
and IO thread enabled. This correction is completed and verified.

The Hardware capture showed the virtual CD/DVD drive empty at that point.
A later Options screenshot verifies the boot order, as recorded below, but
ISO filenames and attachment are not visible in that view. The later installer
launch is recorded below. Exact ISO filenames, VirtIO media attachment,
completed Windows installation, AD promotion, domain naming, guest IP allocation
and remote-management setup are not yet verified.

### Boot order — verified 26 December 2026

A subsequent Options screenshot for VM 104 confirms:

| Setting | Observed value |
|---|---|
| Boot order | ide2, scsi0 |
| Guest OS type | Microsoft Windows 11/2022/2025 |
| Start at boot | No |
| QEMU Guest Agent | Default (Disabled) |

The Windows installer CD/DVD device is first and the existing SCSI system
disk is second. net0 and sata0 are absent from the active boot order. This
verifies the boot-device selection. That Options screenshot alone does not
establish ISO attachment or installer launch; later evidence follows.

### Installer launch and memory increase — verified 26 December 2026

A supplied console screenshot shows Windows Server Setup at **Select Image**.
This verifies that the installer launched, but the selected edition and
completed installation are not visible.

The operator requested more RAM. Six and then eight GiB were discussed as
intermediate recommendations; no screenshot verifies those intermediate
allocations. The latest supplied Summary screenshot for VM 104 confirms:

| Item | Observed value |
|---|---|
| VM state | Running on pve4 at the time of capture |
| Allocated memory | 10.00 GiB (10,240 MiB) |
| Reported memory usage | 9.51 GiB (95.15%) |
| Reported host memory usage | 9.51 GiB |
| CPU allocation and usage | Two vCPUs; 3.94% at capture |
| Boot disk size | 40.00 GiB |
| IP/agent display | No Guest Agent configured |

The reported memory and host-memory figures are the same in that screenshot.
The creation-stage Hardware capture had balloon=0, so that Proxmox bar alone
does not establish memory pressure inside Windows. QEMU Guest Agent status
and balloon-driver memory reporting are separate matters. The subsequent
host CPU and available-memory readings are recorded below; the other workload
allocations still need to be identified before admin01 creation.
The low instantaneous CPU reading does not show a CPU bottleneck at that moment.

### Host CPU and memory pressure — verified 26 December 2026

The operator supplied lscpu and free -h output from root@pve4:

| Item | Observed value |
|---|---|
| CPU model | Intel Core i5-4570S at 2.90 GHz |
| CPU topology | 1 socket, 4 cores per socket, 1 thread per core; 4 logical CPUs |
| CPU maximum frequency | 3600 MHz reported by lscpu |
| Virtualization | VT-x |
| Host RAM | 15 GiB total, 15 GiB used, 232 MiB free, 389 MiB buff/cache |
| Host available memory | 277 MiB |
| Swap | 8.0 GiB total, 973 MiB used, 7.0 GiB free |

These host measurements establish very little RAM headroom with dc01's last
verified 10 GiB allocation. Used swap alone does not establish a current
swapping rate, but the available-memory figure supports reducing allocations.
The earlier VM memory bar was insufficient to diagnose Windows memory pressure;
this separate host reading identifies pressure on pve4.

Keep dc01 at two vCPUs for now: its last supplied instantaneous CPU usage was
3.94%, while all guests share the host's four physical cores. The recommended
next change is to reduce dc01 to 6 GiB (6144 MiB), then check host memory again.
This reduction has not yet been verified. Reassess the guest's requirements
after installation and driver setup before reserving RAM for admin01.

Use a normal shutdown when Windows is installed. If setup is actively copying
or installing files, avoid forcing a power-off mid-installation; wait for a
safe point. Stopping at the earlier image-selection screen only restarts that
installer session. Do not start another substantial guest until host memory
headroom and the existing workload inventory have been reviewed.

### Follow-up host memory reading — verified 26 December 2026

The operator supplied a new free -h capture from root@pve4 after the proposed
resource correction:

| Item | Observed value |
|---|---|
| Total RAM | 15 GiB |
| Used RAM | 11 GiB |
| Free RAM | 3.3 GiB |
| Shared RAM | 61 MiB |
| Buff/cache | 1.0 GiB |
| Available RAM | 4.0 GiB |
| Swap | 8.0 GiB total; 144 MiB used; 7.9 GiB free |

Host available memory improved from 277 MiB to 4.0 GiB, and swap use declined
from 973 MiB to 144 MiB. This confirms improved host headroom at the time of
capture. It does not independently show dc01's final configured memory or
which guests were running, so the proposed 6 GiB setting is not marked as
verified. Return to the VM console to establish the current Windows Setup
stage, and check capacity again before starting the administration VM.

### Next installation stage

Place the Windows Server 2025 and VirtIO installation ISOs on pve4's
ISO-capable `local` storage. Attach Windows to the existing CD/DVD drive and
VirtIO to an additional CD/DVD drive; confirm the Windows installer drive
precedes scsi0 in the boot order before starting the installer.

Choose Windows Server 2025 Standard Evaluation without Desktop Experience
for Server Core. If setup cannot see the SCSI disk, load the appropriate
64-bit Windows Server 2025 `vioscsi` driver from the VirtIO ISO. Installer
steps remain instructions, not completed milestones.

Remaining checks for this stage:

- Read back vmdata's physical mapping, node restriction and pool usage.
- Verify storage availability after a scheduled reboot.
- Capture current cluster membership and quorum.
- Confirm exact installer ISO versions and the VirtIO media attachment.
- Install Windows Server Core, then document the completed installation.
- Read back dc01's final RAM allocation (6 GiB proposed); improved host available memory has been captured.
- Inventory pve4's other workload allocations and reassess capacity before admin01 creation.
- Verify Windows licensing before creating admin01.
