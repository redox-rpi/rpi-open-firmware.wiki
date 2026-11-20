# rpi-open-firmware wiki

Open boot firmware for the Raspberry Pi, for [redox-rpi](https://github.com/redox-rpi/redox-rpi). Code: [redox-rpi/rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware).

How to build, flash and test is in the repository (`bootcode/README.md`, `armstub/README.md`, `docs/`), because it changes with the code. One page per board is in the [redox-rpi wiki](https://github.com/redox-rpi/redox-rpi/wiki).

## Open Firmware Next: what we work on now

| Page | What |
|---|---|
| [Open Firmware Next](Open-Firmware-Next) | Our firmware: the next release, scope, state, boot time, and how we got here |
| [Boot chain](Boot-chain) | Which pieces start Redox in each redox-rpi release, and the end goal |

Work board: [project 3](https://github.com/orgs/redox-rpi/projects/3) · Next release: [v0.1.0](https://github.com/redox-rpi/rpi-open-firmware/milestone/1), status in [#63](https://github.com/redox-rpi/rpi-open-firmware/issues/63) · Test results: [pi-tests](https://github.com/redox-rpi/pi-tests/blob/main/queue.md#done)

## Background: hardware and Broadcom

| Page | What |
|---|---|
| [Models](Models) | The Pi models and what is on each board; our test boards |
| [Broadcom](Broadcom) | Broadcom's firmware per model, every closed piece and whether it can be replaced |
| [Pi 4 / Pi 400 (BCM2711)](BCM2711-open-firmware) | Open firmware on the BCM2711: boot chain, open work, recovery.bin, rough cost (research) |

Broadcom's files: [bootcode.bin](Broadcom-bootcode-bin) · [start.elf](Broadcom-start-elf) · [start_cd.elf](Broadcom-start_cd-elf) · [start_x.elf](Broadcom-start_x-elf) · [start_db.elf](Broadcom-start_db-elf) · [fixup.dat](Broadcom-fixup-dat) · [armstub8](Broadcom-armstub8) · [devicetree (3B+)](Broadcom-devicetree-3B-plus) · [disable-bt overlay](Broadcom-overlay-disable-bt) · [mmc overlay](Broadcom-overlay-mmc) · [licence](Broadcom-licence)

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
