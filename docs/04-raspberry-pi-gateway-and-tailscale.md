# Raspberry Pi Gateway and Tailscale Remote Access

## Completed Milestone

On 1 November 2026, the operator confirmed:

- The Raspberry Pi is connected to eduroam.
- The Pi serves as the Internet gateway for the wired Proxmox lab.
- Tailscale on the Pi provides remote access.
- The third Fujitsu has joined the Proxmox cluster.

This records the working setup as reported by the operator.
Exact configuration files, command output, and reboot persistence
have not yet been captured for this milestone.

## Device Roles

| Component | Role |
|---|---|
| Pi Wi-Fi connection | Internet uplink through eduroam |
| Pi Ethernet connection | Connection to the wired lab switch |
| Pi gateway configuration | Routes lab Internet traffic through the Wi-Fi uplink |
| Tailscale on the Pi | Remote access entry point |
| pve1, pve2, pve3 | Wired Proxmox cluster nodes |

The Pi provides the gateway and remote access functions. Cluster
membership resides on the three Fujitsu nodes.

## Configuration to Capture

Record the working values rather than reconstructing them from earlier
setup attempts:

| Area | Evidence still needed |
|---|---|
| eduroam | Connection manager, active profile, certificate validation settings, autoconnect behavior |
| LAN | Pi eth0 address/prefix captured below; retain current persistent configuration and cabling evidence |
| Proxmox nodes | Current addresses, gateway, DNS servers, and bridge ports |
| Forwarding | Active IPv4 forwarding setting and how it is persisted |
| NAT and firewall | Active rules, rule management tool, and persistence mechanism |
| Tailscale | Device status and the actual access method used to reach Proxmox |
| Subnet routing | Current Pi advertisements and approval status; Ubuntu route acceptance and successful access are documented below |
| Startup | Wi-Fi reconnect, gateway operation, and Tailscale recovery after reboot |

The Pi capture during the December Linksys work confirmed eth0
`192.168.100.1/24`, wlan0 `10.56.96.69/21`, and tailscale0
`100.94.24.31/32`, with all three interfaces UP. The Wi-Fi address is an
observed lease, not an instruction to assign it statically. Forwarding, NAT
rules and eduroam certificate settings were not included in that capture.

A UDP listener inspection on the Pi used:

```bash
sudo ss -lunp
```

`sudo` permits inspection of process information. `ss` lists sockets: `-l`
selects listening sockets, `-u` UDP, `-n` numeric addresses/ports, and `-p`
the owning processes. No DNS listener on UDP 53 or DHCP server on UDP 67
appeared in that capture. The Pi's gateway role does not itself provide
DHCP/DNS service; the Linksys recipe therefore uses 1.1.1.1 for DNS.

Internet gateway traffic and remote access are separate paths. Successful
Tailscale access to the Pi alone does not demonstrate direct access to
the Proxmox web interfaces. Record how each is reached in the working setup.

## Read-Only Evidence Collection

On each Proxmox node:

```bash
hostname
ip -br -4 addr
ip -4 route
cat /etc/network/interfaces
cat /etc/resolv.conf
bridge link show
pvecm status
pvecm nodes
timedatectl status
getent ahostsv4 debian.org
```

On the Raspberry Pi:

```bash
hostname
ip -br -4 addr
ip -4 route
sysctl net.ipv4.ip_forward
tailscale status
systemctl is-enabled tailscaled
systemctl is-active tailscaled
```

After identifying the network and firewall tools actually in use,
capture their active settings and persistent configuration. Do not
publish eduroam credentials, private keys, Tailscale authentication
keys, or other secrets.

### Command explanations

| Command | What it inspects |
|---|---|
| `hostname` | Prints the host name so output can be attributed to the right device |
| `ip -br -4 addr` | Lists IPv4 addresses (`-4`) in compact form (`-br`) |
| `ip -4 route` | Lists IPv4 routes, including the default gateway |
| `cat /etc/network/interfaces` | Displays Proxmox's persistent interface and bridge configuration |
| `cat /etc/resolv.conf` | Displays the resolver addresses currently used by the host |
| `bridge link show` | Lists ports and their bridge membership |
| `pvecm status` | Reports cluster state, votes and quorum |
| `pvecm nodes` | Lists cluster membership |
| `timedatectl status` | Reports clock, timezone and time-synchronization status |
| `getent ahostsv4 debian.org` | Resolves a name through the system's configured IPv4 resolver path |
| `sysctl net.ipv4.ip_forward` | Reads the kernel IPv4 forwarding switch; no value is changed |
| `tailscale status` | Lists Tailscale peers and any route-related notices |
| `systemctl is-enabled tailscaled` | Checks whether Tailscale is enabled to start automatically |
| `systemctl is-active tailscaled` | Checks whether the Tailscale service is running now |


## Ubuntu Remote Access via Tailscale

**Date:** 20 November 2026

### Issue

After migrating the administration laptop from Windows to Ubuntu, Tailscale connectivity was established, but the Proxmox subnet (`192.168.100.0/24`) was inaccessible.

Running `tailscale status` revealed:

```text
Some peers are advertising routes but --accept-routes is false
```

### Resolution

Enabled subnet route acceptance on Ubuntu:

```bash
sudo tailscale set --accept-routes=true
```

This allows Ubuntu to install subnet routes advertised by authorized Tailscale peers.
`sudo` runs the change with administrator privileges. `tailscale set` updates
the existing client configuration, and `--accept-routes=true` enables receipt
of subnet routes without replacing unrelated preferences.

### Verification

The operator confirmed that the Proxmox subnet became accessible after enabling route acceptance.

### Configuration

| Component | Address |
|---|---|
| Ubuntu Tailscale | `100.103.151.108` |
| Raspberry Pi Tailscale | `100.94.24.31` |
| Proxmox subnet | `192.168.100.0/24` |

These addresses reflect the observed configuration on 20 November 2026 and may change.

**Result:** Remote access to the homelab subnet is functioning from Ubuntu without assigning the laptop an additional LAN IP address.



## Linksys recovery and route acceptance — 14 December 2026

Direct Ethernet recovery of the Linksys used an isolated 192.168.1.0/24 link.
Disabling Ubuntu route acceptance was suggested temporarily while testing
direct connectivity. The return-to-lab instructions restore acceptance with
the command above. The operator then confirmed Linksys SSH access at
192.168.100.2. That establishes management reachability, but it does not
independently prove a test from outside the lab or show the laptop's final
route-acceptance read-back.

The router remains downstream of the Pi. No new public port-forwarding rule
or replacement VPN was installed as part of this procedure.

## Remaining Verification

- Record Internet and DNS checks from all three nodes.
- Record access from an external network to the Pi and Proxmox.
- Capture the Pi's current subnet advertisements and approvals; Ubuntu subnet-route access was confirmed in November.
- Verify eduroam reconnects automatically after a Pi reboot.
- Verify node Internet access and Tailscale remote access recover after that reboot.
- Add sanitized configuration excerpts and observed test results.
