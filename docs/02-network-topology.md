# Network Topology and Configuration

## Current Topology

Status updated on 14 December 2026 from operator confirmations and captures:

- All three Fujitsu nodes are members of the Proxmox cluster.
- The Raspberry Pi connects to eduroam over Wi-Fi.
- The Pi provides the wired lab with Internet access.
- Tailscale on the Pi provides remote access to the lab.

| Device | Connection | Role |
|---|---|---|
| pve1 | Ethernet to the lab switch | Proxmox node |
| pve2 | Ethernet to the lab switch | Proxmox node |
| pve3 | Ethernet to the lab switch | Proxmox node |
| pve4 (later capture) | vmbr0 at 192.168.100.14/24; nic0 UP | Additional HP Proxmox host; physical bridge ports and current voting membership need verification |
| Raspberry Pi | Ethernet to the lab switch; Wi-Fi to eduroam | Internet gateway and Tailscale remote access |
| HP Pavilion laptop | Lab network when connected, or remote access | Administration |
| Linksys WRT54GL | Numbered LAN port to the lab switch in the prescribed setup; WAN unused | Wired management at 192.168.100.2; custom OpenWrt 19.07.10 |

The Internet path is: Proxmox nodes → lab switch → Raspberry Pi →
eduroam → Internet. The remote access entry point is Tailscale on the Pi.
Ubuntu subnet routing through Tailscale was confirmed working on 20 November
2026 after route acceptance was enabled. The Pi's exact current advertised
routes, route approval state and NAT/firewall rules still need fresh captures.
The Linksys extends the wired lab; it does not replace the Pi as gateway.

See [Raspberry Pi gateway and Tailscale](04-raspberry-pi-gateway-and-tailscale.md)
for the completed milestone and remaining configuration evidence.

## Address and Interface Records

The following values were recorded on 17 October 2026, before the Pi
gateway and third node were operational. They are historical references,
not a fresh capture of the current configuration.

| Setting | pve1 | pve2 |
|---|---|---|
| IPv4 address | `192.168.100.11/24` | `192.168.100.12/24` |
| Address assignment | Static | Static |
| Default gateway | `192.168.100.1` | `192.168.100.1` |
| Physical interface | `nic0` | `nic0` |
| Linux bridge | `vmbr0` | `vmbr0` |
| DNS server | `1.1.1.1` | `1.1.1.1` |
| DNS search domain | `home.arpa` | `home.arpa` |

Later setup work introduced USB Ethernet adapters and DNS changes.
Capture the current configuration on each node before treating the
historical interface or DNS values as current. pve3's current address still
needs a fresh capture.

### Later address and interface captures

| Device/interface | Recorded value | Evidence and scope |
|---|---|---|
| Pi eth0 | 192.168.100.1/24, UP | Terminal capture during Linksys preparation |
| Pi wlan0 | 10.56.96.69/21, UP | Same capture; dynamic upstream address, not a fixed configuration |
| Pi tailscale0 | 100.94.24.31/32 | Same capture; also recorded in November |
| pve3 USB Ethernet | enx00e04c683947 | November troubleshooting; physical member of vmbr0 |
| pve4 vmbr0 | 192.168.100.14/24, UP | Terminal capture supplied 19 December 2026; nic0 also UP; routes, DNS, physical bridge membership and persistence not captured |
| Linksys LAN | 192.168.100.2/24 | Operator confirmed SSH access after the lab configuration procedure on 14 December |
| Linksys gateway/DNS | 192.168.100.1 / 1.1.1.1 | Configuration recipe values; post-change read-back and Internet/DNS tests pending |

The Linksys LAN DHCP server was set to be ignored in the prescribed recipe;
its final read-back remains to be captured. The Pi's UDP listener capture did
not show DNS port 53 or DHCP server port 67. Do not infer a working lab DHCP
service from the Pi's gateway role. Existing nodes use their configured addresses.

During Linksys recovery only, the laptop used 192.168.1.2/24 on an isolated
Ethernet link, and the bootloader/new firmware used 192.168.1.1. Those are
recovery addresses, not the lab's current subnet. Restore the normal laptop
connection profile after recovery; temporary addresses are not lab inventory.

See the [Linksys guide](05-linksys-openwrt-imagebuilder.md) for the actual
configuration commands and [node troubleshooting](06-node-troubleshooting.md)
for the USB bridge recovery.

## Bridge Configuration at the Initial Milestone

The persistent network configuration was recorded in
`/etc/network/interfaces`:

- The physical interface used `inet manual`.
- `vmbr0` held the management address and default gateway.
- `bridge-ports` attached the physical interface to `vmbr0`.
- `auto vmbr0` enabled the bridge at startup.
- `bridge-stp off` disabled Spanning Tree Protocol.
- `bridge-fd 0` set the bridge forwarding delay to zero.

The bridge connects guest network interfaces to the physical network.

## Historical Connectivity Tests — 17 October 2026

| Source | Destination | Result |
|---|---|---|
| pve1 | pve2 — `192.168.100.12` | Passed: 0% packet loss |
| pve2 | pve1 — `192.168.100.11` | Passed: 0% packet loss |
| pve2 | Gateway — `192.168.100.1` | Failed: Destination Host Unreachable |
| pve2 | DNS lookup for `debian.org` | No addresses returned |

These failures describe the earlier isolated network. The operator
now confirms that the Pi supplies Internet access; the historical
failures are not the current reported status.

## Remaining Documentation and Verification

- Capture addresses, routes, bridge ports, and DNS on all current nodes, including pve4.
- Capture the Pi's LAN and Wi-Fi addresses and routing configuration.
- Record node-to-gateway, Internet, and DNS checks on each node.
- Record remote access tests from outside the lab network.
- Verify the configuration survives a Pi reboot.
- Read back Linksys LAN/DHCP settings, test gateway/DNS access, and verify reboot persistence.
