# Ubuntu SSH Administration and Host Keys

Updated 14 December 2026. Ubuntu on the HP Pavilion is the administration
environment used for Tailscale, the Linksys ImageBuilder container and SSH.
The Windows-to-Ubuntu migration is context for access changes, not a change to
Proxmox cluster membership. The laptop is not a cluster member.

## Keys and configuration carried between operating systems

Earlier Pi access used a key named `lab_pi_ed25519` in the Windows user's
`.ssh` directory, with its matching `.pub` public key. SSH configuration and
key reuse were discussed during migration. Do not copy the whole directory
blindly or assume every old identity was installed on the reflashed Linksys.

Private keys remain local credentials; only public keys belong in a remote
account's authorized-key configuration. Configuration backups, private keys,
passwords and eduroam credentials are not stored in this repository. A newly
flashed Linksys initially used its root account, then had a root password set;
installation of a personal authorized key on it is not confirmed.

## Router alias and address changes

The laptop used the alias `linksys-lab`. Its HostName was changed from
192.168.100.2 to 192.168.1.1 for the clean firmware's first boot. The router
was later returned to the lab address 192.168.100.2, where SSH access was
explicitly confirmed.

Changing an SSH alias's HostName does not change the laptop's interface address.
During isolated recovery the laptop used 192.168.1.2/24; assigning it the router's
192.168.1.1 address would create an address conflict.

The intended per-host configuration in the laptop's `~/.ssh/config` is:

```sshconfig
Host linksys-lab
    HostName 192.168.100.2
    User root
    UserKnownHostsFile ~/.ssh/known_hosts_linksys_lab
    StrictHostKeyChecking ask
```

This is the recommended persistent equivalent of the working one-command
trust-file override; the final file edit has not been captured. Host selects
the alias; HostName is the destination; User selects the remote account.
UserKnownHostsFile isolates this router's trusted host keys. StrictHostKeyChecking
ask prompts before trusting a new key and refuses a changed trusted key.

## Changed host key after flashing

Following the clean flash, SSH reported a different RSA host key for
192.168.1.1. The existing laptop known_hosts file also contained malformed
entries, so the normal key-removal tool refused to rewrite that file. An old
RSA entry was reported at line 9. That line number is historical, not a safe
instruction to delete the ninth line of a file that may since have changed.

With a direct, isolated Ethernet connection to the Linksys, the working
first-boot approach was:

```sh
ssh -o UserKnownHostsFile="$HOME/.ssh/known_hosts_linksys_lab" -o StrictHostKeyChecking=ask linksys-lab
```

ssh opens a terminal connection using the alias. Each -o sets a client option.
The named trust file avoids the malformed main file while preserving the other
hosts' records. $HOME expands to the Ubuntu user's home directory; quoting
preserves the path as one argument. ask retains the trust prompt instead of
turning host verification off. The physical isolated link established which
device was being contacted; a changed key alone was not treated as proof of
the new firmware's identity.

The later lab connection used:

```sh
ssh -o UserKnownHostsFile="$HOME/.ssh/known_hosts_linksys_lab" root@192.168.100.2
```

The option has the same meaning. root@192.168.100.2 selects the account and
destination explicitly, without relying on the alias's current HostName.
The separate IP address may prompt for trust again; compare it with the trusted
post-flash fingerprint before accepting. A matching fingerprint was not
transcribed into this repository from the screenshots.

The original main known_hosts file has not been documented as repaired.
Using a separate file is a scoped workaround, not a global repair, and a
plain alias command needs the per-host configuration above to retain it.

## Noninteractive SSH and command paths

The old Backfire shell did not find sysupgrade when invoked through SSH with
its short name, although the utility existed at /sbin/sysupgrade. The successful
backup used an explicit executable path and PATH for helper commands. See
the [backup procedure](05-linksys-openwrt-imagebuilder.md#configuration-backup-before-flashing).

This distinguishes a missing search path from a missing package. All backup
redirection was performed by the laptop shell, keeping the archive off the
router's limited RAM/filesystem.

## Remaining work

- Confirm the alias permanently points at 192.168.100.2 and uses the scoped trust file.
- Repair malformed entries in the main known_hosts file while preserving unrelated hosts.
- Record authorized-key setup on the new Linksys if it is later performed.
- Verify access and saved settings after a Linksys reboot.

Reference: [OpenSSH client configuration manual](https://man.openbsd.org/ssh_config).
