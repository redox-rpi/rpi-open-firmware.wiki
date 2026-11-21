# Pi 4 / Pi 400 (BCM2711): open firmware

State: 2026-11-21. Research only, no code. This is outside the current
milestones; it comes after [#66](https://github.com/redox-rpi/rpi-open-firmware/issues/66).
Each point is marked **fact** (with a source) or **guess**. The details
of each file are on its own page; the board itself is in the
[redox-rpi wiki](https://github.com/redox-rpi/redox-rpi/wiki/Pi-400).

## The boot chain

| Step | Runs on | Where it comes from | Open? |
|---|---|---|---|
| Boot ROM | VPU core 0, at 0x60000000, 54 MHz crystal | inside the SoC | no, and it can't be changed |
| [`recovery.bin`](Broadcom-recovery-bin) (only if on the SD card) | VPU | first FAT partition of the SD card | Broadcom's is closed; our own is possible |
| [`pieeprom.bin`](Broadcom-pieeprom-bin): second stage bootloader, clocks and LPDDR4 | VPU | SPI EEPROM on the board | closed |
| [`start4.elf`](Broadcom-start4-elf) + [`fixup4.dat`](Broadcom-fixup4-dat) | VPU | boot partition | closed; can be replaced |
| [`armstub8-gic`](Broadcom-armstub8-gic) | ARM | built into `start4.elf`, or from the card | **open** (BSD) |
| U-Boot / kernel | ARM | boot partition | open |

Compared with the Pi 3: the step our `bootcode.bin` does on the Pi 3
(PLLs, SDRAM, loading) is in the EEPROM here, and its SDRAM part is
LPDDR4. `bootcode.bin` on the card is not used. Shared with the Pi 3:
[`LICENCE.broadcom`](Broadcom-licence) and the
[`disable-bt` overlay](Broadcom-overlay-disable-bt).

## Open work for the BCM2711

The only open VPU code for the BCM2711 we found is in
[librerpi/lk-overlay](https://github.com/librerpi/lk-overlay) (same people
as rpi-open-firmware; see [lk-overlay](lk-overlay) for our Pi 3B+ tests).
Facts from its source (master, last push 2026-08-20):

| Part | State in lk-overlay |
|---|---|
| VPU code on the BCM2711 ("VC6") | **runs**: two projects, `rpi4-start4` (replaces `start4.elf`, with the official EEPROM) and `rpi4-recovery` (as `recovery.bin` or EEPROM bootcode; "must be signed") |
| UART, shell, 54 MHz timer | yes (`uart.c`, `CRYSTAL=54000000`) |
| PLLC / VPU clock | yes, a `pi4_pllc()` path in `platform.c` |
| OTP read | yes; `app/signing-dump` reads the boot signing key words (OTP 19–26) |
| Bootloader hand-over | `start4.c` decodes the state the EEPROM passes to `start4.elf` (tags `BVER`, `BSTN` network, `BUSB` VL805, `BSTM` boot mode) |
| Composite (VEC), HVS, pixel valve | code has `PI4` branches; the README says "?" (untested) for Pi 4 |
| GENET Ethernet | 195 lines, register dump only (2022) |
| **LPDDR4 init** | **none** |
| **PCIe / VL805 / USB** | **none** |
| **HDMI** | none, on any Pi |
| Booting Linux on the Pi 4 | "?" in the README |

Other sources that help (facts, but ARM side or documentation only):

- Linux drivers document most of the hardware: `pcie-brcmstb` (PCIe),
  `bcmgenet` (Ethernet), `vc4_hdmi` (both BCM2711 HDMI ports and PHYs),
  `bcm2711_thermal`, and the firmware call that resets the VL805
  (`RPI_FIRMWARE_NOTIFY_XHCI_RESET`).
- [BCM2711 ARM peripherals](https://datasheets.raspberrypi.com/bcm2711/bcm2711-peripherals.pdf):
  official, ARM view only, nothing about the VPU, SDRAM or OTP.
- `armstub8-gic` from [raspberrypi/tools](https://github.com/raspberrypi/tools)
  (BSD): GIC-400 and spin table, already open.
- Nobody we found has published an LPDDR4 init for the BCM2711.

## Rough cost of our own Pi 4/400 firmware

All guesses, in steps, each one usable on its own:

| Step | What | Rough cost | Biggest hurdle |
|---|---|---|---|
| A | Own `start4.elf`, official EEPROM below it (SDRAM done): our bootcode on VC6, 54 MHz, ARM start with `armstub8-gic`, devicetree, mailbox | 3–6 weeks | ARM start and memory map differ from the BCM2837 (35-bit addresses, GIC-400, 0xFE000000 peripherals) |
| B | HDMI from `start4.elf` | 1–2 months | new HDMI block and PHY on the BCM2711; Linux `vc4_hdmi` is the only description |
| C | USB keyboard on the Pi 400 from the firmware: PCIe + VL805 | 1–2 months | the VL805 needs its closed VIA firmware blob; PCIe link setup from Linux `pcie-brcmstb` |
| D | Own `recovery.bin`, then own EEPROM stage: clocks, **LPDDR4**, loading | many months, maybe not doable | **LPDDR4 init and training is undocumented**; it would have to be traced from the official bootloader (register dumps, as with [socdump](Socdump)) |

Other hurdles:

- Writing our own EEPROM image risks a board that needs `usbboot` to
  recover. Until step D is solid, stay with `start4.elf` and `recovery.bin`
  on the card.
- Signing needs the key words from OTP; publishing them is a question for
  the user, not for this wiki.
- Our compiler and tools are for VC4; the VC6 VPU uses the same
  instruction set as far as lk-overlay shows (same `ARCH := vpu`), but this
  is not checked by us.

A sensible first step (guess): step A on the Pi 400, starting from
lk-overlay's `rpi4-start4`, to see our banner on the serial console
(`ttyUSB1`) and answer the RSA question on the [`recovery.bin`](Broadcom-recovery-bin) page.
