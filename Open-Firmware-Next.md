# Open Firmware Next

Our own open boot firmware for the Pi 3B+ and the Pi Zero 2 W. It replaces
Broadcom's `bootcode.bin`, `start*.elf` with `fixup*.dat` and `armstub8`.
Only the Boot ROM in the chip stays. The OS kernel is started straight from
the SD card, with no second bootloader in between. "Next" sets it apart from
the 2019 [rpi-open-firmware](rpi-open-firmware-2019) this repository started
from.

Work is grouped in area epics, each with its feature issues: [Boot picture](https://github.com/redox-rpi/rpi-open-firmware/issues/94), [HDMI and display](https://github.com/redox-rpi/rpi-open-firmware/issues/95),
[Boot sources](https://github.com/redox-rpi/rpi-open-firmware/issues/96), [Boot time](https://github.com/redox-rpi/rpi-open-firmware/issues/97), [Configuration](https://github.com/redox-rpi/rpi-open-firmware/issues/98), [Mailbox and OS interface](https://github.com/redox-rpi/rpi-open-firmware/issues/99), [Power and clocks](https://github.com/redox-rpi/rpi-open-firmware/issues/100), [Release card](https://github.com/redox-rpi/rpi-open-firmware/issues/101).
Decision record: [#18](https://github.com/redox-rpi/rpi-open-firmware/issues/18).

It is flat C for the VPU (VideoCore IV), no RTOS, one file per hardware
block, built with `-Wall -Wextra -Werror`, and every file names where its
code comes from. GPLv2+. Code: [`bootcode/`](https://github.com/redox-rpi/rpi-open-firmware/tree/redox-rpi/bootcode)
and [`armstub/`](https://github.com/redox-rpi/rpi-open-firmware/tree/redox-rpi/armstub).

## Components

| Page | What it is |
|---|---|
| [bootcode.bin](Next-bootcode-bin) | the one VPU file: clocks, SDRAM, SD card, loading, ARM start; stays running as the mailbox service |
| [config.txt and cmdline.txt](Next-config-txt) | the keys and filters it reads, so a card made for Broadcom's firmware boots unchanged |
| [armstub8](Next-armstub8) | the first ARM code: EL3 set-up, spin table for cores 1–3, PSCI |
| [OS interface](Next-os-interface) | CPU state at the kernel entry, memory map, files on the card, what runs alongside the OS |
| [Devicetree](Next-devicetree) | which devicetree is loaded and what the firmware writes into it |
| [Mailbox](Next-mailbox) | the property tags the firmware answers while the OS runs |
| [Boot screen](Next-boot-screen) | HDMI, the progress panel, the handover to the OS framebuffer, boot steps from the OS |
| [Power and clocks](Next-power) | halt and reset, the power domains switched on for the OS, the ARM clock |
| [Monitor and boot selector](Next-monitor) | test builds only: the serial monitor and the test Pi's card |

How this compares with Broadcom's chain: [Boot chain](Boot-chain) and
[Broadcom's files](Broadcom).

## The boot, step by step

```mermaid
flowchart LR
  ROM[Boot ROM] --> BC[bootcode.bin<br/>VPU, L2 cache]
  BC --> SD[SDRAM<br/>SD card, FAT]
  SD --> LD[load armstub8, kernel,<br/>devicetree, initramfs]
  LD --> ARM[ARM start<br/>AArch64, EL3]
  ARM --> AS[armstub8<br/>EL3 to EL2]
  AS --> K[OS kernel]
  BC -.stays.-> MB[mailbox service<br/>on the VPU]
```

1. **Boot ROM** (in the chip, closed): finds `bootcode.bin` on the first FAT
   partition of the SD card, copies it into the VPU's 128 KiB L2 cache at
   `0x80000000` and jumps to `0x80000200`.
2. **bootcode.bin**: VPU clock from PLLC, UART, then the 1 GB LPDDR2 SDRAM
   with a self test. With a halt request in `PM_RSTS` it stays off instead
   ([Power](Next-power)).
3. **Boot screen** (HDMI builds): 1080p on HDMI and a small panel with a
   progress bar from here on ([Boot screen](Next-boot-screen)).
4. **SD card and FAT**: SDHOST, 4-bit, 50 MHz (about 22 MB/s), FAT16 or
   FAT32, root directory with long names.
5. **config.txt** and **cmdline.txt** are read ([config.txt](Next-config-txt)).
6. **Loading**, each to a fixed place in the ARM's memory ([memory map](Next-os-interface#memory-arm-addresses-1-gb-board)):
   the armstub, the kernel, the devicetree, the initramfs.
7. **Devicetree**: overlays applied, `/memory`, `/chosen` and `/psci` set
   ([Devicetree](Next-devicetree)).
8. **Power**: the image and USB power domains and the USB PHY on; the SD
   controller off, so the OS finds it as after reset.
9. **ARM start**: the SDRAM and the peripherals are mapped for the ARM, the
   ARM clock is set from PLLB, the ARM power domain comes up, and the four
   cores start in AArch64 at EL3 at ARM address 0.
10. **armstub8**: EL3 set-up, then core 0 jumps to the kernel in EL2;
    cores 1–3 wait in the spin table ([armstub8](Next-armstub8)).
11. **The VPU stays**: it answers the mailbox for as long as the OS runs
    ([Mailbox](Next-mailbox)), and draws boot steps the OS sends.

Release builds print one line per step on the serial console (GPIO 14/15,
115200 8N1), each load with its size and time.

## The interface between firmware and OS

A kernel starts as on Broadcom's firmware (arm64 boot protocol): core 0
in AArch64 at EL2 at `0x80000`, x0 = the devicetree, cores 1–3 in the
spin table, PSCI for halt and reset. While the OS runs, the VPU answers
the mailbox, shows the OS's framebuffer on HDMI and can draw the OS's boot
steps. Details, with the memory map and the files on the card:
[OS interface](Next-os-interface).

## Features compared

One row per area. Each area name links to its epic, which collects all
present and future feature issues of the area; plans and ideas are there,
not here.

| Area | Broadcom | Open Firmware Next |
|---|---|---|
| [Boot sources](https://github.com/redox-rpi/rpi-open-firmware/issues/96) | SD card, USB, network (3B+ from the ROM) | [SD card](Next-bootcode-bin), SDHOST 4-bit, 50 MHz |
| [Configuration](https://github.com/redox-rpi/rpi-open-firmware/issues/98) | all `config.txt` keys and filters, tryboot, overlays with parameters | [the boot keys and filters](Next-config-txt), [overlays without parameters](Next-devicetree) |
| [Boot picture](https://github.com/redox-rpi/rpi-open-firmware/issues/94) | rainbow square (`disable_splash=1`: none) | [progress panel with steps](Next-boot-screen), steps from the OS through tag `0x000f0002` |
| [HDMI and display](https://github.com/redox-rpi/rpi-open-firmware/issues/95) | mode from EDID, framebuffer; audio through `start.elf` (VCHIQ), which Linux with KMS and Redox do not use: they drive the HDMI audio themselves | [1080p60 DVI, framebuffer for the OS](Next-boot-screen) |
| [Mailbox and OS interface](https://github.com/redox-rpi/rpi-open-firmware/issues/99) | many property tags | [the tags an OS on these boards asks](Next-mailbox), own tags for boot steps and profiling counters |
| [Boot time](https://github.com/redox-rpi/rpi-open-firmware/issues/97) | – | [boot flow](#the-boot-step-by-step) |
| [Power and clocks](https://github.com/redox-rpi/rpi-open-firmware/issues/100) | ARM clock with core voltage, temperature sensor and throttling, halt and wake on GPIO 3, watchdog reset | [ARM clock 600–1200 MHz, halt, wake, PSCI reset](Next-power) |
| [Release card](https://github.com/redox-rpi/rpi-open-firmware/issues/101) | – | [releases](https://github.com/redox-rpi/rpi-open-firmware/releases) |
| 3D (V3D power, clock, GPU memory) | yes | – |
| Video codecs | yes (inside `start*.elf`) | – |
| Open source | no (licence: unmodified files only) | [yes, GPLv2+](Next-bootcode-bin) |

Pi 4, 400 and 5 have other chips: see [BCM2711](BCM2711-open-firmware).
