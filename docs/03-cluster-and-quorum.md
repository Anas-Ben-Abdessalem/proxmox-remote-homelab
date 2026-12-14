# Proxmox Cluster Creation and Quorum Verification

## Current Status — reviewed 14 December 2026

The operator confirms that `pve3` has joined the cluster.
The current cluster consists of `pve1`, `pve2`, and `pve3`.
The Raspberry Pi now supplies Internet access through eduroam and
remote access through Tailscale.

Three-node membership was already confirmed by 1 November. Later pve3 network
troubleshooting restored USB adapter membership in vmbr0 on 21 November;
see [node troubleshooting](06-node-troubleshooting.md). A new all-node quorum
capture and a reboot-persistence check remain pending. No new cluster software
versions, shared storage, replication or high availability are inferred from
that connectivity repair.

The original two-node creation procedure and output below are retained
as a historical record from 17 October 2026. They do not describe the
current node count.

For a standard three-node configuration with one vote per node and
no external quorum device, quorum requires two votes. Confirm the
actual voting configuration with fresh output; no new command output
has been supplied with this status update.

Run on each node and retain the results:

```bash
pvecm status
pvecm nodes
```

`pvecm status` reports votes, quorum and cluster state. `pvecm nodes` lists
membership and identifies the local node. These are inspection commands;
their current three-node output has not been captured in this update.

A Pi quorum witness was an earlier proposal for the two-node stage.
It is no longer a planned requirement for the standard three-node
setup. This does not assert that a witness was installed or removed.

## Historical Purpose

Create the `homelab` cluster from the two operational Fujitsu

Futro S930 nodes and verify cluster membership and quorum.

This milestone follows the

[installation verification](01-proxmox-installation.md) and

[network configuration](02-network-topology.md).

Verification date: **17 October 2026**.

## Lab Configuration

| Setting | pve1 | pve2 |
|---|---|---|
| Proxmox VE manager version | `9.2.2` | `9.2.2` |
| Running kernel | `7.0.2-6-pve` | `7.0.2-6-pve` |
| Management address | `192.168.100.11/24` | `192.168.100.12/24` |
| Management bridge | `vmbr0` | `vmbr0` |
| Physical bridge port | `nic0` | `nic0` |
| Cluster link address | `192.168.100.11` | `192.168.100.12` |

Both nodes connect to the Ethernet switch. The existing wired

management network is also used for cluster communication.

The HP Pavilion laptop provides browser-based administration.

It is not a Proxmox cluster member.

The third Fujitsu is faulty and awaiting replacement.

The Raspberry Pi is not yet connected to the lab switch.

Its gateway, Tailscale, and quorum witness configuration

remains unfinished.

## Checks Before Creation

- Both nodes have distinct hostnames and static addresses.

- Both nodes run the same Proxmox VE manager and kernel versions.

- Node-to-node ping tests passed with 0% packet loss.

- The clocks on both nodes were checked and confirmed aligned.

The gateway `192.168.100.1` was unreachable and DNS resolution

failed during the preceding network checks.

Working local connectivity was sufficient to create the cluster.

Internet connectivity remains a separate task.

### UTC and Local Time

A two-hour difference was noticed when comparing UTC with German

local time.

The command `date -u` prints the current time in UTC (`-u`) without changing the clock. On 17 October 2026,

`Europe/Berlin` uses UTC+2.

This display difference did not indicate a two-hour difference

between the node clocks.

Persistent time synchronization still needs to be verified

and documented.

## Create the Cluster on pve1

1. Open `https://192.168.100.11:8006`.

2. Select **Datacenter → Cluster → Create Cluster**.

3. Enter `homelab` as the cluster name.

4. Select `192.168.100.11` for **Link 0**.

5. Click **Create** and wait for **TASK OK**.

The cluster is created on pve1 only. The second node joins

this existing cluster.

## Join pve2

A joining node must contain no VMs or containers. Joining replaces

its existing `/etc/pve` configuration and imports the cluster

configuration.

1. On pve1, select **Datacenter → Cluster → Join Information**.

2. Click **Copy Information**.

3. Open `https://192.168.100.12:8006`.

4. Select **Datacenter → Cluster → Join Cluster**.

5. Paste the join information.

6. Enter **pve1's root password**.

7. If a local **Link 0** address is requested, select

   `192.168.100.12`.

8. Click **Join** and wait for completion.

The joining node receives a certificate signed by the cluster

certificate authority. Refresh the browser and log in again

if the session disconnects.

## Historical Runtime Verification — 17 October 2026

Run on both nodes through **Node → Shell**:

```bash
pvecm status
```

The outputs from both nodes confirm:

| Field | pve1 | pve2 |
|---|---|---|
| Cluster name | `homelab` | `homelab` |
| Config Version | `2` | `2` |
| Transport | `knet` | `knet` |
| Secure auth | `on` | `on` |
| Nodes | `2` | `2` |
| Node ID | `0x00000001` | `0x00000002` |
| Quorate | `Yes` | `Yes` |
| Expected votes | `2` | `2` |
| Highest expected | `2` | `2` |
| Total votes | `2` | `2` |
| Quorum | `2` | `2` |
| Flags | `Quorate` | `Quorate` |

Both nodes report the same membership:

| Node ID | Votes | Address |
|---|---|---|
| `0x00000001` | `1` | `192.168.100.11` |
| `0x00000002` | `1` | `192.168.100.12` |

The `(local)` marker identifies the node where the command

is executed.

## Understanding Quorum at the Two-Node Milestone

Quorum determines whether enough votes are available to make

cluster configuration changes safely.

Each node contributes one vote. At this historical two-node milestone, the cluster had

two votes available and required two.

If either node becomes unavailable, the remaining node loses

quorum and the cluster configuration filesystem becomes

read-only.

Loss of quorum alone does not automatically stop ordinary

running guests. High availability introduces additional

behavior and is not configured by this milestone.

A Raspberry Pi quorum witness was proposed for the two-node

setup. It would provide an external vote without becoming

a Proxmox virtualization host.

## Historical Result

- The `homelab` cluster contains both operational Fujitsu nodes.

- Both nodes report `Quorate: Yes`.

- Both nodes agree on cluster membership.

- Either node's web interface can be used for cluster administration.

Creating the cluster does not automatically configure shared

storage, guest disk replication, Ceph, backups, or high availability.

The different local LVM thin-pool capacities recorded in the

installation guide remain separate local storage capacities.

## Remaining Tasks

- Capture current membership and quorum output on all three nodes.
- Record pve3's address and software versions.
- Verify and document persistent time synchronization on all nodes.
- Capture the current network and Pi configuration in the relevant guides.

## Reference

[Official Proxmox cluster documentation](https://github.com/proxmox/pve-docs/blob/master/pvecm.adoc)
