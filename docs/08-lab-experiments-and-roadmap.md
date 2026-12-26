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
| HP desktop (`pve4`) | Purchase reported 9 December; reported Intel Core i5 at 2.9 GHz and 16 GB RAM. Terminal captures confirm Proxmox VE 9.3.1, vmbr0 at 192.168.100.14/24, and active local storage including vmdata | Exact model, fresh workload/resource inventory, physical pool mapping, persistence and current cluster quorum |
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

| Planned VM | Operating system and role | Administration |
|---|---|---|
| dc01 | Windows Server 2025 Standard Core; AD DS and DNS | Remote PowerShell and Windows administration tools |
| admin01 | Windows 11 Pro; RSAT management tools | RDP from Ubuntu through the existing Tailscale subnet route |

The initial proposal was two vCPUs and 4 GiB RAM per VM. Final disk sizes and
placement remain pending: two 80 GiB disks cannot both be physically backed
by vmdata alone. Thin provisioning does not add physical capacity. Check the
current workloads and available VM IDs before allocation.

The next stage is to place the Windows Server 2025 and VirtIO installation
ISOs on pve4's ISO-capable `local` storage, then record the settings and create
dc01. ISO downloads, VM creation, Windows installation, AD promotion, domain
naming, guest IP allocation and remote-management setup are not yet verified.
A firmware OEM Windows key reported by the operator does not by itself establish
licensing for admin01; the VM's license or evaluation entitlement remains pending.

Remaining checks for this stage:

- Read back vmdata's physical mapping, node restriction and pool usage.
- Verify storage availability after a scheduled reboot.
- Capture current cluster membership and quorum.
- Verify host resources and CPU compatibility, select unused VM IDs and final disk sizes.
- Confirm installer downloads, then create and document dc01 before OS installation.
