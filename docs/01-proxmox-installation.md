# Proxmox VE Installation and Initial Verification

## Purpose

The original installation milestone covered two Fujitsu Futro S930 thin
clients. All three nodes (`pve1`, `pve2`, `pve3`) subsequently joined the cluster,
as confirmed by the operator by 1 November 2026. The version and storage tables
below preserve the original captures; current pve3 inventory and current
versions for all nodes remain to be collected.

This document records the installed software versions, storage
layout, and commands used to verify the initial setup.

## Hardware

Each operational node has:

- AMD GX-424CC processor with 4 cores at 2.4 GHz
- 8 GB RAM
- 64 GB SSD, reported by Linux as approximately 59.6 GiB
- An Ethernet connection to the lab switch

At the initial milestone, a third Fujitsu unit was faulty and awaiting
replacement. That statement is historical: pve3 was later brought into service.
On 6 December 2026, the operator confirmed approximately 7.4 GiB usable RAM on
pve2 after troubleshooting its earlier approximately 3.5 GiB limit. See
[node troubleshooting](06-node-troubleshooting.md).

## Installed Software

| Setting | Node 1 | Node 2 |
|---|---|---|
| Hostname | `pve1` | `pve2` |
| Proxmox VE manager version | `9.2.2` | `9.2.2` |
| Running kernel | `7.0.2-6-pve` | `7.0.2-6-pve` |
| Installation disk | `/dev/sda` | `/dev/sda` |
| Root filesystem | ext4 | ext4 |

The HP Pavilion laptop is used to access the Proxmox web
interface for administration.

## Storage Layout

The following sizes are rounded values reported by `lsblk`.

| Component | Purpose | pve1 | pve2 |
|---|---|---|---|
| `sda` | Physical SSD | 59.6 GiB | 59.6 GiB |
| `sda2` | EFI system partition, mounted at `/boot/efi` | 512 MiB | 512 MiB |
| `sda3` | Partition containing LVM storage | 58.5 GiB | 59.1 GiB |
| `pve-root` | ext4 root filesystem, mounted at `/` | 24.8 GiB | 25.9 GiB |
| `pve-swap` | Swap space | 7.3 GiB | 3.5 GiB |
| `pve-data` | LVM thin pool for guest storage | 17.2 GiB | 20.3 GiB |

The nodes have different allocations for root, swap, and guest
storage. These values describe the configuration at the original capture.

The `pve-data` sizes represent pool capacity, not measured free
space. The `_tmeta` and `_tdata` entries shown by `lsblk` are
components of the thin pool.

## Verification

The following read-only commands are executed on each node
through the Proxmox web interface under Node → Shell.

### Check the hostname

```bash
hostname
```

Expected output: `pve1` on the first node and `pve2` on the second.
`hostname` prints the machine's configured host name without changing it.

### Check the Proxmox version

```bash
pveversion
```

Both nodes report Proxmox VE manager version `9.2.2` and
running kernel `7.0.2-6-pve`.
These are historical recorded values. `pveversion` reports the installed
Proxmox manager version and running kernel for a fresh comparison.

### Inspect the storage layout

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

The output confirms the installation disk, EFI partition,
LVM storage, root filesystem, and swap allocation.
`lsblk` lists block devices. `-o` chooses columns: device name, size, type,
filesystem type, and mount points. This is a read-only inspection.

## Result

- Both nodes boot into Proxmox VE.
- The web interface is accessible.
- Each node has a unique hostname.
- Both nodes run the same Proxmox VE manager and kernel versions.
- The storage layout of each node is recorded.

Cluster membership and network configuration are documented
separately.
