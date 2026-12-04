# Steam Controller (2026) on Raspberry Pi: `hid-steam` backport

## Totally AI generated driver

> **What "AI generated" means here:** the backport, the debugging, the DKMS packaging and this README were done by
> an AI working over SSH on a Raspberry Pi 5.
> The **driver code itself is not AI-written**. It is the upstream Linux 7.3 `hid-steam` driver, written by the
> people credited [below](#credits). The AI's own changes to it are
> [12 lines](patches/0001-backport-hid-steam-v7.3-to-6.12.patch). Review before you trust it.

---

This repo lets **Valve's 2026 Steam Controller** work as a real gamepad on a **Raspberry Pi running kernel 6.12**
(Raspberry Pi OS Bookworm, RetroPie, etc.).

**Why it's needed:** native support for the new controller (`28de:1302`–`1305`) arrived in
**Linux 7.3**. As of December 2026, Raspberry Pi kernels (up to `rpi-6.18.y`) only know the original 2015 controller
and the Steam Deck. Without this driver the controller only works as a mouse and keyboard ("lizard mode"), and
EmulationStation, RetroArch and other games can't see it as a gamepad.

**What this does:** builds the Linux 7.3 `hid-steam.c` as an out-of-tree module for the Pi's 6.12 kernel, and uses
**DKMS** to rebuild it automatically whenever the kernel is updated.

## Tested on

| | |
|---|---|
| Hardware | Raspberry Pi 5 |
| OS | Debian 12 Bookworm (Raspberry Pi OS) + RetroPie (manual install) |
| Kernel | `6.12.119+rpt-rpi-2712` |
| Controller | Steam Controller (2026) via the **wireless receiver "Puck"** (`28de:1304`) |
| Result | Gamepad + motion sensors (`js0`, `js1`), works in EmulationStation |

Not tested: Pi 4 (`-v8` kernel), USB-cable connection (`1302`/`1305`), Bluetooth (`1303`). The driver includes
them, so they *should* work, but nobody has tried them with this backport.

## Using the controller: lizard mode vs gamepad mode

The new controller works like the Steam Deck: **after power-on it is in mouse/keyboard mode** (right trackpad = mouse,
A = Enter, B = Esc).

**Hold the ☰ (Start/menu) button for about ½ second** to toggle:

| Mode | Trackpads | Games / EmulationStation |
|---|---|---|
| Lizard (default) | mouse | ❌ no gamepad input |
| Gamepad | click only | ✅ sticks, buttons, triggers, grip paddles, gyro |

Want **always gamepad, no toggle**? Turn lizard mode off permanently:
```bash
echo "options hid_steam lizard_mode=0" | sudo tee /etc/modprobe.d/hid-steam.conf
```
(Delete that file to get the toggle back.)

---

## Option A: Install it manually

**1. Update to kernel 6.12 and install build tools**
```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y dkms build-essential linux-headers-rpi-2712   # Pi 4: linux-headers-rpi-v8
sudo reboot
```
Afterwards, `uname -r` should show `6.12.x+rpt-rpi-2712`.

> `apt install dkms` may also pull in generic Debian headers (`linux-headers-arm64`) that the Pi never boots.
> They're harmless but take ~80 MB: `sudo apt purge linux-headers-arm64 'linux-headers-6.1.0-*' linux-kbuild-6.1`

**2. Get the source and register it with DKMS**
```bash
git clone https://github.com/thewe344/Steam-Controller-2026-driver-for-RetroPi.git
sudo cp -r Steam-Controller-2026-driver-for-RetroPi/src /usr/src/hid-steam-7.3
sudo dkms add hid-steam/7.3
sudo dkms install hid-steam/7.3
```

**3. Check it**
```bash
dkms status                     # hid-steam/7.3, 6.12.x, aarch64: installed
modinfo hid_steam | grep -E "^(filename|version)"
#   filename: /lib/modules/<kernel>/updates/dkms/hid-steam.ko.xz
#   version:  7.3-backport
sudo reboot
```
After the reboot, turn the controller on and hold ☰:
```bash
cat /sys/module/hid_steam/version   # 7.3-backport
ls /dev/input/js*                   # js0 = gamepad, js1 = motion sensors
dmesg | grep -i "steam controller"  # "Steam Controller '...' connected"
```

**4. RetroPie / EmulationStation**: hold ☰ (gamepad mode), then hold **A** at the welcome screen, or use
*Start → Configure Input*, and map the buttons. If it offers to configure "Steam Controller Motion Sensors",
skip it (that's the gyro).

### Uninstall
```bash
sudo dkms remove hid-steam/7.3 --all
sudo rm -rf /usr/src/hid-steam-7.3 /etc/modprobe.d/hid-steam.conf
sudo reboot
```
The Pi goes back to its built-in (old) `hid-steam` driver.

### Building against a different kernel
The only changes from upstream are in [`patches/`](patches/0001-backport-hid-steam-v7.3-to-6.12.patch):
1. defines `BTN_GRIPL`, `BTN_GRIPR`, `BTN_GRIPL2`, `BTN_GRIPR2` (button codes `0x224`–`0x227`, added to the
   kernel after 6.12), and only if the kernel doesn't already have them
2. adds `MODULE_VERSION("7.3-backport")`. Without a version, DKMS treats the module as "the same version" as the
   built-in one and **refuses to install it**.

To redo the backport from scratch: download `drivers/hid/hid-steam.c` and `drivers/hid/hid-ids.h` from the
[Linux v7.3 tag](https://github.com/torvalds/linux/tree/v7.3/drivers/hid), apply the patch, and build with
`make -C /lib/modules/$(uname -r)/build M=$PWD modules`. On kernels older than 6.12 you'll probably hit more
missing APIs (for example `<linux/unaligned.h>` only exists from 6.12).

---

## Option B: Let Claude do it

This is how this repo was created. Claude Code ran on a Linux PC and controlled the Pi over SSH.

**1. Give Claude SSH access to the Pi** (key-based)
```bash
# on the PC
ssh-copy-id pi@<pi-ip>
```
If the Pi only accepts keys and has no key yet, add your `~/.ssh/id_ed25519.pub` to
`/home/pi/.ssh/authorized_keys` on the Pi (e.g. with a USB stick, or `curl` from a short-lived local web server).

**2. Decide how Claude gets `sudo`.** Building and installing a kernel module needs root. Either:
- run the `sudo` commands yourself when Claude asks (safest), or
- allow passwordless sudo **temporarily**, and turn it off again afterwards (RetroPie images have it enabled by
  default in `/etc/sudoers.d/010_pi-nopasswd`).

**3. Ask Claude.** For example:

> My Raspberry Pi is at `pi@192.168.1.83` (SSH key set up). I have a 2026 Steam Controller that only works as a
> mouse. Install the hid-steam backport from https://github.com/thewe344/Steam-Controller-2026-driver-for-RetroPi with DKMS,
> then check that the controller shows up as a gamepad. Tell me before you reboot or change anything outside
> /usr/src and the DKMS tree.

Or, to have it work out the problem from scratch like the first time:

> Get my 2026 Steam Controller working as a gamepad on my Pi (`pi@<ip>`). Check over SSH what the kernel sees,
> and if the driver is missing, backport it from mainline Linux and set it up with DKMS.

**What to expect:** it reads `lsusb`, `/proc/bus/input/devices` and `dmesg`, compares the Pi's `hid-steam` with
mainline, builds, installs with DKMS, and tests by listening to `/dev/input/event*` while you press buttons.
In the original session the problems it had to solve were: the missing `BTN_GRIP*` codes, DKMS refusing to replace
the built-in module (the "version sanity check"), and EmulationStation seeing a gamepad but getting no input. That
last one was lizard mode, which on this controller is toggled by holding ☰ rather than switched off automatically.

Watch what it runs. Claude Code shows every command, and you can tell it to stop or ask first.

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Controller only moves the mouse | Lizard mode. Hold ☰ for ½ s, or set `lizard_mode=0` (see above) |
| `"1 GAMEPAD DETECTED"` but buttons do nothing | Same as above: in lizard mode the driver discards gamepad input |
| Stopped working after `apt upgrade` | `sudo dkms status`. If not `installed` for the new kernel, check that `linux-headers-rpi-2712` is installed and run `sudo dkms autoinstall` |
| `modinfo hid_steam` shows `kernel/drivers/hid/...` not `updates/dkms/...` | Built-in driver is winning. Make sure `src/hid-steam.c` has `MODULE_VERSION`, then `sudo dkms remove hid-steam/7.3 --all && sudo dkms install hid-steam/7.3` |
| `dkms: command not found` over SSH | It's in `/usr/sbin`: use `sudo dkms ...` or `export PATH=$PATH:/usr/sbin` |
| Kernel ≥ 7.3 | You don't need this repo. `dkms.conf` won't build for 7.3+ (`BUILD_EXCLUSIVE_KERNEL`) |

---

## Credits

**The driver** (everything in `src/hid-steam.c` except the 12-line backport patch):
- **Rodrigo Rivas Costa**: original author of the Linux `hid-steam` driver (2018)
- **Vicki Pfau** / **Valve Software**: Steam Deck support, and the 2026 Steam Controller ("Ibex") support that
  landed in Linux 7.3
- The **Linux kernel HID subsystem** maintainers and contributors: `hid-steam.c`, `hid-ids.h`
  ([torvalds/linux v7.3](https://github.com/torvalds/linux/tree/v7.3/drivers/hid))

**Software this builds on:**
- [Raspberry Pi kernel](https://github.com/raspberrypi/linux) and **Raspberry Pi OS**, based on [Debian](https://www.debian.org/)
- [DKMS](https://github.com/dell/dkms): Dynamic Kernel Module Support
- [RetroPie](https://retropie.org.uk/) and [EmulationStation](https://github.com/RetroPie/EmulationStation): where it was tested
- [SDL](https://www.libsdl.org/): what EmulationStation uses to read the gamepad

**Information used:**
- [Phoronix: "Linux 7.3 Merges Initial Kernel Driver Support For The 2026 Steam Controller"](https://phoronix.com/news/Linux-7.3-HID): how we found out the driver existed upstream
- [Phoronix: SDL adds support for the new Steam Controller](https://phoronix.com/news/sdl-steam-controller-2026)
- [GamingOnLinux: HID Remapper supports the new Steam Controller](https://www.gamingonlinux.com/2026/05/hid-remapper-added-support-for-the-new-steam-controller/page=1/): the hardware alternative if this doesn't work for you

**Testing, hardware and the idea:** [@thewe344](https://github.com/thewe344)

## License

**GPL-2.0-or-later**, same as the upstream driver (`SPDX-License-Identifier: GPL-2.0+` in `hid-steam.c`).
See [`LICENSE`](LICENSE). All original copyright notices in the source files are kept unchanged.
