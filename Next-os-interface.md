# OS interface (ours)

Part of [Open Firmware Next](Open-Firmware-Next). What an OS kernel can
rely on when it starts on this firmware. It follows the arm64 Linux boot
protocol and Broadcom's firmware, so a kernel that boots on Broadcom's
firmware boots here too.

## CPU state at the kernel entry

| | |
|---|---|
| Core 0 | AArch64, EL2, MMU and caches off, at the kernel's load address `0x80000` |
| Registers | x0 = the devicetree's address, x1–x3 = 0 |
| Cores 1–3 | in the armstub, `wfe` on their spin-table slot (`0xe0`, `0xe8`, `0xf0`) until the kernel writes an address there and sends `sev`; the slots are in the devicetree as `cpu-release-addr` |
| Timer | CNTFRQ_EL0 = 19.2 MHz, CNTVOFF_EL2 = 0 |
| Secure calls | PSCI 1.0 by SMC (`SYSTEM_OFF`, `SYSTEM_RESET`), announced in `/psci` |

## Memory (ARM addresses, 1 GB board)

| Address | What |
|---|---|
| `0x0`–`0xfff` | armstub8 with the spin table; kept from the kernel by the devicetree's `/memreserve/` |
| `0x80000` | kernel image |
| `0x2000000` | devicetree, with 1 MB room to grow |
| `0x2100000` | [initramfs](Initramfs); its start and end are in `/chosen` |
| `0x0`–`0x3e000000` | the ARM's memory (SDRAM minus 32 MB), as in `/memory` and the mailbox |
| `0x3e000000`–`0x40000000` | the VPU's 32 MB: its own data and the framebuffer (from 4 MB in, up to 12 MB) |
| `0x3f000000` | peripherals |

## Files on the SD card (first FAT partition)

| File | Needed | What |
|---|---|---|
| `bootcode.bin` | yes | this firmware |
| `config.txt` | no | keys and filters ([config.txt](Next-config-txt)) |
| `kernel8.img` or `kernel=` | yes | the kernel |
| `cmdline.txt` or `cmdline=` | no | first line becomes `/chosen bootargs` |
| devicetree | no | `device_tree=`, or a merged one by board, or Broadcom's for the board plus `overlays/` |
| `initramfs NAME` | no | loaded after the devicetree ([initramfs](Initramfs)) |
| `armstub=` or `armstub8.bin` | no | otherwise the built-in armstub8 |

No `start*.elf` and no `fixup*.dat` are read.

## While the OS runs

- **Mailbox** channel 8, Broadcom's property format: board, memory, MAC,
  clocks, power, temperature and the framebuffer ([Mailbox](Next-mailbox)).
- **Framebuffer**: allocated through the mailbox, shown by the HVS on HDMI.
  The boot screen's panel is copied into it at the handover.
- **Boot steps**: tag `0x000f0002` lets the OS move the boot screen's bar
  and add lines until its own console takes over ([Boot screen](Next-boot-screen)).
- **Halt and reset**: PSCI in the armstub, a watchdog reset; after a halt
  the firmware stays off until GPIO 3 goes low ([Power](Next-power)).
