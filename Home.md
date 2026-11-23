# rpi-open-firmware wiki

Open boot firmware for the Raspberry Pi, for [redox-rpi](https://github.com/redox-rpi/redox-rpi). Code: [redox-rpi/rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware).

How to build, flash and test is in the repository (`bootcode/README.md`, `armstub/README.md`, `docs/`), because it changes with the code. One page per board is in the [redox-rpi wiki](https://github.com/redox-rpi/redox-rpi/wiki).

## Open Firmware Next: what we work on now

| Page | What |
|---|---|
| [Open Firmware Next](Open-Firmware-Next) | Our firmware: the boot step by step, the interface to the OS, and one page per component |
| [Boot chain](Boot-chain) | Broadcom's chain and ours, piece by piece, and what stays closed |

Work board: [project 3](https://github.com/orgs/redox-rpi/projects/3) · Next release: [v0.1.0](https://github.com/redox-rpi/rpi-open-firmware/milestone/1), status in [#63](https://github.com/redox-rpi/rpi-open-firmware/issues/63) · Test results: [pi-tests](https://github.com/redox-rpi/pi-tests/blob/main/queue.md#done)

## Broadcom's firmware: one page per file, by platform

Overview of all files, what each model boots with and every closed piece: [Broadcom](Broadcom).

| Platform | Files |
|---|---|
| **VideoCore IV**: Pi Zero 2 W, Pi 3B+ | [bootcode.bin](Broadcom-bootcode-bin) · [start.elf](Broadcom-start-elf) · [start_cd.elf](Broadcom-start_cd-elf) · [start_x.elf](Broadcom-start_x-elf) · [start_db.elf](Broadcom-start_db-elf) · [fixup.dat](Broadcom-fixup-dat) · [armstub8](Broadcom-armstub8) · [devicetree (3B+)](Broadcom-devicetree-3B-plus) · [mmc overlay](Broadcom-overlay-mmc) |
| **VideoCore VI**: Pi 4, Pi 400 ([overview and open work](BCM2711-open-firmware)) | [pieeprom.bin](Broadcom-pieeprom-bin) · [recovery.bin](Broadcom-recovery-bin) · [start4.elf](Broadcom-start4-elf) · [fixup4.dat](Broadcom-fixup4-dat) · [armstub8-gic](Broadcom-armstub8-gic) |
| **VideoCore VII**: Pi 5, CM5 | all in the EEPROM, see [Broadcom](Broadcom) |
| Shared by IV and VI | [devicetree and overlays](Devicetree) (how they work) · [disable-bt overlay](Broadcom-overlay-disable-bt) · [licence](Broadcom-licence) |

## Hardware

| Page | What |
|---|---|
| [Models](Models) | The Pi models, short: what the firmware needs; our test boards. In full: [redox-rpi wiki](https://github.com/redox-rpi/redox-rpi/wiki) |

## Tools

| Page | What |
|---|---|
| [Tools](Tools) | Compiler, simulator, QEMU, serial monitor, boot selector, test set-up |
| [VPU compiler](VPU-compiler) | Fewer toolchain dependencies: TinyCC with a VC4 backend, LLVM, alternatives |
| [socdump](Socdump) | Register dumps as reference values |

## Sources

| Page | What |
|---|---|
| [Glossary](Glossary) | The words on these pages, in short |
| [Sources](Sources) | Every outside source, its last change and whether we watch it |
| [rpi-open-firmware (2019)](rpi-open-firmware-2019) | The original open firmware on our Pi 3B+ (first experiment) |
| [lk-overlay](lk-overlay) | librerpi/lk-overlay on our Pi 3B+, with our three patches (reference, no code taken) |
