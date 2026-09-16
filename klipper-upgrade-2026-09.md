# Klipper upgrade review, September 2026

## What was compared

| | |
|---|---|
| Running on the printer | `v0.13.0-454-ge60fe3d99`, host and MCU identical |
| That commit's date | 2026-01-02 |
| Upstream head | `9871eeef1`, 2026-09-15 |
| Commits in between | 308 |
| Latest release tag | still `v0.13.0`, so everything below is unreleased master |
| Touching `klippy/` (host) | 224 commits |
| Touching `src/` (MCU firmware) | 50 commits, so the MCU has to be reflashed |

Printer facts this review was filtered against, read from the running
machine rather than assumed:

- MCU `stm32f103xe`, 64 KB flash, application at `0x8002000`, so 57344 bytes
  usable. The current `klipper.bin` is 37616 bytes, leaving about 19 KB.
- A second, Linux host MCU (`[mcu rpi]` over `/tmp/klipper_host_mcu`).
- `[bltouch]` on PC13/PC14, with `stepper_z: endstop_pin = probe:z_virtual_endstop`.
- `[load_cell]` with `sensor_type: hx711` on PC6/PA4, 80 sps, already
  calibrated (`counts_per_gram`, `reference_tare_counts`).
- `[input_shaper]`, `[adxl345]`, `[resonance_tester]`, `[bed_mesh]`,
  `[safe_z_home]`, three `[tmc2208]`.

## Verdict

Worth doing, but for one specific reason rather than general maintenance:
the load cell probing path got the attention, and it lands squarely on
hardware that is already wired and calibrated on this machine. Item 1 names
the HX711 explicitly.

Against it: this is master, not a release. The heaviest rework of all went
into probe and homing, which is exactly the subsystem this printer leans on
through `probe:z_virtual_endstop`. That is where a regression would land.

## Top 10

1. **`load_cell_probe`: precision on slow ADCs** (`fe4eb8650`, PR #7301).
   Fits a piecewise function, a linear region below contact and a constant
   tare region above, so the contact Z is resolved between ADC samples. The
   commit message names the HX711 as the case it is meant for. This printer
   runs an HX711 at 80 sps, the slowest sensor upstream supports for probing.

2. **`load_cell_probe` can home through `probe:z_virtual_endstop`.**
   Together with item 1 this is the path to probing with the load cell
   instead of the BLTouch, which would remove a physical part. The sensor is
   already configured and calibrated. Needs verifying that the load cell is
   mounted so it actually sees nozzle contact, and that NumPy is present on
   the host, which `[load_cell_probe]` requires.

3. **New `trigger_analog` module**, 22 commits. `sos_filter.py` is folded
   into it, filters are generated at runtime, tap detection was added, and
   trigger types became generic. This is the machinery underneath items 1
   and 2. It can be compiled out on small flash builds, which matters here:
   19 KB of headroom is comfortable but not unlimited.

4. **`adccmds`: homing and probing can trigger off ordinary MCU ADC pins.**
   Touch probing no longer needs a dedicated ADC chip, and multiple reports
   batch into one message.

5. **`load_cell` error handling.** Double counting of errors fixed, sensor
   timeout reporting fixed, ADC status exposed, floating point sample rates
   fully supported.

6. **Linux host MCU: out of bounds array access on GPIO setup** (PR #7196),
   plus a raised limit on gpiochip numbers. This printer runs a host MCU, so
   this is a memory safety fix in code that is actually executing here.

7. **`input_shaper`: `SET_INPUT_SHAPER` did not update `shaper_freq`.** A
   bug that bites while tuning, which is when the command gets used. Also a
   missing comma in the 3-HUMP EI shaper matrix (PR #7235), a generalized
   MZV shaper, and parameterizable custom shapers.

8. **Probe and homing consolidation**, 18 plus 3 commits. One code path for
   probing and for homing through the probe, `axis_twist_compensation`
   applied correctly, sign inversion in probe calibrate fixed (PR #7178),
   and G28 no longer floods the console with probe detail.

9. **`reactor` and `mcu` diagnostics.** High latency detection, better
   latency attribution to the callback responsible, garbage collection split
   out, and the MCU's build config exposed in status. Useful on a host as
   modest as this one.

10. **`virtual_sdcard` reads through a thread.** Less chance of the host
    stalling on slow storage mid print.

Deliberately left out: 31 `probe_eddy_current`, 7 `ldc1612`, 7 `rp2040`,
7 `motan` and 6 `temperature_probe` commits, about 58 in total, none of
which apply to this machine.

## Breaking changes, checked against this printer

`docs/Config_Changes.md` gained nine entries. Checked one by one:

| Entry | Applies here |
|---|---|
| 20260915 `TEMPERATURE_PROBE_CALIBRATE METHOD=tap` removed | no, no temperature_probe |
| 20260525 `probe:z_virtual_endstop` internals changed | **used**, but only the mixing of it with other Z endstops became invalid, and it is not mixed here |
| 20260501 `probe_eddy_current` `tap_threshold` recalibration | no |
| 20260408 `flash_can.py` renamed to `lib/katapult/flashtool.py` | no, nothing in this repo calls it |
| 20260318 `probe_eddy_current` parameter scoping and `z_offset` rename | no |
| 20260214 `MANUAL_STEPPER STOP_ON_ENDSTOP` values deprecated | no manual_stepper |
| 20260207 sx1509/uc1701 i2c errors now warn instead of shut down | no such devices |
| 20260109 `{printer.probe.last_z_result}` deprecated | not referenced by any macro |
| 20260109 `PROBE` and `PROBE_ACCURACY` console output changed | **relevant to read**, see below |
| 20260109 `screws_tilt_adjust` reporting | no screws_tilt_adjust |
| 20251122 `generic_cartesian` `axis` option | no |

So nothing in the configuration breaks. Two things to be aware of rather
than to fix:

- `PROBE` and `PROBE_ACCURACY` now report Z relative to the nominal bed Z
  instead of relative to the probe's `z_offset`, and intermediate X and Y
  reports have the probe offsets applied. Numbers from before and after the
  upgrade are not directly comparable.
- The probe and homing rework is the largest single change surface, and it
  is the subsystem this printer homes with.

## Effort and rollback

Updating means rebuilding, because there is no compiler on the printer. The
MCU side changed in 50 commits, so `klipper.bin` has to be rebuilt and
reflashed through katapult, not just the host code swapped.

```mermaid
flowchart TD
    A[Save the Z offset permanently first] --> B[Keep current mcu-firmware/klipper.bin as the rollback]
    B --> C[Pull upstream, rebuild MCU and host firmware]
    C --> D[Flash MCU via katapult, deploy klippy]
    D --> E{Homes and probes correctly?}
    E -->|yes| F[PROBE_ACCURACY, re-check first layer]
    E -->|no| G[Reflash the kept klipper.bin, restore old klippy]
    F --> H{Want load cell probing?}
    H -->|yes| I[Check NumPy on host, configure load_cell_probe, drop bltouch]
    H -->|no| J[Done]
```

Do the Z offset save before any of this. A live `SET_GCODE_OFFSET` value
lives in RAM only, while a value written into `printer.cfg` through
`Z_OFFSET_APPLY_PROBE` and `SAVE_CONFIG` survives the upgrade.

The committed `mcu-firmware/klipper.bin` in this repository is the working
37616 byte build for `e60fe3d99`. Keep it reachable before overwriting, it
is the rollback path.

## Does the MCU have to be reflashed?

Short answer: not for the configuration as it stands today, but yes if you
want the load cell probing that is the main reason to upgrade in the first
place.

### Why the host alone would run

Klipper negotiates against the MCU's data dictionary at connect, not against
the version string. There is no version equality check that refuses to
start. Upstream has deliberately built fallbacks for a newer host talking to
older firmware, and two of them were confirmed in the code:

- `klippy/mcu.py`, `MCU_adc`: the ADC report format changed from a single
  `value=%hu` to a batched `values=%*s`. The new host probes with
  `try_lookup_command()` for the old `query_analog_in` form and, if the MCU
  only has that, registers `_old_handle_analog_in_state` and returns early.
  Thermistors therefore keep working on the old firmware.
- `klippy/extras/bus.py`: `i2c_read`/`i2c_write` were replaced by
  `i2c_transfer`. When `i2c_transfer` is absent the module falls back to the
  old pair and calls `configfile.deprecate_mcu_code()`, which goes through
  `runtime_warning()`. That surfaces as a warning in the status and the log,
  not as an error.

Comparing the running firmware's `mcu-firmware/klipper.dict` (105 commands,
26 responses, built from `e60fe3d99`) against every MCU command the new host
can reference turns up 29 names the old firmware does not have. Sorted by
whether this machine can reach them:

| Group | Applies here |
|---|---|
| `ads131m0x`, `bmi160`, `ds18b20`, `pca9685`, `ldc1612`, `canbus_status`, `set_sercom_pin` | no such hardware |
| `i2c_transfer`, `i2c_response`, `i2c_set_software_bus`, `spi_set_software_bus` | falls back, and no i2c device is configured; the ADXL345 runs hardware SPI on the host MCU |
| `config_trigger_analog`, `trigger_analog_*`, `hx71x_attach_trigger_analog`, `sos_filter_set_offset_scale` | only reached when `[load_cell_probe]` exists, which it does not |

`hx71x.setup_trigger_analog()` is a method that `load_cell_probe` calls. A
plain `[load_cell]` section never touches it, so today's configuration does
not need any of the new commands.

### Why you should flash anyway

- Items 1 and 2 of the top 10, the whole reason this upgrade is interesting,
  need new firmware. `config_trigger_analog`, `hx71x_attach_trigger_analog`
  and the `trigger_analog_*` family do not exist in the running build, and
  `sos_filter_set_active` changed its parameter from `coeff_int_bits` to
  `coeff_frac_bits`.
- Item 6, the out of bounds GPIO fix, lives in the Linux host MCU, which is
  a second binary that has to be rebuilt regardless.
- Running a newer host on older firmware means carrying deprecation warnings
  and an untested combination. Upstream supports it, but it is not what
  anyone else is running.

### What was not verified

The fallbacks above were read in the source and are certain. A blanket claim
that every subsystem negotiates down was not established: an attempt to
diff all command formats wholesale produced noise, because many strings in
`klippy` are Python format templates rather than dictionary lookups, so
`oid=%d` there and `oid=%c` in the dictionary are the same command. Treat
"host only" as plausible and cheap to test, not as proven for every path.
