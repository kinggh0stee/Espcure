# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## What this is

**EspCure** — an open-source DIY cannabis curing chamber controller built on ESPHome and ESP32-C6. Inspired by the Cannatrol and the thermoelectric wine-cooler modification documented at rollitup.org. The base hardware is a Honeywell thermoelectric (Peltier) fridge with its original control board bypassed and replaced by an ESP32-C6.

**Control topology** (key mental model): the **Peltier chases dew point**, and cold-plate condensation is the dehumidifier. Its effective target is the setpoint, raised by a temperature-aware soft humidity floor when the chamber is warm. The **heater chases temperature** with a heat-only PID. There is no active temperature *cooling*: chamber temp floats (typically ~17–19 °C), and the heater only holds the floor.

Capabilities:
- **Selectable chamber sensor**: SHT31 (`sht3xd`) or SHT45 (`sht4x`), both at I²C 0x44, chosen via the `sht_platform` substitution at the top of `espcure.yaml`. No wiring change. **SHT45 (`sht4x`) is the shipped default**; the SHT31 lines are kept commented directly below for a one-step swap-back.
- **Heat-only PID** temperature control with live tunable Kp/Ki/Kd (default target 17.2 °C / 63 °F). Heater rarely runs.
- **Peltier cold-plate dehumidification** — the TEC runs continuous 0–100% duty (15 Hz ledc) driven by the self-tuning Allende cooling loop; there is no external dehumidifier relay
- **Humidity control by dew point** (self-tuning Allende: proportional + adaptive bias, Dew Point Deadband default ±0.1 °C). A VPD mode exists in the code but is `internal: true` (hidden from the web UI and HA, not user-selectable) — see the web-UI declutter note below
- Dew point derived sensor (+ an internal VPD sensor, still computed but no longer shown anywhere); **Dew Point Target** sensor (the effective target the loop chases); Dew Point Error diagnostic (dew point − target)
- **Humidity floors** (`min_chamber_rh`, default 55 %), two layers:
  - **Soft floor**: the 20 s loop raises its dew-point target to the DP that gives floor + 3 % RH at the **2 h average** chamber temperature (`chamber_t_slow`). The program's DP targets assume ~17 °C, and a warmer chamber is drier air at the same DP.
  - **Hard floor**: the Peltier is forced off below the floor until floor + 3 %.
- **Renameable / multi-unit** — `device_name`/`friendly_name` substitutions set the mDNS hostname and HA entity prefix per unit; optional `mac_suffix: "true"` appends the MAC for batch flashing. `fw_version` substitution is the single source of truth for the firmware version (feeds `esphome.project.version` + the Firmware Version text sensor).
- **10-day dry program** (dew point, epoch-anchored): day 0 ramps 15.6 °C, day 1 reaches 13.9 °C, days 2–5 hold 12.2 °C, days 6–9 hold 11.1 °C, day ≥10 auto-off. Self-heals missed ticks (outages, reboots). HA time and SNTP both set the same system clock. Manual day edits apply within 60 s. Program start/stop is flushed to flash within ~2 s.
- **High-temp safety ceiling** (`max_chamber_temp`, default 27 °C): forces the Peltier on above the limit, since the heat-only PID can't cool. Chamber Status shows "Over-Temp".
- Chamber Status text sensor (Sensor Fault / Frost Guard / Over-Temp / Dry Floor / Cooling / Heating / Idle, in that priority)
- Software frost floor (forces Peltier off if chamber air drops below configurable floor, default 4 °C; heater keeps running)
- **SSD1306 OLED display**: 3 pages, with no auto-cycle; only the BOOT button (GPIO9) changes page.
  - Page 1: temp/RH large, dew point vs effective target (`SP x.x°C*`, with `*` when the soft floor raised it), DP error/status, and a context-aware bottom row.
  - Page 2: control settings.
  - Page 3: program status.
  - No VPD on the display anymore.
- **WS2812 RGB LED** (GPIO8, built-in) — **cure-progress indicator** at half power: idle=purple, active program fades **blue→green by day**, cured=solid green, frost=white blink (safety override). The light is `internal: true`; the **Status LED Enable** switch is the single on/off control. Painted by the `paint_status_led` script.
- Home Assistant integration via encrypted native API (device_class + state_class on all sensors); two ready-to-import Lovelace dashboards — `docs/ha-dashboard.yaml` (zero dependencies) and `docs/ha-dashboard-mushroom.yaml` (Mushroom/HACS edition)
- Diagnostic sensors: Firmware Version, Peltier (Dehumidify) Duty (%), Dew Point Error, Cool Bias (Allende), PID Heat Output, PID Integral, uptime, WiFi signal
- Device-hosted web UI at `http://espcure.local` — `web_server` v3, dark mode toggle, entities in 6 sorting groups (Climate & Temperature, Humidity & Dew Point, Cure Programs, Status & Indicators, Setup & Tuning, Diagnostics); no HA required. **Web-UI declutter:** `entity_category: config`/`diagnostic` does NOT hide entities from the device web page (it only tucks them away in HA), so the page is decluttered by (a) grouping set-once knobs into the bottom "Setup & Tuning" + "Diagnostics" groups and (b) `internal: true` on never-used entities (the whole VPD suite, the `page_button` BOOT sensor, the `humidity_control_mode` text) — `internal: true` removes from BOTH the web page and HA
- OTA updates, fallback AP
- GitHub Actions CI validates `esphome config` and **compiles both sensor variants** (SHT31 + SHT45, each with its own heater statements) on every PR that touches the firmware

## Repository layout

```
espcure.yaml            Main ESPHome configuration
secrets.yaml.example    Template — copy to secrets.yaml (gitignored)
requirements.txt        Python deps — pins esphome==2026.5.3 for CI parity
requirements-docs.txt   Docs deps — pins mkdocs-material>=9.5
mkdocs.yml              MkDocs config; site published to GitHub Pages
README.md               Project overview and feature list
CHANGELOG.md            Release history (Keep a Changelog format)
TODO.md                 Project TODO list (prioritized)
docs/
  index.md              Docs home page (MkDocs entry point)
  hardware.md           BOM, pinout, wiring guide
  setup.md              First-flash and HA integration guide
  calibration.md        Sensor offset calibration procedure
  pid-tuning.md         PID autotune and manual tuning guide
  cooling-loop.md       Allende Peltier loop: how it works, humidity floors, Cool Bias meaning, tuning
  cure-programs.md      Cure programs (10-day dry) and HA automations
  ha-dashboard.yaml     Ready-to-import Lovelace dashboard (zero HACS dependencies)
  ha-dashboard-mushroom.yaml  Alternative dashboard built on HACS cards (Mushroom, mini-graph-card, ApexCharts, Plotly Graph Card, card-mod)
  display-plan.md       Display hardware options, wiring, ESPHome config skeleton
  wiring_diagrams.py    Pillow script that renders wiring_control.png + wiring_power.png
  wiring_control.png    Control-side wiring diagram (embedded in hardware docs)
  wiring_power.png      12 V power-side wiring diagram (incl. every fuse + rating)
  sht_wiring.py         Pillow script that renders sht_wiring.png (chamber-sensor wiring)
  sht_wiring.png        SHT45/SHT31 wiring diagram
  assets/
    favicon.svg         Docs site favicon
  stylesheets/
    extra.css           Custom CSS for MkDocs Material theme
  overrides/
    home.html           Custom home-page template
.github/
  workflows/
    validate.yml        ESPHome CI: `esphome config` + matrix compile of both sensor variants (PRs + main pushes)
    docs.yml            Auto-deploy MkDocs to GitHub Pages on push to main
    docs-check.yml      `mkdocs build --strict` on PRs touching docs/mkdocs (broken links/anchors fail)
.claude/
  agents/               Sub-agent definitions (see below)
  settings.json         Permissions
```

## Primary config file

All ESPHome work lives in **`espcure.yaml`**. Key sections:

| Section | Purpose |
|---|---|
| `substitutions` (device identity) | `device_name`/`friendly_name` — per-unit hostname (`http://<device_name>.local`), HA entity prefix, setup-AP SSID. `mac_suffix` (default `"false"`) appends the MAC for batch flashing. `fw_version` — single source of truth for the firmware version; **bump it on every release** (feeds `esphome.project.version` + the Firmware Version text sensor). |
| `substitutions.sht_platform` | Chamber sensor select: `sht3xd` (SHT31) or `sht4x` (SHT45); **ships as `sht4x`** with the SHT31 lines commented inline. Swap also sets the `sht_heater_on`/`sht_heater_off` substitutions (heater API differs) — no lambda editing. CI compiles both variants. |
| `wifi.power_save_mode: none` | Keeps the radio always-on. Do NOT remove — ESP-IDF's default modem sleep gets the device evicted by some APs (~15 min disconnect flaps, notably Ubiquiti). |
| `climate.pid` | **Heat-only** temperature PID (heater chases temp), named "Temperature Control" — defaults Kp=0.35, Ki=0.005, Kd=1.2; deadband ±0.5 °C; default target 17.2 °C (63 °F); heater target held ≥ 1 °C below `max_chamber_temp` **on the device**: an `on_control` lambda clamps every request (web UI/REST, HA, lambdas, boot restore — all go through `ClimateCall::perform()`, whose control callbacks run before validation), and `max_chamber_temp`'s on_value pulls the target down when the ceiling is lowered. The clamp is gated on `id(max_chamber_temp).has_state()`: `Number::state` has no initializer and is **not** NaN before the number publishes, so don't replace the gate with a NaN check. The first-boot default (no saved state) is assigned without `on_control`, so `default_target_temperature` must stay below 21 °C (lowest ceiling 22 − 1). `visual.max_temperature: 26 °C` additionally caps the UI/HA slider. On boot it is set to `mode: HEAT`. |
| `output.ledc` (peltier) | 15 Hz; both TECs in parallel on GPIO18. **Not a PID output** — driven by the 20 s Allende loop as continuous duty 0.0–1.0. |
| `output.ledc` (heater) | 15 Hz; PTC element on GPIO19; `heat_output` of the PID |
| `interval` (20 s) | **Allende self-tuning cooling loop**: drives the Peltier with continuous duty (0.0–1.0), proportional output plus adaptive bias learning. Outputs the `peltier_duty` global + `peltier_output` LEDC. Each tick first refreshes state that never touches the Peltier: dry-floor hysteresis (`dry_floor_active`), the 2 h temperature average (`chamber_t_slow`), the effective target (`dp_target` = max(setpoint, DP giving floor + 3 % RH at `chamber_t_slow`)) and the over-temp latch (`overtemp_active`, 1 °C hysteresis). Then the priority chain: frost guard → high-temp ceiling (while `overtemp_active`) → dew-point mode → sensor fault → dry floor → Allende math vs `dp_target`. Sub-1 % **or NaN** output is rounded to 0 (`if (!(out >= PELTIER_ON_EPS))`), and a NaN bias resets to 1.0. VPD control is internal/dead (entities untouched for a one-line revert). |
| `interval` (60 s) | Frost-guard loop — forces Peltier off below the floor via `frost_active` global; heater keeps running. Coordinates with the 20 s Allende loop (short-circuit on frost). |
| `interval` (2 s) | Fan control + LED refresh — fan ON when a cure program is active (`dry10_program_active`) **or** `peltier_cooling` (from the 20 s Allende loop) **or** heater heating (continuous circulation during programs); then calls the `paint_status_led` script. The LED painter is **edge-triggered** via the `led_state` global and gated by `switch.status_led_enable`. |
| `switch.fan_relay` | GPIO5 — fan rail SSR; runs continuously while a cure program is active, else ON when Peltier cooling or heater heating. Always commanded ON in the same lambda as the Peltier (hot-side airflow). |
| `switch.status_led_enable` | Gates the 2 s status-LED loop (default ON). OFF turns the WS2812 off and stops the loop driving it; fan control is unaffected. |
| `time` (homeassistant + sntp) | Both platforms set the **same** ESP32 system clock (whichever synced last wins), so either one keeps it valid. Day math uses the UTC epoch only, so the source and timezone don't matter. No cron: day advancement runs every 60 s via the epoch-anchored interval (restored `dry10_start_epoch`). |
| `number.*_setpoint` | User-facing setpoints exposed to HA and web UI. `dew_point_hysteresis` (renamed on UI to "Dew Point Deadband") default 0.1 °C: now serves dual roles in Allende loop — (a) gates bias adaptation (`\|error\| > deadband`), and (b) triggers satisfied-cutoff (force Peltier to 0 if `error < -deadband`). Both are measured against the effective target `dp_target`. `restore_value: true` — existing units keep their stored value across OTA updates. |
| `number.min_chamber_temp` / `number.max_chamber_temp` | Frost floor (default 4 °C) and high-temp safety ceiling (default 27 °C). `max_chamber_temp`'s on_value clamps the heater target to ceiling − 1 °C if it is now above that. |
| `number.min_chamber_rh` | Dry floor (default 55 %, range 30–60 %), two layers. **Soft**: the 20 s loop's target is raised to hold floor + 3 % RH at `chamber_t_slow`. **Hard**: below the floor itself the Peltier is suspended until RH recovers 3 % above the floor, with the bias integrator frozen. Max 60 so the soft floor (63 %) stays below the cure hold's 67 % at 17.2 °C. |
| `number.allende_cool_gain` | Proportional gain for the Allende cooling loop (default 0.03125, range 0.0–0.2, unit 1/°C). It adds `gain × error` to the 0.5 baseline before the bias multiplies it, about 3 % duty per °C at bias 1. It rarely needs changing, and a pinned bias reflects load, not gain. |
| `number.pid_k*` | Live PID tuning — `on_value` calls `set_control_parameters` |
| `number.vpd_setpoint` / `number.vpd_hysteresis` | VPD control setpoints (kPa) for VPD mode |
| `global.peltier_cooling` | bool — single source of truth for "Peltier is condensing" (float outputs can't be read back); read by the 2 s fan control loop. |
| `global.peltier_duty` | float (0.0–1.0) — mirrors the last Allende loop output written to `peltier_output` LEDC. Updated every 20 s; read by the `peltier_output_pct` sensor to expose duty as a diagnostic percentage. `restore_value: false` — no persistence needed (derived from real-time loop state). |
| `global.cool_bias` | float (0.0–3.0, restored): the Allende adaptive-bias integrator. It starts at 1.0, drifts ±0.01 every 20 s if `\|error\| > deadband`, and is clamped 0–3. It **settles at ≈ 2× the duty needed** (output ≈ 0.5 × bias at zero error). Pinned at 3 means over capacity (normal on day 1 with wet material); pinned at 0 means drying on its own; gain/deadband fix neither. It is frozen whenever any guard (frost, ceiling, mode off, sensor fault, dry floor) holds. It survives reboots (`restore_value: true`), is read by the `cool_bias_sensor` diagnostic, and the "Reset Cool Bias" button resets it to 1.0. |
| `global.dry10_start_epoch` | uint32_t (restored): 10-Day Dry program start timestamp (epoch seconds). Set on the first valid-time tick after the program is enabled, and re-anchored by manual day edits. Authority for elapsed-day computation. |
| `global.dry10_day_internal` | bool: marks the 60 s interval's own writes to `dry10_day`. The interval sets it true immediately before writing; `dry10_day`'s on_value consumes (clears) it, so only genuine manual/external edits are recorded. Number writes always fire on_value (`Number::publish_state` has no dedup), so the flag can't go stale. |
| `global.dry10_manual_day` | int (-1 = none): a manual "10-Day Program Day" edit waiting to be applied. The on_value records it while the program is ON (ignored when OFF, including the boot-time restore, which runs before the switch). On its next valid-time tick the 60 s interval sets `dry10_start_epoch = now − N × 86400` and flushes prefs. In the same tick, through a local `apply_now` flag, it re-applies that day's setpoint, or completes at day ≥ 10, even though the day number didn't change. Lazy on purpose: an edit made before the clock is valid is applied later, not lost. |
| `global.dry_floor_active` | bool: hard dry-floor flag (RH < `min_chamber_rh` → set; RH > floor + 3 → clear). Evaluated at the **top** of every 20 s tick, before any guard can return, and acted on at step 5 (Peltier off). Mirrors `frost_active` on the humidity side. |
| `global.overtemp_active` | bool: the over-temp **latch**. It is set when chamber T > `max_chamber_temp`, and cleared only when T < max − 1 °C or the reading is NaN. While set, step 2 forces the Peltier to 100 % with the fan ON. The 1 °C hysteresis stops a hot room flipping the TECs full-on/off every few minutes. Drives Chamber Status "Over-Temp". |
| `global.dp_target` | float (NAN until the first tick): the effective dew-point target the 20 s loop chased last tick. Mirrored by the `dew_point_target` sensor, `dew_point_error`, and OLED page 1. |
| `global.chamber_t_slow` | float (NAN until the first valid reading; not restored): EMA of chamber temperature, `+= (t − slow) × 20/7200` per tick (~2 h time constant). After 90 consecutive NaN ticks (30 min) it is set back to NAN, so it re-seeds from the next reading; the count is a `static` counter in the 20 s lambda. Used for the soft floor **instead of the live temperature**: the Peltier cools the chamber, so a live-T target would fall as soon as it ran (positive feedback through the bias → full-on/full-off limit cycles in simulation). |
| `script.flush_prefs` | `mode: restart`, 2 s delay, then `global_preferences->sync()`. Forces restored values to flash after a program toggle or re-anchor, instead of waiting for the 5 min `flash_write_interval` batch. Without it, a power cut within 5 min of stopping a run restored "ON + anchor" and resumed it. The 2 s delay lets restoring globals (polled every 1 s) queue their new values first. |
| `sensor.dew_point_target` | Template sensor (Humidity & Dew Point group) exposing `dp_target`. Equals the setpoint unless the soft floor raised it. |
| `switch.dry10_program_active` | 10-day dew-point dry program |
| `switch.use_dew_point_control` | Dew Point mode toggle (default ON; mutual-exclusive with VPD mode) |
| `switch.use_vpd_control` | VPD mode toggle — now `internal: true` (hidden from web UI + HA, not selectable). VPD branch was removed from the cooling loop; VPD entities remain in the file for a one-line revert. |
| `button` (Autotune / Restart / Clear Sensor Condensation / Reset Cool Bias) | PID autotune, controller restart, sensor condensation-clear, Allende bias reset. Heater statements come from the `sht_heater_on`/`sht_heater_off` substitutions. On the SHT31 that is a real ~1 s heater pulse via the raw commands `write_command(0x306D/0x3066)`; on the SHT45 it is a no-op fresh read (no on-demand heater API). "Reset Cool Bias" sets `cool_bias` back to 1.0. |
| `text_sensor.chamber_status` | Human-readable operating state, in priority order: Sensor Fault (temp or RH NaN, i.e. 95 s sensor timeout, or up to ~half a minute after boot) → Frost Guard → Over-Temp → Dry Floor → Cooling → Heating → Idle |
| `web_server.sorting_groups` | 6 UI groups (Climate & Temperature, Humidity & Dew Point, Cure Programs, Status & Indicators, Setup & Tuning, Diagnostics) — every visible entity sets `sorting_group_id` + `sorting_weight`. Essentials on top; all `entity_category: config` knobs cluster in "Setup & Tuning", diagnostics last. NOTE: `entity_category` does NOT hide entities from the web page (HA-only); web declutter = grouping + `internal: true`. |
| `light.status_led` | WS2812 RGB LED (GPIO8), `internal: true` — driven only by the `paint_status_led` script. On/off via `switch.status_led_enable` (the single user control). |
| `script.paint_status_led` | Shared LED painter = **cure-progress**: idle purple@0.5, active program fades blue→green (`rgb(0, day/total, 1-day/total)`; total 10), `cure_complete` → solid green, frost → white blink (priority override). Called by the 2 s interval, instantly by the `status_led_enable` switch and the day-counter `on_value`, and edge-triggered via `led_state` (key encodes program+day) so the Frost Blink pulse isn't restarted. |
| `global.cure_complete` | bool (restored) — set when a program auto-completes (the 60 s day-advancement interval's completion branch), cleared on program start. Holds the LED solid green ("cured") after the program switches off. |
| `text_sensor` (Firmware Version) | Diagnostic sensor showing `${fw_version}` on the web UI + HA — confirms what's flashed without reading boot logs |
| `display.oled` (pages) | SSD1306 OLED, 3 pages. Only `page_button` (GPIO9) changes page; there is no auto-cycle, and content refreshes every 5 s. Page 1: with no temperature reading it shows `Sensor init...` in the first minute after boot and `SENSOR FAULT` later (95 s sensor timeout). Otherwise: T+RH large; DP vs effective target (`SP x.x°C*`, with `*` when `dp_target` > setpoint); DP error + chamber status; context-aware bottom row (frost / program day + temp target / standby). No VPD shown. The Roboto font uses ESPHome's default glyph set: Latin plus `°`, `—` and `*`, but **no `→`**. |
| `esp32_improv` | BLE WiFi provisioning; BOOT button (GPIO9) is the authorizer |
| `improv_serial` | Serial WiFi provisioning (USB fallback) |

## Build & flash

```bash
# Install ESPHome — use requirements.txt to match the CI-pinned version
pip install -r requirements.txt

# Validate config
esphome config espcure.yaml

# First flash (USB)
esphome run espcure.yaml

# Subsequent OTA
esphome run espcure.yaml --device espcure.local
```

**Never flash without running `esphome config` first** — it catches YAML errors.

**Always install with `pip install -r requirements.txt`** — pins `esphome==2026.5.3`, matching `validate.yml`. Installing a different version can produce parse differences that only surface in CI.

On **Windows**, the same commands work from PowerShell inside a venv (`py -m venv venv; .\venv\Scripts\Activate.ps1`); if `esphome` isn't on PATH, call it as `py -m esphome config espcure.yaml`. Use `Copy-Item secrets.yaml.example secrets.yaml` instead of `cp`. See `docs/setup.md` for the full cross-platform flow.

### Docs site

```bash
# Local preview
mkdocs serve

# Deploy to GitHub Pages (maintainers only — CI does this automatically)
mkdocs gh-deploy
```

The docs site is automatically deployed by `.github/workflows/docs.yml` on every push to `main`.

## GitHub Actions CI

| Workflow | File | Trigger | What it does |
|---|---|---|---|
| ESPHome Validate | `.github/workflows/validate.yml` | PR or push to `main` touching `espcure.yaml`, `secrets.yaml.example`, `requirements.txt`, or the workflow itself; also manual `workflow_dispatch` | Writes a placeholder `secrets.yaml` and runs `esphome config espcure.yaml`. Then a **matrix compile job** builds firmware for both `sht_platform` values. The SHT31 run overrides the heater substitutions to the real `write_command(0x306D/0x3066)` statements; the SHT45 run overrides them to `";"`. Both heater paths are therefore compiled. The PlatformIO/ESP-IDF toolchain is cached. |
| Deploy Docs | `.github/workflows/docs.yml` | Push to `main` (any file) or manual `workflow_dispatch` | Installs `requirements-docs.txt`, runs `mkdocs gh-deploy --force` to GitHub Pages |
| Docs Check | `.github/workflows/docs-check.yml` | PR touching `docs/**`, `mkdocs.yml`, `requirements-docs.txt` or the workflow; manual `workflow_dispatch` | `mkdocs build --strict`. The `validation:` block in `mkdocs.yml` makes broken page links, links to pages outside the nav and missing `#anchors` warnings, so they fail the PR. Run it locally before pushing doc changes. |

No real credentials are stored in the repo. The dummy `api_encryption_key` used in CI is a valid base64-encoded 32-byte value so the ESPHome parser accepts it.

## Development rules

1. **Route work to the matching agent** before making non-trivial changes (see table below).
2. Validate with `esphome config espcure.yaml` after every edit.
3. All electrical/safety changes require `safety-reviewer` sign-off.
4. Keep `secrets.yaml.example` in sync with any new `!secret` keys added.
5. Don't hard-code WiFi credentials, API keys, or passwords — always use `!secret`.
6. The Peltier (`peltier_output`, GPIO18) is written **only** by the 20 s Allende loop lambda and the 60 s frost-guard lambda (which only ever forces 0). Never add it back as a climate `cool_output`. The 20 s loop rounds sub-1 % duty to 0, so whenever the Peltier output is nonzero the fan must be commanded ON in the same lambda (hot-side airflow). The `peltier_cooling` global tracks this state for the 2 s fan loop.
7. PID `kp`/`ki`/`kd` changes must be documented in `docs/pid-tuning.md`.
8. Install dependencies with `pip install -r requirements.txt` (not bare `pip install esphome`) to stay in sync with the CI-pinned ESPHome version.
9. Update `CHANGELOG.md` for any user-facing change — new entities, behaviour changes, removals. Follow Keep a Changelog format (`### Added / Changed / Fixed / Removed` under `## [Unreleased]`).
10. Any non-ASCII glyph in a `text_sensor` or `display` lambda must be written as terminated hex byte escapes (e.g. `\xc2\xb0""C` for `°C`). See the UTF-8 gotcha below — an unterminated escape produces invalid UTF-8 that crashes the HA API connection.
11. New entities should declare a `web_server: sorting_group_id` + `sorting_weight` so they land in the right web-UI group.
12. Bump the `fw_version` substitution (top of `espcure.yaml`) on every release — it is the single source of truth for the version shown in boot logs, HA device info, and the Firmware Version sensor.

## Sub-agents

| Agent | Model | Role |
|---|---|---|
| `plan` | **opus** | Architecture, approach, significant design decisions |
| `esphome-dev` | sonnet | YAML edits, component config, automations, lambdas |
| `hardware-advisor` | **opus** | BOM, component selection, wiring, voltage/current safety |
| `pid-tuner` | sonnet | PID coefficient analysis, autotune interpretation, control loop |
| `safety-reviewer` | **opus** | Electrical safety, frost protection logic, thermal runaway review |
| `docs-writer` | haiku | README, hardware docs, setup guides, cure-program docs |
| `ha-integration` | haiku | Home Assistant dashboard YAML, HA automations, Lovelace cards |
| `senior-reviewer` | **opus** | Final review gate for major changes — audits correctness, safety compliance, secrets hygiene, and doc sync |
| `ci-checker` | sonnet | Pre-push validation — runs `esphome config`, checks safety invariants, scans for leaked secrets |

### Mandatory workflow

1. For any non-trivial change: consult `plan` (opus) for approach.
2. Route implementation to the matching specialist agent.
3. Run `ci-checker` to validate config, secrets, and safety invariants before pushing.
4. Electrical or safety-touching changes → `safety-reviewer` before done.
5. Update relevant docs via `docs-writer` if behavior changed.
6. Run `senior-reviewer` as the final gate before any major change is merged.

## Key constraints & gotchas

- **Peltier and heater outputs**: Both use `ledc` at 15 Hz (`peltier_output` GPIO18, `heater_output` GPIO19). At 15 Hz the TEC junction sees average power rather than thermal cycling, which reduces junction fatigue vs slow_pwm. Do not switch these to `slow_pwm` or reduce below ~10 Hz.
- **3 outputs use SSR-40 DD**: Fan rail (GPIO5), TEC cooling (GPIO18), heater element (GPIO19) — all DC-DC solid-state relays. No mechanical relay modules. SSR-40 DDs must be on heatsinks when carrying > 5 A. GPIO23 (formerly a dehumidifier relay) is now free/unused.
- **Fusing (`docs/hardware.md`)**: separate branch fuses for Peltier (15 A, 14 AWG), heater (7.5 A, 16 AWG), fan rail (2 A) and buck input (1–2 A), plus a 20 A main fuse on 12 AWG (feed and negative return). Measure the total current: above 16 A, use 25 A on 10 AWG, within the PSU rating.
  - **The heater and the fans must never share a fuse.** A blown shared fuse would kill the fans while the TECs keep running with no hot-side airflow, and the firmware can't detect a dead fan.
  - Recommended: a normally-closed thermal cutoff (KSD301-type, ~60–70 °C, DC-rated, preferably **manual-reset**) on each TEC heatsink, in series with that TEC.
  - Any wiring/fuse change needs `safety-reviewer` sign-off.
- **3.3 V GPIO → SSR-40 DD**: ESP32-C6 outputs 3.3 V; SSR-40 DD spec minimum is 3 V. Verify each SSR triggers reliably at 3.3 V before final install. If marginal, add a 2N2222 NPN driver on the control line.
- **Heat-only PID / no active cooling**: the PID only drives the heater. Temperature has no active cooling path — the chamber floats (typically ~17–19 °C) and the heater holds the floor. The **only** downward authority is the humidity-driven Peltier plus the high-temp safety ceiling (`max_chamber_temp`, default 27 °C), which forces the Peltier on above the limit. Do not re-add `cool_output` to the PID.
- **No cold-plate sensor**: There is no DS18B20. Frost protection is software-only: if `chamber_temp` drops below `min_chamber_temp` (default 4 °C), the **Peltier is forced off** until the chamber recovers 2 °C above the floor. The heat-only PID keeps running (heating aids recovery). The `frost_active` global tracks this state and short-circuits the 20 s Allende loop.
- **GPIO reference**:

  | GPIO | Function |
  |---|---|
  | GPIO5 | Fan rail SSR-40 DD (on when Peltier cooling or heater heating) |
  | GPIO8 | WS2812 RGB LED (built-in DevKitC-1 LED) |
  | GPIO9 | BOOT / page button — OLED page cycle + BLE provisioning authorizer |
  | GPIO10 | Free — claimed by *either* the optional cold-plate DS18B20 (DATA + 4.7 kΩ pull-up) *or* the ST7789 TFT DC line (`docs/display-plan.md`), not both |
  | GPIO18 | Peltier (cooling) SSR-40 DD — `ledc` 15 Hz; driven by the 20 s Allende cooling loop |
  | GPIO19 | Heater SSR-40 DD — `ledc` 15 Hz; `heat_output` of the PID |
  | GPIO21 | I²C SDA (SHT45 + SSD1306) |
  | GPIO22 | I²C SCL (SHT45 + SSD1306) |
  | GPIO23 | Unused (formerly dehumidifier relay) |

- **Shared I²C bus**: the chamber sensor (SHT31/SHT45, address `0x44`) and SSD1306 OLED (address `0x3C`) share GPIO21/GPIO22. Do not add a second `i2c:` block — add new devices to the existing bus with their own `address:` key.
- **Humidity loop drives the Peltier**: the 20 s Allende loop outputs continuous duty (0.0–1.0) to chase the effective dew-point target (`dp_target`) via a self-tuning proportional + adaptive-bias controller. Cooling the cold plate below the dew point condenses moisture out of the air. The loop learns the duty the chamber needs (the `cool_bias` global, ≈ 2× that duty), which reduces manual tuning. The `peltier_cooling` global tracks demand (float outputs can't be read back). Sub-1 % **and NaN** duty is rounded to 0 (a NaN bias resets to 1.0), and any nonzero output turns the fan on in the same lambda (hot-side airflow). Each tick, before the chain, refreshes the dry-floor flag, the 2 h temperature EMA, the target and the over-temp latch (1 °C hysteresis). Loop priority: frost guard → high-temp ceiling (while latched; Over-Temp) → dew-point mode → sensor fault (temp, RH or dew point NaN) → hard dry floor → Allende math. VPD mode is internal/dead, but its code is untouched for a one-line revert.
- **Soft humidity floor (v1.7.0)**: `dp_target = max(dew_point_setpoint, DP giving (min_chamber_rh + 3) % RH at chamber_t_slow)`, with the same Magnus constants as the `dew_point` sensor.
  - Why it exists: the program's DP targets assume a ~17 °C chamber, and EspCure can't cool. The 11.1 °C cure hold is 67 % RH at 17.2 °C but 56.5 % at 20 °C and 50 % at 22 °C. It engages above ~19.6 °C during the cure hold with the default floor.
  - **Do not switch it to the live chamber temperature.** The Peltier cools the chamber, so a live-T target drops as soon as the Peltier runs. That positive feedback through the bias integrator produced full-on/full-off limit cycles in simulation, no better than v1.6.1; the 2 h EMA fixed it (RH 57.9 ± 0.1 % in a 22.5 °C room, zero hard-floor trips).
  - The hard floor stays as the backstop, for fast warm-ups and drying the Peltier didn't cause.
- **Cure programs**: The 10-day dry program is epoch-anchored (restored `dry10_start_epoch`). Day advancement runs every 60 s and computes elapsed days from the system clock (set by HA time or SNTP; both feed the same clock). Self-heals missed ticks and multi-day outages (catch-up jumps directly to the correct day). If the clock isn't valid yet, days don't advance until it is. Day counter uses `restore_value: true` — restarting ESPHome does not reset it.
- **⚠️ Boot-restore re-fires `on_turn_on`**: ESPHome template switches call `turn_on()` when restoring a saved ON state at boot, which fires the `on_turn_on` automation. The `dry10_program_active` switch's fresh-start resets are therefore guarded by an epoch sentinel. Those resets are: cure_complete cleared, any pending manual day dropped, day→0, setpoint→15.6, temp target 17.2, Dew Point mode ON. The epoch itself is zeroed by `on_turn_off`, not here. The guard is: `if (id(dry10_start_epoch) != 0) return;` — a restored in-flight program (nonzero anchor, restored at priority 800 before the switch fires at 798) resumes untouched, while a genuine OFF→ON enable (anchor zeroed by `on_turn_off`) resets. **Do not remove this guard** and do not split the on_turn_on back into a YAML action list (the guard's early return must skip everything). Any new restored switch with side-effecting `on_turn_on` needs the same consideration. Both `on_turn_on` (fresh path) and `on_turn_off` call `flush_prefs`. Restored values are otherwise batched to flash every 5 min, so without the flush a power cut shortly after stopping a run restored "ON + anchor" and the guard resumed the stopped run.
- **10-day dry program** (epoch-anchored, 60 s interval): `dry10_day` counter (0–10) represents actual days elapsed since program start, not calendar days. The interval computes `elapsed = (now_timestamp - dry10_start_epoch) / 86400` and updates the dew-point setpoint: day 0 → 15.6 °C (ramp origin), day 1 → 13.9 °C (mid-ramp), days 2–5 → 12.2 °C, days 6–9 → 11.1 °C, day ≥10 → auto-off. Program start also sets temp target 17.2 °C (63 °F).

  **Manual edits** to `dry10_day` re-anchor the schedule, so setting day N is equivalent to restarting N days ago:

  - The on_value only *records* the edit (`dry10_manual_day`).
  - The 60 s interval re-anchors and applies that day's setpoint (or completes at day 10) on its next valid-time tick, within 60 s. Before v1.7.0 the setpoint waited for the next day boundary, up to 24 h.
  - **Completion always writes the 11.1 °C cure hold** before switching the program off. Without that, a manual day 10, or an outage catch-up past day 10, completed with the stage it jumped from still active (up to 15.6 °C DP, ~90 % RH) while the LED said "cured".
  - While a run is in progress, the interval is the only writer of `dry10_day` and of the program's setpoint. The switch's fresh-start path also writes both (day 0 / 15.6 °C) when a run starts.

  The `dry10_program_status` text sensor exposes progress (`Ramp to 12.2°C` / `Dry 12.2°C` / `Cure 11.1°C`). The dry floor (Peltier suspension) may still hold the output off — the setpoint schedule advances regardless.
- **Sensor calibration**: SHT45 self-heating is ~0.1–0.2 °C (much less than SHT31). Still calibrate with `offset` in `filters` after install.
- **⚠️ A dead sensor must read NaN: keep the `timeout: 95s` filters** on `chamber_temp` and `chamber_rh`.
  - ESPHome's SHT drivers (2026.5.3) publish nothing on a failed read, so without the filter a disconnected or failed sensor **freezes at its last value**. The frost guard, the ceiling, the floors and the heater PID (which only recomputes on a publish) would then act on stale data indefinitely.
  - Every fail-safe keys on NaN: step 4 of the 20 s loop (dew point NaN, so the Peltier is off), the PID (NaN, so heater 0), the over-temp latch release, the 30-minute `chamber_t_slow` reset, and the "Sensor Fault" status. The timeout is what makes NaN appear mid-run.
  - The value is 95 s: three missed 30 s reads plus margin, so two missed reads don't trigger it.
  - Any new sensor that feeds a safety path needs the same treatment.
- **Dew-point philosophy**: control dew point, not raw RH. With `use_dew_point_control` ON, the Peltier is driven by the effective target `dp_target`: the `dew_point_setpoint` (°C), raised by the soft humidity floor in a warm chamber. The `dew_point` sensor is calculated from SHT45 T + RH via the Magnus formula — do not replace it with a direct sensor.
- **Humidity control modes**: Dew Point mode is the only user-selectable mode. A VPD mode still exists in the code (`use_vpd_control`, `vpd_setpoint`, `vpd_hysteresis`, the `vpd`/`vpd_error` sensors) but all of it is now `internal: true` — hidden from the web UI and HA, so VPD can't be enabled and the VPD branch in the 20 s Allende loop is dead-but-harmless. The mutual-exclusion (`use_dew_point_control` on_turn_on turns off `use_vpd_control`) is still wired. To bring VPD back, remove the `internal: true` flags (and restore the `web_server` sorting keys + the HA dashboard cards). Both modes drive only the Peltier — no humidifier/dehumidifier relay. RH-only control was removed (RH without temperature is meaningless).
- **ESP32-C6 requires ESP-IDF**: The `framework: type: esp-idf` must not be changed to `arduino`. The C6 variant is not Arduino-compatible in ESPHome.
- **BLE provisioning**: `esp32_improv` is enabled with `authorizer: page_button` (GPIO9 BOOT button). Hold the BOOT button while a phone scans for the device to authorize WiFi provisioning. `improv_serial` provides the same over USB serial.
- **UTF-8 in text-sensor / display lambdas**: non-ASCII glyphs must be emitted as terminated hex byte escapes. Write `°C` as `\xc2\xb0""C`, **not** `\xc2\xb0C` — in the latter the `\x` escape greedily absorbs the following `C` hex digit, producing byte `0x0C` and invalid UTF-8. HA's protobuf parser rejects the malformed `TextSensorStateResponse` and drops the API connection in a reconnect loop (`CONNECTION_CLOSED errno=128`). The `""` terminates the escape. Applies to all `°` and `—` (`\xe2\x80\x94`) glyphs in `chamber_status`, `humidity_control_mode`, `dry10_program_status`, and the OLED page lambdas. **Don't use `→` (or other arrows) in any string the OLED prints**, including `dry10_program_status`, which page 3 shows. The Roboto font's default glyph set has no U+2192, so ESPHome draws an empty box and logs a "Codepoint not found" warning on every 5 s refresh. The ramp phase therefore reads `Ramp to 12.2°C`.
- **WiFi power save is intentionally disabled** (`power_save_mode: none`): ESP-IDF's default modem sleep lets the radio go dormant between DTIM beacons, which some APs (notably Ubiquiti) read as a dead client and evict on a ~15-minute timer — the device flaps offline→online without rebooting. Cost is ~20 mA extra idle current, negligible for a mains-powered controller. Do not remove this line.
- **No preset buttons**: the former "Apply Dry Profile"/"Apply Cure Profile" one-tap buttons were removed in v1.3.1 (redundant with the programs + the always-visible Dew Point Setpoint number, and their 20 °C temp target conflicted with the 17.2 °C default). Manual holds = set the Dew Point Setpoint number directly with Dew Point mode ON. Don't re-add them.
- **Chamber sensor swap (SHT31 ↔ SHT45)**: selected by `substitutions.sht_platform` (`sht3xd` or `sht4x`); **the active default is `sht4x` (SHT45)** with the SHT31 lines kept commented directly below. Both are I²C 0x44, same wiring. The sensor block omits `precision`/`repeatability` and the heater key — both platforms default to highest-quality measurement and heater-off, so a bare block is valid for either. The component `id` stays `sht45` regardless (avoids touching every `id(chamber_temp)`/`id(chamber_rh)` ref). **Swapping = three substitutions** (all at the top of `espcure.yaml`, documented inline): `sht_platform` plus the matching `sht_heater_on`/`sht_heater_off` pair. No lambda editing. CI compiles both variants so a mismatch fails the PR.
- **On-chip heater / Clear Sensor Condensation**: the button's heater statements come from the `sht_heater_on`/`sht_heater_off` substitutions, so one button compiles for either sensor.
  - **SHT31** (sht3xd): the substitutions send the raw heater commands, `id(sht45).write_command((uint16_t) 0x306D);` to enable and `0x3066` to disable (the driver's own constants; `write_command` is public on `SensirionI2CDevice`). **Do not use `set_heater_enabled(bool)`**: in ESPHome 2026.5.3 it only stores a flag that `setup()` sends once, so calling it at runtime does nothing. Versions before v1.7.0 used it and never actually pulsed the heater. The driver measures in single-shot mode, so commands between readings are accepted.
  - The **SHT45** (sht4x) has **no on-demand heater API** — its `heater_power`/`heater_time`/`heater_max_duty` are config-time only (applied once at setup; there is no `set_heater_max_duty()` runtime method). So on SHT45 the substitutions are no-ops (`";"`) and the button just refreshes the reading. ⚠️ **`esphome config` does NOT compile lambdas** — a wrong heater method only fails at compile; that's why CI now **compiles both variants** (`.github/workflows/validate.yml` matrix) to catch it.
- **Temp target**: the 10-Day Dry program holds temp target 17.2 °C (63 °F). Dew-point setpoints drive the Peltier. They assume a chamber near that temperature; the soft humidity floor protects warmer chambers (see above).
