# Zenith OS — Custom Debian-based Linux Distro

A `live-build` project that produces a bootable, installable `.iso` for
**Zenith OS**: Debian 12 (bookworm) + XFCE desktop + your dev stack
(Python, Node, Docker, Java) preinstalled, custom branding, and a
themed shell prompt.

## What you get after building
- A hybrid ISO you can boot in a VM (VirtualBox/QEMU) or flash to a USB
  stick and boot on real hardware.
- Live-boot desktop with a default user `lohit` (auto-created at boot by
  live-boot via the `username=lohit` parameter). Set/verify the password
  with `passwd` on first login before distributing this to anyone.
- Custom login banner, MOTD, and colored shell prompt.
- All your usual dev tools ready out of the box.

## Requirements
Run this on a real **Debian or Ubuntu machine or VM** (not inside this
chat's sandbox — it needs full root/chroot access and several GB of
disk space). A fresh Ubuntu 22.04+ VM works great.

```bash
sudo apt update
sudo apt install -y live-build live-config live-boot
```

## Build steps

1. Copy this whole `zenithos-build/` folder onto your Debian/Ubuntu
   machine.
2. From inside the folder:

```bash
cd zenithos-build
sudo lb clean          # always start clean
sudo ./auto/config     # applies the config in auto/config
sudo ./auto/build      # this is the long step — 20-60+ min, several GB downloaded
```

3. When it finishes you'll have `live-image-amd64.hybrid.iso` in this
   directory. That's your bootable Zenith OS.

## Test it

```bash
# Quick boot test with QEMU
qemu-system-x86_64 -m 2048 -cdrom live-image-amd64.hybrid.iso
```

Or load the ISO into VirtualBox/VMware as you would any installer ISO.

## Customizing further
- **Packages**: edit `config/package-lists/custom.list.chroot` — one
  Debian package name per line.
- **Branding**: `config/includes.chroot/etc/issue` (boot banner) and
  `.../etc/motd` (login message). Add a wallpaper by dropping a `.png`
  into `config/includes.chroot/usr/share/backgrounds/` and pointing
  XFCE's default theme at it via another hook.
- **Post-install behavior**: add more `*.hook.chroot` scripts to
  `config/hooks/live/` — they run inside the chroot near the end of
  the build, in filename order (hence the `0100-` prefix).
- **Base distro version**: change `--distribution bookworm` in
  `auto/config` (e.g. `trixie` for Debian 13, or use `ubuntu-defaults-builder`
  instead of `live-build` if you'd rather base this on Ubuntu directly).

## Known gotchas
- Build needs internet access to Debian mirrors — don't run it
  air-gapped.
- First build downloads ~1-2GB of packages; subsequent builds reuse
  the local cache (`cache/` dir) so they're much faster.
- If `lb build` fails partway, always run `sudo lb clean` before
  retrying — stale chroot state causes weird errors.
- Change the default `lohit` user's password (`passwd`) before sharing
  the ISO with anyone else.

---
Crafted by lohit ganugula
