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
`persistence`, so changes under `/` survive reboots.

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
Debian packages served from the OldDeb apt repository:

```
deb [trusted=yes] https://qqqqr250.github.io/olddeb/repo ./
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

The repository is unsigned and served over HTTPS; apt trusts it explicitly.
Reinstalling is only needed when the base distribution changes (for example
Debian 12 → 13).

The current package set is **12.4.1**, which adds the firewall below plus the
installer-entry and browser-icon fixes. Systems still on 12.3 or 12.4 pick it
up with the same `sudo apt update && sudo apt upgrade` and a reboot (or
`sudo systemctl start olddeb-firewall`). Boot-to-desktop applies to new
installs and the raw images; existing systems keep their login setting (the
release notes show how to opt in).

## Firewall

Inbound connections are denied by default. `olddeb-base` ships
`/etc/olddeb/firewall.nft` and enables `olddeb-firewall.service`, an nftables
ruleset loaded at boot:

- allowed: loopback, replies to outgoing connections, ICMP/ping, DHCP client
  replies
- denied: every other new inbound connection, including SSH on port 22
- outbound: unrestricted

SSH is installed but off, and it stays unreachable even after
`sudo systemctl start ssh`. To allow it, uncomment `tcp dport 22 accept` in
`/etc/olddeb/firewall.nft` and reload:

```sh
sudo systemctl reload olddeb-firewall
```

The unit is enabled during installation but never started by the package
scripts, so upgrading over SSH cannot cut the session. It takes effect at the
next boot.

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
