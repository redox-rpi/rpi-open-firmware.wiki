# Power and clocks (ours)

Part of [Open Firmware Next](Open-Firmware-Next): what the firmware
switches on for the OS, how halt and reset work, and the ARM clock.
Code: `bootcode/power.c`, `i2c.c`, `arm.c`, `main.c`, and the
[armstub](Next-armstub8)'s PSCI handler.

## Power domains before the ARM starts

The Boot ROM leaves the image domain (USB, H.264, ISP) and the USB domain
off, and the ARM's first USB access would then abort. Before the ARM
starts the firmware does what `start.elf` does, in this order: USB domain
off, image domain on, USB domain on, USB PHY over MDIO. On the 3B+ it also
releases the LAN chip's reset through the GPIO expander on I²C (pin 3 of
the FXL6408), not a SoC pin.

The SD controller (SDHOST) is powered down again after loading, so the
OS's driver finds it as after a reset.

## Halt and reset

| | How |
|---|---|
| Reset | PSCI `SYSTEM_RESET`, or the OS writes the PM watchdog itself: a full chip reset, the Boot ROM starts again |
| Halt | PSCI `SYSTEM_OFF`: the armstub sets partition 63 (`0x555`) in `PM_RSTS`, then the watchdog reset |
| After a halt | `bootcode.bin` sees partition 63 at its start, prints one line and stays in a low-power loop: no SDRAM, no HDMI (the monitor goes to standby) |
| Wake up | GPIO 3 (pin 5) to ground; the firmware clears the partition and boots. A power cycle clears it too |

This is the same convention as Linux's `bcm2835_wdt` and Broadcom's
firmware. It is a halt, not a cut of the 5 V: the Pi 3 and Zero 2 W have no
PMIC that can switch the board off.

## ARM clock

- At the start: PLLB at about 939 MHz for the ARM.
- The OS changes it with mailbox tag `0x00038002`: 600 MHz to the maximum,
  1200 MHz on the 3B+ and 1000 MHz on the Zero 2 W (its chip's rating; at
  1200 MHz it crashed under load).
- PLLB stays between 600 and 1750 MHz, where its analog values work; up to
  875 MHz the ARM channel divides it by 2. The channel is held while PLLB
  relocks, so the cores stop for a moment; the generic timer runs on from
  the crystal. If PLLB does not lock, the old setting comes back.
- No core voltage control, so no overclocking (see
  [Core voltage](#core-voltage)).

Other clocks keep the rate the firmware set: the VPU from PLLC
(1000 MHz), SD card 50 MHz, EMMC and Ethernet from PLLC's PER channel.

## Core voltage

Both boards have a core regulator on the same bit-banged I²C bus,
SDA GPIO 46 and SCL GPIO 47 (Broadcom's dt-blob calls them `SMPS_SDA` and
`SMPS_SCL`). Our firmware reads them with the monitor's `i2cscan` and
`i2cr`, but writes neither of them, so the core runs at the regulator's
power-on value.

| | Pi Zero 2 W | Pi 3B+ |
|---|---|---|
| Regulator | onsemi NCP6343X (single buck) | MaxLinear MxL7704 (4 bucks + LDO), buck 4 |
| I²C address | `0x1C` | `0x1D` |
| Voltage register | `0x11` PROG: bit 7 enable, bits 6..0 = 600 mV + n × 6.25 mV | `0x14`: 6.25 mV per step |
| At power-on | `E4` = 1.225 V | `C0` = 1.200 V |
| Broadcom's firmware sets | 1.25 V at 600 MHz, 1.25625 V at 1000 MHz | `D9` = 1.35625 V for 1400 MHz |

**NCP6343X registers at power-on** (Zero 2 W, read with `i2cr 1C <reg> 1`;
they match the datasheet's NCP6343X factory configuration):

| Register | Value | Meaning |
|---|---|---|
| `0x01` INTSEN | `01` | power good |
| `0x11` PROG | `E4` | enabled, 1.225 V |
| `0x12` PGOOD | `00` | |
| `0x13` TIME | `19` | voltage up 6.25 mV per 0.166 ms, down 6.25 mV per 2.666 ms |
| `0x14` COMMAND | `00` | Auto mode: PFM at light load, DVS in Auto mode |
| `0x15` MODULE | `80` | all output stages |
| `0x16` LIMCONF | `E3` | factory limits |

A raise is a write to PROG; the regulator ramps on its own at the TIME
rate, so 1.225 → 1.25625 V (5 steps) takes under 1 ms.

**Broadcom's voltages on the Zero 2 W**, read from Redox on Broadcom's
firmware through `/scheme/rpi-firmware/voltages` (redox-rpi experiment
`voltages`, mailbox tags `0x00030003`, `0x00030005`, `0x00030008`; values
in µV):

| ARM clock | core | sdram_c / sdram_p / sdram_i |
|---|---|---|
| 600 MHz (idle, after the OS asked for a lower ARM clock) | 1250000 | 1200000 |
| 1000 MHz (idle and with four busy cores) | 1256250 | 1250000 |

The core's minimum and maximum are 1250000 and 1256250: Broadcom's firmware
never runs the Zero 2 W's core below 1.25 V, and adds one step for
1000 MHz. Broadcom's firmware does not lower the ARM clock on its own:
when no OS asks for a lower clock, it stays at 1000 MHz and 1.25625 V,
idle and under load (Pi test 773: 4 h of load and idle, 240 samples,
no change).

**Broadcom's clock route on the Zero 2 W** (Pi test 778, register dumps
with the OS asking for 600 and 1000 MHz):

| | 600 MHz | 1000 MHz |
|---|---|---|
| core / SDRAM | 1.25000 V / 1.20 V | 1.25625 V / 1.25 V |
| PLLB | 1200 MHz: ndiv 62, frac 0x80000, no prescaler | 2000 MHz: ndiv 52, frac 0x15556, x2 prescaler (ANA1 0x144000) |
| ARM channel divider | /2 | /2 |
| other clocks | PLLA 2250, PLLC 2000 MHz, VPU divider 4, V3D 250 MHz | PLLA 2400, PLLC 2400 MHz, VPU divider 3, V3D 300 MHz |

Broadcom changes the ARM clock by relocking PLLB and keeps the ARM
channel divider at /2; it raises the core clocks with the ARM clock.
It does not lower the clock on its own; the OS asks for it.

**What Broadcom's firmware does with the NCP6343X** (behaviour):

- At boot it sets forced PWM (COMMAND bit 7), so the regulator never
  runs in PFM, and writes LIMCONF with its two top bits set (the
  power-on value already has them). TIME and MODULE stay as they are. It
  sets no voltage at that point; the first one comes with the first clock
  setting.
- A voltage is a write of PROG with the EN bit kept, the code rounded up
  to the next 6.25 mV step. No readback, and no wait for the ramp.
- On a clock change it raises the voltages before the clocks go up and
  lowers them after the clocks went down.

## Temperature and throttling

- **Sensor:** the SoC sensor at `0x7e212000`, read as Linux's
  `bcm2835_thermal` does: millidegrees = 407000 − 538 × reading. The
  firmware starts its clock (19.2 MHz / 10) and the sensor itself.
- **Mailbox:** tag `0x00030006` gives the temperature, `0x0003000a` the
  limit, `0x00030046` the throttle bits: 1 and 2 while throttled, 17 and
  18 once it has happened since the start.
- **Throttle:** while the OS runs, the VPU checks every 250 ms. From 5 °C
  below the limit the ARM clock's upper limit goes down 100 MHz per check,
  down to 600 MHz; 10 °C below the limit it goes up again until it is
  gone. The rate the OS asked for (tag `0x00038002`) is kept and comes
  back. Each change is one `thermal:` line on the serial console.
- **Limit:** `temp_limit=` in [config.txt](Next-config-txt), 40–85 °C,
  default 85, so throttling starts at 80 °C. As on Broadcom's firmware it
  can only be lowered.
- No core voltage change: this is a safety net, not power management.

| | Broadcom (behaviour) | Open Firmware Next |
|---|---|---|
| Throttles from | about 80 °C, harder at 85 °C | 80 °C (`temp_limit` − 5) |
| Lowers | ARM clock and core voltage | ARM clock only |
| `temp_limit` | yes, lower only | yes, lower only |
