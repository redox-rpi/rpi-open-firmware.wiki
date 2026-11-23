# armstub8 (ours)

Part of [Open Firmware Next](Open-Firmware-Next). The first code the four
Cortex-A53 cores run, at ARM address 0 in EL3. It replaces the
[`armstub8`](Broadcom-armstub8) that Broadcom builds into `start.elf`.
Written from Raspberry Pi's BSD-licensed
[`armstub8.S`](https://github.com/raspberrypi/tools/blob/master/armstubs/armstub8.S),
plus a PSCI handler of our own. Code: [`armstub/`](https://github.com/redox-rpi/rpi-open-firmware/tree/redox-rpi/armstub).

## Where it comes from

`bootcode.bin` has it built in. A card can bring its own with `armstub=` in
`config.txt` (or as `armstub8.bin`). Broadcom's `start.elf` can start ours
too (`armstub=armstub8.bin`), because it keeps Broadcom's layout.

## What it does

**In EL3, every core:**
- CNTFRQ_EL0 = 19.2 MHz, CNTVOFF_EL2 = 0; the ARM local timer from the
  crystal, divided by 1.
- SMPEN in CPUECTLR_EL1; lower ELs may use the Cortex-A53 control
  registers; no FP/SIMD traps.
- SCR_EL3: non-secure, HVC and SMC on, EL2 in AArch64.
- VBAR_EL3 = its own vector table at `0x800` (for PSCI).
- SCTLR_EL2 with MMU and caches off, then `eret` to EL2.

**Core 0:** jumps to the kernel (`0x80000`) with x0 = the devicetree's
address and x1–x3 = 0, as the arm64 Linux boot protocol wants it.

**Cores 1–3:** `wfe` on their spin-table slot (`0xe0`, `0xe8`, `0xf0`)
until the kernel writes an entry address there and sends `sev`. The
kernel finds the slots through `cpu-release-addr` in the devicetree.

## Layout

| Offset | What |
|---|---|
| `0x0` | entry |
| `0xe0`, `0xe8`, `0xf0` | spin-table slots of cores 1, 2, 3 |
| `0xf0` | magic `0x5afe570b` (core 3's slot overlaps it; a slot that still holds the magic counts as empty) |
| `0xf4` | version |
| `0xf8` | devicetree address, filled in by the firmware |
| `0xfc` | kernel address, filled in by the firmware |
| `0x100` | the word `PSCI` when the stub answers PSCI |
| `0x800` | EL3 vector table |

It must stay inside the first 4 KiB, which the devicetree reserves.

## PSCI

| Call | Answer |
|---|---|
| `PSCI_VERSION` | 1.0 |
| `PSCI_FEATURES` | 0 for the calls in this table, `NOT_SUPPORTED` otherwise |
| `SYSTEM_OFF` | sets the halt partition (63) in `PM_RSTS`, then a full reset through the PM watchdog |
| `SYSTEM_RESET` | a full reset through the PM watchdog |
| anything else | `NOT_SUPPORTED`; cores 1–3 still start through the spin table, not `CPU_ON` |

After `SYSTEM_OFF` the firmware stays off until GPIO 3 goes low
([Power](Next-power)). The firmware adds the `/psci` node only for a stub
with PSCI, so a kernel with an old stub falls back to the watchdog.

## Test

`armstub/qemu-psci.py` boots a kernel through the stub in QEMU (all cores
start in EL3) and runs `poweroff` or `reboot`; both end in the watchdog
reset. QEMU does not keep `PM_RSTS` over the reset, so the halt itself is
tested on the Pi.
