# Monitor and boot selector (test builds)

Part of [Open Firmware Next](Open-Firmware-Next). Two test builds of
`bootcode.bin` for firmware work. **Never in a release:** anyone on the
serial pins gets full control of the chip.

## Serial monitor (`make MONITOR=1`)

After the SDRAM test it prints `rbc> monitor: press Enter within 5 s`.
With no input it goes on with the normal boot, so an unattended boot still
works. Only Enter opens it; line noise at power-on is ignored.

Each command gets one reply line starting with `ok` or `err`, then the
prompt `rbc> `. Numbers are hex.

| Command | What |
|---|---|
| `r A`, `w A V`, `s A M`, `c A M` | read, write, set bits, clear bits |
| `d A N` | dump N bytes |
| `l A N [C]` | load N bytes sent as hex; with C the CRC-32 must match |
| `crc A N` | CRC-32 of N bytes |
| `g A [r0 r1 r2 r3]` | call VPU code at A |
| `chain A N [R]` | copy a `bootcode.bin` image to `0x80000000` and start it (trampoline at `0x80019000`, so up to 100 KB); R = 1 takes the SDRAM down first |
| `arm [M]` | start the ARM cores at ARM 0 (M = 0: AArch32) |
| `sd`, `sdr L A N`, `ls`, `fl NAME A` | SD card set-up, read sectors, list the FAT root, load a file |
| `boot64 [K [DTB]]` | the release build's boot, from the monitor |
| `bs` | the boot screen with fixed texts |
| `reset` | full chip reset through the watchdog |
| `boot` | leave the monitor |

Load into SDRAM through the uncached alias (for example `0xc1000000`);
other `0x8…` addresses would evict the running code from the L2 cache.
After an `err`, input is dropped until the line has been quiet for 0.5 s,
so the rest of a broken upload is not read as commands.

From the host, `bootcode/rbc-load.sh [--enter] FILE [ADDR] [chain|go|none]`
writes to the serial port and reads the replies from the log of the one
serial reader, so there is never a second reader. About 5.7 KB of file per
second at 115200 baud; a failed load is retried up to three times.

## Boot selector (`make MONITOR=1 CHAIN_IMAGE=…`)

The monitor with Broadcom's `bootcode.bin` built in (the file unchanged,
about 60 KB in all). On the test Pi's card it lets a test pick the boot
path from the serial line alone, with no card swap.

- **No Enter within 5 s:** it chains Broadcom's code **before** touching
  the SDRAM, and the Pi boots exactly as with Broadcom's card.
- **Enter:** our SDRAM set-up, then the monitor, for firmware tests.
- **`boot`, or 300 s without input:** a watchdog reset; the selector
  starts again and, with nobody pressing Enter, boots normally.

The normal boot gets about 5 s longer.

## What we learned

- **Chaining after our SDRAM set-up fails.** With the SDRAM left running,
  Broadcom's code skips its own set-up and sees only 256 MB. The cause
  (behaviour only, from the disassembly): its SDRAM routine sets the size
  to 256 MB first and skips its whole set-up if `SD_CS` bit 0 (RESTRT)
  reads 1. Our set-up ends with that bit set; the Boot ROM leaves `SD_CS`
  at `0x794200`, with the bit clear. With the SDRAM taken down first it
  hangs. So the selector chains before our set-up.
- **Leaving the monitor needs a full reset.** Plain jumps hung. The fix is
  the watchdog reset Linux's `bcm2835_wdt` uses:
  `PM_WDOG = 0x5a000000 | 10`, then
  `PM_RSTC = 0x5a000000 | (PM_RSTC & ~0x30) | 0x20`.
- **Chained over running SDRAM**, our own `bootcode.bin` keeps the SDRAM
  as it is: running the set-up again on a live controller hangs.
