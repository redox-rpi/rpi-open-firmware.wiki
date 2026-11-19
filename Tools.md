# Tools

What we build, run and test the firmware with. How to use each one is in the
repository READMEs; this page says what each tool is for.

## Build

| Tool | For | Where |
|---|---|---|
| VC4 GCC 6.2.1, binutils, newlib | builds the VPU firmware (`bootcode/`) | `redox-rpi/build-toolchain.sh` (fixed sources, about 40 minutes); from [itszor/vc4-toolchain](https://github.com/itszor/vc4-toolchain), our copy [redox-rpi/vc4-toolchain](https://github.com/redox-rpi/vc4-toolchain) |
| ARM GCC (`aarch64-linux-gnu-`) | `armstub8` and ARM test programs | the build host's packages |
| TinyCC with a VC4 backend | a small compiler to replace the old GCC, in work | [redox-rpi/tinycc](https://github.com/redox-rpi/tinycc), discussion in [VPU compiler](VPU-compiler) |

## Run without a Pi

| Tool | For | Where |
|---|---|---|
| resim | VPU simulator: runs `bootcode.bin`, checks the boot screen and the mailbox against a model | [redox-rpi/resim](https://github.com/redox-rpi/resim); `bootcode/tests/*-sim.sh` |
| QEMU `raspi3b` | runs `armstub8` with the Redox kernel, for example the PSCI poweroff | `armstub/qemu-psci.py` |
| Host tests | the devicetree, `config.txt` and FAT code built for the host | `bootcode/tests/fdt-test.sh`, `config-test.sh`, `fat-test.sh` |

## On the Pi

| Tool | For | Where |
|---|---|---|
| Serial monitor (`MONITOR=1`) | test builds only: read registers, load a payload over serial, run it | [Open Firmware Next](Open-Firmware-Next#serial-monitor-test-builds-only), `bootcode/rbc-load.sh` |
| Boot selector | the test Pi's card: our monitor with Broadcom's `bootcode.bin` built in, so tests need no card swap | [Open Firmware Next](Open-Firmware-Next#boot-selector-the-test-pis-card) |
| socdump | a Redox tool that dumps registers as reference values | [socdump](Socdump) |
| Test set-up | serial console, power switch (Shelly plug), HDMI capture (NanoKVM), test queue and reports | [redox-rpi/pi-tests](https://github.com/redox-rpi/pi-tests) |
