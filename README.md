# EspCure

Open-source DIY cannabis curing chamber controller built on ESPHome + ESP32-C6. Inspired by the [Cannatrols](https://cannatrols.com/) and the thermoelectric wine-cooler modification documented at [rollitup.org](https://www.rollitup.org/t/thermoelectric-wine-cooler-drying-and-curing-diy.1088980/). Base hardware is a Honeywell thermoelectric fridge with its original control board replaced by an ESP32-C6.

## How it works

There are two separate control loops:

- **The Peltier chases dew point.** Cooling the cold plate below the dew point condenses moisture, so it is the dehumidifier.
- **The heater chases temperature** with a heat-only PID.

There's no active temperature *cooling*: the chamber floats with the room (typically ~17–19 °C) and the heater only holds the floor. A high-temperature safety ceiling forces the Peltier on if the chamber ever overheats. If the room runs warm, a temperature-aware humidity floor stops the same dew point from over-drying the cure.

## Features

- **Heat-only temperature PID** — PTC heater chases setpoint (default 17.2 °C / 63 °F); live-tunable Kp/Ki/Kd without reflashing
- **Peltier cold-plate dehumidification** — condenses moisture from air; no external dehumidifier relay
- **Self-tuning Allende cooling loop**: chases dew point with continuous duty (0–100 %) and learns the duty the chamber needs on its own. A VPD mode exists in code but is hidden (`internal: true`).
- **10-Day Dry program**: a proven dew-point recipe.
  - 2-day ramp 15.6 → 13.9 → 12.2 °C DP, then hold 12.2 °C (days 2–5) and 11.1 °C (days 6–9).
  - Switches itself off after day 10.
  - Day tracking is anchored to the start time: it survives reboots and self-heals missed ticks and outages.
  - Manual day jumps apply within a minute.
- **Humidity floors**:
  - a **soft floor** raises the dew-point target in a warm chamber so RH holds at floor + 3 % (58 % by default) instead of drying toward 50 %;
  - a **hard floor** (default 55 % RH) suspends the Peltier outright.
- **Dew point + Dew Point Target sensors**: dew point is derived from the SHT45 readings with the Magnus formula; the target shows what the loop is chasing.
- **Temperature safety ceiling**: forces the Peltier ON if the chamber exceeds 27 °C, whatever the humidity demand (Chamber Status **Over-Temp**).
- **Frost floor**: the Peltier is suspended below 4 °C while the heater keeps running to aid recovery; no cold-plate sensor needed.
- **Sensor-fault fail-safe**: if the chamber sensor stops answering, its readings turn to "unknown" after 95 s. Then the Peltier and heater switch off and Chamber Status shows **Sensor Fault** until readings return.
- **SSD1306 OLED display**: three pages (temp/RH/dew point vs target, control settings, program status); the BOOT button (GPIO9) switches pages.
- **WS2812 RGB LED** (GPIO8, built-in) — cure-progress indicator at 50% brightness: purple when idle (no program), fades blue→green during active program (by day), solid green when cured, white blink during frost guard (safety); toggled by **Status LED Enable** switch
- **Device-hosted web UI** at `http://espcure.local`: ESPHome's built-in web app (`web_server` v3) with entities in six groups (Climate & Temperature, Humidity & Dew Point, Cure Programs, Status & Indicators, Setup & Tuning, Diagnostics); no HA required.
- **Home Assistant integration** through the encrypted native API, with device_class and state_class on all sensors, plus two ready-to-import dashboards.
- **GitHub Actions CI**: `esphome config` validation plus a full firmware compile of both sensor variants (SHT31 + SHT45) on every PR that touches the firmware.
- OTA updates, fallback WiFi AP

## Hardware Required

- ESP32-C6 DevKitC-1
- SHT31 or SHT45 breakout (I²C 0x44 — chamber temp + RH; selectable via `sht_platform` substitution in `espcure.yaml`)
- 3× SSR-40 DD (fan rail GPIO5 / Peltier TEC GPIO18 / PTC heater GPIO19), `ledc` 15 Hz on the TEC + heater
- 12 V 50 W PTC ceramic heater with integrated fan
- 12 V → 5 V buck converter (LM2596 / MP1584EN) for the ESP32
- Thermoelectric fridge base with Peltier cold plate (~28 L, e.g. Honeywell wine cooler)

Full BOM and wiring: [`docs/hardware.md`](docs/hardware.md)

## Quick Start

**Linux / macOS:**
```bash
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt          # pins esphome==2026.5.3 (matches CI)
cp secrets.yaml.example secrets.yaml
# edit secrets.yaml with your WiFi credentials, API key, OTA password
esphome config espcure.yaml              # validate before flashing
esphome run espcure.yaml                 # flash via USB (first time)
```

**Windows (PowerShell):**
```powershell
py -m venv venv; .\venv\Scripts\Activate.ps1
pip install -r requirements.txt          # pins esphome==2026.5.3 (matches CI)
Copy-Item secrets.yaml.example secrets.yaml
# edit secrets.yaml with your WiFi credentials, API key, OTA password
esphome config espcure.yaml              # validate before flashing
esphome run espcure.yaml                 # flash via USB (first time)
```

Full guide (including key generation on both platforms): [`docs/setup.md`](docs/setup.md)

## Documentation

| Doc | Contents |
|---|---|
| [`docs/hardware.md`](docs/hardware.md) | BOM, GPIO pinout, wiring guide |
| [`docs/setup.md`](docs/setup.md) | Flash guide, HA integration, first-run checklist |
| [`docs/calibration.md`](docs/calibration.md) | SHT45 offset calibration procedure |
| [`docs/pid-tuning.md`](docs/pid-tuning.md) | Heat-only PID autotune + tuning log |
| [`docs/cooling-loop.md`](docs/cooling-loop.md) | Allende self-tuning Peltier cooling loop — how it works, humidity floors, tuning |
| [`docs/cure-programs.md`](docs/cure-programs.md) | 10-Day Dry cure program, HA automations |
| [`docs/ha-dashboard.yaml`](docs/ha-dashboard.yaml) | Ready-to-import Lovelace dashboard (5 tabs, no HACS needed) |
| [`docs/ha-dashboard-mushroom.yaml`](docs/ha-dashboard-mushroom.yaml) | Alternative dashboard built on HACS cards (Mushroom, mini-graph-card, ApexCharts, Plotly Graph Card, card-mod) |
| [`docs/display-plan.md`](docs/display-plan.md) | OLED display wiring + TFT upgrade path |

## License

MIT
