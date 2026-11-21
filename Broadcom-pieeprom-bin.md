# `pieeprom.bin` (the Pi 4 / Pi 400 EEPROM bootloader)

Not a file on the card: the second stage bootloader in the SPI EEPROM on
the Pi 4, Pi 400 and CM4. It does on these boards what
[`bootcode.bin`](Broadcom-bootcode-bin) does on the Pi 3. Raspberry Pi
ships it in [raspberrypi/rpi-eeprom](https://github.com/raspberrypi/rpi-eeprom),
not in the firmware release redox-rpi uses.

[Pi 4 / Pi 400 overview](BCM2711-open-firmware) · [All Broadcom files](Broadcom)

## Facts

- The Boot ROM reads the boot OTP bits, then tries
  [`recovery.bin`](Broadcom-recovery-bin) on the SD card, then this
  EEPROM, then USB device mode (`usbboot`). Sources:
  [Tesarik 2019](https://hackaday.io/page/6372-raspberry-pi-4-boot-sequence),
  [Raspberry Pi docs, EEPROM boot flow](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html).
- It **sets up the clocks and the SDRAM (LPDDR4)**, then loads
  [`start4.elf`](Broadcom-start4-elf) and [`fixup4.dat`](Broadcom-fixup4-dat)
  from SD, USB, network or NVMe. Source: Raspberry Pi docs ("Initialise
  clocks and SDRAM").
- It carries the firmware of the VL805 USB controller (Pi 4B rev 1.4 and
  later, Pi 400, CM4); older 4B boards have their own `vl805` EEPROM.
  Source: Raspberry Pi docs (`vl805.bin`, `VL805=`).
- It passes its state to `start4.elf` (tags such as `BVER`, `BSTN`,
  `BUSB`, `BSTM`, decoded in lk-overlay's `start4.c`). `start4.elf`
  contains the matching strings (`bootloader_state`, `bootloader_version`,
  `/chosen/bootloader`).
- It is checked by the ROM like `recovery.bin` (HMAC-SHA1 without secure
  boot, RSA with secure boot); see [`recovery.bin`](Broadcom-recovery-bin).

## Replaceable?

**Maybe, much later.** Nobody we found has published an LPDDR4 init for
the BCM2711; it would have to be traced from this bootloader (register
dumps as with [socdump](Socdump)). Writing our own EEPROM image risks a
board that needs `usbboot` to recover, so own code goes to
[`recovery.bin`](Broadcom-recovery-bin) or
[`start4.elf`](Broadcom-start4-elf) first. Rough cost: step D in the
[overview](BCM2711-open-firmware#rough-cost-of-our-own-pi-4400-firmware).
