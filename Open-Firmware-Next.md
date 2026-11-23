# Open Firmware Next

Our own open boot firmware for the Pi 3B+ and the Pi Zero 2 W. It replaces
Broadcom's `bootcode.bin`, `start*.elf` with `fixup*.dat` and `armstub8`.
Only the Boot ROM in the chip stays. The OS kernel is started straight from
the SD card, with no second bootloader in between. "Next" sets it apart from
the 2019 [rpi-open-firmware](rpi-open-firmware-2019) this repository started
from.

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
6. **Loading**, each to a fixed place in the ARM's memory (table below):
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

What an OS kernel can rely on when it starts on this firmware. It follows
the arm64 Linux boot protocol and Broadcom's firmware, so a kernel that
boots on Broadcom's firmware boots here too.

**CPU state at the kernel entry**

| | |
|---|---|
| Core 0 | AArch64, EL2, MMU and caches off, at the kernel's load address `0x80000` |
| Registers | x0 = the devicetree's address, x1–x3 = 0 |
| Cores 1–3 | in the armstub, `wfe` on their spin-table slot (`0xe0`, `0xe8`, `0xf0`) until the kernel writes an address there and sends `sev`; the slots are in the devicetree as `cpu-release-addr` |
| Timer | CNTFRQ_EL0 = 19.2 MHz, CNTVOFF_EL2 = 0 |
| Secure calls | PSCI 1.0 by SMC (`SYSTEM_OFF`, `SYSTEM_RESET`), announced in `/psci` |

**Memory (ARM addresses, 1 GB board)**

| Address | What |
|---|---|
| `0x0`–`0xfff` | armstub8 with the spin table; kept from the kernel by the devicetree's `/memreserve/` |
| `0x80000` | kernel image |
| `0x2000000` | devicetree, with 1 MB room to grow |
| `0x2100000` | initramfs; its start and end are in `/chosen` |
| `0x0`–`0x3e000000` | the ARM's memory (SDRAM minus 32 MB), as in `/memory` and the mailbox |
| `0x3e000000`–`0x40000000` | the VPU's 32 MB: its own data and the framebuffer (from 4 MB in, up to 12 MB) |
| `0x3f000000` | peripherals |

**Files on the SD card** (first FAT partition)

| File | Needed | What |
|---|---|---|
| `bootcode.bin` | yes | this firmware |
| `config.txt` | no | keys and filters ([config.txt](Next-config-txt)) |
| `kernel8.img` or `kernel=` | yes | the kernel |
| `cmdline.txt` or `cmdline=` | no | first line becomes `/chosen bootargs` |
| devicetree | no | `device_tree=`, or a merged one by board, or Broadcom's for the board plus `overlays/` |
| `initramfs NAME` | no | loaded after the devicetree |
| `armstub=` or `armstub8.bin` | no | otherwise the built-in armstub8 |

No `start*.elf` and no `fixup*.dat` are read.

**While the OS runs**

- **Mailbox** channel 8, Broadcom's property format: board, memory, MAC,
  clocks, power, temperature and the framebuffer ([Mailbox](Next-mailbox)).
- **Framebuffer**: allocated through the mailbox, shown by the HVS on HDMI.
  The boot screen's panel is copied into it at the handover.
- **Boot steps**: tag `0x000f0002` lets the OS move the boot screen's bar
  and add lines until its own console takes over ([Boot screen](Next-boot-screen)).
- **Halt and reset**: PSCI in the armstub, a watchdog reset; after a halt
  the firmware stays off until GPIO 3 goes low ([Power](Next-power)).

## Features compared

| Feature | Broadcom | Open Firmware Next |
|---|---|---|
| Boot from the SD card | yes | [yes](Next-bootcode-bin), SDHOST 4-bit, 50 MHz ([faster: #89](https://github.com/redox-rpi/rpi-open-firmware/issues/89)) |
| Boot from USB | yes | [#87](https://github.com/redox-rpi/rpi-open-firmware/issues/87) |
| Boot from the network | yes (3B+ from the ROM) | [#87](https://github.com/redox-rpi/rpi-open-firmware/issues/87) |
| `config.txt` keys and filters | all | [the boot keys](Next-config-txt) |
| tryboot (`[tryboot]` filter) | yes | – |
| Devicetree overlays | with parameters | [without parameters](Next-devicetree) |
| Boot picture | rainbow square | [progress panel with steps](Next-boot-screen), steps from the OS through tag `0x000f0002` |
| HDMI mode | from EDID | [1080p60 fixed](Next-boot-screen) ([EDID: #76](https://github.com/redox-rpi/rpi-open-firmware/issues/76)) |
| Audio over HDMI | yes | [#23](https://github.com/redox-rpi/rpi-open-firmware/issues/23) |
| Framebuffer for the OS | yes | [yes](Next-mailbox) |
| Mailbox property tags | many | [the set an OS on these boards asks](Next-mailbox) |
| ARM clock changes | yes, with core voltage | [600–1200 MHz, no voltage control](Next-power) ([#72](https://github.com/redox-rpi/rpi-open-firmware/issues/72)) |
| Temperature reading | yes | – |
| Halt and wake on GPIO 3 | yes | [yes, PSCI `SYSTEM_OFF`](Next-power) |
| Reset | watchdog | [PSCI `SYSTEM_RESET`, watchdog](Next-armstub8) |
| 3D (V3D power, clock, GPU memory) | yes | – |
| Video codecs | yes (inside `start*.elf`) | – |
| Profiling counters for GPU and display | – | [tag `0x000f0001`](Next-mailbox) ([#66](https://github.com/redox-rpi/rpi-open-firmware/issues/66)) |
| Open source | no (licence: unmodified files only) | [yes, GPLv2+](Next-bootcode-bin) |

"–" means there is no page or issue for it.

Pi 4, 400 and 5 have other chips: see [BCM2711](BCM2711-open-firmware).
