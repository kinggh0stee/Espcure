# Changelog

All notable changes to EspCure are documented here.

---

## [Unreleased]

## v1.7.1 — 2026-12-06

**Upgrading from v1.7.0:** OTA as usual; no migration. If your stored heater target is above Max Chamber Temperature − 1 °C, it is clamped on the first boot (logged as a warning).

### Changed
- **The heater target is now capped on the device, not just in the UI.** In v1.7.0 the 26 °C cap only limited the web UI and Home Assistant sliders, and the device's own web page (no login on the LAN) accepted any target.
  - The climate's `on_control` now clamps every request to **1 °C below Max Chamber Temperature**, wherever it comes from: the web UI/REST, HA, a lambda, or the stored value at boot. That is the point where the over-temp latch releases, so the heater can't be set to fight the Peltier the ceiling forces on.
  - Lowering the ceiling pulls an over-high target down with it.
  - Clamps are logged as warnings.
  - The clamp waits until the ceiling has loaded its saved value, so it can never apply a bogus cap during boot.

### Added
- **Docs Check CI workflow** (`.github/workflows/docs-check.yml`): PRs that touch the docs run `mkdocs build --strict`. `mkdocs.yml` now turns broken page links, links to pages outside the nav, and missing `#anchors` into warnings, so a bad link fails the PR instead of reaching the live site.

### Fixed
- **The 12 V power diagram now draws every fuse with its rating:** main 20 A\*, buck 1–2 A, fan rail 2 A, Peltier 15 A and heater 7.5 A, plus a legend entry and a fusing note. The "fuses not drawn" caveat in `docs/hardware.md` is gone.
  - The buck's −12 V return now runs around the loads to the return bus. It used to cross every fused +12 V branch wire right at the fuses, where a fuse terminal could be misread as touching ground.
  - The ESP32 box is wide enough for its title.
- **Both wiring diagrams cut off their last note line.** Their canvas now sizes itself to fit the notes. On the power diagram, the whole PSU-sizing note had been clipped.

## v1.7.0 — 2026-12-05

**Upgrading from v1.6.x:** OTA as usual; no migration is needed. One new entity, `sensor.espcure_dew_point_target`, appears in Home Assistant. If your chamber runs warmer than about 19.5 °C during the cure hold, expect the Peltier to work less and RH to hold near 58 % rather than sinking toward 50 %. That is the new soft floor at work.

### Added
- **Temperature-aware humidity floor ("soft floor").** The program's dew-point targets assume a chamber at about 17 °C, but EspCure can't actively cool, and the same dew point is drier air in a warmer chamber. The 11.1 °C cure hold is 67 % RH at 17.2 °C, 56.5 % at 20 °C and 50 % at 22 °C. The 20 s cooling loop now raises its dew-point target to whatever gives **Min Chamber RH + 3 %** (58 % by default) at the chamber's **2-hour average temperature**, whenever that is above the setpoint.
  - The average, not the live reading, is deliberate: the Peltier cools the chamber as it runs, and a live-temperature target fed that back into the loop and swung it between full-on and off.
  - Simulated in a 22.5 °C room, v1.7.0 holds RH at 57.9 ± 0.1 % with no hard-floor trips, against 56.4 ± 3.4 % and 8 trips in 42 h on v1.6.1.
  - In a cool chamber (17–19 °C) it never engages. The existing hard floor (Peltier off below Min Chamber RH) remains as the backstop.
- **Dew Point Target sensor** (Humidity & Dew Point group): the target the loop is actually chasing. It equals the Dew Point Setpoint normally and reads higher while the soft floor is holding a warm chamber up. OLED page 1's `SP` now shows the target, marked `*` when it has been raised.
- **"Over-Temp" Chamber Status** while the high-temp safety ceiling forces the Peltier on. Previously this read as plain "Cooling".
- **"Sensor Fault" Chamber Status** (highest priority) while the chamber sensor gives no reading: 95 s after it stops answering, and for up to about half a minute after boot. The example HA alert in `docs/cure-programs.md` and the Mushroom status chip include it.
- **Cooling Loop (Allende) card on both HA dashboards**: Cool Gain, Dew Point Deadband, live Cool Bias with a plain-language reading, and the Reset Cool Bias button. The plain edition's card also shows the dry floor, Dew Point Target and Peltier duty. Previously these were reachable only through the device web UI or the HA device page.
- **Dashboards:** Dew Point Target on both (Overview, history graphs, and the ApexCharts "Dew Point vs Target" chart). The Mushroom edition adds an Over-Temp status chip.
- **Docs:** a "Dry Floor / Over-Temp / Sensor Fault" HA alert automation example in `docs/cure-programs.md`.

### Changed
- **Manual "10-Day Program Day" edits now take effect within 60 s.** Setting day N still re-anchors the schedule (as if the run had started N days ago). It now also applies that day's dew-point setpoint straight away, and setting day 10 completes the program. Previously the new setpoint waited for the next day boundary, up to 24 h later. An edit made before the clock is valid is applied once it is.
- **The high-temp safety ceiling now has 1 °C of hysteresis.** It forces the Peltier on above Max Chamber Temperature and lets go only once the chamber is 1 °C below it. Previously it let go the moment the chamber dipped under the ceiling, so a hot room flipped the TECs between 100 % and off every few minutes.
- **The heater's target temperature is capped at 26 °C in the web UI and Home Assistant** (was ESPHome's default 30 °C), below the default 27 °C ceiling, so the heater isn't set to fight the Peltier the ceiling forces on. This is a UI limit; the device doesn't clamp a target sent by other means.
- **The 2-hour temperature average is dropped after 30 minutes without a valid reading** and re-seeded from the next one, so a long sensor fault can't leave the soft floor working from an hours-old temperature. The 30 minutes run from when the sensor's reading turns invalid, 95 s after it stops answering (see the frozen-sensor fix below).
- **The cooling loop's sensor-fault step also checks the raw temperature and humidity**, not just the dew point, which refreshes only every 30 s. The Peltier now stops on the first 20 s tick after the 95 s sensor timeout fires.
- **OLED page 1 shows `SENSOR FAULT`** when the chamber sensor stops answering mid-run. It shows `Sensor init...` only in the first minute after boot.
- **Mushroom dashboard tiles show "—"** for an unknown temperature, humidity, dew point or dew point error, with grey temperature, humidity and dew-point-error icons. Before, they showed a misleading "0.0 °C" during a sensor fault or while the device was offline.
- **SHT31: Clear Sensor Condensation sends heater-off a second time**, 200 ms after the final reading. A command that lands while the sensor is mid-measurement is rejected, and a lost "off" would leave the heater on until reboot.
- **Dew Point Error** is now measured against the Dew Point Target (what the loop acts on) instead of the raw setpoint. The two are identical unless the soft floor is active.
- **The dry-floor flag is evaluated on every 20 s tick**, ahead of the frost, ceiling and mode guards, so the flag and Chamber Status stay accurate while another guard owns the Peltier.
- **Peltier duty below 1 % is rounded to 0.** Every nonzero TEC duty now has the fan commanded on in the same pass. Previously a duty under 1 % drove the TEC without the fan.
- **10-Day Program Status / OLED page 3:** the ramp phase reads `Ramp to 12.2°C` (was `Ramp→12.2°C`); see Fixed.
- **CI:**
  - GitHub Actions moved to Node 24 majors (`checkout@v7`, `setup-python@v7`, `cache@v6`).
  - The ESPHome Validate workflow can now be run by hand (`workflow_dispatch`).
  - The SHT31 build now compiles the SHT31's real heater statements; it used to compile the SHT45 no-ops.
- **Docs:** `docs/cooling-loop.md` rewritten. It covers the soft and hard floors, an RH-versus-temperature table, what the Cool Bias actually means, and when (rarely) to touch gain, deadband or the bias reset.
- Project tooling: sub-agent model pins replaced with tier aliases; the project permission list no longer pre-approves flashing (`esphome run`) and installs from `requirements.txt` only.

### Fixed
- **A failed chamber sensor froze at its last reading, so nothing failed safe** (existed since the first release).
  - ESPHome's SHT drivers publish nothing when a read fails, so after a wiring or sensor failure mid-run, the last temperature and humidity stayed on display indefinitely.
  - The frost guard, the safety ceiling, the humidity floors and the heater PID all kept acting on the stale values. The heater could stay at its last duty, and the cooling loop's bias could drift to full Peltier power. The "sensor fault" fail-safe only ever applied before the first reading after boot.
  - Both chamber sensors now have a `timeout: 95s` filter, which reports "unknown" (NaN) after three missed 30 s readings. Then the Peltier stops, the heater drops to 0, the over-temp latch releases, and Chamber Status shows **Sensor Fault**. Control resumes when readings return.
- **Finishing the program early left the wrong humidity setpoint.**
  - A manual "day 10", or catching up past day 10 after an outage, completed the program (LED "cured") but kept the stage it jumped from. Jumping from day 0 left a 15.6 °C dew point, about 90 % RH at 17.2 °C; an outage from day 4 left 12.2 °C.
  - Completion now always leaves the 11.1 °C cure hold, as a natural finish does.
- **SHT31: Clear Sensor Condensation never actually pulsed the heater.** ESPHome's `set_heater_enabled()` only stores a flag that the driver sends once at boot. The SHT31 heater statements now send the sensor's heater enable/disable commands (`0x306D` / `0x3066`) directly. This is compile-tested in CI but not yet hardware-tested. SHT45 behavior is unchanged: a fresh reading only.
- **The fan rule now holds even for an invalid output.** An invalid (NaN) Peltier duty is treated as 0, and an invalid stored Cool Bias resets to 1.0. Before, a NaN could slip past the sub-1 % check, skip the fan command and reach the output. It could not happen in practice; this is hardening.
- **Stopping the 10-Day Dry program could be undone by a power cut.** The program switch and its start anchor are restored values, written to flash in 5-minute batches. A power cut within 5 minutes of stopping a run restored "ON + anchor", and the boot-restore guard then resumed the run you had stopped. Starting or stopping (and any re-anchor) now writes to flash within about 2 s.
- **The dry-floor flag could go stale.** It was only evaluated after the frost, ceiling and mode guards, so while one of them held the Peltier, Chamber Status could keep showing "Dry Floor" after RH recovered, or miss a real dry floor.
- **OLED page 3 drew an empty box during the ramp days.** The status text used `→`, which the OLED's Roboto font doesn't contain; ESPHome also logged a warning on every 5 s refresh.
- **Dashboards gave the wrong advice about Cool Bias.** They said "~1.0 is healthy" and suggested adjusting gain or deadband when the bias is pinned. In fact the bias settles at about **2× the duty the Peltier needs**. A bias pinned at 3 means over capacity (normal on day 1 with wet material); pinned at 0 means the chamber is drying on its own. Gain and deadband change neither, as the simulation confirmed.
- **Dashboards only flagged high humidity.** RH colors now alarm below the 55 % dry floor too, where over-drying a cure starts.
- **Docs: the "Dew Point Out of Range" HA automation example referenced a non-existent entity** (`sensor.espcure_chamber_dew_point`). It is corrected to `sensor.espcure_dew_point`; copies of the old example never fired.
- **Docs: the "10-Day Dry Complete" HA automation now fires only on auto-completion** (day counter ≥ 10), not on any program switch-off including a manual cancel.
- **Docs corrections:**
  - **Home page:** the default target is 63 °F / 17.2 °C (not 60 °F / 15.6 °C); there is no user-selectable VPD mode; the program steps every 24 h from start, not at midnight; the frost floor suspends the Peltier, not the PID.
  - **Setup:** the OLED doesn't auto-cycle pages; the web-UI group list now matches the firmware; there is one program switch; the fans don't switch on at boot by themselves.
  - **Display:** ESP32-C6 flash pins are GPIO24–30 (not 12–17); the TFT example's SCK moved off strapping pin GPIO4.
  - **Hardware:**
    - The SHT45 has no on-demand heater, so its Clear Sensor Condensation button only takes a fresh reading.
    - **Fusing reworked.** The heater and the fan rail shared one 5 A fuse, already 90–100 % loaded before the heater's cold-start surge. If it blew, the fans died while the TECs, on their own branch, kept running with no hot-side airflow. They now have separate fuses (7.5 A heater, 2 A fans), and the buck converter input gets its own 1–2 A fuse.
    - The main fuse is sized for its feed wire and the running load: 20 A on 12 AWG, or 25 A on 10 AWG if the measured total exceeds 16 A. Wire sizes cover both conductors of every run, and builders are told to measure the TEC and total current.
    - A normally-closed thermal cutoff on each TEC heatsink is recommended (new BOM row; manual-reset preferred, since auto-reset contacts can weld closed), and the power diagram now notes that it doesn't draw the fuses.
    - Wire gauges are now matched to the fuse ratings: 18 AWG is fine for the fan rail and signals, but not for the 15 A Peltier branch or the main feed.
    - The 100 W PSU example was dropped, since it can't run both TECs and the heater.
  - **Calibration:** the SHT31 heater pulse makes the sensor read warm and **dry** (RH down), not "temperature and RH up". The offset examples now keep the `timeout: 95s` safety line, so pasting them can't remove the dead-sensor protection.
  - **Setup / TODO:** a sensor-fault bench test (unplug the sensor mid-run) is in the first-run checklist.
  - **Cure programs:** the program needs a valid clock (HA or SNTP) to advance; it was described as "preferred but not required".
  - **Setup / README / CLAUDE.md:** the Mushroom dashboard needs five HACS cards (Plotly Graph Card and card-mod were missing from the lists).
  - **PID tuning:** the 17.2 °C default replaces stale 15.6 °C references; heat-only autotune needs the chamber to cool below the target on its own.
  - **README:** the web UI is ESPHome's Lit-based app (not React); CI compiles both sensor variants on PRs that touch the firmware.
- **Changelog:**
  - The Deadband-rename entry (in the v1.6.1 notes below) wrongly claimed the HA entity ID was unchanged; corrected with a migration note.
  - The v1.6.1 notes understated the "Day 11/10" window and misdescribed Cool Bias; corrected inline.
- `docs/hardware.md` no longer refers to the hidden VPD loop.

## v1.6.1 — 2026-08-03

_Consolidated notes for firmware 1.4.0 → 1.6.1 — no intermediate release headings were cut while these shipped._

### Added
- **Dry floor (minimum humidity safety).** New `Min Chamber RH (Dry Floor)` number (default 55%, range 30–60%): if chamber RH drops below it, the Peltier is forced off (dehumidification stops) until RH recovers 3% above the floor. The Allende bias integrator is frozen while floored. New "Dry Floor" chamber-status state. Mirrors the frost floor on the humidity side.
- **SNTP fallback time source.** The 10-Day Dry program no longer depends solely on HA time sync. Time resolution now uses HA time (preferred, when connected) or SNTP (internet NTP fallback). Day advancement runs every 60 s and self-heals missed ticks and multi-day outages.
- **Allende self-tuning cooling loop** — the Peltier is now driven by a 20 s proportional+adaptive-bias controller instead of the old 30 s bang-bang loop. Continuous duty (0–100%) output with learned steady-state bias that adapts every 20 s, reducing manual tweaking and power waste. See `docs/cooling-loop.md` for tuning guidance.
- **Cool Gain (Allende) number** — proportional gain entity (default 0.03125, range 0.0–0.2). Scales dew-point error to duty output. Increase if response is sluggish; decrease if oscillating.
- **Cool Bias (Allende) diagnostic sensor** — read-only view of the live Allende integrator state (0.0–3.0). _(Corrected in v1.7.0: this entry originally said the bias "should settle around 1.0" and that a pinned bias meant gain or deadband needed adjusting. In fact it settles at about 2× the duty needed. Pinned at 3 means over capacity; pinned at 0 means the chamber is drying on its own; tuning changes neither.)_
- **Reset Cool Bias button** — manually resets the Allende integrator to 1.0, e.g. after a hardware change. _(Corrected in v1.7.0: it is not needed after a frost event, because the bias is frozen while the frost guard holds.)_
- **`docs/cooling-loop.md`** — new documentation page explaining the Allende loop, how to tune gain/deadband, and how to interpret bias diagnostics.
- **Preferences flash write batching** — added `preferences.flash_write_interval: 5min` to batch NVS writes; the cool_bias integrator updates every 20 s, so unbatched writes would wear flash quickly. Batched 5-minute intervals are safe and wear-friendly.

### Changed
- **10-Day Dry day counter now epoch-anchored (bug fix).** Program start anchors a restored epoch timestamp (`dry10_start_epoch`); a 60 s interval computes elapsed days from whichever time source is valid (HA or SNTP) and advances the day + dew-point setpoint. Self-heals missed ticks and multi-day gaps (catch-up jumps directly to the correct day). Days are now true 24-hour periods from program start (not calendar-midnight boundaries) — a program started at 11 PM no longer gets a 1-hour "day 1". Manually editing the "10-Day Program Day" number re-anchors the schedule.
- **Peltier now outputs continuous 0–100% duty instead of on/off.** The Allende loop drives `peltier_output.set_level(0.0–1.0)` every 20 s, where output is calculated as `(0.5 + error×gain)×bias`. The `peltier_output_pct` diagnostic sensor now reports the real continuous duty percentage instead of a fixed 0 or 100.
- **Dew Point Hysteresis renamed to Dew Point Deadband.** ⚠️ **Home Assistant entity ID changed:** `number.espcure_dew_point_hysteresis` → `number.espcure_dew_point_deadband`. ESPHome derives the HA entity ID from the entity's *name*; the YAML `id:` (`dew_point_hysteresis`, unchanged) is internal to the firmware only. **Migration:** update any HA automations or dashboard cards that reference the old ID, then delete the orphaned "unavailable" entity (Settings → Devices & services → EspCure). The new label reflects its expanded role in the Allende loop: it gates bias adaptation (only ticks if `|error| > deadband`) and triggers satisfied-cutoff (Peltier forced to 0 if `error < -deadband`).
- **Overview Humidity graph now has an interactive 1h/6h/12h/24h range toggle.** Replaced the fixed-24h `mini-graph-card` with a `custom:plotly-graph` card (new HACS dependency: [Plotly Graph Card](https://github.com/dbuezas/lovelace-plotly-graph-card)), which adds native clickable range-selector buttons plus pan/zoom on the chart itself. The Temp & Dew Point graph next to it is unchanged.
- **OLED page 2 now shows both safety floors** — the frost floor (°C) and the new dry floor (%RH) on one line.
- Stale code comments describing the pre-v1.3 LED color scheme ("blue = cooling, red = heating") and the old midnight-cron day numbering were corrected to the current cure-progress LED and epoch-anchored semantics.

### Fixed
- **Rebooting mid-cure no longer restarts the 10-Day Dry program from day 0.** ESPHome re-fires a template switch's `on_turn_on` automation when its saved ON state is restored at boot, so every reboot (power blip, OTA update) re-ran the program's fresh-start resets — wiping the day counter back to 0 and the setpoint back to the 15.6 °C ramp. The fresh-start resets are now guarded by the program-start epoch: a restored in-flight run (nonzero anchor) resumes untouched; only a genuine OFF→ON enable (anchor zeroed by `on_turn_off`) resets. Note: the one-time OTA from ≤ v1.5.0 to this version has no stored anchor, so a program running across that upgrade will restart once.
- **Program status can no longer display "Day 11/10".** The 1-based day display (status sensor + OLED) is capped at 10 while the day counter reads 10 before completion. _(Corrected in v1.7.0: in v1.6.1 a manual "day 10" took up to 24 h to complete, not "a brief window"; v1.7.0 completes it within 60 s.)_
- **Cool Gain default now sits on its step grid.** Step changed 0.005 → 0.00625 so the 0.03125 (1/32) default no longer snaps to 0.030/0.035 on first adjustment.

- **10-Day Dry program no longer silently stalls and over-dries when disconnected from HA at midnight.** The old midnight cron (now deleted) required HA connection to fire; if the device was offline at midnight, the day didn't advance and the chamber sat at the same dew-point setpoint (often a hold value like 11.1 °C) until the next HA reconnect — causing over-drying. The new epoch-anchored 60 s interval makes HA optional: day advancement works as long as *any* time source is valid (HA preferred, SNTP fallback).

### Removed
- **Midnight cron for 10-day dry step.** Replaced by the 60 s epoch-anchored interval (above). The `time.on_time` (cron) entry is gone; two `time:` platforms (homeassistant + sntp) now handle time resolution without a cron trigger.
- **The old 30 s bang-bang Peltier loop has been replaced by the 20 s Allende loop.** The `interval: 30s` block that did on/off (`set_level(1.0/0.0)`) humidity control is gone. The 60 s frost-guard loop remains to short-circuit Peltier during frost events.
- **VPD control has been removed from the Allende loop.** VPD entities (`vpd_setpoint`, `vpd_hysteresis`, `vpd`, `vpd_error`, `use_vpd_control`) remain in the code but are marked `internal: true` (hidden from the UI and HA). The 20 s loop now only implements dew-point mode. To restore VPD, remove the `internal: true` flags and update HA dashboard references.
- **Cannatrol 4+4 built-in program removed.** The 4-day dry → 4-day cure program is no longer available. Removed: `switch.cannatrol_program_active`, `number.cannatrol_day`, `global.cannatrol_phase`, `text_sensor.cannatrol_program_status`, midnight cron phase-transition logic, and HA dashboard cards for Cannatrol program status. The 10-Day Dry program is now the only built-in cure protocol. Units mid-run on a Cannatrol cycle will have it stop after OTA update; the Peltier reverts to the plain dew-point setpoint. Manual dew-point hold control is still available via the **Dew Point Setpoint** number.

## v1.3.1 — 2026-06-28

### Fixed
- **WiFi link no longer drops every ~15 minutes.** ESP-IDF's default WiFi modem sleep (`WIFI_PS_MIN_MODEM`) let the radio go dormant between DTIM beacons, which some access points (notably Ubiquiti's) read as a dead client and evict on a ~15-minute health-check timer — the device flapped offline→online without ever rebooting (uptime kept climbing). Added `power_save_mode: none` to the `wifi:` block to keep the radio always-on. Trade-off: ~20 mA higher idle current, negligible for a mains-powered controller.
- **OLED page 1 decluttered.** The primary readings page dropped the never-used VPD figure and now shows the dew point alongside its setpoint (`DP 13.5°C  SP 11.1°C`), the dew-point error next to the chamber status, and a context-aware bottom row (frost guard / active program day + temp target / standby). Makes it clear at a glance whether the Peltier needs to run. Pages 2 and 3 are unchanged.

### Removed
- **Apply Dry Profile / Apply Cure Profile preset buttons removed.** The two one-tap presets set a fixed dew-point setpoint, forced the temp target to 20 °C, and enabled dew-point mode. They were redundant — the 10-Day Dry program covers drying and the always-visible **Dew Point Setpoint** number can park the chamber at any hold value by hand — and their 20 °C temp target conflicted with the new 17.2 °C (63 °F) default. To park a manual hold (e.g. a 52 °F / 11.1 °C storage cure), set the Dew Point Setpoint number directly with Dew Point mode ON. Removed from the device web UI, Home Assistant, and the HA dashboard.

### Changed
- **Dew Point Hysteresis default tightened to 0.1 °C** (was 0.5 °C). The Peltier now holds the dew-point band ±0.1 °C instead of ±0.5 °C, tracking the setpoint much more tightly at the cost of more frequent on/off cycling. Adjustable live via the `Dew Point Hysteresis` number. Note: this is `restore_value: true`, so existing units keep their stored value across an update — set it to 0.1 in the web UI (or it applies automatically on a fresh/NVS-cleared install).
- **Default temperature target raised to 17.2 °C (63 °F).** The PID `default_target_temperature` and the 10-Day Dry program's temp target moved from 15.6 °C (60 °F) to 17.2 °C (63 °F), matching the validated real-world program default (heater rarely runs; chamber floats ~63–67 °F). Dew-point setpoints and the 10-day ramp schedule (15.6 → 13.9 → 12.2 → 11.1 °C) are unchanged. The Cannatrol program (20 °C) is unaffected.
- **Default chamber sensor is now the SHT45 (`sht4x`).** The `sht_platform` substitution now ships as `sht4x` (was `sht3xd`/SHT31), with the matching no-op heater substitutions (`sht_heater_on`/`sht_heater_off` = `";"`) since the SHT45 has no on-demand heater API — the Clear Sensor Condensation button just takes a fresh reading. The SHT31 (`sht3xd`) remains a supported option, kept commented inline directly below the active lines for a one-step swap-back. Both variants still compile in CI. Re-calibrate after swapping (see `docs/calibration.md`).

### Added
- **Firmware Version diagnostic sensor** — a new `Firmware Version` text sensor (Diagnostics group, top) shows the running firmware version (e.g. `1.2.0`) on the device web UI and in Home Assistant, so you can confirm what's flashed without reading boot logs. The version now comes from a single `fw_version` substitution that feeds both `esphome.project.version` and this sensor — bump it in one place per release.

## v1.2.0 — 2026-06-20

### Added
- **Renameable device — run multiple EspCures on one network/HA.** The device name and friendly name are now `device_name`/`friendly_name` substitutions at the top of `espcure.yaml` instead of being hardcoded. Set them per unit before flashing to give each its own mDNS hostname (`http://<device_name>.local`), Home Assistant entity-ID prefix, and setup-AP SSID (`<friendly_name>-Setup`), so two or more controllers no longer collide on `espcure.local` or duplicate entity IDs. Defaults are unchanged (`espcure` / `EspCure`). The firmware `project.name` (`kinggh0stee.espcure`) intentionally stays constant across units.
- **Optional MAC-suffix auto-naming** — a `mac_suffix` substitution (default `"false"`) wires `esphome.name_add_mac_suffix`. Set it to `"true"` to append the device MAC to the hostname (`espcure-a1b2c3.local`) so every flashed unit is unique with no per-unit editing — useful for flashing a batch from one config. Trade-off: the clean `<device_name>.local` address is replaced by the MAC-suffixed one (or use the IP).

### Changed
- **Fans now run continuously while a cure program is active.** Previously the fan rail (GPIO5) was ON only when the Peltier was cooling or the heater was heating. Now, whenever a cure program (`10-Day Dry` or `Cannatrol 4+4`) is running, the fans run continuously for constant air circulation and even drying; with no program active the original behaviour (ON when cooling or heating) is unchanged. The Peltier hot-side airflow guarantee is preserved — the fan is still commanded ON in the same lambda as the Peltier.

## v1.1.0 — 2026-06-17

### Fixed
- **Status LED behaviour — purple idle, no more flicker, instant reliable toggle.** Three fixes: (1) the idle colour was green at **0.04** brightness — WS2812s flicker badly at that low a duty cycle, which read as a "pulsing green" LED; idle is now **purple at 0.5** (half power), eliminating the flicker. (2) Toggling felt broken — the painter was edge-triggered inside the 2 s interval, so the `Status LED Enable` switch only took effect on the next tick, and the separate `Status LED` light entity fought the loop (turning it off left nothing to re-assert, so it "toggled off and not on"). The painter is now a shared `paint_status_led` script that the enable switch calls **instantly** on toggle, and the `status_led` light is `internal: true` so the enable switch is the **single** on/off control. (3) On/off now retains across reboots via the enable switch (`RESTORE_DEFAULT_ON`).
- **SHT45 sensor swap no longer breaks the build** — the "Clear Sensor Condensation" button shipped a commented SHT45 block that called `id(sht45).set_heater_max_duty(1.0f)`, but **that method does not exist** on the `sht4x` platform (its heater is config-time only — `heater_power`/`heater_time`/`heater_max_duty` YAML keys; there is no runtime on-demand heater action). Following the documented "swap to SHT45" steps would therefore fail at compile. The button is now driven by `sht_heater_on`/`sht_heater_off` substitutions: a real `set_heater_enabled()` pulse on the SHT31, and no-ops (`";"`, just a fresh reading) on the SHT45. Swapping sensors is now three grouped substitutions with no lambda edits, and CI compiles both variants so a regression can't slip through. (Supersedes the earlier "carries both heater-API variants" note.)
- **Status LED now toggles reliably** — the 2 s status-LED loop previously re-issued a full light call every cycle. That restarted the "Frost Blink" pulse effect each pass (so it never blinked smoothly), mixed `set_transition_length()` with `set_effect()` in the same call (ESPHome drops the transition), and stomped any manual control of the `Status LED` entity within 2 s — so toggling it from HA/the web UI appeared to do nothing. The loop is now **edge-triggered** via a new `led_state` global: it only issues a light call when the cooling/heating/idle/frost state actually changes. Fan control still runs unconditionally every 2 s.
- **PID autotune `negative_output` on heat-only loop** — the autotune button previously used `negative_output: -1.0`, but the temperature PID has no `cool_output`. With no cooling actuator the `-1.0` level goes nowhere, making the relay-feedback oscillation asymmetric and the resulting gains unreliable. Changed to `negative_output: 0.0` so the test correctly oscillates between "heater full on" and "heater off (passive cool-down)". Updated `docs/pid-tuning.md` with heat-only timing expectations (60–120 min) and a recommendation to prefer manual tuning.
- **Text-sensor states crashing the Home Assistant API connection** — the `°C` glyph in several status strings was written as `\xc2\xb0C`, where C's `\x` escape greedily absorbs the following hex-digit `C`, producing the byte `0x0C` and invalid UTF-8 on the wire. HA's protobuf parser rejected the malformed `TextSensorStateResponse`, throwing a fatal `data_received()` error that dropped and reconnected the API connection in a loop (logged on the device as `CONNECTION_CLOSED errno=128`). Terminated each affected escape with `""` (`\xc2\xb0""C`) — the same workaround used for the arrow/em-dash glyphs. Affected the `Humidity Control Mode`, `10-Day Program Status`, and `Cannatrol Program Status` text sensors, plus two OLED display strings. Display-only; no behavior change beyond a stable HA connection.

### Added
- **Status LED is now a cure-progress indicator.** At half power throughout: **purple** when idle (no program), then while a cure program runs it fades **blue → green** as the days advance (`rgb(0, day/total, 1−day/total)` — blue on day 0, greener each day; `total` = 10 for the 10-Day Dry program, 8 for Cannatrol 4+4), and holds **solid green ("cured")** after the program auto-completes, via a new restored `cure_complete` global (cleared when the next program starts). Frost guard still overrides with a white blink. The day-counter `on_value` and the program switches repaint instantly. This replaces the previous cooling=blue / heating=red operational colors on the LED.
- **Status LED Enable switch** — a new `Status LED Enable` switch (Status & Indicators group, default ON) gates the automatic status-LED indicator. Turn it off to kill the WS2812 glow entirely (e.g. in a dark room); the 2 s loop turns the LED off and stops driving it until re-enabled. Fan control is unaffected — it always runs. Pairs with the edge-trigger fix: with the LED enabled, status indication stays automatic; toggling the LED light entity directly is still respected until the next state change.
- **CI now compiles both sensor variants** — `.github/workflows/validate.yml` gained a matrix `compile` job that builds the firmware for **both** `sht_platform` values (SHT31 and SHT45) after the `esphome config` step, with the PlatformIO/ESP-IDF toolchain cached. `esphome config` only parses YAML — it does **not** compile lambdas — so enum/method typos (like a wrong sensor-heater call) previously slipped through to flash time. The compile gate catches them, and keeps either sensor option buildable.
- **Selectable chamber sensor (SHT31 or SHT45)** — added a `sht_platform` substitution at the top of `espcure.yaml` to switch between the SHT31 (`sht3xd`) and SHT45 (`sht4x`). Both share I²C 0x44 and the same wiring; only the platform and the on-chip heater API differ. The sensor block now omits `precision`/`heater_max_duty` (both platforms default to highest-quality measurement + heater-off). The "Clear Sensor Condensation" button's heater statements come from the `sht_heater_on`/`sht_heater_off` substitutions, set alongside `sht_platform` (see the SHT45 swap fix below). Default ships as `sht3xd` (SHT31). Docs: `docs/hardware.md` "Swapping the chamber sensor" + `docs/calibration.md` re-calibration note.
- **Clear Sensor Condensation button now works** — the button previously only logged a message. It now pulses the sensor's on-chip heater for one measurement cycle to evaporate condensation, then takes a clean reading. Added `id: sht45` to the sensor platform block to enable on-demand component calls.
- **Cross-platform setup instructions** — `README.md` and `docs/setup.md` now give both Linux/macOS and Windows (PowerShell) commands for creating a venv, installing the pinned ESPHome, copying `secrets.yaml`, and generating the API key. `CLAUDE.md` notes the Windows `py -m esphome` / `Copy-Item` equivalents.

- **Firmware version reporting** — the device now declares its version via ESPHome `project` (`kinggh0stee.espcure` / `1.1.0`), shown in the boot logs and Home Assistant device info. Bump on each tagged release.

### Changed
- **Device web UI declutter** — the `espcure.local` page was reorganized and thinned. Key correction: in `web_server` v3, `entity_category: config`/`diagnostic` does **not** hide entities from the device web page (it only tucks them away in Home Assistant), and sorting groups render expanded on load — so the live page previously listed everything. New scheme: six groups (Climate & Temperature, Humidity & Dew Point, Cure Programs, **Status & Indicators**, **Setup & Tuning**, Diagnostics) with essentials on top; every `entity_category: config` knob (frost floor, safety ceiling, dew-point hysteresis, PID Kp/Ki/Kd, autotune, day counters, Clear Sensor Condensation) now clusters in the bottom "Setup & Tuning" group, and diagnostics sit last. `Frost Floor Active` (live safety flag) is promoted near the top; `Controller Online` and `Restart Controller` gained `entity_category: diagnostic` (HA tidiness). No control/safety logic changed; fully reversible.
- **Web UI reorganization** (`web_server` v3 sorting groups):
  - **6 groups instead of 7** — merged the thin VPD group into "Humidity & Dehumidification" (VPD and Dew Point are two modes of one loop, so all four VPD entities now sit beside their Dew Point counterparts).
  - **Set-once knobs hidden via `entity_category: config`** — PID Kp/Ki/Kd, PID Autotune, the dew-point/VPD hysteresis, frost floor + safety ceiling, the program day counters, and Clear Sensor Condensation now live in the config section instead of cluttering the live dashboard.
  - **Climate renamed "Chamber Temperature" → "Temperature Control"** to end the name collision with the `chamber_temp` sensor (also renames the HA entity to `climate.espcure_temperature_control`).
  - **"Peltier Output" → "Peltier (Dehumidify) Duty"**, moved to Diagnostics with `entity_category: diagnostic` (renames HA entity to `sensor.espcure_peltier_dehumidify_duty`).
  - **Reordered** — Apply Dry/Cure presets promoted to the top of Cure Programs; Frost Floor Active promoted to the top of Diagnostics.
  - **`Chamber Fans`** marked `diagnostic` (it is auto-driven by the 2 s loop; manual toggling fights the controller).
  - `docs/ha-dashboard.yaml` updated for the two renamed entity_ids.
- **Docs sweep / accuracy pass** across every document:
  - `docs/setup.md` now installs ESPHome via the pinned `requirements.txt` (was bare `pip install esphome`), matching CI.
  - `docs/cure-programs.md` corrected the VPD Hysteresis default to **0.1 kPa** (config value; doc previously said 0.2) and added the 0.8 kPa VPD Setpoint default.
  - `docs/hardware.md` removed a stale "dehumidifier exhaust" mention (no dehumidifier in this build) and fixed the fusing example to match the 300 W / 25 A BOM PSU.
  - `docs/pid-tuning.md` documents the heat-only autotune caveat (`negative_output: -1.0` with no `cool_output`).
  - `docs/display-plan.md` / `CLAUDE.md` flag that GPIO10 is claimed by *either* the optional cold-plate DS18B20 *or* the ST7789 TFT DC line, not both.
  - `CLAUDE.md` updated for the grouped web UI (`web_server` sorting groups), the UTF-8 byte-escape convention, diagnostic sensors, and per-program temp targets.

### Removed
- **VPD mode + two helper entities hidden from the UI (web page + HA) via `internal: true`** — to declutter, the entire VPD suite (`vpd` sensor, `vpd_error`, `vpd_setpoint`, `vpd_hysteresis`, `use_vpd_control`), the `page_button` BOOT-button binary sensor, and the duplicate `humidity_control_mode` text sensor are now `internal: true`. They keep working internally (the OLED still reads `vpd`/`humidity_control_mode`; the BOOT button still cycles OLED pages and authorizes BLE provisioning; the dew-point mutual-exclusion still fires) but no longer appear on the device web page or in Home Assistant. Dew Point is now the only user-selectable humidity mode; the 30 s VPD branch is dead-but-harmless. `docs/ha-dashboard.yaml` had its VPD gauge, VPD history line, Humidity-Control-Mode badge/row, VPD Control Mode card, and VPD Error diagnostic line removed accordingly. Reversible by deleting the `internal: true` flags (and restoring the web/HA references).
- **Fahrenheit, entirely — the build is now Celsius-only.** Removed the `chamber_temp_f` and `dew_point_f` °F template sensors, the OLED's °F temperature/setpoint readouts, and every °F reference from the web UI, the HA dashboard (`docs/ha-dashboard.yaml`), and the documentation. The OLED main page now shows the temperature setpoint in the slot the °F readout used to occupy. Numeric temperatures are reported in °C only. (A `Fahrenheit Display` toggle was prototyped and then dropped in favor of Celsius-only.)

---

## v1.0.0 — 2026-06-13

First stable release. Major control-loop rework plus a full documentation and UI polish pass.

### Added
- **Control-topology rework** — the Peltier now chases dew point / VPD (cold-plate condensation is the dehumidifier) and the heater chases temperature. The temperature PID is now **heat-only**.
- **10-Day Dry Program** (`10-Day Dry Program` switch) — dew-point recipe: a 2-day ramp 60→57→54 °F DP, hold 54 °F (days 3–6), hold 52 °F (days 7–10), auto-off after day 10. `10-Day Program Day` counter and `10-Day Program Status` text sensor.
- **High-temperature safety ceiling** — `Max Chamber Temperature (Safety Ceiling)` number (default 27 °C / 80 °F). Because the PID is heat-only, this forces the Peltier on above the ceiling so the chamber can't overheat.
- **VPD target mode** — humidity control mode (`VPD Control Mode` switch); `VPD Setpoint` and `VPD Hysteresis` number entities
- **Organized web UI** — entities grouped (Climate & Temperature, Humidity & Dew Point, VPD, Cure Programs, PID Tuning, Hardware & Status, Diagnostics) via `web_server` v3 sorting groups, plus added icons across the board.
- **Peltier Output** and **VPD Error** sensors — exposed so the Home Assistant dashboard renders without missing entities.
- **Docs site polish** — SVG favicon, `display-plan.md` added to the MkDocs nav.
- **Optional cold-plate sensor section** (commented YAML): DS18B20 one-wire on GPIO10 for direct frost detection
- **GitHub Actions CI** — `esphome config` validation runs on every PR that touches `espcure.yaml`; `requirements.txt` added
- **HA dashboard enhancements** — VPD gauge, color-coded overview badges, conditional program progress bars, 7-day temperature history, VPD control section
- **Made for ESPHome compliance** — `esp32_improv` and `improv_serial` components added for BLE + serial WiFi provisioning

### Changed
- **Temperature PID is now heat-only** (`cool_output` removed). Default target raised 55 °F → **60 °F (15.6 °C)** — a realistic floor for Peltier strength. Set to `mode: HEAT` on boot.
- **Peltier is no longer a PID output** — it is bang-bang driven by the 30 s dew-point/VPD loop via `set_level(1.0/0.0)`. New `peltier_cooling` global tracks demand.
- **Frost guard** now forces the **Peltier** off below `min_chamber_temp` (was: suspend whole PID). The heater keeps running during frost to aid recovery.
- **Fan relay** ON when the Peltier is cooling OR the heater is heating; commanded ON in the same lambda as the Peltier so the hot-side fan always has airflow.
- **Peltier and heater outputs** both use `ledc` at 15 Hz (Peltier switched from `slow_pwm`; junction sees average power, reducing fatigue).
- **BOM**: replaced 5 V PSU with a 12 V → 5 V buck converter (e.g. LM2596 or MP1584EN module) — one less power brick.
- **README.md** rewritten to reflect current hardware (ESP32-C6, SHT45, SSR-40 DDs) and current features (OLED, RGB LED, two humidity modes, Cannatrol 4+4 + 10-Day Dry, VPD, CI)
- `cannatrol_day` max_value raised 8 → 9 to accommodate end-of-program day counter
- Removed piezo buzzer (`ledc_output`, `rtttl`, frost/program-complete melodies); GPIO10 is now free
- `docs/display-plan.md` rewritten as an "implemented" reference (OLED live in config); updated GPIO budget to reflect GPIO8/9 assignments
- `docs/setup.md` full rewrite: LED colour table, OLED page guide, 10-step setup, comprehensive first-run checklist
- `docs/hardware.md`: buzzer removed from BOM/GPIO table; OLED wiring section added
- `docs/calibration.md`: removed DS18B20 section (no cold-plate sensor in this build); added humidity salt reference table
- `CLAUDE.md`: added OLED and WS2812 RGB LED to capabilities; added display/LED key-section entries
- `docs/hardware.md`, `docs/cure-programs.md`, `docs/pid-tuning.md`, `docs/ha-dashboard.yaml`, `CLAUDE.md`: updated for the heat-only / Peltier-dehumidification topology, the new 10-Day Dry program, and the safety ceiling

### Removed
- **External dehumidifier relay** (`Dehumidifier` switch, GPIO23) — the Peltier cold plate is now the sole dehumidification mechanism. GPIO23 is free.
- **RH humidity control mode** — `Humidity Setpoint` / `Humidity Hysteresis` numbers, the `Humidity Error` sensor, and the RH bang-bang branch. RH without temperature is unreliable.
- **18-day RH step-down program** — `Cure Program (18-day)` switch, `Cure Program Day` counter, `Cure Program Status` sensor (replaced by the 10-Day Dry program).
- **Apply Cold-Plate Profile** button — it relied on the removed RH fallback.
- **PID Cool Output** diagnostic sensor — the PID no longer has a cool output.

---

## v0.9.0 — 2026-06-11

### Added
- **SSD1306 OLED display** — 3-page cycling (temp/RH/DP/VPD, control settings, program status); 5 s auto-cycle; BOOT button (GPIO9) manual page advance
- **WS2812 RGB LED** (GPIO8, built into DevKitC-1) — cooling=blue, heating=red(dim), idle=green(very dim), frost=white Frost Blink effect
- **`docs/display-plan.md`** — display hardware options, wiring, ESPHome config skeleton, TFT upgrade path

---

## v0.8.0 — 2026-06-10

### Added
- **Rich HA Lovelace dashboard** (`docs/ha-dashboard.yaml`) — 5 tabs: Overview (gauges, history), Programs (cure programs + presets), Outputs (relay states), PID Tuning (live Kp/Ki/Kd sliders + reference), Diagnostics
- `chamber_temp_f` sensor (°F) for Cannatrol-style display

### Changed
- Offline warning card added to Overview tab (conditional on `controller_online`)

---

## v0.7.0 — 2026-06-09

### Added
- **Live PID tuning** — `PID Kp`, `PID Ki`, `PID Kd` number entities; changes apply instantly via `climate.pid.set_control_parameters`; values persist across reboots via `restore_value: true` + `on_boot` priority -200
- **PID Autotune button** — triggers ESPHome relay-feedback autotune
- `docs/pid-tuning.md` — live tuning workflow, autotune procedure, diagnostic reference table

---

## v0.6.0 — 2026-06-08

### Added
- **Device-hosted web UI** (`web_server: version: 3, local: true`) — full React dashboard at `http://espcure.local`; dark mode toggle; works without Home Assistant
- **One-tap presets**: Apply Dry Profile, Apply Cure Profile, Apply Cold-Plate Profile buttons

---

## v0.5.0 — 2026-06-07

### Added
- **Cannatrol 4+4 program** — 4-day dry (12.2 °C DP) → 4-day cure (11.1 °C DP); `cannatrol_phase` global tracks phase; midnight cron advances day counter; `Cannatrol Program Status` text sensor
- **Dew Point Control Mode switch** — toggles between RH bang-bang and dew-point bang-bang
- `Dew Point Setpoint` + `Dew Point Hysteresis` number entities
- `Dew Point Error` diagnostic sensor
- `docs/cure-programs.md` — both programs, presets, HA automation examples

---

## v0.4.0 — 2026-06-06

### Added
- **18-day step-down cure program** — −1 %/day from 78 % → 60 % RH; `Cure Program Day` counter; midnight cron; `Cure Program Status` text sensor
- `Humidity Setpoint` + `Humidity Hysteresis` number entities
- `Humidity Error` diagnostic sensor

---

## v0.3.0 — 2026-06-05

### Added
- **Dew Point** + **VPD** derived sensors (Magnus formula)
- **Chamber Status** text sensor (Cooling / Heating / Idle / Frost Guard)
- **Humidity Control Mode** text sensor (live setpoint readout)
- **Software frost floor** — `min_chamber_temp` number entity; 60 s guard loop; PID suspends/resumes; `Frost Floor Active` binary sensor
- **SHT45 on-chip heater** — `Clear Sensor Condensation` button (logs pulse; `heater_max_duty: 0.0` keeps it off by default)

---

## v0.2.0 — 2026-06-04

### Added
- **PID temperature control** — `climate.pid` with dual `slow_pwm` outputs (Peltier TEC + PTC heater, 20 s period)
- **Fan relay** (GPIO5, SSR-40 DD) — always ON at boot via `on_boot` priority -100
- **Dehumidifier relay** (GPIO23) — 30 s humidity bang-bang loop
- **Min Chamber Temperature** (frost floor) setpoint
- Home Assistant native API (encrypted) + OTA + fallback AP
- `docs/hardware.md`, `docs/setup.md`, `docs/calibration.md`

---

## v0.1.0 — 2026-06-03

### Added
- Initial ESPHome config for **ESP32-C6** (ESP-IDF framework, `variant: esp32c6`)
- **SHT45** sensor (`sht4x` platform, I2C 0x44, `precision: High`)
- I2C bus on GPIO21/22
- WiFi + captive portal + `secrets.yaml` pattern
- `CLAUDE.md` + sub-agent definitions
