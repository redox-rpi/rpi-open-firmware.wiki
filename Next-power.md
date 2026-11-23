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
- No core voltage control yet, so no overclocking.

Other clocks keep the rate the firmware set: the VPU from PLLC
(1000 MHz), SD card 50 MHz, EMMC and Ethernet from PLLC's PER channel.

## Temperature and throttling

With [PR #109](https://github.com/redox-rpi/rpi-open-firmware/pull/109) (issue [#108](https://github.com/redox-rpi/rpi-open-firmware/issues/108), not merged and not tested on the Pi
yet; until then the firmware reads no sensor and says "never throttled"):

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
