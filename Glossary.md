# Glossary

The words that come up on these pages, in short. Links lead to the page with
the details.

| Word | Meaning |
|---|---|
| **AArch64** | The 64-bit mode of the ARM cores. Redox runs in it; the firmware starts the ARM in it. |
| **ARM** | The four Cortex-A53 cores that run Redox. On the Pi they start only after the VPU's firmware has set up the chip. |
| **armstub / `armstub8`** | A small piece of ARM code at address 0 that runs first on the ARM cores. It sets up the cores, parks cores 1–3 in the spin table and jumps to the kernel. Ours also answers PSCI. [Broadcom's](Broadcom-armstub8), [ours](Next-armstub8) |
| **BCM2837 / BCM2710** | The chip of the Pi 3B+ and the Pi Zero 2 W (RP3A0 is the same chip with memory on top). The devicetrees call it BCM2710. [Models](Models) |
| **Boot ROM** | Code inside the chip that cannot be changed. It looks for `bootcode.bin` on the SD card, loads it into the VPU's cache and starts it. |
| **Boot screen** | Our panel on HDMI with a title, a progress bar and the boot steps, shown until Redox draws its own picture (#20). |
| **Boot selector** | The test Pi's card: our monitor with Broadcom's `bootcode.bin` built in, so a test can load our firmware over serial without a card swap. [Tools](Tools) |
| **`bootcode.bin`** | The first file on the card, run by the Boot ROM on the VPU. Broadcom's sets up SDRAM and loads `start.elf`. Ours does all the work itself and starts Redox. [Broadcom's](Broadcom-bootcode-bin) |
| **`config.txt`** | The card's settings file (kernel, initramfs, overlays, …). Our firmware reads the same keys as `start.elf` (#48). |
| **Devicetree (dtb)** | A binary description of the board's hardware, handed to the kernel. Overlays (`.dtbo`) change parts of it. [Devicetree and overlays](Devicetree), the 3B+'s file: [devicetree (3B+)](Broadcom-devicetree-3B-plus) |
| **Direct boot** | The firmware loads `kernel8.img` and the initramfs itself and starts Redox, with no U-Boot and no Redox bootloader (#31). |
| **`fixup.dat`** | A data file that belongs to `start.elf` and fixes its memory layout. Our firmware does not need it. [fixup.dat](Broadcom-fixup-dat) |
| **HDMI, pixel valve** | The HDMI block sends the picture to the monitor. The pixel valve sets the timing (1080p60) between the HVS and HDMI. |
| **HVS** | Hardware Video Scaler: reads framebuffers from memory and composes the picture that goes out on HDMI. |
| **initramfs** | The file system the kernel finds in memory at its start, loaded by the firmware next to the kernel; on Redox the initfs (`init` and the first drivers), on a live card with the whole RedoxFS. [initramfs](Initramfs) |
| **`kernel8.img`** | On a redox-rpi card: `rpi-boot-stub` with the Redox kernel built in. |
| **lk-overlay** | librerpi's open firmware on the LK kernel. A reference for us; no code taken. [lk-overlay](lk-overlay) |
| **Mailbox** | How the ARM asks the VPU firmware for things: memory split, board revision, MAC address, clocks, framebuffer. Our firmware answers the requests Redox uses (#26). |
| **Mini UART, PL011** | The two serial ports. Our firmware prints on the mini UART; Redox's console uses the PL011 on the same pins (GPIO 14/15). |
| **Monitor** | Test builds only (`MONITOR=1`): a serial command line in our firmware to read registers and load and run code. |
| **OTP** | One-time-programmable memory in the chip: board revision, serial number, MAC address. |
| **PLL** | The chip's clock generators. The firmware sets them for the VPU, the ARM, SDRAM and HDMI. |
| **PSCI** | The standard ARM call (`smc`) to power off or reset. Our `armstub8` answers SYSTEM_OFF and SYSTEM_RESET, so `shutdown` and `reboot` work (#40). |
| **Release card** | The card image of a firmware release: our `bootcode.bin` and a minimal Redox, one card for the 3B+ and the Zero 2 W (#56, #57). |
| **resim** | A simulator for the VPU. We run our firmware in it before the Pi. [Tools](Tools) |
| **SDRAM** | The board's main memory (1 GB on the 3B+, 512 MB on the Zero 2 W). The firmware sets it up and splits it between the ARM and the VideoCore (#29). |
| **SDHOST, Arasan (EMMC)** | The two SD card controllers. Our firmware reads the card with the Arasan controller; Redox uses it too. |
| **Spin table** | Where cores 1–3 wait until the kernel writes their start address. |
| **`start.elf`** | Broadcom's main firmware on the VPU, a whole operating system. Our firmware replaces it. [start.elf](Broadcom-start-elf) |
| **U-Boot** | A general bootloader that older redox-rpi cards used between the firmware and Redox. The release card does not use it. |
| **VC4, VideoCore IV** | The GPU block of the chip. It contains the VPU, the HVS, the 3D unit (V3D with its QPUs) and the video blocks. |
| **VPU** | The VideoCore's main processor. It starts first, before the ARM, and runs `bootcode.bin`. We write its code in C and build it with VC4 GCC. [VPU compiler](VPU-compiler) |
