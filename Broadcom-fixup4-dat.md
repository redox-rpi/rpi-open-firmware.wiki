# `fixup4.dat` (Pi 4 / Pi 400)

The data file that comes with [`start4.elf`](Broadcom-start4-elf), as
[`fixup.dat`](Broadcom-fixup-dat) comes with `start.elf`. The EEPROM
bootloader reads both. redox-rpi's Pi 400 bring-up card carries it.

[Pi 4 / Pi 400 overview](BCM2711-open-firmware) · [All Broadcom files](Broadcom)

## Facts

- 5,510 bytes in release `1.20260915` (`fixup.dat`: 7,381).
- It starts with repeated 16-bit words (`0f13 030f 030f …`), the same kind
  of start as `fixup.dat`. What the words mean is not checked by us.
- The other variants (`fixup4cd.dat`, `fixup4x.dat`, `fixup4db.dat`) go
  with the `start4*.elf` variants and are not on our cards.

## Replaceable?

Goes with `start4.elf`: own firmware there needs no `fixup4.dat`.
