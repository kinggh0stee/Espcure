# Setup Guide

## Prerequisites

- Python 3.11+ and ESPHome installed (see below — use the pinned `requirements.txt`)
- Home Assistant running (for HA API integration and time sync)
- Hardware assembled per `docs/hardware.md`
- USB connection to the ESP32-C6 (first flash only)
- Internet access at compile time (Roboto font downloaded from Google Fonts for the OLED display)

### Install ESPHome

Use the pinned `requirements.txt` so your local build matches CI (`esphome==2026.5.3`). A virtual environment keeps it isolated.

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

**Windows (PowerShell):**
```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

> If `esphome` isn't found after install on Windows, invoke it as `py -m esphome` instead.

---

## 1. Prepare secrets

**Linux / macOS:**
```bash
cp secrets.yaml.example secrets.yaml
```

**Windows (PowerShell):**
```powershell
Copy-Item secrets.yaml.example secrets.yaml
```

Edit `secrets.yaml` with your values:

```yaml
wifi_ssid: "YourNetworkName"
wifi_password: "YourWiFiPassword"
ap_password: "espcure-setup"
api_encryption_key: "<generate below>"
ota_password: "<choose a strong password>"
```

Generate a random API encryption key:

**macOS / Linux:**
```bash
python3 -c "import base64,os; print(base64.b64encode(os.urandom(32)).decode())"
```

**Windows (PowerShell):**
```powershell
[Convert]::ToBase64String((1..32 | ForEach-Object { [byte](Get-Random -Max 256) }))
```

Or if Python is installed on Windows:
```powershell
python -c "import base64,os; print(base64.b64encode(os.urandom(32)).decode())"
```

---

## 1b. Name the device (required if you run more than one)

The device name and friendly name are substitutions at the top of `espcure.yaml`:

```yaml
substitutions:
  device_name: espcure      # mDNS hostname + HA entity-ID prefix — must be unique & lowercase
  friendly_name: EspCure    # human-readable label in HA and the web UI
```

A single EspCure works fine with the defaults. If you run **two or more on the
same network or Home Assistant**, give each unit its own name *before flashing* —
otherwise both fight over `espcure.local` and create duplicate HA entity IDs.

| | Unit 1 | Unit 2 |
|---|---|---|
| `device_name` | `espcure` | `espcure-2` |
| `friendly_name` | `EspCure` | `EspCure 2` |
| Web UI | `http://espcure.local` | `http://espcure-2.local` |
| Setup AP SSID | `EspCure-Setup` | `EspCure 2-Setup` |

`device_name` must be lowercase letters, digits, and hyphens. The firmware
project ID (`kinggh0stee.espcure`) stays the same across all units — don't change it.

> **Keep the clean `espcure.local` address.** Hand-picking `device_name` per unit
> (above) keeps a tidy mDNS hostname for each (`espcure.local`, `espcure-2.local`).
> There is also a `mac_suffix` substitution (default `"false"`) — leave it `"false"`
> unless you specifically want auto-unique naming. Setting it `"true"` appends the
> MAC (`espcure-a1b2c3.local`), which is convenient for flashing a batch from one
> config but **gives up the easy `.local` name**. Most builds should leave it off.

---

## 2. Validate config

```bash
esphome config espcure.yaml
```

Fix any reported errors before flashing. This also downloads the Roboto font files on first run.

---

## 3. First flash (USB)

Connect the ESP32-C6 DevKit via USB-C. If the device doesn't enter flash mode automatically, hold the **BOOT** button (GPIO9) while pressing **RST**, then release RST.

```bash
esphome run espcure.yaml
```

When complete, the ESP32 reboots and connects to your WiFi. The built-in RGB LED (GPIO8) is a cure-progress indicator (50% brightness):

| LED state | Meaning |
|---|---|
| Purple | Idle — no cure program running |
| Blue → green gradient | Cure program active — fades from blue to green as days progress |
| Solid green | Cured — active program completed or `cure_complete` flag set |
| White blinking | **Frost guard active** — safety override (chamber temp too low) |
| Off | Status LED Enable switch turned off, or device booting |

---

## 4. Open the device web UI

Browse to **`http://espcure.local`** (or the IP address shown in ESPHome logs).

The device-hosted dashboard gives full control without Home Assistant. Entities are sorted into six groups, essentials first:

| Group | What you get |
|---|---|
| **Climate & Temperature** | Temperature Control (heat-only PID thermostat: target temp, action), chamber temperature |
| **Humidity & Dew Point** | Chamber humidity, dew point, Dew Point Target, Dew Point Setpoint, Dew Point Control Mode |
| **Cure Programs** | 10-Day Dry Program switch, 10-Day Program Status |
| **Status & Indicators** | Chamber Status (Cooling / Heating / Idle / Frost Guard / Dry Floor / Over-Temp / Sensor Fault), Frost Floor Active, Status LED Enable |
| **Setup & Tuning** | Set-once knobs: frost floor, safety ceiling, dry floor, deadband, 10-Day Program Day (manual day jump), Cool Gain, and PID Kp/Ki/Kd (changes apply instantly, no reflash); autotune, condensation-clear and bias-reset buttons |
| **Diagnostics** | Firmware version, IP address, Controller Online, Peltier duty, Dew Point Error, Cool Bias, PID heat output and integral, Chamber Fans, WiFi signal, uptime, Restart Controller |

A dark-mode toggle sits in the top-right corner and follows the system preference by default.

The web UI runs entirely from the ESP32 flash — no internet required after first compile.

---

## 5. OLED display

If you wired an SSD1306 OLED to GPIO21/22 (see `docs/display-plan.md`), it starts on the main page and refreshes every 5 seconds. Press the **BOOT button** (GPIO9, on the DevKit board) to step to the next page. Pages don't change on their own.

| Page | Content |
|---|---|
| **Main** | Temperature °C + RH % (large); dew point vs target (`SP`, with `*` when the soft humidity floor has raised it); DP error + chamber status; bottom row: frost banner, program day + temp target, or standby |
| **Control** | Humidity control mode, temp setpoint (°C), frost and dry floors, WiFi signal |
| **Programs** | 10-Day Dry program status, DP error |

---

## 6. Add to Home Assistant

1. **Settings → Devices & Services → Add Integration → ESPHome**
2. Enter `espcure.local` (or IP address)
3. Enter the `api_encryption_key` from your `secrets.yaml`
4. All entities appear under the **EspCure** device

### Import the dashboard

A complete 5-tab Lovelace dashboard is at `docs/ha-dashboard.yaml` and needs no extra cards. If you use HACS, `docs/ha-dashboard-mushroom.yaml` is an alternative built on five HACS frontend cards; install them first: Mushroom, mini-graph-card, ApexCharts card, Plotly Graph Card and card-mod.

1. **Settings → Dashboards → Add Dashboard**
2. Give it a name (e.g. "EspCure"), toggle **Show in sidebar**
3. Open the new dashboard, click the **⋮ menu → Edit → Raw configuration editor**
4. Paste the contents of `docs/ha-dashboard.yaml` and save

---

## 7. First-run checklist

- [ ] `esphome config espcure.yaml` passes with zero errors
- [ ] `http://espcure.local` loads and shows live sensor values
- [ ] Chamber temperature reads a plausible value
- [ ] Chamber humidity reads a plausible value
- [ ] Chamber Fans switch on whenever the Peltier or heater runs (and stay on while the program is active)
- [ ] Status LED shows purple when idle (no program running)
- [ ] OLED displays temperature and RH on Page 1 (if connected)
- [ ] Climate entity shows target 17.2 °C
- [ ] Dew-point humidity mode is active by default
- [ ] 10-Day Dry Program switch is OFF by default
- [ ] HA device shows all entities after integration is added
- [ ] **Sensor-fault bench test**: with the chamber running, unplug the SHT sensor's lead **at the sensor end**, leaving the OLED connected (they share the I²C bus). Within about 2.5 minutes, Chamber Status should show **Sensor Fault**, the OLED **SENSOR FAULT**, and PID Heat Output and Peltier Duty should both read 0. Plug it back in, and control resumes on its own.

---

## 8. Time sync (mostly automatic)

Cure-program day advancement is anchored to the program's start time and needs a valid clock. It is resilient: Home Assistant and internet time (SNTP) both set the same device clock, so either source keeps it valid, and missed ticks self-heal.

Days are counted in elapsed hours (UTC), so the timezone doesn't affect the program. Setting it correctly in **Settings → System → General → Time zone** still keeps logs and history readable.

If neither HA nor internet NTP is reachable, the program pauses day advancement until a time source becomes valid. No days are lost.

---

## 9. Calibrate sensors

After the chamber has been running for 30 minutes, follow `docs/calibration.md` to apply temperature and humidity offsets. The SHT45 reads within ±0.1 °C from the factory but mounting position and airflow introduce small errors.

---

## 10. Subsequent OTA updates

After the first USB flash, all future updates are wireless:

```bash
esphome run espcure.yaml --device espcure.local
```

---

## Fallback / Recovery

If the ESP32 loses WiFi or cannot reach HA:
- It broadcasts a **`EspCure-Setup`** fallback WiFi AP (password: `ap_password` from secrets)
- Connect to this network and browse to `http://192.168.4.1`
- The controller continues operating with last-known setpoints during WiFi outage
- OTA and web UI remain available on the fallback AP
