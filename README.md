<p align="center">
  <img src="docs/assets/logo.png" width="160" height="160" alt="MOTH OS logo">
</p>

# MOTH OS (飞蛾系统)

MOTH OS is a tiny, plain & old-hardware-friendly Linux distribution for 32-bit
and 64-bit PCs that still have a job to do. It continues the 12.x series
under a new name, look and control center.

Debian 12 "bookworm" · CLI first · optional deshell desktop · BIOS + UEFI/Secure Boot (amd64) · i386 + amd64

Read more at **[moth.nl0.net](https://moth.nl0.net/)**. If MOTH OS is useful to you, you can support development on [Ko-fi](https://ko-fi.com/jc592301).

![MOTH OS desktop](docs/assets/desktop.png)

## Download

Open the [latest release](https://github.com/qqqqr250/moth-os/releases/latest)
and download **one** file:

| Your PC | File |
|---|---|
| 64-bit PC (most PCs) | [`moth-13-amd64-desktop.iso`](https://github.com/qqqqr250/moth-os/releases/download/v13.0.9/moth-13-amd64-desktop.iso) |
| 64-bit PC as a TV / media center (amd64 only) | [`moth-13-amd64-tv.iso`](https://github.com/qqqqr250/moth-os/releases/download/v13.0.9/moth-13-amd64-tv.iso) |
| Old 32-bit PC | [`moth-13-i386-desktop.iso`](https://github.com/qqqqr250/moth-os/releases/download/v13.0.9/moth-13-i386-desktop.iso) |

All three are the same live system (console, installer and desktop); the TV
ISO additionally carries Kodi and the media-center stack for offline installs.

Write the ISO to a USB stick or CD-RW, boot it and log in as `user` / `live`
(autologin on tty1, passwordless `sudo`):

```sh
sha256sum -c SHA256SUMS-v13.0.9                   # optional: check the file
sudo dd if=moth-13-amd64-desktop.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

On the live system:

- Run `startx` for the desktop: Xorg, Openbox and the
  [deshell](https://github.com/qqqqr250/deshell) desktop environment (panel,
  launcher, desktop icons and menu, lock screen, notifications, tray, hotkeys,
  OSD, autostart and an XSETTINGS theme for GTK apps) in the MOTH night
  palette. It needs about 512 MB RAM — 1 GB is comfortable with Helium; the
  console is fine at 256 MB.
- `Super+Space` opens the launcher and right-clicking the desktop opens
  deshell's desktop menu. `Super+L` locks the screen (PAM password, also after
  idle and before suspend), `Super+Return` opens a terminal, `Super+E` files,
  `Super+D` shows the desktop and `Print` saves a screenshot to `~/Pictures`.
  The launcher has Terminal, htop, Midnight Commander, **Helium** (amd64) or
  **Firefox ESR** (i386), and **Install MOTH OS to disk**.
- Install to a disk from that launcher entry, or with `sudo install-to-disk`
  on the console. The installer can also fetch other desktops from Debian
  during installation (KDE Plasma, GNOME, Cinnamon, MATE, Budgie, UKUI, Xfce,
  LXQt, LXDE, Enlightenment, Sugar, Window Maker + GNUstep; plus the Yami
  Wayland shell and MOTH OS TV / Kodi on amd64). These choices need Internet
  access, except MOTH OS TV on the dedicated TV ISO, which is included and
  preselected there.
- On the **MOTH OS TV** ISO (amd64) the live system auto-starts Kodi 20 in
  fullscreen on tty1 with a MOTH splash. Exit Kodi to reach the Openbox +
  deshell desktop and a terminal; relaunch it from **MOTH TV (Kodi)** in the
  menu, the launcher, or `moth-tv-kodi`. The `moth-tv` metapackage includes
  IPTV Simple Client, the Adaptive/RTMP/FFmpegDirect inputstream addons,
  HDMI-CEC (`libcec6`, `cec-utils`), infrared remote support (`ir-keytable`,
  `lirc`, `lirc-x`, `evtest`) and controllers (`kodi-peripheral-joystick`,
  `joystick`). Android TV/DRM streaming apps are not part of it.
- A cheap **Dim / Low-Power** mode is one click away: the `dim` pill on the
  panel, `>dim` in the launcher, or `mothctl dim toggle` in a terminal.
- The launcher is also a **command palette**: type `>` for `>wifi`, `>ssh`,
  `>ssh 30m`, `>ram`, `>dim`, `>lamp`, `>cocoon`, `>status` and more.

![MOTH OS launcher and glow command palette](docs/assets/launcher.png)

### Other files in the release

You do not need these for a normal install. Every file is the same system,
with the `moth-*` update packages already installed:

| File | What it is |
|---|---|
| `moth-13-<arch>.img.zst` | Raw MBR/ext4 disk image with GRUB and the desktop included — `dd` it to a disk, no installer. The amd64 image also carries an EFI System Partition and boots on UEFI/Secure Boot. It autologins `user` on tty1 and starts the desktop; `Ctrl+Alt+F2` gives a console. |
| `moth-13-<arch>-rootfs.tar.zst` | Root filesystem tarball with the desktop included (for chroot or containers). |
| `SHA256SUMS-v13.0.9`, `MANIFEST.txt` | Checksums and sizes of the release files. |
| Legacy 12.x transitional repository package | In the v13.0.9 release assets (filename kept for compatibility); pulls in `moth-repo`, which switches apt to `/etc/apt/sources.list.d/moth.list` and `moth-keyring`. |

## What MOTH OS 13 adds

Version 13 keeps the 12.x base, installer, desktop and low-RAM tuning,
and evolves them into one coherent system:

- **Unified "moth" look and naming.** A low-glare night/charcoal palette with
  moon-white text and a fluorescent amber lamp accent, a new MOTH logo, and
  `MOTH // ...` prompts, MOTD, launcher and boot menu. Internal paths move to
  `/etc/moth`, `/usr/lib/moth` and `/usr/share/moth`; packages, commands,
  desktop entries, services and modules are `moth*`.
- **Dim / Low-Power mode.** The panel `dim` pill, `>dim` in the launcher or
  `mothctl dim on|off|toggle|status` flips a per-user flag
  (`~/.config/moth/dim`, `MOTH_DIM_FILE` overrides). It dims the panel and
  slows its background polling (the memory indicator reads `/proc` every 30 s
  instead of every 5 s). No root needed.
- **Glow command palette.** The launcher search doubles as a command palette;
  type `>` and commands take arguments: `>ssh 30m` opens tcp/22 for 30 minutes
  only, `>ssh off`, `>dim on`, `>cocoon init`, `>lamp --dry-run`.
- **Control center `mothctl`** (static Rust, amd64 + i386): the 12.x
  dashboard commands plus `cocoon [init]` (grow live persistence),
  `lamp [--dry-run]` (apply the home-LAN preset) and `dim`. `cocoon` and `lamp`
  are also installed as wrappers.
- **Keyring package and migration.** `moth-keyring` owns
  `/usr/share/keyrings/moth-archive-keyring.gpg`; `moth-repo` depends on it
  and installs `/etc/apt/sources.list.d/moth.list`. In-place `apt full-upgrade`
  upgrades migrate systems from the 12.x series; empty transitional packages
  keep the 12.x package names installable and depend on the new `moth-*`
  packages.
- **MOTH OS TV edition (amd64 only).** A dedicated `moth-13-amd64-tv.iso`
  live media-center image and a **MOTH OS TV (Kodi)** desktop choice in both
  installers. Kodi 20 starts automatically on tty1 inside the normal MOTH X11
  session (Openbox + deshell underneath) with a MOTH splash; exiting Kodi
  lands on that desktop with a terminal, and Kodi can be relaunched as
  `moth-tv-kodi` or from the **MOTH TV (Kodi)** menu entry. The `moth-tv`
  metapackage (amd64, based on `moth-base` + `moth-desktop`, no browser
  dependency) carries the same Kodi/IPTV/CEC/IR/controller stack. The TV ISO
  preinstalls it in the squashfs so TV installs work offline; normal amd64
  media install `moth-tv` from the MOTH OS repository plus Kodi from Debian
  when the TV choice is selected. The TV ISO is browser-free (links2/w3m
  remain as text browsers; `sudo apt install moth-browser` adds Helium), while
  normal amd64 images still ship Helium and do not contain the Kodi stack. The
  TV choice is hidden and rejected on i386.

## Persistence: `cocoon`

Add an ext4 partition labelled `persistence` holding a `persistence.conf`
with the line `/ union`. The default command line already contains
`persistence`, so changes under `/` survive reboots. On the live medium the
`mothctl` control center can prepare a USB stick or spare partition for you:

```sh
sudo mothctl cocoon                # or: sudo mothctl persist-setup
mothctl status                     # shows Persistence: active after reboot
```

`cocoon` is the friendly name for the same step (`mothctl cocoon init` and
`/usr/bin/cocoon` work too). It erases the chosen device, formats it ext4 as
`persistence`, writes `/persistence.conf` and asks you to reboot.
`--device /dev/sdX` selects one directly and `--dry-run` shows the plan
without touching anything.

## Ventoy

The ISO boots through [Ventoy](https://www.ventoy.net/) on BIOS machines
(tested with 1.1.18, "Boot in normal mode"). On amd64 the ISO also boots
directly on UEFI firmware with Secure Boot enabled (Microsoft-signed shim +
Debian-signed GRUB + signed Debian kernel); i386 is BIOS-only. Ventoy's
built-in `.dat` persistence is for casper-based distros and is ignored by
`live-boot`, so use the ext4 persistence partition above instead.

## UEFI and Secure Boot

The **amd64** edition boots on BIOS and on UEFI firmware, with Secure Boot
enabled or disabled; the **i386** edition stays BIOS-only (there is no
Microsoft-signed 32-bit shim).

- **Live ISO**: amd64 carries a FAT ESP with `EFI/BOOT/BOOTX64.EFI` (shim),
  `EFI/BOOT/grubx64.efi` and the GRUB menu under `EFI/debian/grub.cfg`, plus
  the usual isolinux BIOS path. Both `-cdrom` and a `dd`'ed USB stick boot on
  UEFI firmware; the GRUB menu mirrors the Live / failsafe / serial entries.
- **Installed systems**: the installer detects UEFI via `/sys/firmware/efi`
  and then partitions GPT with an EFI System Partition (512 MiB; with LUKS
  also a 512 MiB `/boot`) and installs shim + signed GRUB with Secure Boot
  enabled. On BIOS it keeps the MBR + `grub-pc` layout. The raw amd64 disk
  image has the same ESP layout.
- The chain is Debian's own signed boot files (`shim-signed`,
  `grub-efi-amd64-signed`, `linux-image-amd64`); nothing is self-signed.
  Out-of-tree kernel modules would need their key enrolled with `mokutil`.

## Build from source

The live-build configuration, hooks and scripts live in
[moth-os-build](https://github.com/qqqqr250/moth-os-build):

```sh
git clone https://github.com/qqqqr250/moth-os-build
cd moth-os-build
sudo ./scripts/build.sh i386            # or amd64, or amd64-tv
sudo ./scripts/make-disk-image.sh i386
sudo ./scripts/make-rootfs.sh i386
```

Artifacts are written to `out/` as `moth-13-<arch>-desktop.iso`,
`moth-13-amd64-tv.iso` (TV edition, ISO only), `moth-13-<arch>.img.zst` and
`moth-13-<arch>-rootfs.tar.zst`. The full
procedure is in the [website](https://moth.nl0.net/); boot and
persistence evidence for the 12.x series is in
[moth-verification](https://github.com/qqqqr250/moth-verification).

## Browser

On amd64 the default browser is [Helium](https://helium.computer/), a
Chromium-based browser bundled with the system. On i386 the default is Debian's
32-bit Firefox ESR: Helium publishes x86_64 and arm64 builds only, so it cannot
run on a 32-bit CPU. `xdg-open`, `x-www-browser`, `$BROWSER` and the launcher all
open the right browser, and links2/w3m remain installed for text-only or very
low-RAM machines.

## Updates

MOTH OS components (desktop, browser, installer, low-RAM tuning, `mothctl`)
are Debian packages served from the signed MOTH OS apt repository:

```
deb [signed-by=/usr/share/keyrings/moth-archive-keyring.gpg] https://moth.nl0.net/repo ./
```

Installed systems update in place — no reinstall for a new MOTH OS release:

```sh
sudo apt update && sudo apt full-upgrade
```

Debian security updates come from Debian's own repositories, as usual. The
repository URL is now `https://moth.nl0.net/repo`; the legacy
12.x mirror URL `https://qqqqr250.github.io/olddeb/repo` stays available for
existing apt sources. A system installed from a 12.x ISO that has not enabled
the repository yet can install the transitional repository package from the
release (it pulls in `moth-repo` and `moth-keyring`) and then enable it once:

```sh
sudo moth-enable-repo --install
```

The repository `Release` is signed, and `moth-keyring` installs the public
keyring at `/usr/share/keyrings/moth-archive-keyring.gpg`:

```
Archive signing key fingerprint:
DC18 1961 AEEF C176 D809  917A 54A9 58D0 051A 5060
```

The key identity and fingerprint are deliberately unchanged from the 12.x
series, so releases signed before and after the rename stay verifiable. The
key is also published at
<https://moth.nl0.net/repo/moth-archive-keyring.gpg> (ASCII armor:
`moth-archive-keyring.asc`); check an installed copy with
`gpg --show-keys --with-fingerprint /usr/share/keyrings/moth-archive-keyring.gpg`
and verify `InRelease` with
`gpgv --keyring /usr/share/keyrings/moth-archive-keyring.gpg InRelease`.

The current package set is **13.0.9**. An in-place upgrade from the 12.x
series (or an earlier 13.x release) with
`sudo apt update && sudo apt full-upgrade` migrates in place:

- Empty transitional packages keep the 12.x package names installable; they
  depend on `moth-base`, `moth-desktop`, `moth-browser`, `moth-repo` and
  `moth-base`.
- The new packages use `Breaks`/`Replaces` on the legacy package names below
  13.0.0.
- `moth-base`'s postinst copies the 12.x state (`firewall.allowed`, `desktop`,
  `installed`, legacy `firewall.nft`) to `/etc/moth`; existing `/etc/moth`
  files win.
- `moth-repo`'s postinst removes the old apt source list and archive keyring
  and uses `/etc/apt/sources.list.d/moth.list` with `moth-keyring`.
- The transitional packages can be removed after the upgrade.

New installs use the scenario packages: `moth-lamp` (the low-power CLI
scenario: `moth-base`), `moth-desk` (`moth-base` + `moth-desktop` +
`moth-browser`) and, for Kodi media centers on amd64, `moth-tv`
(`moth-base` + `moth-desktop` + the Kodi/IPTV/CEC/IR/controller stack; no
browser). Reinstalling is only needed when the base distribution changes (for
example Debian 12 → 13).

## Control center: `mothctl`

`mothctl` is a small static Rust binary (amd64 and i386, no runtime
dependencies) that gives the console a single control center:

```sh
mothctl                    # interactive dashboard (TUI on a terminal)
mothctl status [--json]    # architecture, memory/zram, firewall, persistence
mothctl mem top            # top memory processes; sudo mothctl mem drop frees page cache
mothctl firewall list      # default-deny base rules, persistent and temporary allows
sudo mothctl firewall allow ssh --temp 30m
sudo mothctl firewall allow http
sudo mothctl firewall deny ssh
mothctl ssh status         # or: sudo mothctl ssh on [--temp 30m] | off
sudo mothctl cocoon        # grow live persistence (alias: persist-setup, `cocoon init`)
sudo mothctl lamp          # apply the home-LAN preset (alias: `lan` preset)
mothctl dim toggle         # Dim / Low-Power mode (no root)
mothctl preset list
mothctl preset apply rescue|writer|lan --dry-run
```

The TUI shows the architecture (i386/amd64, SSE2), zram compression,
allowed firewall ports and the persistence mode. Up/Down or `j`/`k` select a
service, Enter toggles its persistent firewall allow, `d` drops page cache,
`s` toggles SSH, `r` refreshes and `p` starts the persistence setup. Read-only
views work without root; changes ask for it (`sudo` or `pkexec mothctl`).
`/usr/bin/cocoon` and `/usr/bin/lamp` are thin wrappers for
`mothctl cocoon` and `mothctl lamp`; `>cocoon` and `>lamp` work in the
launcher palette too.

### Hardware-revival presets

`/usr/share/moth/presets/*.conf` describes curated package sets, services
and firewall rules. `mothctl preset list` shows them, `mothctl preset info
<name>` explains the plan and `sudo mothctl preset apply <name> [--dry-run]`
installs it:

| Preset | For | Includes |
|---|---|---|
| `rescue` | failing disks and rescue work | smartmontools, testdisk, gddrescue, memtester, stress-ng, sleuthkit, cryptsetup, ntfs-3g, dosfstools, e2fsprogs, xfsprogs, btrfs-progs, exfatprogs, rsync |
| `writer` | minimal terminal, writing and retro development | wordgrinder, neovim/vim, tmux, mc, calcurse, newsboat, tig, git, gcc, make, gdb, python3, minicom, picocom, frotz |
| `lan` | home LAN node | Samba, CUPS, Avahi, rsync; enables `smbd`, `nmbd`, `avahi-daemon`, `cups`; allows `ssh`, `samba`, `cups`, `mdns` through the firewall |

`mothctl lamp` (or `>lamp`) is the shortcut for the `lan` preset.

### Desktop additions

- The deshell panel has a **memory-pressure indicator**: used RAM and the
  zram compression ratio, amber below 20% available and red below 10%
  (earlyoom acts at 5%). Click it for the breakdown, top memory processes and
  a **Free Page Cache** button.
- The **network indicator** shows the active Wi-Fi SSID, `Wired` or
  `OFFLINE`; click it for the NetworkManager device summary, **Network
  settings** and **Wi-Fi setup (nmtui)**. NetworkManager handles scanning,
  saved networks, DHCP and DNS.
- **Sound** is handled by PulseAudio + ALSA (`pactl`, `alsamixer`,
  `pavucontrol`); the panel has a volume indicator, media keys work with an
  OSD, and `moth-audio-init.service` unmutes the common mixer controls on first
  boot. Intel SOF/SST firmware is included for modern laptop codecs.
- The **`dim` pill** next to it toggles Dim / Low-Power mode, as does `>dim`
  or `mothctl dim toggle`. The flag is per user and shared by the panel,
  palette and command; the panel and memory indicator poll less often while
  it is on.
- The deshell launcher (`Super+Space`) is also the **glow command palette**:
  type `>` and then `wifi`, `ssh [30m|off|status]`, `ram`, `status`,
  `firewall`, `persist`, `cocoon [init]`, `lamp [--dry-run]`,
  `dim [on|off|toggle|status]` or `presets`.
- When there is no default route the launcher switches to **offline mode**:
  online entries (MOTH Store, browsers) are hidden and local tools — MOTH OS
  Manual, Links2 and w3m starting on that manual — come first. On a weak
  Wi-Fi link they are prioritised rather than hidden.
- The console prompt (login shells, `xterm -ls`) and MOTD use a restrained
  retro `MOTH // 13` / `MOTH OS // 13` style. Appearance settings now use the
  same night palette and gain the `dim` panel module once
  (`modules_version = 3`).
- Settings, Store and Installer keep their roles under the MOTH name:
  `moth-settings`, `moth-store` and `moth-installer` (launcher: **MOTH OS
  Settings**, **MOTH Store**, **Install MOTH OS to disk**).

## Firewall

Inbound connections are denied by default. `moth-base` ships
`/etc/moth/firewall.nft` and enables `moth-firewall.service`, an nftables
ruleset loaded at boot:

- allowed: loopback, replies to outgoing connections, ICMP/ping, DHCP client
  replies
- denied: every other new inbound connection, including SSH on port 22
- outbound: unrestricted

SSH is installed but off, and it stays unreachable even after
`sudo systemctl start ssh`. Allow services through the firewall with
`mothctl`:

```sh
sudo mothctl firewall allow ssh            # persistent (also: http, https, dns,
                                           # mdns, samba, cups, rsync, vnc, rdp)
sudo mothctl firewall allow ssh --temp 30m # temporary; expires on its own
mothctl firewall list                      # persistent and temporary rules
sudo mothctl firewall deny ssh
sudo mothctl ssh on                        # shortest path: allow tcp/22 + start sshd
```

Persistent allows are stored in `/etc/moth/firewall.allowed`, temporary ones
in `/run/moth-firewall.temp`; `moth-firewall.service` applies the base file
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
  usable; networking through `NetworkManager` (`nmtui`, `nmcli`, or Settings → Network).
- Inbound connections are denied by default (`moth-firewall`); SSH is
  installed but closed until explicitly allowed.
- Installed raw images autologin `user` on tty1 and start the desktop;
  `Ctrl+Alt+F2` gives a console and `sudo` still asks for the password. The
  live ISO stays CLI-first, and the installer asks whether to enable this.
- Debian 12 is the last bootable 32-bit Debian; LTS support ends June 2028.
- Verification logs and screenshots for the 12.x series remain at
  [moth-verification](https://github.com/qqqqr250/moth-verification). For
  MOTH OS 13.0.9 the full build passes its image checks (including
  NetworkManager, nmcli/nmtui, Wi-Fi/NIC firmware, PulseAudio/ALSA tools and
  Intel SOF firmware inside the squashfs), the amd64 UEFI and Secure Boot
  boots reach the login prompt, the TV ISO checks and UEFI boot pass, the QEMU
  live-Internet smoke test gets DHCP, DNS and HTTP to deb.debian.org through
  NetworkManager, and the signed 13.0.9 apt repository is published at
  https://moth.nl0.net/repo. Full QEMU verification on 13.0.9 passed for the
  i386 console ISO, the Yami Wayland desktop on amd64, the TV edition (live
  Kodi auto-start, exit to Openbox + deshell, relaunch, offline TV install and
  installed Kodi auto-start), and an in-place 12.5.0 -> 13.0.9
  `sudo apt update && sudo apt full-upgrade` with state, custom firewall and
  branding migration across reboot.

## License

MOTH OS is released under the [MIT License](https://opensource.org/licenses/MIT).
