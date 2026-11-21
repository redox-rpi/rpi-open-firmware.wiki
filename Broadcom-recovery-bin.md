# `recovery.bin` (Pi 4 / Pi 400)

A VPU program on the first FAT partition of the SD card. If it is there
and valid, "the ROM executes this instead of the contents of the EEPROM"
(Raspberry Pi docs). Broadcom's version updates the EEPROM; it is not on
redox-rpi's cards. It can't come from USB or TFTP.

[Pi 4 / Pi 400 overview](BCM2711-open-firmware) · [All Broadcom files](Broadcom)

## How the ROM checks it

- **With secure boot** (OTP programmed by the owner): Raspberry Pi's RSA
  key in the ROM; a development key can be revoked by an OTP bit. On the
  BCM2711 a customer key can't sign the bootloader, only `boot.img`.
  Sources: [Security architecture](https://www.raspberrypi.com/documentation/security/security-architecture.html),
  [Pi 4 boot security whitepaper](https://pip.raspberrypi.com/categories/685-whitepapers-app-notes/documents/RP-004651-WP/Raspberry-Pi-4-Boot-Security.pdf).
- **Without secure boot** (all our boards): a 20-byte **HMAC-SHA1** at the
  end. Its key is a salt in the boot ROM XOR OTP words 19–22, the same on
  every board (one `recovery.bin` works on all). Sources:
  [Tesarik 2019](https://hackaday.io/page/6372-raspberry-pi-4-boot-sequence),
  [librerpi signing-tool](https://github.com/librerpi/rpi-tools/tree/master/signing-tool),
  [clever's checker](https://gist.github.com/cleverca22/c2daffd51bb8c7eaed994ca75c72aa9e).
- Newer bootcode files also carry an RSA-2048 signature and a key index
  (284-byte footer). Whether the ROM checks the RSA part depends on an OTP
  bit; on a B1 board it was off. Source: signing-tool `docs.txt`.
- [`start4.elf`](Broadcom-start4-elf) is not checked without secure boot.
  Own code running as `start4.elf` can read the OTP words (lk-overlay
  `app/signing-dump`), and with them sign own code as `recovery.bin`.

## Replaceable?

**Yes, in principle:** any VPU program runs, as long as the HMAC is
right. Nothing is written to the EEPROM unless the program does it, so
**taking the file off the card is the way back**. lk-overlay has a
project for it (`rpi4-recovery`, "must be signed").

- **Guess:** it runs from on-chip memory (SRAM/L2), so it is small, and it
  must set up the SDRAM itself before loading anything big: the LPDDR4
  problem of [`pieeprom.bin`](Broadcom-pieeprom-bin) again.
- **Open:** whether our Pi 400 (BCM2711**C0**) checks the RSA part even
  without secure boot. On an official 2022 beta bootcode, clever's checker
  found the HMAC right but its own RSA check failed. To check on our Pi 400
  with an `rpi4-start4` build and `signing-dump`.
- Signing needs the key words from OTP; publishing them is a question for
  the user, not for this wiki.
