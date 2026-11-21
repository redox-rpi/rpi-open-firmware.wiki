# `start4.elf` (Pi 4 / Pi 400)

The main firmware of the BCM2711, the counterpart of
[`start.elf`](Broadcom-start-elf). The EEPROM bootloader
([`pieeprom.bin`](Broadcom-pieeprom-bin)) loads it with
[`fixup4.dat`](Broadcom-fixup4-dat); it boots the ARM and keeps running on
the VPU, answering the mailbox. redox-rpi's Pi 400 bring-up card carries it.

[Pi 4 / Pi 400 overview](BCM2711-open-firmware) · [All Broadcom files](Broadcom)

## Facts

From release `1.20260915` (the one redox-rpi uses), read with `readelf`
and `strings` on 2026-11-21:

| | |
|---|---|
| Size | 2,298,912 bytes (`start.elf`: 3,023,104) |
| ELF machine | "Broadcom VideoCore III processor", as `start.elf` |
| Entry | `0xcec00200`, a small loader of 0x1a08 bytes; the main code (0x1d4194 bytes) loads at `0x0ec02800` |
| Build | `VC_BUILD_ID_TIME: Sep 14 2026`, variant `start` |

Strings that show what it does besides `start.elf`'s work:

- the bootloader handover: `bootloader_state`, `bootloader_version`,
  `bootloader_config`, `/chosen/bootloader/usb`;
- the VL805: `+USB_VL805_EEPROM`, `No VLI EEPROM`, `Using bootloader HUB2`,
  `Using bootloader MCU`;
- the ARM stubs it accepts from the card: `armstub8.bin`,
  `armstub8-gic.bin`, `armstub8-gic-highperi.bin`, `armstub8-32.bin`,
  `armstub8-32-gic.bin`; built in is [`armstub8-gic`](Broadcom-armstub8-gic);
- recovery boot names: `recovery.img`, `recovery8.img`, `recovery_mode`,
  `/mfs/sd/recovery.elf`.

The variants `start4cd.elf`, `start4x.elf`, `start4db.elf` exist in
Broadcom's release (as for `start.elf`) but are not on our cards.

## Replaceable?

**Yes.** Without secure boot the bootloader does not check it, so own VPU
code runs here with the official EEPROM below it, SDRAM already set up.
lk-overlay's `rpi4-start4` does this (UART, shell, 54 MHz timer, PLLC,
OTP read). This is step A in the
[overview](BCM2711-open-firmware#rough-cost-of-our-own-pi-4400-firmware).
