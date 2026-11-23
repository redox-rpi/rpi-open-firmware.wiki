# bootcode.bin (ours)

The only VPU file of [Open Firmware Next](Open-Firmware-Next). It does the
work of Broadcom's [`bootcode.bin`](Broadcom-bootcode-bin) **and**
[`start.elf`](Broadcom-start-elf): SDRAM, loading, ARM start, and the
mailbox service afterwards.

## Facts

| | |
|---|---|
| Size | about 48 KB (release build with HDMI) |
| Format | raw VPU code, as the Boot ROM wants it: loaded to `0x80000000` (L2 cache), entry at `0x80000200` |
| Limit | the Boot ROM loads at most 128 KiB |
| Source | [`bootcode/`](https://github.com/redox-rpi/rpi-open-firmware/tree/redox-rpi/bootcode), C for the VPU, GCC 6.2.1 for VC4 |
| Licence | GPLv2+ (SDRAM, clock, UART and ARM sequences from rpi-open-firmware) |
| Boards | Pi 3B+ and Pi Zero 2 W, one file for both |

## Builds

| Build | `make` | What |
|---|---|---|
| Release | `BOOT=1 HDMI=1` | boots from the SD card, boot screen on HDMI, quiet serial |
| Release, no HDMI | `BOOT=1` | the same without the boot screen |
| Mailbox trace | `BOOT=1 MBOX_TRACE=1` | one serial line per mailbox request (debug) |
| Load CRC | `LOAD_CRC=1` | a CRC-32 of each loaded file in its serial line (about 0.5 s more) |
| Monitor | `MONITOR=1` | test builds only, see [Monitor](Next-monitor) |

`BUILD_ID` goes into the banner, the first serial line.

## What it does, in order

| Step | File | What |
|---|---|---|
| Entry | `start.S` | stack, exception vectors |
| Clocks | `clock.c` | PLLC at 1000 MHz, VPU clock, 1 MHz system timer |
| Serial | `uart.c` | PL011 on GPIO 14/15, 115200 8N1 |
| Halt check | `main.c` | a halt request in `PM_RSTS` keeps the board off ([Power](Next-power)) |
| SDRAM | `sdram.c` | LPDDR2 set-up and self test; SDRAM ready about 50 ms after start |
| Boot screen | `hdmi.c`, `hvs.c`, `bootscreen.c` | HDMI builds: 1080p and the panel ([Boot screen](Next-boot-screen)) |
| SD card | `sd.c` | SDHOST, read only, 4-bit at 50 MHz, with a slower-clock retry |
| FAT | `fat.c` | FAT16/32, root directory, long names, any case |
| config.txt | `config.c` | [keys and filters](Next-config-txt) |
| Loading | `boot64.c` | armstub, kernel, devicetree, initramfs ([memory](Open-Firmware-Next#the-interface-between-firmware-and-os)) |
| Devicetree | `dt.c` | overlays, `/memory`, `/chosen`, `/psci` ([Devicetree](Next-devicetree)) |
| Power | `power.c`, `i2c.c` | image and USB domains, USB PHY; on the 3B+ the LAN chip through the GPIO expander |
| ARM start | `arm.c` | address map, ARM clock (PLLB), ARM power domain, bridge, AArch64 bit |
| Service | `mbox.c` | answers the mailbox until the next reset ([Mailbox](Next-mailbox)) |

On the Zero 2 W the ARM clock is capped at 1000 MHz, the chip's rating.

## Serial output

One line per step, for example:

```
redox-rpi bootcode <build id> (release, boots from the SD card, boot screen on HDMI)
SDRAM ready after … us
boot64: kernel8.img … bytes at ARM 00080000 in … ms
boot64: initramfs … bytes at ARM 02100000 in … ms
```

Errors say which file or step failed, and the boot screen shows the step
in red. There is no fallback: the firmware stops there.

## Findings on the way

- **Boot ROM time.** On the Zero 2 W the Boot ROM takes about 250 ms
  before `bootcode.bin` runs. The system timer is not reset by the ROM, so
  the first time stamp shows it.
- **Chaining after our SDRAM set-up fails.** With the SDRAM left running,
  Broadcom's `bootcode.bin` skips its own set-up and assumes 256 MB: it
  sets the size first and skips everything if `SD_CS` bit 0 (RESTRT) is
  1, which our set-up leaves set. Details on [Monitor](Next-monitor).
- **AArch64 start.** The AArch64 bit (`ARM_CONTROL0` bit 9) is defined in
  rpi-open-firmware but never set there; we set it.
- **Power domains.** The Boot ROM leaves the image and USB domains off;
  the ARM's first USB access then aborts. `start.elf` powers them, so we
  do too.

What Broadcom's closed `bootcode.bin` does (behaviour only):
[Broadcom bootcode.bin](Broadcom-bootcode-bin).
