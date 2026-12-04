# Steam Controller (2026) on Raspberry Pi: `hid-steam` backport

## Totally AI generated driver

> The backport, DKMS packaging and this README were done by an AI. The driver code itself is upstream Linux 7.3
> `hid-steam` by the people in [Credits](#credits). The AI's changes are
> [12 lines](patches/0001-backport-hid-steam-v7.3-to-6.12.patch). Review before you trust it.

Linux 7.3 added support for the 2026 Steam Controller (`28de:1302`–`1305`), but Raspberry Pi kernels (as of
`rpi-6.18.y`) don't have it, so the controller only shows up as a mouse and keyboard. This repo builds the 7.3 driver
as a DKMS module for Pi 6.12 kernels.

**Tested:** Pi 5, Bookworm + RetroPie, `6.12.119+rpt-rpi-2712`, wireless receiver (`1304`).
**Untested:** Pi 4 (`-v8`), USB cable (`1302`/`1305`), Bluetooth (`1303`).

## Lizard mode

The controller starts in mouse/keyboard mode, as on the Steam Deck. **Hold ☰ for ½ s** to switch to gamepad mode.
To always use gamepad mode (this turns the toggle off):
```bash
echo "options hid_steam lizard_mode=0" | sudo tee /etc/modprobe.d/hid-steam.conf
```

## Install (manual)

```bash
sudo apt update && sudo apt full-upgrade -y                    # → kernel 6.12
sudo apt install -y dkms build-essential linux-headers-rpi-2712  # Pi 4: linux-headers-rpi-v8
sudo reboot

git clone https://github.com/thewe344/Steam-Controller-2026-driver-for-RetroPi.git
sudo cp -r Steam-Controller-2026-driver-for-RetroPi/src /usr/src/hid-steam-7.3
sudo dkms add hid-steam/7.3
sudo dkms install hid-steam/7.3
sudo reboot
```
Verify: `cat /sys/module/hid_steam/version` → `7.3-backport`. After pressing ☰, `/dev/input/js0` is the gamepad and
`js1` is the gyro (skip the gyro in EmulationStation).

`apt install dkms` may pull in generic `linux-headers-arm64` (~80 MB, not used on a Pi). Remove it with
`sudo apt purge linux-headers-arm64 'linux-headers-6.1.0-*' linux-kbuild-6.1`.

**Uninstall:** `sudo dkms remove hid-steam/7.3 --all && sudo rm -rf /usr/src/hid-steam-7.3`, then reboot.

## Install (with Claude Code)

Set up key-based SSH to the Pi. Root is needed, so either approve `sudo` steps yourself or allow passwordless sudo
temporarily. Then:

> Install the hid-steam backport from https://github.com/thewe344/Steam-Controller-2026-driver-for-RetroPi on
> `pi@<ip>` with DKMS and verify the controller shows up as a gamepad. Ask before rebooting.

## Patch

Against upstream v7.3 `drivers/hid/hid-steam.c`:
1. `#define BTN_GRIPL/GRIPR/GRIPL2/GRIPR2` (`0x224`–`0x227`) if missing. These were added after 6.12.
2. `MODULE_VERSION("7.3-backport")`. Without it, DKMS's version sanity check keeps the in-kernel module.

`hid-ids.h` is unchanged from v7.3. Kernels older than 6.12 will need more work (e.g. `<linux/unaligned.h>`).
`dkms.conf` skips kernels ≥ 7.3, which have the driver natively.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Mouse only / "1 gamepad detected" but no input | Lizard mode. Hold ☰, or set `lizard_mode=0` |
| Broken after kernel update | `dkms status`. Check headers are installed, then `sudo dkms autoinstall` |
| `modinfo hid_steam` points to `kernel/drivers/hid/` | `MODULE_VERSION` missing. Re-add, `dkms remove` + `install` |

## Credits

- **Rodrigo Rivas Costa**: original `hid-steam` driver (2018)
- **Vicki Pfau / Valve Software**: Steam Deck and 2026 Steam Controller support (Linux 7.3)
- **Linux HID subsystem** maintainers: [`drivers/hid` @ v7.3](https://github.com/torvalds/linux/tree/v7.3/drivers/hid)
- [Raspberry Pi kernel](https://github.com/raspberrypi/linux), Raspberry Pi OS, [Debian](https://www.debian.org/),
  [DKMS](https://github.com/dell/dkms), [RetroPie](https://retropie.org.uk/),
  [EmulationStation](https://github.com/RetroPie/EmulationStation), [SDL](https://www.libsdl.org/)
- References: [Phoronix: Linux 7.3 HID](https://phoronix.com/news/Linux-7.3-HID),
  [Phoronix: SDL support](https://phoronix.com/news/sdl-steam-controller-2026),
  [GamingOnLinux: HID Remapper](https://www.gamingonlinux.com/2026/05/hid-remapper-added-support-for-the-new-steam-controller/page=1/)
- Testing and hardware: [@thewe344](https://github.com/thewe344)

## License

GPL-2.0-or-later, same as upstream. See [`LICENSE`](LICENSE).
