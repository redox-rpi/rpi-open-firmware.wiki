# initramfs

The second file the firmware loads for the OS, next to the kernel: a small
file system that the kernel finds in memory at its start. Part of the
[OS interface](Next-os-interface) of [Open Firmware Next](Open-Firmware-Next);
Broadcom's `start.elf` does the same.

## Why there is one

At its start the kernel cannot read the SD card: that needs a driver
first. On Redox drivers are ordinary programs, and programs are files on
the card. The firmware can already read the card, so it brings the first
files along: `init` and the drivers needed to reach the real root file
system. Redox calls this file system **initfs**; Linux uses the same
mechanism.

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

The serial console shows one line with its size and load time, e.g.
`boot64: initramfs … bytes at ARM 02100000 in … ms`, and the boot screen
shows the MB loaded at 65 % ([Boot screen](Next-boot-screen)).

## Size and boot time

The SD card gives about 22 MB/s (4-bit, 50 MHz), so each MB of initramfs
costs about 45 ms of boot time. It is usually the largest file the
firmware loads, much larger than the kernel (about 2 MB).

## The two kinds on redox-rpi cards

| | Live | Root on the card |
|---|---|---|
| Contents | initfs and the whole RedoxFS root file system | initfs only: `init`, the SD card driver, the framebuffer |
| Size | about 51 MB | about 12.5 MB |
| Load time | about 2.3 s | about 0.6 s |
| After the start | Redox runs from memory | `init` mounts the RedoxFS partition on the card as `/` |
| Changes | gone after a restart | kept on the card |

## After the start: does it stay in memory?

The firmware's part ends with the handover; what happens to the memory
afterwards is the OS's business. The firmware keeps only its armstub
(`0x0`–`0xfff`) out of the kernel's way (`/memreserve/`); the initramfs
range is ordinary memory that the OS may free.

| | Redox | Linux |
|---|---|---|
| Who serves the files | a process, the initfs daemon, as `/scheme/initfs` (`bootstrap/src/exec.rs`) | the kernel unpacks the archive into a RAM file system (rootfs) |
| After `/` is mounted | the daemon keeps running until power-off; the memory is never freed | `switch_root` deletes the RAM file system and starts `/sbin/init` from the real root; the kernel frees the initrd range ("Freeing initrd memory") |
| Memory it costs while the OS runs | the whole initramfs (12.5 MB with root on the card; on a live card the whole system, 51 MB, which is needed anyway) | none |

So on Redox a small initfs means not only a shorter boot but also more
free memory: 1 GB on the 3B+, 512 MB on the Zero 2 W.

**A `switch_root` for Redox** would need more than freeing the memory:
the processes started from the initfs (`init`, the SD card driver,
`redoxfs`) run with their code mapped from it. They would have to be
started again from the root partition first; then the daemon could exit
and the kernel would have to take the range back as free memory. That is
a change in Redox's bootstrap and kernel, not in the firmware.

How Redox uses it after the handover: [redox-rpi architecture, initfs](https://github.com/redox-rpi/redox-rpi/blob/main/docs/architecture.md#5-initfs-init-and-drivers).
