# Open firmware on the BCM2711 (Pi 4 / Pi 400): what is known

State: 2026-11-20. Research only, no code. This is outside the current
milestones; it comes after [#66](https://github.com/redox-rpi/rpi-open-firmware/issues/66).
Each point is marked **fact** (with a source) or **guess**.

## 1. The boot chain

| Step | Runs on | Where it comes from | Open? |
|---|---|---|---|
| Boot ROM | VPU core 0, at 0x60000000, 54 MHz crystal | inside the SoC | no, and it can't be changed |
| `recovery.bin` (only if on the SD card) | VPU | first FAT partition of the SD card | Broadcom's is closed; our own is possible, see 3 |
| Second stage bootloader (`bootcode` in `pieeprom.bin`) | VPU | SPI EEPROM on the board | closed |
| `start4.elf` + `fixup4.dat` | VPU | boot partition | closed; can be replaced, see 2 |
| `armstub8-gic.bin` | ARM | built into `start4.elf`, or from the card | **open** (BSD) |
| U-Boot / kernel | ARM | boot partition | open |

Facts:

- The ROM reads the boot OTP bits, then tries `recovery.bin` on the SD card,
  then the SPI EEPROM, then USB device mode (`usbboot`). Source:
  [Tesarik 2019](https://hackaday.io/page/6372-raspberry-pi-4-boot-sequence),
  [Raspberry Pi docs, EEPROM boot flow](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html).
- If a valid `recovery.bin` is on the card, "the ROM executes this instead
  of the contents of the EEPROM". It can't come from USB or TFTP. Source:
  Raspberry Pi docs.
- The **second stage bootloader in the EEPROM sets up clocks and SDRAM**
  (LPDDR4), then loads `start4.elf` from SD, USB, network or NVMe. Source:
  Raspberry Pi docs ("Initialise clocks and SDRAM").
- `bootcode.bin` on the card is not used on the Pi 4/400. Source: Raspberry Pi docs.
- The VL805 USB controller gets its firmware from the bootloader EEPROM
  (Pi 4B rev 1.4 and later, Pi 400, CM4); older 4B boards have their own
  `vl805` EEPROM. Source: Raspberry Pi docs (`vl805.bin`, `VL805=`).

So, compared with the Pi 3: the step our `bootcode.bin` does on the Pi 3
(PLLs, SDRAM, loading) is in the EEPROM here, and its SDRAM part is LPDDR4.

## 2. Open work for the BCM2711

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

## 3. recovery.bin as a way in

Facts:

- **With secure boot** (OTP programmed by the owner), the ROM checks the
  second stage and `recovery.bin` with Raspberry Pi's RSA key in the ROM;
  a development key can be revoked by an OTP bit. On the BCM2711 a
  customer key can't sign the bootloader, only `boot.img`. Source:
  [Security architecture](https://www.raspberrypi.com/documentation/security/security-architecture.html),
  [Pi 4 boot security whitepaper](https://pip.raspberrypi.com/categories/685-whitepapers-app-notes/documents/RP-004651-WP/Raspberry-Pi-4-Boot-Security.pdf).
- **Without secure boot** (all our boards), the image needs a 20-byte
  **HMAC-SHA1** at the end. Its key is a salt in the boot ROM XOR OTP
  words 19–22, and it is the same on every board (one `recovery.bin` works
  on all). Sources: [Tesarik 2019](https://hackaday.io/page/6372-raspberry-pi-4-boot-sequence),
  [librerpi signing-tool](https://github.com/librerpi/rpi-tools/tree/master/signing-tool),
  [clever's checker](https://gist.github.com/cleverca22/c2daffd51bb8c7eaed994ca75c72aa9e).
- Newer bootcode files also carry an RSA-2048 signature and a key index
  (284-byte footer). Whether the ROM checks the RSA part depends on an OTP
  bit; on a B1 board it was off. Source: signing-tool `docs.txt`.
- `start4.elf` is not checked without secure boot, so own VPU code runs as
  `start4.elf` (lk-overlay `rpi4-start4`), and from there the OTP words
  can be read (`signing-dump`). With them, own code can be signed as
  `recovery.bin`. Source: lk-overlay README and code.

What can run there:

- **Fact:** any VPU program, as long as the HMAC is right. It runs instead
  of the EEPROM. Nothing is written to the EEPROM unless the program does
  it, so **taking the file off the card is the way back**.
- **Guess:** it runs from on-chip memory (SRAM/L2), so it is small, and
  it has to set up SDRAM itself before it can load anything big. That is
  the LPDDR4 problem again.
- **Open:** whether our Pi 400 (BCM2711**C0**) checks the RSA part even
  without secure boot. On an official 2022 beta bootcode, clever's checker
  found the HMAC right but its own RSA check failed, so either that check
  is incomplete or the ROM doesn't enforce RSA there. To check on
  our Pi 400 with an `rpi4-start4` build and `signing-dump`.

## 4. Rough cost of our own Pi 4/400 firmware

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
(`ttyUSB1`) and answer the RSA question in section 3.
