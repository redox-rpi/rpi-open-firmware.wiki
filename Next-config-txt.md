# config.txt and cmdline.txt (ours)

Part of [Open Firmware Next](Open-Firmware-Next). The firmware reads the
`config.txt` keys a direct ARM boot needs, so a card made for Broadcom's
firmware boots unchanged. Keys it does not know are ignored, as Broadcom's
`start.elf` does. Code: `bootcode/config.c`, host test
`tests/config-test.sh`.

## Keys

| Key | Default | What |
|---|---|---|
| `arm_64bit=1` | 1 | only 64-bit is supported; 0 gives a message |
| `kernel=NAME` | `kernel8.img` | the kernel, loaded to `0x80000` |
| `initramfs NAME [followkernel\|ADDR]`, `ramfsfile=NAME` | a file called `initramfs`, if there | loaded after the devicetree (`0x2100000`); an address is ignored with a message |
| `armstub=NAME` | `armstub8-redox.bin` or `armstub8.bin` on the card, else the built-in one | loaded to `0x0` |
| `device_tree=NAME` | by board | empty value: no devicetree ([Devicetree](Next-devicetree)) |
| `dtoverlay=NAME[,...]` | – | applied on the VPU from `overlays/NAME.dtbo`; parameters not supported (a message) |
| `dtparam=...` | – | not supported (a message) |
| `cmdline=NAME` | `cmdline.txt` | its first line becomes `/chosen bootargs` |
| `temp_limit=C` | 85 | with [PR #109](https://github.com/redox-rpi/rpi-open-firmware/pull/109): 40–85 °C, throttling starts 5 °C below it ([Power](Next-power#temperature-and-throttling)) |
| `boot_title=TEXT` | the build ID | the title line of the [boot screen](Next-boot-screen); our own key, Broadcom's firmware ignores it |

Not followed: `include` and `os_prefix` (a message). Not read at all:
`gpu_mem`, `enable_uart`, `start_file`, `fixup_file`, HDMI and overclock
keys. The serial console is always on, the VPU keeps 32 MB.

## Filters

A `[section]` line decides whether the lines after it apply, as in
Broadcom's documentation of `config.txt` filters.

| Filter | Applies on |
|---|---|
| `[all]` | everything again |
| `[pi3]` | 3B, 3B+, 3A+, CM3, CM3+ |
| `[pi3+]` | 3B+, 3A+ |
| `[pi0]` | Zero, Zero W, Zero 2 W |
| `[pi02]` | Zero 2 W |
| `[board-type=0xN]` | board type N (bits 4..11 of the board revision) |
| `[gpioN=0\|1]` | GPIO N reads 0 or 1 |
| anything else (`[pi4]`, `[tryboot]`, `[HDMI:1]`, `[EDID=…]`, `[0xSERIAL]`, `[none]`) | never, until the next `[all]` |

A model filter replaces the previous model filter, a GPIO filter the
previous GPIO filter, and the two combine.

## cmdline.txt

Only the first line is used, as is, for `/chosen bootargs`. The firmware
adds nothing to it (Broadcom's adds board values such as the serial
number and the MAC address; ours puts those in the mailbox only).

## Example: one card for both firmwares

The card boots with ours and with Broadcom's: ours ignores `enable_uart`
and `gpu_mem`, Broadcom's ignores `boot_title`.

```
arm_64bit=1
kernel=kernel8.img
initramfs initramfs followkernel

enable_uart=1
dtoverlay=disable-bt
dtoverlay=mmc
gpu_mem=16

boot_title=My OS, open firmware
```

With `device_tree=` unset, the firmware takes the merged devicetree for the
board if the card has one, else Broadcom's for the board with the two
overlays applied ([Devicetree](Next-devicetree)).
