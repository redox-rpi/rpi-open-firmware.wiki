# initramfs

The second file the firmware loads for the OS, next to the kernel: a small
file system that the kernel finds in memory at its start. Part of the
[OS interface](Next-os-interface) of [Open Firmware Next](Open-Firmware-Next);
Broadcom's `start.elf` does the same.

## Why there is one

At its start the kernel may not be able to read the SD card yet: that
needs a driver and a file system. The firmware can already read the card,
so it brings the first files along. Linux needs it only when the driver
for its root device is not built into the kernel; Redox needs it always
(its drivers are programs). What Redox puts in it:
[redox-rpi architecture, initfs](https://github.com/redox-rpi/redox-rpi/blob/main/docs/architecture.md#5-initfs-init-and-drivers).

## How the firmware hands it over

```mermaid
flowchart LR
  C[config.txt<br/>initramfs NAME followkernel] --> L[bootcode.bin loads NAME<br/>to ARM 0x2100000]
  L --> D[devicetree /chosen<br/>linux,initrd-start / -end]
  D --> K[kernel reads it<br/>as its first file system]
```

1. `config.txt` names it: `initramfs NAME followkernel` (or
   `ramfsfile=NAME`). Without such a line a file called `initramfs` is
   loaded, if the card has one ([config.txt](Next-config-txt)).
2. `bootcode.bin` loads it to ARM address `0x2100000`, right after the
   devicetree's 1 MB ([memory map](Next-os-interface#memory-arm-addresses-1-gb-board)).
   An address given in `config.txt` is ignored with a message.
3. It writes the start and end into the devicetree:
   `/chosen linux,initrd-start` and `linux,initrd-end`
   ([Devicetree](Next-devicetree)).
4. The kernel takes the range from there. The firmware does not look
   inside the file; its format is the OS's business.

No second bootloader is needed for this. With UEFI, the Redox bootloader
loads the initfs and hands it to the kernel; with Open Firmware Next the
firmware does that handover itself and starts the kernel directly.

The serial console shows one line with its size and load time, e.g.
`boot64: initramfs … bytes at ARM 02100000 in … ms`, and the boot screen
shows the MB loaded at 65 % ([Boot screen](Next-boot-screen)).

## Size and boot time

The SD card gives about 22 MB/s (4-bit, 50 MHz), so each MB of initramfs
costs about 45 ms of boot time. It is usually the largest file the
firmware loads, much larger than the kernel (about 2 MB).

## After the start: does it stay in memory?

The firmware's part ends with the handover; what happens to the memory
afterwards is the OS's business. The firmware keeps only its armstub
(`0x0`–`0xfff`) out of the kernel's way (`/memreserve/`); the initramfs
range is ordinary memory that the OS may free.

Linux frees it after `switch_root` ("Freeing initrd memory"). Redox keeps
it until power-off; details and the ideas around it are in the
[redox-rpi architecture](https://github.com/redox-rpi/redox-rpi/blob/main/docs/architecture.md#5-initfs-init-and-drivers).

## Ideas for less of it

Each MB not loaded saves about 45 ms. Ideas in the
[Boot time](https://github.com/redox-rpi/rpi-open-firmware/issues/97) epic:

| Idea | What changes |
|---|---|
| [Minimal initfs](https://github.com/redox-rpi/redox-rpi/issues/642) | only what is needed to mount `/` (a few MB instead of 12.5) |
| [initfs in `kernel8.img`](https://github.com/redox-rpi/rpi-open-firmware/issues/112) | one file instead of two; the same bytes are loaded |
| [Kernel and initfs from the RedoxFS partition](https://github.com/redox-rpi/rpi-open-firmware/issues/114) | the firmware reads RedoxFS, so the FAT partition holds only the firmware |
| [The VPU as the first block device](https://github.com/redox-rpi/rpi-open-firmware/issues/113) | Redox reads sectors, or whole files, through the mailbox; no initramfs loaded up front |
| [`auto_initramfs=1`](https://github.com/redox-rpi/rpi-open-firmware/issues/68) | Broadcom's key: the initramfs is found by the kernel's name, no `initramfs` line needed |
| [switch_root for Redox](https://github.com/redox-rpi/redox-rpi/issues/643) | the memory is freed once `/` is mounted (a Redox change) |
