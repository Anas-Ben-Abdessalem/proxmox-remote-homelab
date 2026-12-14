# Linksys WRT54GL: OpenWrt Build, Flash and Lab Management

Updated **14 December 2026**. The operator confirmed successful boot of the
custom OpenWrt 19.07.10 image, root password setup, and SSH access at
**192.168.100.2** after the lab configuration procedure.

## Current result and limits

| Item | Confirmed result |
|---|---|
| Hardware | Linksys WRT54GL v1.1; nominal 4 MiB flash, 16 MiB RAM |
| Running release | OpenWrt 19.07.10, r11427-9ce6aa9d8d |
| Target / architecture | brcm47xx/legacy / mipsel_mips32 |
| Management | Wired SSH; root password set |
| Lab management address | 192.168.100.2, operator-confirmed access |
| Wireless and web interface | Omitted from this image: no WLAN support or LuCI |
| Lab gateway | Raspberry Pi at 192.168.100.1; the Linksys does not replace it |

OpenWrt 19.07 is end of life. This is a legacy hardware experiment, not a
current supported router platform. First boot and management access work;
long-term stability, settings persistence after reboot, and an independent
outside-the-lab access test remain unverified.

## Original firmware and upgrade constraints

The installed firmware before the change was **OpenWrt Backfire 10.03.1**,
not DD-WRT. Router-side captures established:

| MTD device | Name | Hexadecimal size |
|---|---|---|
| mtd0 | cfe | 00040000 |
| mtd1 | linux | 003b0000 |
| mtd2 | rootfs | 001b2c00 |
| mtd3 | nvram | 00010000 |
| mtd4 | rootfs_data | 00180000 |

The erase size was 00010000. The linux partition is **3,866,624 bytes**.
rootfs/rootfs_data are subregions, not additional independent flash capacity.
CFE and NVRAM are not the firmware installation target.

The original RAM capture showed 14,316 KiB total, 12,248 used, 2,068 free,
1,532 buffers, and no swap. An earlier capture from the Docker container
showed the laptop's BIOS partition and RAM; it was correctly excluded from
router sizing.

Backfire's sysupgrade supported `-b` configuration backup and `-n` discard-old-
configuration behavior, but its help did not include a test-only `-T` option.
Its `/lib/upgrade/platform.sh` selected `PART_NAME=linux` and accepted only
magic word 4844, asking for TRX images. This distinction mattered: a running-
firmware upgrade would need raw TRX; the bootloader route used the Linksys BIN.
The final installation used bootloader TFTP, not SSH sysupgrade.

## Configuration backup before flashing

The archive was saved on the **Ubuntu laptop** and the operator confirmed
that listing it showed the configuration files successfully:

```sh
ssh linksys-lab 'PATH=/usr/sbin:/usr/bin:/sbin:/bin /sbin/sysupgrade -b -' > ~/wrt54gl-backfire-2026-12-14.tar.gz
chmod 600 ~/wrt54gl-backfire-2026-12-14.tar.gz
tar -tzf ~/wrt54gl-backfire-2026-12-14.tar.gz
```

- `ssh linksys-lab` uses the laptop's existing router alias. The quoted command
  runs on the router. Its explicit PATH makes system helpers discoverable;
  `/sbin/sysupgrade` avoids a noninteractive shell's missing `/sbin` lookup.
- `-b -` creates a configuration archive on standard output. The laptop-side
  `>` writes that output into the local archive, rather than filling router RAM.
- `chmod 600` allows only the file owner to read/write the archive.
- `tar -tzf` lists (`-t`) a gzip archive (`-z`) from the named file (`-f`), without
  extracting it. This confirmed readability, not a tested full restoration.

The initial attempt without `/sbin/sysupgrade` failed with `sysupgrade: not
found`; a file created by that failed redirection was not accepted as a backup.
The valid archive remains on the laptop and is not included in this repository.
The old configuration was not bulk-restored onto 19.07.

## ImageBuilder environment

The laptop working directory was `~/Labs/wrt54gl-imagebuilder`, mounted as
`/work` in an Ubuntu 20.04 Docker container. The successful builder directory
was `/work/openwrt-imagebuilder-19.07.10-brcm47xx-legacy.Linux-x86_64`.
Mounting the directory kept generated artifacts outside the container lifecycle.

An earlier 18.06.9 attempt failed; it is not the installed build. The matching
ImageBuilder came from the official 19.07.10 brcm47xx/legacy archive. Download
and verify the archive against the official checksum list before reproducing it.
The complete stock Linksys images considered were too large for this exercise;
a smaller file for a different Linksys model was not substituted.

Dependencies installed **inside the build container** were:

```sh
apt-get update
apt-get install -y build-essential gawk gettext git wget ca-certificates unzip xz-utils bzip2 file rsync perl patch python2 python3 libncurses5 libncurses-dev libssl1.1 zlib1g-dev
```

`apt-get update` refreshes package indexes. `apt-get install -y` installs the
listed packages and accepts package-manager prompts. build-essential provides
compiler/build tools; gawk, gettext, Perl, patch and Python support build
scripts. Git/wget/CA certificates support downloads. Archive utilities unpack
inputs, file identifies formats, and rsync copies files. ncurses, OpenSSL and
zlib packages provide required libraries/headers. Python 2 served old checks;
Python 3 was needed for 19.07 image metadata generation.

Old HTTP package-feed URLs failed with wget return code 8 and missing-package
errors, including a libgcc dependency failure. The archive-host correction was:

```sh
sed -i.bak 's|http://downloads\.openwrt\.org/|https://archive.openwrt.org/|g' repositories.conf
cat repositories.conf
make package_reload
```

Run these from the extracted ImageBuilder directory. `sed -i.bak` edits the
file while retaining a .bak copy; its substitution changes the host/protocol
and preserves release/architecture paths. Escaped dots match literal dots;
`g` replaces all matches on each line. `cat` displays the result; retain the
local `file:packages` entry. `make package_reload` refreshes package indexes.
No signature verification bypass was part of the recorded solution.

## Reduced image recipe

The successful build command, **inside the 19.07.10 ImageBuilder**, was:

```sh
set -o pipefail
make image PROFILE="linksys-wrt54g" \
  PACKAGES="dropbear -kmod-b43 -kmod-b43legacy -wpad-basic -wpad-mini -iw -iwinfo -luci -luci-ssl -ppp -ppp-mod-pppoe -odhcp6c -odhcpd-ipv6only -ip6tables -kmod-ip6tables -kmod-ipt-offload" \
  V=s 2>&1 | tee build.log
```

- `set -o pipefail` makes the pipeline report a build failure even if tee succeeds.
- `make image` assembles an image; PROFILE selects the WRT54G-family profile.
- PACKAGES adds names without a minus and removes names prefixed with a minus.
  This kept Dropbear SSH while removing Broadcom WLAN drivers, wireless utilities,
  LuCI, PPP and the listed IPv6 components. Basic IPv4 services remained.
- `V=s` requests verbose output. `2>&1` combines error and normal output; the
  pipe sends it to tee, which displays it and saves build.log. Backslashes
  continue a single command across lines.

The build reached `Calculating checksums...` and returned to the prompt.
The resulting filename was
`openwrt-19.07.10-brcm47xx-legacy-linksys-wrt54g-squashfs.bin`.
The recipe embedded no personal SSH key or lab address; credentials and lab
settings were configured after boot.

## Image size and TRX validation

From the build directory:

```sh
stat -c '%n: %s bytes' bin/targets/brcm47xx/legacy/*wrt54g-squashfs.bin
sha256sum bin/targets/brcm47xx/legacy/*wrt54g-squashfs.bin
```

`stat -c` sets the output format: %n is the name and %s the byte count.
The wildcard selects the WRT54G filename, not similarly named WRT54G3G/GS files.
`sha256sum` computes an identifying hash; the wrapped BIN hash was requested
but its output was not captured. The raw TRX hash below was captured.

| Artifact | Size | Recorded validation |
|---|---|---|
| Linksys-wrapped BIN | 2,887,712 bytes | 978,912 bytes below the linux partition size |
| Raw TRX | 2,887,680 bytes | 978,944 bytes below that partition; header, length and CRC passed |

The validation script checked the W54G wrapper, found HDR0 at byte 32, removed
those 32 wrapper bytes, read the little-endian declared length and stored CRC,
and required length to be at least 28, within the file, and at most 0x003b0000.
It verified `(zlib.crc32(trx[12:length]) ^ 0xffffffff)` against the stored CRC
before writing `/work/wrt54gl-19.07.10.trx`.

Raw TRX SHA-256:

```text
1725247e7e10b51f1c3956ef325438dbf4850c103f42a24119c3954f80897d79
```

Only renaming BIN to TRX would not perform the conversion. Size and CRC checks
established file suitability checks, not guaranteed runtime stability.

## Why the flash route changed to TFTP

On the old router, these nonessential services were stopped:

```sh
/etc/init.d/uhttpd stop
/etc/init.d/dnsmasq stop
wifi down
free
```

The first command stops the old web server. The second stops DNS/DHCP.
`wifi down` disables the wireless interfaces. `free` reports RAM usage.
The resulting capture showed 1,860 KiB free and 1,532 KiB buffers: 3,392 KiB
combined. The raw TRX alone was 2,820 KiB, leaving too little conservative
headroom for staging and running the updater in router RAM. The procedure
therefore switched to bootloader TFTP rather than forcing a low-memory flash.

## Bootloader TFTP procedure and observed transfer

The boot-wait settings supplied while old SSH still worked were:

```sh
nvram set boot_wait=on
nvram set wait_time=10
nvram commit
nvram get boot_wait
nvram get wait_time
```

`nvram set` changes the named bootloader setting; boot_wait enables the recovery
window and wait_time requests ten seconds. `nvram commit` saves the values.
The get commands read them back. Their read-back was not captured, although
TFTP subsequently accepted the image. No CFE binary or NVRAM partition image
was flashed.

The laptop connected directly to a numbered Linksys LAN port, isolated from
the lab switch. The laptop Ethernet address was 192.168.1.2/24, with gateway
and DNS blank for that recovery link. CFE used **192.168.1.1**, not 198.162.1.1.
A TTL=100 response was the documented bootloader-window indicator, not proof
that the new Linux image had booted.

The wrapped image was copied to the laptop working directory as
`wrt54gl-19.07.10.bin`. From that directory, the laptop client was opened with:

```sh
tftp -v 192.168.1.1
```

`tftp` opens the client to the bootloader's TFTP server, normally UDP 69.
`-v` requests verbose transfer reporting. At the **tftp prompt**, the commands
were:

```text
binary
rexmt 1
timeout 60
status
put wrt54gl-19.07.10.bin
```

binary selects octet transfer without text conversion. rexmt sets a one-second
retry interval; timeout sets the overall transfer timeout to sixty seconds.
status displays client settings. put uploads the wrapped BIN to the bootloader.
The transfer was timed to the boot window after disconnecting/reconnecting the
router's DC power. Power was left connected during programming and reboot.

Observed attempts:

- An initial netascii transfer was rejected with error 4 and a downgrade message.
  The message alone did not establish its complete cause.
- After binary/octet mode was selected, one transfer timed out.
- The next transfer reported **2,887,712 bytes sent in 13.9 seconds**, exactly
  matching the wrapped BIN size.

The operator was told to leave power untouched for at least five minutes.
Transfer success was followed by actual SSH/release checks before installation
was called successful. No further flash command is needed for this milestone.

## First boot and memory/storage captures

SSH at the initial 192.168.1.1 address worked. A changed host key plus malformed
old known_hosts required a separate per-router trust file; see the
[SSH administration guide](07-ubuntu-ssh-administration.md).

These commands were run **in the new router's SSH session**:

```sh
cat /etc/openwrt_release
free
passwd
df -h /overlay
uci show network
```

`cat` displayed the release identification; free reported RAM. passwd changed
root's password, with no characters displayed during entry. df displayed the
writable overlay's space usage; -h selected readable units. uci show network
read the network configuration without changing it.

The release output reported 19.07.10, revision r11427-9ce6aa9d8d, target
brcm47xx/legacy and architecture mipsel_mips32. Password setup returned
`passwd: password for root changed by root`.

| Runtime memory, KiB | Total | Used | Free | Shared | Buff/cache | Available | Swap |
|---|---|---|---|---|---|---|---|
| First 19.07.10 capture | 11,932 | 6,300 | 1,636 | 92 | 3,996 | 3,048 | 0 |

Available memory includes reclaimable cache; this idle snapshot does not prove
that additional packages will fit. The writable overlay on /dev/mtdblock5 was
1.2 MiB total, 216 KiB used, 1,000 KiB available, and 18% used.

The initial LAN was a static bridge over eth0.1 at 192.168.1.1/24.
Switch VLAN 1 contained ports `0 1 2 3 5t`; VLAN 2 contained `4 5t`, with WAN
on eth0.2. The software port numbers were not relabelled as physical jacks
without a separate mapping test.

## Return to the lab subnet

The following recipe was supplied in the **router SSH session**:

```sh
uci set dhcp.lan.ignore='1'
uci commit dhcp
uci set network.lan.ipaddr='192.168.100.2'
uci set network.lan.netmask='255.255.255.0'
uci set network.lan.gateway='192.168.100.1'
uci set network.lan.dns='1.1.1.1'
uci commit network
uci show network.lan
uci show dhcp.lan
```

uci set stages a configuration value. dhcp.lan.ignore disables the LAN DHCP
server, so the Linksys does not assign addresses to existing lab devices.
ipaddr assigns its management address; netmask places it on 192.168.100.0/24.
gateway selects the Raspberry Pi for off-subnet traffic; dns selects 1.1.1.1.
Each uci commit saves its named configuration. The show commands read back
settings, allowing the gateway to be checked before applying the address change.

The application commands were:

```sh
/etc/init.d/dnsmasq restart
/etc/init.d/network reload
```

The first restarts DNS/DHCP with the new setting; the second applies interface
changes. Moving the router address disconnects the old SSH session. The
prescribed cabling uses a numbered LAN port to the lab switch and leaves WAN
unused. Ubuntu Tailscale route acceptance was to be restored after recovery,
as described in the [Pi guide](04-raspberry-pi-gateway-and-tailscale.md).

The new connection command on the **Ubuntu laptop** was:

```sh
ssh -o UserKnownHostsFile="$HOME/.ssh/known_hosts_linksys_lab" root@192.168.100.2
```

ssh opens a session as root. -o sets a client option; UserKnownHostsFile selects
the separate router trust database, with $HOME expanded to the laptop home
directory. A new address can produce a new trust prompt; compare the host
fingerprint with the trusted post-flash session rather than bypassing checking.

After these instructions, the operator explicitly confirmed successful access.
This establishes SSH reachability at 192.168.100.2. Final LAN/DHCP read-back,
Internet/DNS tests, and an outside-the-lab Tailscale-only test were not shown.

## Troubleshooting and lessons recorded

| Symptom | Resolution or interpretation |
|---|---|
| ncurses prerequisite failed | Install libncurses-dev inside the build container |
| Old package feeds failed; libgcc unavailable | Use matching archived release/architecture feeds and refresh indexes |
| Python 3 metadata error 127 | Install Python 3 and rebuild |
| Build log ended with Interrupt | The build had been interrupted; rerun with tee for live progress |
| maxlen/NVRAM warning | A packaging-tool maximum warning; compare full image bytes to actual partitions rather than assuming it measured an overwrite |
| Other ASUS/Netgear wrapper output appeared | Identify the exact Linksys filename; another wrapper line is not the selected router image |
| SquashFS reported approximately 1.18 MiB | That excludes other image components; use the complete BIN/TRX size |
| sysupgrade not found over noninteractive SSH | Use the explicit /sbin path and a full PATH for helpers |
| Host key changed after clean flash | Use a separate verified trust record; preserve other lab host keys |

## Pending checks and follow-up

- Capture the exact installed package manifest and wrapped BIN SHA-256.
- Read back final network and DHCP settings; verify gateway and DNS access.
- Verify root password and network settings survive a router reboot.
- Test remote SSH from outside the lab using the Pi/Tailscale path alone.
- Keep WLAN/LuCI additions as a separate build experiment; they are absent today.
- The external command-generator dashboard is planned, not implemented.

## References and recovery material

- [Official 19.07.10 target archive](https://archive.openwrt.org/releases/19.07.10/targets/brcm47xx/legacy/)
- [OpenWrt 19.07 release status](https://openwrt.org/releases/19.07/start)
- [19.07.10 ImageBuilder Makefile](https://github.com/openwrt/openwrt/blob/v19.07.10/target/imagebuilder/files/Makefile)
- [WRT54G image definition](https://github.com/openwrt/openwrt/blob/v19.07.10/target/linux/brcm47xx/image/Makefile)
- [TRX tool implementation](https://github.com/openwrt/openwrt/blob/v19.07.10/tools/firmware-utils/src/trx.c)
- [WRT54GL boot-wait/TFTP firsthand procedure](https://www.florentflament.com/blog/openwrt-on-linksys-wrt54gl.html)
- [tftp-hpa command reference](https://dyn.manpages.debian.org/trixie/tftp-hpa/tftp.1.en.html)

The archived Backfire recovery candidate is
[openwrt-wrt54g-squashfs.bin](https://archive.openwrt.org/backfire/10.03.1/brcm-2.4/openwrt-wrt54g-squashfs.bin),
with published MD5 1bd7980df25a27e1687ad2781a16bb73. It was identified as a
recovery resource; a rollback transfer and restore were not tested. Preserve
the bootloader and model-specific image format when planning recovery.
