# Mailbox (ours)

Part of [Open Firmware Next](Open-Firmware-Next). After the ARM starts,
the VPU stays in a loop and answers the ARM's mailbox property requests,
as Broadcom's `start.elf` does. This is how the OS asks the firmware for
board facts, clocks, power and the framebuffer. Code: `bootcode/mbox.c`,
simulator test `tests/mbox-sim.sh`.

## Format

Broadcom's property interface, channel 8: the ARM writes the bus address
of a 16-byte aligned buffer, ORed with the channel, to mailbox 1. The VPU
fills in the answers and writes the same value back to mailbox 0.

Buffer: size, code (`0x80000000` = done), then tags of
{id, buffer size, request/response length, values …}, ended by tag 0. A
tag the firmware answers gets bit 31 in its length word; a tag it does not
know keeps it clear.

## Tags

**Board**

| Tag | What | Answer |
|---|---|---|
| `0x00000001` | firmware revision | |
| `0x00010001` | board model | |
| `0x00010002` | board revision | from OTP row 30 |
| `0x00010003` | MAC address | `b8:27:eb` + the low 24 bits of the serial number |
| `0x00010004` | board serial | from OTP row 28 |
| `0x00010005` | ARM memory | base 0, size = SDRAM − 32 MB |
| `0x00010006` | VideoCore memory | the last 32 MB |
| `0x00010007` | clocks list | empty |

**Power**

| Tag | What |
|---|---|
| `0x00020001` | get power state |
| `0x00020002` | power-on wait time |
| `0x00028001` | set power state (bit 0 on, bit 1 wait) |

**Clocks and temperature**

| Tag | What | Answer |
|---|---|---|
| `0x00030001` | clock state | |
| `0x00030002` | clock rate | the real rate from the PLL and divider registers |
| `0x00030004`, `0x00030007` | max, min rate | ARM: 1200 MHz (Zero 2 W: 1000), 600 MHz |
| `0x00030047` | measured rate | |
| `0x00038002` | set clock rate | the ARM clock only, 600 MHz to the max; other clocks keep their rate ([Power](Next-power)) |
| `0x00038042` | set SDHOST clock | "not set by the firmware" (~0), so the driver programs the divider itself |
| `0x00030006` | temperature | with [PR #109](https://github.com/redox-rpi/rpi-open-firmware/pull/109): the SoC sensor in millidegrees; before it not answered |
| `0x0003000a` | max temperature | 85 °C, or `temp_limit` ([PR #109](https://github.com/redox-rpi/rpi-open-firmware/pull/109)) |
| `0x00030046` | throttled | never; with [PR #109](https://github.com/redox-rpi/rpi-open-firmware/pull/109) bits 1, 2 (now) and 17, 18 (since the start), see [Power](Next-power#temperature-and-throttling) |
| `0x00030048` | notify reboot | |

**Framebuffer**

| Tag | What |
|---|---|
| `0x00040001`, `0x00048001` | allocate (bus base, size), release |
| `0x00040002` | blank screen |
| `0x0004x003`, `0x0004x004` | physical and virtual size (get, test, set) |
| `0x0004x005` | depth: 8, 16, 24 or 32 bit |
| `0x0004x006` | pixel order (0 BGR, 1 RGB) |
| `0x0004x007` | alpha mode |
| `0x00040008` | pitch |
| `0x0004x009` | virtual offset (panning) |
| `0x0004x00a` | overscan: none |

The framebuffer lies in the VPU's 32 MB, from 4 MB in, up to 12 MB
(1920x1080 at 32 bit fits once, at 16 bit twice). Default size
1920x1080 in HDMI builds, 1024x768 otherwise. The HVS shows
it on HDMI; a smaller buffer is centred.

**Our own tags** (not in Broadcom's firmware)

| Tag | Request | Answer |
|---|---|---|
| `0x000f0001` | sampler period in µs (0 stops) | bus address and size of a ring of GPU and display counters, for profiling |
| `0x000f0002` | percent, flags, text | 1 when drawn on the [boot screen](Next-boot-screen), 0 when not |

Broadcom's firmware does not know these tags: the bit 31 test tells the OS
whether it runs on ours.

## Debug

`make BOOT=1 MBOX_TRACE=1` prints one serial line per request, with its
tags and `?` after a tag it does not answer, and an "alive" line every
10 s. Release builds print only mailbox errors, because the OS usually has
its console on the same UART.
