# Boot chain

How a Pi 3B+ or Pi Zero 2 W starts an OS kernel: with Broadcom's closed
firmware, and with our open one ([Open Firmware Next](Open-Firmware-Next)).
Which pieces each chain has, what each piece does, and what stays closed.

The Pi has two kinds of processor: the **VPU** (VideoCore IV), which
starts first and owns clocks, memory and the display, and the four
**ARM Cortex-A53** cores, where the OS runs.

## The two chains

**Broadcom's firmware**

```mermaid
flowchart LR
  ROM[Boot ROM] --> BC[bootcode.bin<br/>Broadcom] --> SE[start*.elf + fixup*.dat<br/>Broadcom, ThreadX]
  SE --> AS[armstub8<br/>built in] --> K[kernel<br/>or a bootloader]
  SE -.stays.-> MB[mailbox service]
```

**Our firmware**

```mermaid
flowchart LR
  ROM[Boot ROM] --> BC[bootcode.bin<br/>ours] --> AS[armstub8<br/>ours] --> K[kernel<br/>or a bootloader]
  BC -.stays.-> MB[mailbox service]
```

Ours has one VPU stage instead of two: `bootcode.bin` does the work of
both `bootcode.bin` and `start.elf`. Both chains start the kernel the same
way (arm64 boot protocol, devicetree in x0), so a kernel or a bootloader
such as U-Boot runs on either. Step by step and the exact interface:
[Open Firmware Next](Open-Firmware-Next).

## Piece by piece

| Piece | Runs on | Broadcom's | Ours |
|---|---|---|---|
| Boot ROM | VPU | in the chip, closed; finds `bootcode.bin` on SD, USB or the network, loads at most 128 KiB into the L2 cache and jumps to `0x80000200` | the same: it cannot be replaced (and cannot be broken) |
| `bootcode.bin` | VPU, L2 cache | [closed](Broadcom-bootcode-bin), 52 KB: PLLs, SDRAM, then loads `start*.elf`; SD, USB and network boot | [open](Next-bootcode-bin), about 48 KB: PLLs, SDRAM, SD card, `config.txt`, loads everything and starts the ARM; SD card only |
| `start*.elf` + `fixup*.dat` | VPU, SDRAM | [closed](Broadcom-start-elf), ThreadX RTOS: `config.txt`, clocks, memory split, HDMI, devicetree, kernel load, ARM start | not used: done by our `bootcode.bin` |
| armstub8 | ARM, EL3 | [built into `start.elf`](Broadcom-armstub8), BSD source | [ours](Next-armstub8), from the same BSD source, plus PSCI for halt and reset |
| Devicetree + overlays | read by the firmware | open (Raspberry Pi Linux tree); the firmware adds memory, MAC, serial and more | the same files; ours applies the overlays and sets memory, `bootargs`, initramfs and `/psci` ([Devicetree](Next-devicetree)) |
| Mailbox service | VPU, while the OS runs | inside `start.elf` | inside our `bootcode.bin` ([Mailbox](Next-mailbox)) |
| Boot picture | VPU | rainbow square | progress panel with steps ([Boot screen](Next-boot-screen)) |
| `LICENCE.broadcom` | – | must ship with every card that carries Broadcom files | not needed on a card with only our firmware |

## What the OS asks the firmware

After boot, an OS talks to the running VPU firmware over the mailbox
property interface: board revision, memory size, MAC address, clocks,
power domains, temperature, the framebuffer. Broadcom's `start.elf`
answers many more tags than an OS on these boards needs; ours answers the
set listed on [Mailbox](Next-mailbox) and says so for any other tag (bit 31
clear), so an OS can tell.

## What stays closed

| Piece | Why |
|---|---|
| Boot ROM | part of the chip |
| Video codecs (H.264, MPEG-2, VC-1) | driven by code inside Broadcom's `start*.elf`; the block's registers are not documented. The open options are software decoding on the ARM or a codec driver of our own |
| Wi-Fi and Bluetooth chip firmware | a Cypress/Broadcom blob loaded by the OS driver, not part of the boot |

So "no Broadcom code after the Boot ROM" is reachable for booting,
console and display; "100 % open" is not, because of the ROM.

## What ours does not do yet

| Broadcom's chain can | Ours |
|---|---|
| USB and network boot | SD card only |
| HDMI modes from EDID, audio over HDMI | 1080p60 fixed, no audio |
| 3D (V3D power and clock, GPU memory split) | not set up |
| Overclocking with core voltage | no voltage control, ARM clock capped at the chip's rating |
| tryboot, `[tryboot]` filter | not supported |

## Other open VPU firmware

- [rpi-open-firmware (2019)](rpi-open-firmware-2019): the C++ project this
  repository started from; its SDRAM, clock and ARM start sequences are in
  ours.
- [lk-overlay](lk-overlay): the LK RTOS on the VPU; replaces
  `bootcode.bin` and `start.elf`, started the ARM in AArch64 on our Pi;
  a small mailbox server, no HDMI.
- Pi 4 and 400: a different chain with an EEPROM bootloader, see
  [BCM2711](BCM2711-open-firmware).
