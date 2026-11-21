# `armstub8-gic` (built into `start4.elf`)

Not a file on the card: the first ARM code on the Pi 4 and Pi 400, inside
[`start4.elf`](Broadcom-start4-elf). The Pi 3 counterpart is
[`armstub8`](Broadcom-armstub8). `armstub=<file>` in `config.txt`
replaces it.

[Pi 4 / Pi 400 overview](BCM2711-open-firmware) · [All Broadcom files](Broadcom)

## What it does

From Raspberry Pi's open source,
[`armstub8.S`](https://github.com/raspberrypi/tools/blob/master/armstubs/armstub8.S)
(BSD licence), built with `GIC` set: the same steps as
[`armstub8`](Broadcom-armstub8) (timer, SMP bit, EL3 to EL2, spin table
for cores 1–3), plus the setup of the **GIC-400** interrupt controller
(distributor and CPU interface into non-secure mode), which the BCM2711
has instead of the Pi 3's interrupt blocks.

`start4.elf` names further variants (see its page): `armstub8-gic-highperi`
for the high peripheral mode, and 32-bit ones.

## Replaceable?

**Already open**; only built in. Our own build would come with own
firmware on the BCM2711 (step A in the
[overview](BCM2711-open-firmware#rough-cost-of-our-own-pi-4400-firmware)).
