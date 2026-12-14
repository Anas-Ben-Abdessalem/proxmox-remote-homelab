# Proxmox Node Troubleshooting

Updated 14 December 2026. Outcomes below come from operator confirmations;
proposed checks are explicitly separated from completed repairs.

## pve3 USB Ethernet and bridge recovery

On 5 November, pve3 repeatedly lost connectivity after shutdown or restart.
The physical adapter is `enx00e04c683947`. Its intended management bridge is
`vmbr0`; the IP address belongs on the bridge rather than the physical port.
The persistent configuration already contained `auto vmbr0` and the correct
adapter name. Adding the same line again was not an established fix.

On 21 November, the USB adapter was UP but vmbr0 remained down and
`bridge link show` initially returned no ports. Bringing up the physical
adapter alone did not restore the bridge's connection to the Ethernet cable.

The recovery command was run in the **pve3 host shell**:

```bash
ip link set dev enx00e04c683947 master vmbr0
```

`ip link set` changes a network interface's runtime properties. `dev` selects
the USB adapter, and `master vmbr0` attaches it as a bridge port. This does not
move the host's address onto the adapter or edit persistent configuration.
The operator confirmed that connectivity returned after this command.

The inspection and verification commands discussed were:

```bash
ip -br link show dev enx00e04c683947
bridge link show
ping -c 4 192.168.100.11
```

- `ip -br link show dev ...` displays that adapter's link state in brief form.
- `bridge link show` displays bridge ports and their state; the USB adapter
  should appear with `master vmbr0`.
- `ping -c 4` sends four ICMP echo requests to pve1, then stops. Successful
  responses verify a path to pve1, not the entire cluster's health.

Runtime recovery is confirmed; reboot persistence is not. A later maintenance
check must inspect `/etc/network/interfaces`, confirm the USB adapter is the
bridge port, and repeat bridge and connectivity checks after reboot. A USB
hotplug or startup-order cause was not conclusively established.

## pve2 RAM recognition

On 5–6 December, the BIOS reported 8192 MB, but Linux initially reported only
approximately 3.5 GiB. A Grml check showed the same low usable memory before
the issue was resolved. After RAM/module troubleshooting, the operator
confirmed approximately **7.4 GiB usable on pve2** on 6 December.

This establishes the repaired usable capacity. The available record does not
isolate a single BIOS setting or module action as the definitive cause.
Do not treat the earlier 4 GB Linux reading as the node's current capacity.

## Remaining checks

- Verify pve3's bridge membership survives reboot and adapter reconnection.
- Capture current interfaces, addresses and bridge configuration on all nodes.
- Capture fresh cluster membership and quorum after the network recovery.
- Keep current node RAM and software-version captures with future inventory updates.
