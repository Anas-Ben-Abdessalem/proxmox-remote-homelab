# Active Directory Lab: Windows Server Initial Configuration

Documented 26 December 2026 from operator-supplied screenshots.

This guide continues the [VM and storage preparation](08-lab-experiments-and-roadmap.md#active-directory-lab-on-pve4).

## Verified progress

- VM 104, labelled `dc01`, was created.
- Its 40 GiB system disk was reattached as SCSI 0 with Discard and IO thread enabled.
- Its boot order was set to the Windows installer DVD followed by the SCSI disk.
- Windows Server Setup reached installation-target selection.
- A later screenshot shows an Administrator command window in the installed
  Windows system at the **Send Diagnostic data to Microsoft** prompt.
- The next SConfig screenshot confirms **Windows Server 2025 Standard Evaluation**
  and diagnostic data set to **Required**.

The first-start screen verifies an initial session in installed Windows.
The later SConfig screen identifies the edition as Windows Server 2025
Standard Evaluation. Installation type, activation/evaluation status and
final guest RAM allocation still require direct read-back. AD DS installation
and domain-controller configuration remain pending.

## Diagnostic-data selection — verified complete

The two displayed choices are:

| Choice | Meaning |
|---|---|
| 1 — Required | Send the basic device, settings, capabilities and health information described on screen. |
| 2 — Required plus Optional | Also send the additional usage and diagnostic information described on screen. |

Diagnostic data means information Windows sends to Microsoft about the system
and its operation. The recommended choice was **1 — Required**. The subsequent
SConfig screenshot shows Required, verifying that selection.

### Menu procedure provided and its purpose

1. Press **Escape** if the window title begins with Select. This exits the
   console's text-selection mode so typed characters can reach the menu.
2. Type **1**, then press **Enter**. This chooses Required diagnostic data.
   It is a menu response, not a terminal command.
3. Inspect the next screen. On Server Core, the expected initial interface
   is **SConfig**, a built-in text menu for the server's basic settings.

Server Core is the Windows Server installation option without the full
desktop interface. It supports command-line and remote administration.
SConfig helps set the computer name, network configuration, updates and
remote-management options.

## Initial SConfig screen — verified 26 December 2026

**SConfig** is the built-in text menu for initial Windows Server administration.
The supplied screenshot confirms:

| Item | Observed value |
|---|---|
| OS edition | Windows Server 2025 Standard Evaluation |
| Computer name | Automatically generated name beginning WIN-; not yet DC01 |
| Membership | Workgroup: WORKGROUP |
| Remote management | Enabled |
| Update setting | Download only |
| Remote Desktop | Disabled |
| Diagnostic data | Required |

A **workgroup** is a grouping of standalone Windows computers without the
central directory and authentication of an AD domain. The WORKGROUP setting
is expected before creating the lab's first domain.

Remote management enables supported administrative tools such as remote
PowerShell and Windows administration consoles. Remote Desktop is a separate
feature for an interactive remote session. An Enabled remote-management row
does not by itself verify network connectivity or an SSH/RDP login.

### Next action: rename the Windows computer to DC01

The label dc01 in Proxmox and the computer name inside Windows are separate.
Set the Windows computer name before configuring AD:

1. In SConfig, type **2** and press **Enter** to select Computer name.
2. Enter **DC01** and press **Enter**.
3. When asked to restart, type **Y** and press **Enter**.
4. Sign in again as Administrator and verify that SConfig reports DC01.

This changes the Windows computer's identity; restarting applies the new
name throughout the operating system. DC01 is the chosen label for the first
planned domain controller. Renaming is the next instructed step, not yet
a verified completed change.

Reference: [Microsoft SConfig documentation](https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig#set-the-computer-name).

## Pending verification and configuration

- Rename the Windows computer to DC01, restart and verify the resulting name.
- Read back the installation type and activation/evaluation status.
- Confirm the VM's actual current RAM allocation.
- Verify full guest-tools completion, remaining device drivers and installed guest-agent services.
- Enable and test VNC clipboard integration.
- Configure and test the Windows computer name, network settings and time.
- Install Active Directory Domain Services and DNS, then configure the domain.

The Proxmox VM label `dc01` does not automatically set the computer name
inside Windows. **Active Directory Domain Services (AD DS)** is the Windows
Server role that provides the domain directory and authentication services.
A **domain controller** is a server running those services for a domain.
The OS first-start screenshot does not establish that AD DS has been installed
or that this server has been promoted to a domain controller.

## Guest tools and clipboard preparation — 26 December 2026

A PowerShell `Get-Volume` screenshot identifies the attached media:

| Drive | Observed contents |
|---|---|
| D: | virtio-win-0.1.302 driver DVD |
| E: | Windows installation DVD |
| C: | Installed Windows volume; approximately 39.02 GB total and 30.09 GB remaining as displayed |

The operator launched `D:\virtio-win-guest-tools.exe`. A screenshot shows the
Virtio-win-driver-installer Custom Setup screen, and the operator subsequently
reported clicking Finish. This records the driver installer's reported finish;
full bundle completion, running guest services and clipboard functionality
still require verification.

The bundle's components serve different purposes:

- VirtIO drivers enable Windows to use the VM's virtual devices.
- The SPICE guest agent supplies integration features including clipboard support.
- QEMU Guest Agent is a separate management service; it is not the clipboard implementation.
- Installing the Balloon driver alone does not enable dynamic RAM allocation in Proxmox.

### Next clipboard procedure

Allow any remaining outer guest-tools installation to complete. Once it has
finished, request a normal shutdown from Windows PowerShell:

```powershell
Stop-Computer
```

This asks the Windows guest to shut down normally; it does not shut down the
physical Proxmox server. With VM 104 off, open Hardware → Display → Edit,
show Advanced options and set Clipboard to VNC, retaining the current display
type. Save, start the VM and sign in again.

For the clipboard test, copy `hostname` on the Ubuntu administration laptop.
Open the noVNC sidebar's Clipboard panel, paste the text into its text box,
then paste into Windows PowerShell and press Enter:

```powershell
hostname
```

The command reads the Windows computer name. Its output can verify pasted
text execution and whether the earlier DC01 rename took effect. Clipboard
sharing transfers text; it is separate from network file transfer.

The clipboard setting and test are instructions, not completed milestones.
If the Clipboard panel is absent or pasting fails, inspect the installed
SPICE guest integration and its service after the VM has been started with
the VNC clipboard device.

### Remote keyboard note

The operator's Ubuntu logout dialog appeared while Windows requested
Ctrl+Alt+Del. The local desktop intercepted the physical shortcut. The
provided procedure is to cancel that dialog, open the noVNC sidebar,
select Extra Keys (A), and use Send Ctrl-Alt-Del to target the VM.

References:

- [VirtIO guest-tools installer](https://github.com/virtio-win/virtio-win-guest-tools-installer)
- [Proxmox VNC clipboard documentation](https://lists.proxmox.com/pipermail/pve-devel/2023-November/060623.html)
