# Devicetree (ours)

Part of [Open Firmware Next](Open-Firmware-Next). The firmware loads a
devicetree from the card, edits it on the VPU as Broadcom's `start.elf`
does, and passes its address to the kernel in x0. Code: `bootcode/dt.c`
and `bootcode/boot64.c`, host test `tests/fdt-test.sh` (the result equals
`fdtoverlay`'s). About devicetrees and overlays in general:
[Devicetree](Devicetree).

## Which devicetree

First match wins:

1. `device_tree=NAME` in `config.txt`. An empty value means no devicetree
   (and then no initramfs either).
2. A merged devicetree for the board, if the card has it:
   `redox-3bp.dtb` (3B+) or `redox-zero2w.dtb` (Zero 2 W). These are
   Broadcom's devicetrees with the overlays already applied, from our
   first cards; the `dtoverlay=` lines are then **not** applied again.
3. Broadcom's devicetree for the board, chosen from the board revision
   in the OTP.

It goes to ARM address `0x2000000`, with 1 MB room to grow.

## What the firmware changes

| Change | What |
|---|---|
| Overlays | each `dtoverlay=NAME` from `overlays/NAME.dtbo`, resolved as libfdt does (`__fixups__`, `__local_fixups__`); `__overrides__` (parameters) not supported |
| `/memory` | `reg` = 0 to the end of the ARM's memory (SDRAM minus the VPU's 32 MB) |
| `/chosen bootargs` | the first line of `cmdline.txt` |
| `/chosen linux,initrd-start`, `linux,initrd-end` | where the initramfs was loaded (`0x2100000`) |
| `/psci` | added when the armstub answers PSCI (the word `PSCI` at `0x100`): `compatible = "arm,psci-1.0", "arm,psci-0.2"`, `method = "smc"` |

Not changed, unlike Broadcom's firmware: no MAC address, serial number or
board revision in the tree, no framebuffer node, no `/chosen` values for
the console or the clocks. The OS gets those from the
[mailbox](Next-mailbox).

## Limits

- The blob's structure block must come before its strings block (dtc
  writes them so).
- Overlay parameters (`dtoverlay=NAME,param=value`) and `dtparam=` give a
  message and are ignored.
- The devicetree must keep `0x0`–`0x1000` reserved (`/memreserve/`) for the
  [armstub](Next-armstub8); Broadcom's devicetrees do.
