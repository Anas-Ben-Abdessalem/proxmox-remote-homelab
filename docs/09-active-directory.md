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

That first-start screen verifies that the operating-system installation
progressed to an initial Windows session. It does not show the exact OS
edition, installation type, activation status, final guest RAM allocation or
a completed Active Directory installation. Those remain to be checked.

## Current screen: diagnostic data

The two displayed choices are:

| Choice | Meaning |
|---|---|
| 1 — Required | Send the basic device, settings, capabilities and health information described on screen. |
| 2 — Required plus Optional | Also send the additional usage and diagnostic information described on screen. |

Diagnostic data means information Windows sends to Microsoft about the system
and its operation. The recommended choice for this lab is **1 — Required**.
This recommendation is not yet a verified selection.

### Next actions and their purpose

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

## Pending verification and configuration

- Confirm the diagnostic-data choice and next configuration screen.
- Read back the OS edition and installation type.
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
