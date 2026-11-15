# rpi-open-firmware wiki

This wiki is for reading about the open boot firmware in [redox-rpi/rpi-open-firmware](https://github.com/redox-rpi/rpi-open-firmware): Broadcom's closed files, how the boot works, our own firmware, and the other projects we compare with.

Pages that have to change together with the code stay in the repository: how to build, flash and test (`bootcode/README.md`, `armstub/README.md`, `redox-rpi/README.md`) and the original upstream README. Hardware, one page per board, is in the [redox-rpi wiki](https://github.com/redox-rpi/redox-rpi/wiki).

## Pages

| Page | What |
|---|---|
| [Models](Models) | The Pi models and what is on each board: chip, cores, memory, USB, network, Wi-Fi, our test boards |
| [Broadcom](Broadcom) | Broadcom's firmware per model, every closed piece, and one page per file |
| [Boot chain](Boot-chain) | Broadcom's boot pieces, how each redox-rpi release starts, the steps to the end goal |
| [Own firmware](Own-firmware) | Our firmware ([redox-rpi#230](https://github.com/redox-rpi/redox-rpi/issues/230)): milestones, monitor, boot selector, ARM start, findings |
| [rpi-open-firmware (2019)](rpi-open-firmware-2019) | Upstream's firmware on our Pi 3B+, and the 3B+ risks |
| [lk-overlay](lk-overlay) | librerpi/lk-overlay on our Pi 3B+, with our three patches |
| [Sources](Sources) | Every outside source with its last change and whether we watch it |
| [VPU compiler](VPU-compiler) | Fewer toolchain dependencies: TinyCC with a VC4 backend, LLVM, alternatives |
| [socdump](Socdump) | Register dumps as reference values for the firmware |

## Broadcom's files

[bootcode.bin](Broadcom-bootcode-bin) · [start.elf](Broadcom-start-elf) · [start_cd.elf](Broadcom-start_cd-elf) · [start_x.elf](Broadcom-start_x-elf) · [start_db.elf](Broadcom-start_db-elf) · [fixup.dat](Broadcom-fixup-dat) · [armstub8](Broadcom-armstub8) · [devicetree (3B+)](Broadcom-devicetree-3B-plus) · [disable-bt overlay](Broadcom-overlay-disable-bt) · [mmc overlay](Broadcom-overlay-mmc) · [licence](Broadcom-licence)

## Test results

Pi test results are in the redox-rpi/pi-tests [queue (Done)](https://github.com/redox-rpi/pi-tests/blob/main/queue.md#done) and its [reports](https://github.com/redox-rpi/pi-tests/tree/main/reports). The firmware's milestones are tracked in [redox-rpi#230](https://github.com/redox-rpi/redox-rpi/issues/230).
