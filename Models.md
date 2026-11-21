# Pi models: hardware

The Raspberry Pi models this project looks at, short: only what the
firmware needs. USB, network, display and everything else are on the
board pages in the redox-rpi wiki.

Which firmware each one boots with: [Broadcom](Broadcom).
One page per model with everything we know about its hardware:
[Pi 3B+](https://github.com/redox-rpi/redox-rpi/wiki/Pi-3B-plus), [Pi 400](https://github.com/redox-rpi/redox-rpi/wiki/Pi-400),
[Pi 5 and CM5](https://github.com/redox-rpi/redox-rpi/wiki/Pi-5) (in the wiki).

| | Pi Zero / Zero W | Pi Zero 2 W | Pi 3B+ | Pi 400 | Pi 5 / CM5 |
|---|---|---|---|---|---|
| SoC | BCM2835 | RP3A0 (BCM2710A1 and 512 MB in one package) | BCM2837B0 | BCM2711C0 | BCM2712, with the RP1 I/O chip on PCIe |
| ARM cores | 1 × ARM1176, 32-bit (ARMv6) | 4 × Cortex-A53, 64-bit, 1 GHz | 4 × Cortex-A53, 64-bit, 1.4 GHz | 4 × Cortex-A72, 64-bit, 1.8 GHz | 4 × Cortex-A76, 64-bit, 2.4 GHz |
| VPU / GPU | VideoCore IV | VideoCore IV | VideoCore IV | VideoCore VI | VideoCore VII |
| RAM | 512 MB | 512 MB | 1 GB LPDDR2 | 4 GB LPDDR4 | 2 to 16 GB LPDDR4X (CM5: 2 to 16 GB, eMMC optional) |
| Crystal | 19.2 MHz | 19.2 MHz | 19.2 MHz | 54 MHz | 54 MHz |
| Peripherals (ARM address) | `0x20000000` | `0x3F000000` | `0x3F000000` | `0xFE000000` (low peripheral mode) | from the devicetree (most I/O behind RP1) |
| Interrupts | BCM2835 interrupt controller | BCM2836 per-core block + BCM2835 controller | BCM2836 per-core block + BCM2835 controller | GIC-400 | GIC-400 |
| Boot media | SD card, USB device mode | SD card, USB device mode | SD card, USB, network (in the Boot ROM) | SD card, USB, network (EEPROM bootloader) | SD card or eMMC (CM5), USB, NVMe, network (EEPROM bootloader) |
| SD controllers | SDHOST and Arasan (EMMC) | SDHOST and Arasan | SDHOST and Arasan | EMMC2 | SDHCI in the BCM2712 |
| Power chip | none (discrete regulators) | none (discrete regulators) | MaxLinear MxL7704 | not checked | Renesas DA9091 |
| In redox-rpi | not supported: 32-bit ARM, Redox needs 64-bit | supported | supported; the test Pi | boots to a login over the network (row 325) | not run yet; the maintainer has a CM5 IO board |

## Our test hardware

- **Pi 3B+:** the test Pi, on the build host homenodellm's network, with
  a serial console (USB adapter, `ttyUSB0`), a switchable power plug, an
  HDMI grabber, and the boot selector card
  ([Open Firmware Next](Open-Firmware-Next#boot-selector-the-test-pis-card)).
- **Pi Zero 2 W:** USB Ethernet HATs with an RTL8152, network boot.
- **Pi 400:** serial console on `ttyUSB1`, network boot from its EEPROM.
- **Compute Module 5 with the IO board:** the maintainer has one; not set
  up as a test board yet.

Notes:

- The Zero and Zero W have a 32-bit ARMv6 core. Our firmware work could
  still run on them (same VPU as the 3B+), but redox-rpi cannot.
- "Supported" means redox-rpi images boot on it today, all with
  Broadcom's firmware.
