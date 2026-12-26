# Proxmox Remote Home Lab

A home lab built with Fujitsu thin clients, Proxmox VE, and a
Raspberry Pi to learn virtualization, clustering, networking,
and secure remote administration.

This repository documents the setup process, configuration
decisions, troubleshooting, and practical exercises.

## Objectives

- Install and configure Proxmox VE on physical machines.
- Build a cluster and understand how quorum works.
- Create and manage virtual machines and containers.
- Configure secure remote access using a Raspberry Pi and Tailscale.
- Practice backups, recovery, and node maintenance.

## Hardware

| Device | Specifications | Intended role |
|---|---|---|
| 3 × Fujitsu Futro S930 | AMD GX-424CC, 4 cores, 8 GB RAM, 64 GB SSD per node | Proxmox cluster nodes |
| HP Pavilion laptop | Intel Core i7, 11th generation, 20 GB RAM | Administration and additional local VMs |
| Raspberry Pi | 4 GB RAM, 128 GB microSD card | Internet gateway and Tailscale remote access |
| Ethernet switch | Connects the wired lab devices | Lab network |
| Linksys WRT54GL v1.1 | 4 MiB flash, 16 MiB RAM; custom OpenWrt 19.07.10 | Wired management and switch experiment |
| TP-Link Archer C7 v5 | Purchased; vendor administration interface reached | Separate Freifunk experiment; completed flash not recorded |
| HP workstation (`pve4`) | Intel Core i5-4570S at 2.9 GHz; 4 cores / 4 threads; 16 GB RAM reported, 15 GiB usable | Proxmox VE installed; active `vmdata` thin pool for the planned AD lab |

All three Fujitsu nodes (`pve1`, `pve2`, and `pve3`) are now members
of the cluster. The Raspberry Pi connects to eduroam over Wi-Fi and
provides Internet access to the wired lab, plus remote access through
Tailscale.

Status updated on **14 December 2026** using operator confirmations and terminal
captures. The Linksys boots the custom image and is accessible by SSH at
`192.168.100.2`. Its image provides Ethernet and SSH; WLAN and LuCI were omitted.
The Raspberry Pi remains the Internet gateway.

Ubuntu administration and Tailscale subnet access work. pve3's USB bridge
attachment was recovered manually, and pve2's usable RAM was restored to
approximately 7.4 GiB. A separate Sophos exercise ran in VirtualBox on the
Ubuntu laptop, not on the Proxmox cluster.

The guides distinguish observed output, operator-reported results, configuration
recipes, and pending checks. Historical versions and addresses are dated records,
not fresh measurements of the whole cluster.

### pve4 update — documented 26 December 2026

Terminal captures confirm Proxmox VE 9.3.1 on `pve4`. The storage preparation
capture confirmed an active, empty `vmdata` thin pool with **108.3 GiB** available
at that milestone. Later Hardware screenshots confirm **VM 104 (`dc01`)**
was created with 4 GiB RAM, two vCPUs and a 40 GiB disk on vmdata. A later
Summary screenshot verifies the RAM allocation increased to **10 GiB**, while
the VM still has two vCPUs. Its disk attachment was corrected from IDE to
**SCSI 0**, with Discard and IO thread enabled. Windows Server Setup reached
the image-selection screen; completed Windows installation and the separate
administration VM are not yet verified. A host capture after the 10 GiB
allocation showed only **277 MiB available** and **973 MiB swap used**.
A later host reading improves to **4.0 GiB available** and **144 MiB swap used**.
Reducing dc01 to 6 GiB was recommended; the final guest memory configuration
still needs direct read-back.
See [pve4 storage preparation and the AD plan](docs/08-lab-experiments-and-roadmap.md#active-directory-lab-on-pve4).
Fresh cluster membership and quorum output is still required to update the
voting configuration beyond the earlier three-Fujitsu milestone.

## Current Progress

- [x] Prepare the available Fujitsu hardware.
- [x] Install Proxmox VE on all three nodes.
- [x] Access the Proxmox web interface.
- [x] Document hostnames and network configuration.
- [x] Document and verify the cluster configuration.
- [x] Connect the Raspberry Pi to eduroam.
- [x] Use the Raspberry Pi as the lab's Internet gateway.
- [x] Configure remote access through Tailscale on the Raspberry Pi.
- [x] Add the third Fujitsu node to the cluster.
- [x] Enable Ubuntu acceptance of the Pi's Tailscale subnet route.
- [x] Recover pve3 connectivity by attaching its USB Ethernet adapter to vmbr0.
- [x] Restore pve2's usable RAM to approximately 7.4 GiB.
- [x] Reach the Sophos GUI and test client Internet access in the VirtualBox exercise.
- [x] Back up the Linksys Backfire configuration and validate the archive listing.
- [x] Build and validate a reduced OpenWrt 19.07.10 image for the Linksys.
- [x] Flash the Linksys via binary-mode TFTP and verify its running release.
- [x] Set the Linksys root password and confirm SSH access at 192.168.100.2.
- [x] Verify pve4 host details and an active, empty `vmdata` thin pool (108.3 GiB at preparation).
- [x] Create and verify VM 104 (`dc01`) virtual hardware on pve4.
- [x] Correct dc01's main disk attachment to SCSI 0 with Discard and IO thread enabled.
- [x] Boot Windows Server Setup to its image-selection screen.
- [x] Verify dc01's RAM allocation increased to 10 GiB and capture the resulting host resource state.
- [x] Verify improved pve4 memory headroom: 4.0 GiB available, 144 MiB swap used.
- [ ] Read back dc01's final memory setting and review capacity before further guest allocations.
- [ ] Verify the VirtIO driver media and complete the Server Core installation.
- [ ] Capture current cluster membership and quorum output.
- [ ] Verify persistent time synchronization on all nodes.
- [ ] Record current addresses, interfaces, DNS, forwarding, and NAT configuration.
- [ ] Capture current Pi advertised routes and approval state; Ubuntu subnet-route acceptance is documented.
- [ ] Verify DNS from each node and connectivity after a Raspberry Pi reboot.
- [ ] Verify pve3 USB bridge attachment persists after a reboot.
- [ ] Verify Linksys management settings persist after a reboot and test access from outside the lab.
- [ ] Build the external router command-generator dashboard; currently a proposal.
- [ ] Complete and document practical lab exercises.


## Available Guides

1. [Proxmox installation and initial verification](docs/01-proxmox-installation.md)
2. [Network topology and configuration](docs/02-network-topology.md)
3. [Cluster creation and quorum verification](docs/03-cluster-and-quorum.md)
4. [Raspberry Pi gateway and Tailscale remote access](docs/04-raspberry-pi-gateway-and-tailscale.md)
5. [Linksys ImageBuilder, backup, TFTP flash and SSH configuration](docs/05-linksys-openwrt-imagebuilder.md)
6. [pve3 USB Ethernet recovery and pve2 RAM troubleshooting](docs/06-node-troubleshooting.md)
7. [Ubuntu SSH administration and host-key handling](docs/07-ubuntu-ssh-administration.md)
8. [Sophos exercise, additional hardware and planned work](docs/08-lab-experiments-and-roadmap.md)

## Documentation Plan

1. Hardware and network topology
2. Proxmox installation
3. Network configuration
4. Cluster creation and quorum
5. Raspberry Pi setup
6. Tailscale remote access
7. Virtual machines and containers
8. Backups and recovery
9. Troubleshooting and lessons learned

## Project Status

Work in progress. Completed tasks and tested configurations
are added as the lab develops.
