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

## Current screen: SConfig — verified 26 December 2026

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
- Verify remaining virtual-device drivers and management-agent installation.
- Configure and test the Windows computer name, network settings and time.
- Install Active Directory Domain Services and DNS, then configure the domain.

The Proxmox VM label `dc01` does not automatically set the computer name
inside Windows. **Active Directory Domain Services (AD DS)** is the Windows
Server role that provides the domain directory and authentication services.
A **domain controller** is a server running those services for a domain.
The OS first-start screenshot does not establish that AD DS has been installed
or that this server has been promoted to a domain controller.
