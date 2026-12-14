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
| HP desktop | Purchase reported on 9 December; Intel Core i5 at 2.9 GHz, 16 GB RAM | Exact model, installed OS, storage, and whether it will join the cluster |
| TP-Link Archer C7 | Purchased; hardware revision v5.0 identified; vendor admin panel reached | Final running Freifunk version and integration with this lab |
| Existing Gigabit switch | Remains the wired lab interconnect | No additional switch purchase or changed topology established |

For the Archer, the selected image was
`gluon-ffbo-22.1.4-f-2309-tp-link-archer-c7-v5.bin`. The available conversation
does not independently establish a completed flash or operational mesh/VPN
connection. This is separate from the successfully flashed Linksys WRT54GL.

HDDs, storage adapters, GPU upgrades and larger servers were discussed as
possible purchases. No corresponding installed storage, GPU or Ceph expansion
is recorded as completed. Cluster membership alone does not provide replicated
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
