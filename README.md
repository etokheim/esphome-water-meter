# ESPHome water meter

Count water through pulse-output flow sensors (e.g. Hall-effect turbine sensors
such as the USC-HS21TI) on an ESP32, and report total volume and live flow to
Home Assistant.

- **Accurate totals offline.** Pulses are counted on the device and the total is
  stored in flash. Loss of Wi-Fi or Home Assistant does not stop counting, and a
  reboot does not reset the total.
- **Monotonic total.** `Total` is a `total_increasing` water sensor and only grows.
  Recalibrating changes how *future* pulses are converted, never past volume,
  so Home Assistant's statistics and the Energy dashboard stay consistent.
- **Snappy flow rate.** Measured from the time between pulses, sent up to twice a
  second while water runs and dropping to 0 within ~2 s after it stops. Nothing
  is sent while idle.
- **One-step calibration.** Draw a known volume, then type the real amount into
  `Correct Last Draw`.
- **Several meters per ESP32**, each shown as its own sub-device.

## Usage

```yaml
esphome:
  name: water-meter
  devices:
    - id: kitchen_cold_device
      name: Kitchen Cold Water

esp32:
  board: esp32dev

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: !secret api_key

ota:
  - platform: esphome

logger:

packages:
  water_meter:
    url: https://github.com/etokheim/esphome-water-meter
    ref: v1.0.0
    files:
      - path: water-meter-device.yaml          # once per device
      - path: water-meter.yaml                 # once per sensor
        vars:
          meter_id: kitchen_cold               # unique, C++-safe
          meter_pin: GPIO18
          device_id: kitchen_cold_device
          default_pulses_per_liter: "51.3"     # optional, until calibrated
```

Add another `water-meter.yaml` entry (and an `esphome.devices` row) for each
additional sensor. To vendor the files instead, copy them next to your config
and use `!include` with `file:` and `vars:` the same way.

### Wiring (NPN open-collector, 3-wire)

| Wire | Connect to |
|---|---|
| Red (VCC) | 5 V (not 3.3 V); share ground with the ESP32 |
| Black (GND) | ESP32 GND |
| Yellow (signal) | GPIO (the internal pull-up is enabled) |

GPIO5 works but is a strapping pin; prefer non-strapping pins for new builds.

## Entities (per meter)

| Entity | Purpose |
|---|---|
| Total | Lifetime volume, L, `total_increasing` (use in the Energy dashboard's water section) |
| Flow Rate | Current flow, L/min |
| Last Draw Volume | Volume of the last completed draw (water on → off) |
| Correct Last Draw | Enter the real volume of the last draw to calibrate |
| Calibration Pulses Per Liter | Stored calibration; can be edited directly |
| Last Draw Average Flow, Last Draw Pulses, Total Pulses | Diagnostics |

Action: `esphome.<device>_set_<meter_id>_total` (`liters`) sets the stored total,
for example to match a utility meter. Lowering it is seen as a meter reset.

## Calibrating

1. Run water into a container of known volume (a few litres or more, at the
   flow you normally use).
2. Turn the water off and wait ~10 s for the draw to end. `Last Draw Volume`
   shows what the meter measured.
3. Enter the real volume in `Correct Last Draw`. The device sets
   pulses-per-litre from that draw's pulse count. Repeat to check consistency.

Turbine sensors under-read at very low flow; calibrate at your typical flow.

## Behaviour details

- A draw ends after 10 s without pulses. Draws under 5 pulses (drips, noise)
  do not replace the last draw.
- Totals are flushed to flash at the end of each draw, before a deliberate
  reboot, and at least every minute while water runs. A sudden power cut during
  a draw can lose up to a minute of counting.
- ESPHome's default 15-minute Wi-Fi/API reboot is disabled. Instead the device
  reboots after 60 min without a Home Assistant connection, but only after
  10 min without flow, saving totals first. Firmware hangs are handled by the
  ESP32 task watchdog.

Tunables (`vars` / `defaults` in each file): `flow_timeout`,
`flow_publish_interval`, `draw_end_timeout_ms`, `min_draw_pulses`,
`pulse_filter`, `offline_reboot_after_min`, `offline_reboot_idle_min`.
