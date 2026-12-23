# OldDeb

OldDeb is a tiny, plain & old-hardware-friendly Linux distribution for 32-bit
and 64-bit PCs that still have a job to do.

Debian 12 "bookworm" · CLI first · optional deshell desktop · BIOS · i386 + amd64

Read more at **[qqqqr250.github.io/olddeb](https://qqqqr250.github.io/olddeb)**.

![OldDeb desktop](docs/assets/desktop.png)

## Download

Open the [latest release](https://github.com/qqqqr250/olddeb/releases/latest)
and download **one** file:

| Your PC | File | Size |
|---|---|---|
| 64-bit PC (most PCs) | [`olddeb-12-amd64-desktop.iso`](https://github.com/qqqqr250/olddeb/releases/download/v12.5.0/olddeb-12-amd64-desktop.iso) | 938 MB |
| Old 32-bit PC | [`olddeb-12-i386-desktop.iso`](https://github.com/qqqqr250/olddeb/releases/download/v12.5.0/olddeb-12-i386-desktop.iso) | 846 MB |

Both are the same live system: console, installer and desktop.

Write the ISO to a USB stick or CD-RW, boot it and log in as `user` / `live`
(autologin on tty1, passwordless `sudo`):

```sh
sha256sum -c SHA256SUMS-v12.5.0                    # optional: check the file
sudo dd if=olddeb-12-amd64-desktop.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

On the live system:

- Run `startx` for the desktop: Xorg, Openbox and the
  [deshell](https://github.com/qqqqr250/deshell) shell (panel, launcher,
  notifications, tray). It needs about 512 MB RAM — 1 GB is comfortable with
  Helium; the console is fine at 256 MB.
- `Super+Space` opens the launcher and right-clicking the desktop opens the
  Openbox menu. The launcher has Terminal, htop, Midnight Commander,
  **Helium** (amd64) or **Firefox ESR** (i386), and **Install OldDeb to disk**.
- Install to a disk from that launcher entry, or with `sudo install-to-disk`
  on the console.

![OldDeb launcher](docs/assets/launcher.png)

### Other files in the release

You do not need these for a normal install. Every file is the same system,
with the `olddeb-*` update packages already installed:

| File | What it is |
|---|---|
| `olddeb-12-<arch>.img.zst` | Raw MBR/ext4 disk image with GRUB and the desktop included — `dd` it to a disk, no installer. It autologins `user` on tty1 and starts the desktop; `Ctrl+Alt+F2` gives a console. |
| `olddeb-12-<arch>-rootfs.tar.zst` | Root filesystem tarball with the desktop included (for chroot or containers). |
| `SHA256SUMS-v12.5.0`, `MANIFEST.txt` | Checksums and sizes of the release files. |
| `olddeb-repo_12.4.1_all.deb` | One-time apt repository setup for systems installed from v12.2 or older. |

## Persistence

Add an ext4 partition labelled `persistence` holding a `persistence.conf`
with the line `/ union`. The default command line already contains
`persistence`, so changes under `/` survive reboots. On the live medium the
`olddeb` control center can prepare a USB stick or spare partition for you:

```sh
sudo olddeb persist-setup          # pick a device interactively
olddeb status                      # shows Persistence: active after reboot
```

It erases the chosen device, formats it ext4 as `persistence`, writes
`/persistence.conf` and asks you to reboot. `--device /dev/sdX` selects one
directly and `--dry-run` shows the plan without touching anything.

## Ventoy

The ISO boots through [Ventoy](https://www.ventoy.net/) on BIOS machines
(tested with 1.1.18, "Boot in normal mode"). UEFI and Secure Boot are not
supported: the ISO is BIOS-only by design. Ventoy's built-in `.dat`
persistence is for casper-based distros and is ignored by `live-boot`, so use
the ext4 persistence partition above instead.

## Build from source

The live-build configuration, hooks and scripts live in
[olddeb-build](https://github.com/qqqqr250/olddeb-build):

```sh
git clone https://github.com/qqqqr250/olddeb-build
cd olddeb-build
sudo ./scripts/build.sh i386            # or amd64
sudo ./scripts/make-disk-image.sh i386
sudo ./scripts/make-rootfs.sh i386
```

Artifacts are written to `out/`. The full procedure is in the
[website](https://qqqqr250.github.io/olddeb); boot and persistence evidence is
in [olddeb-verification](https://github.com/qqqqr250/olddeb-verification).

## Browser

On amd64 the default browser is [Helium](https://helium.computer/), a
Chromium-based browser bundled with the system. On i386 the default is Debian's
32-bit Firefox ESR: Helium publishes x86_64 and arm64 builds only, so it cannot
run on a 32-bit CPU. `xdg-open`, `x-www-browser`, `$BROWSER` and the launcher all
open the right browser, and links2/w3m remain installed for text-only or very
low-RAM machines.

## Updates

OldDeb's own components (desktop, browser, installer, low-RAM tuning) are
Debian packages served from the signed OldDeb apt repository:

```
deb [signed-by=/usr/share/keyrings/olddeb-archive-keyring.gpg] https://qqqqr250.github.io/olddeb/repo ./
```

Installed systems update in place — no reinstall for a new OldDeb release:

```sh
sudo apt update && sudo apt upgrade
```

Debian security updates come from Debian's own repositories, as usual. If you
installed v12.2 or earlier, enable the OldDeb repository once:

```sh
curl -fLO https://github.com/qqqqr250/olddeb/releases/download/v12.3/olddeb-repo_12.3_all.deb
sudo apt install ./olddeb-repo_12.3_all.deb
sudo olddeb-enable-repo --install
```

The repository `Release` is signed, and `olddeb-repo` installs the public
keyring at `/usr/share/keyrings/olddeb-archive-keyring.gpg`:

```
OldDeb Archive Signing Key <olddeb@users.noreply.github.com>
Fingerprint: DC18 1961 AEEF C176 D809  917A 54A9 58D0 051A 5060
```

`olddeb-enable-repo` rewrites `/etc/apt/sources.list.d/olddeb.list` to the
`signed-by=` form above. The key is also published at
<https://qqqqr250.github.io/olddeb/repo/olddeb-archive-keyring.gpg>; check an
installed copy with
`gpg --show-keys --with-fingerprint /usr/share/keyrings/olddeb-archive-keyring.gpg`.
Reinstalling is only needed when the base distribution changes (for example
Debian 12 → 13).

The current package set is **12.5.0**: it carries the graphical installer,
the `olddeb` control center, hardware-revival presets, the signed repository
keyring and the desktop additions below. Systems on older package versions
pick them up with the same `sudo apt update && sudo apt upgrade` and a reboot.

## Control center: `olddeb`

`olddeb` is a small static binary (amd64 and i386, no runtime dependencies)
that gives the console a single control center:

```sh
olddeb                    # interactive dashboard (TUI on a terminal)
olddeb status [--json]    # architecture, memory/zram, firewall, persistence
olddeb mem top            # top memory processes; sudo olddeb mem drop frees page cache
olddeb firewall list      # default-deny base rules, persistent and temporary allows
sudo olddeb firewall allow ssh --temp 30m
sudo olddeb firewall allow http
sudo olddeb firewall deny ssh
olddeb ssh status         # or: sudo olddeb ssh on | off
sudo olddeb persist-setup
olddeb preset list
```

The TUI shows the architecture (i386/amd64, SSE2), zram compression,
allowed firewall ports and the persistence mode. Up/Down or `j`/`k` select a
service, Enter toggles its persistent firewall allow, `d` drops page cache,
`s` toggles SSH, `r` refreshes and `p` starts `persist-setup`. Read-only
views work without root; changes ask for it (`sudo` or `pkexec olddeb`).

### Hardware-revival presets

`/usr/share/olddeb/presets/*.conf` describes curated package sets, services
and firewall rules. `olddeb preset list` shows them, `olddeb preset info
<name>` explains the plan and `sudo olddeb preset apply <name> [--dry-run]`
installs it:

| Preset | For | Includes |
|---|---|---|
| `rescue` | failing disks and rescue work | smartmontools, testdisk, gddrescue, memtester, stress-ng, sleuthkit, cryptsetup, ntfs-3g, dosfstools, e2fsprogs, xfsprogs, btrfs-progs, exfatprogs, rsync |
| `writer` | minimal terminal, writing and retro development | wordgrinder, neovim/vim, tmux, mc, calcurse, newsboat, tig, git, gcc, make, gdb, python3, minicom, picocom, frotz |
| `lan` | home LAN node | Samba, CUPS, Avahi, rsync; enables `smbd`, `nmbd`, `avahi-daemon`, `cups`; allows `ssh`, `samba`, `cups`, `mdns` through the firewall |

### Desktop additions

- The deshell panel has a **memory-pressure indicator**: used RAM and the
  zram compression ratio, amber below 20% available and red below 10%
  (earlyoom acts at 5%). Click it for the breakdown, top memory processes and
  a **Free Page Cache** button.
- The deshell launcher (`Super+Space`) is also a command palette: type
  `>wifi`, `>ssh`, `>ram`, `>status`, `>firewall`, `>persist` or `>presets`.
- When there is no default route the launcher switches to **offline mode**:
  online entries (app store, browsers) are hidden and local tools — OldDeb
  Manual, Links2 and w3m starting on that manual — come first. On a weak
  Wi-Fi link they are prioritised rather than hidden.
- The console prompt (login shells, `xterm -ls`) and MOTD use a restrained
  retro `OLDEB // 12` style.

## Firewall

Inbound connections are denied by default. `olddeb-base` ships
`/etc/olddeb/firewall.nft` and enables `olddeb-firewall.service`, an nftables
ruleset loaded at boot:

- allowed: loopback, replies to outgoing connections, ICMP/ping, DHCP client
  replies
- denied: every other new inbound connection, including SSH on port 22
- outbound: unrestricted

SSH is installed but off, and it stays unreachable even after
`sudo systemctl start ssh`. Allow services through the firewall with the
`olddeb` tool:

```sh
sudo olddeb firewall allow ssh            # persistent (also: http, https, dns,
                                          # mdns, samba, cups, rsync, vnc, rdp)
sudo olddeb firewall allow ssh --temp 30m # temporary; expires on its own
sudo olddeb firewall list                 # persistent and temporary rules
sudo olddeb firewall deny ssh
sudo olddeb ssh on                        # shortest path: allow tcp/22 + start sshd
```

Persistent allows are stored in `/etc/olddeb/firewall.allowed`, temporary ones
in `/run/olddeb-firewall.temp`; `olddeb-firewall.service` applies the base file
and all allowed rules in one `nft` transaction. Raw ports work too (`22`,
`tcp/8080`, `udp/5353`). The unit is enabled during installation but never
started by the package scripts, so upgrading over SSH cannot cut the session.
It takes effect at the next boot.

## Notes

- i686-class CPU minimum (no 486/Pentium I); 256 MB RAM boots, 512 MB is
  comfortable. The desktop needs the upper end of that. Firefox ESR on i386
  needs SSE2 (Pentium 4 / Athlon 64 era or newer); links2 and w3m remain for
  older CPUs.
- zram (50 %, zstd), earlyoom and volatile journald keep low-RAM machines
  usable; networking through `dhcpcd`.
- Inbound connections are denied by default (`olddeb-firewall`); SSH is
  installed but closed until explicitly allowed.
- Installed raw images autologin `user` on tty1 and start the desktop;
  `Ctrl+Alt+F2` gives a console and `sudo` still asks for the password. The
  live ISO stays CLI-first, and the installer asks whether to enable this.
- Debian 12 is the last bootable 32-bit Debian; LTS support ends June 2028.

## License

OldDeb is released under the [MIT License](https://opensource.org/licenses/MIT).
