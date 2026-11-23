# Boot screen (ours)

Part of [Open Firmware Next](Open-Firmware-Next). In HDMI builds
(`make BOOT=1 HDMI=1`) the firmware drives HDMI itself and shows a small
panel from the moment the SDRAM runs until the OS has its own console.
Broadcom's firmware shows its rainbow square instead. Code:
`bootcode/hdmi.c`, `hvs.c`, `bootscreen.c`; simulator tests
`tests/hvs-sim.sh` and `tests/bootscreen-sim.sh` (the panel against a
Python model).

## HDMI

- 1080p60, DVI timing (no audio, no InfoFrames), no EDID read.
- PLLH, the HDMI block and the pixel valve set up in the order Linux's
  `vc4` driver uses; analog values from lk-overlay; target values compared
  with what `start.elf` sets.
- HDMI starts right after the SDRAM. A monitor shows the first picture
  1.5 to 3 s later, after it has synced, so the first steps are often
  over by then.

## The panel

A 640x160 RGB565 buffer in the VPU's memory, shown as one HVS plane in the
middle of a black screen. It holds:

- a **title**: `boot_title=` from `config.txt`, else the firmware's
  neutral one,
- a **progress bar**,
- the **last four steps**, a failed step in red.

The panel and its font (U-Boot's 8x16) are compiled in; it needs nothing
from the card.

## The firmware's steps

| Bar | Step |
|---|---|
| 10 % | bootcode and build ID, SDRAM ready |
| 20 % | SD card and its name |
| 30 % | loading the armstub |
| 45 % | loading the kernel |
| 60 % | loading the devicetree |
| 65 % | loading the initramfs (with the MB loaded so far) |
| 75 % | starting the ARM |
| 90 % | ARM running (the OS's first mailbox request) |

These fill the first 40 % of the bar; the rest is for the OS's steps.

## Handover to the OS

When the OS allocates a framebuffer through the [mailbox](Next-mailbox),
the HVS shows that buffer instead of the panel. At that moment the
firmware clears the new buffer to black and copies the panel into its
middle, so the picture stays the same until the OS draws. It does the same
again if the OS changes its framebuffer later.

## Steps from the OS (tag `0x000f0002`)

An OS that wants its own steps on the panel sends:

| Value | What |
|---|---|
| percent | 0..100 of the OS's boot; fills the last 60 % of the bar (`~0`: the bar stays); the bar never goes back |
| flags | bit 0: the step failed (red); bit 1: the last step (bar full, nothing drawn after it) |
| text | one line, printable ASCII, up to 79 bytes; empty: no new line |

Answer: 1 when drawn, 0 when there is no panel in the OS's framebuffer or
the last step was already sent. The firmware copies only the changed rows
into the OS's framebuffer. The OS should send steps only while nothing
else draws into its framebuffer, and the last one before its own console
starts.

## Known issues

- Between the stages a single grey/green frame can show
  ([#82](https://github.com/redox-rpi/rpi-open-firmware/issues/82)).
- The monitor's sync time hides the first steps
  ([#20](https://github.com/redox-rpi/rpi-open-firmware/issues/20)).
