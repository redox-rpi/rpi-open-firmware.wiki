# Devicetree and overlays

What a devicetree is, what an overlay does to it, and who handles both on
a Raspberry Pi. The same on every Pi model, so one page. The files
themselves: [bcm2710-rpi-3-b-plus.dtb](Broadcom-devicetree-3B-plus),
[disable-bt.dtbo](Broadcom-overlay-disable-bt), [mmc.dtbo](Broadcom-overlay-mmc).

## The problem it solves

A PC finds its hardware by asking: PCI and ACPI tables say which devices
are there and where. An ARM chip like the BCM2837 can't be asked. Its
UARTs, SD controllers, timers and so on sit at fixed addresses, and
nothing on the chip lists them. The kernel needs this list from outside.

The **devicetree** is that list: a description of the board's hardware,
handed to the kernel at boot. With it, one kernel runs on many boards; it
reads which hardware is there instead of having it built in.

## What is in it

A tree of **nodes**, each with **properties** (name = value). A shortened
part of the 3B+'s tree, in the text form (`.dts`):

```dts
/ {
    model = "Raspberry Pi 3 Model B+";
    compatible = "raspberrypi,3-model-b-plus", "brcm,bcm2837";

    aliases {
        serial0 = &uart1;        /* the console UART */
    };

    chosen {
        bootargs = "...";        /* the kernel command line */
    };

    memory@0 {
        reg = <0x0 0x0>;         /* RAM: start, size; the firmware fills it in */
    };

    soc {
        ranges = <0x7e000000 0x3f000000 0x1000000>;   /* bus -> ARM addresses */

        uart0: serial@7e201000 {
            compatible = "arm,pl011";
            reg = <0x7e201000 0x200>;
            interrupts = <2 25>;
            status = "okay";
        };
        uart1: serial@7e215040 {
            compatible = "brcm,bcm2835-aux-uart";
            reg = <0x7e215040 0x40>;
            status = "okay";
        };
    };
};
```

The properties that matter most:

| Property | Meaning |
|---|---|
| `compatible` | which hardware this is; a driver looks for its own string here (`"arm,pl011"` → the PL011 driver) |
| `reg` | where its registers are (address, length) |
| `interrupts` | which interrupt it raises |
| `status` | `"okay"` = there and in use, `"disabled"` = the kernel leaves it alone |
| `ranges` | how the chip's bus addresses (`0x7e…`, as in Broadcom's documents) map to the ARM's (`0x3f…` on the 3B+) |
| labels and `&name` | `uart0:` names a node; `&uart0` points to it from elsewhere (a *phandle*) |

Special nodes: `/memory` (the RAM the ARM gets), `/chosen` (the command
line, where the initramfs is), `/aliases` (short names such as
`serial0`).

## Source and binary

| Form | File | Made by |
|---|---|---|
| text, for people | `.dts`, `.dtsi` (shared parts) | the Raspberry Pi Linux tree |
| binary, for the boot | `.dtb` ("flattened devicetree", FDT, starts with `d00dfeed`) | compiled with `dtc` |

`dtc -I dtb -O dts file.dtb` turns a binary back into text. The Pi's
devicetrees are open source (GPL/BSD), not closed code.

## Overlays

An **overlay** (`.dtbo`) is a small patch for a devicetree. It doesn't
describe a board; it changes nodes of one: turn something on or off, move
pins, add a device (a HAT, a display). That way there is one devicetree per
board and many small overlays, instead of a devicetree for every
combination.

An overlay consists of **fragments**. Each one names a target node (by
label, such as `uart0`) and the properties to set there. The labels are
resolved when the overlay is applied, through tables in the files
(`__fixups__` in the overlay, `__symbols__` in the base tree).

Example, [disable-bt](Broadcom-overlay-disable-bt), shortened:

```dts
fragment@0 { target = <&uart1>;  __overlay__ { status = "disabled"; }; };
fragment@1 { target = <&uart0>;  __overlay__ { status = "okay"; }; };
fragment@5 { target-path = "/aliases";
             __overlay__ { serial0 = "/soc/serial@7e201000"; }; };
```

After it, the mini UART is off, the PL011 is on, and `serial0` (the
console) is the PL011.

**Parameters:** `dtparam=` in `config.txt` changes single values the base
tree offers (for example `dtparam=audio=on`), and an overlay can take
parameters too (`dtoverlay=mmc,overclock_50=50`).

## Who does what at boot

1. The **firmware** picks the devicetree for the board (by its revision;
   `device_tree=` in `config.txt` picks another).
2. It applies the **overlays** from the `dtoverlay=` lines in `config.txt`
   and the `dtparam=` values.
3. It **fills in** what only it knows: `/memory` (the ARM's part of the
   RAM after the memory split), `/chosen` (the command line from
   `cmdline.txt`, the initramfs range), the MAC address, the serial number
   and the board revision.
4. It puts the finished tree into RAM and starts the ARM with its address
   (register `x0` on 64-bit). The kernel, or U-Boot first, reads it from
   there.

Broadcom's `start*.elf` does all four steps. **Our firmware** does them
too: it applies `dtoverlay=` lines itself (`bootcode/dt.c`), or takes a
devicetree whose overlays were already merged on the build host
(`redox-3bp.dtb`, `redox-zero2w.dtb`). It also adds `/psci` when the
armstub answers PSCI.
