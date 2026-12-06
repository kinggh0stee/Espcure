# Cure Programs

## Control Architecture Overview

EspCure uses a **decoupled control topology**:

- **Temperature (heater only)**: the PID targets 17.2 °C by default and rarely runs (the chamber floats at 17–19 °C). Above a 27 °C safety ceiling, the Peltier is forced ON whatever the humidity demand, and Chamber Status shows **Over-Temp**.
- **Humidity (Peltier cold plate)**: a self-tuning Allende loop on dew point runs every 20 s with continuous duty from 0 to 100 %, learned through an adaptive bias. It condenses moisture from the air onto the Peltier cold plate, the only dehumidifier. It chases the **Dew Point Target**: the setpoint, raised by the soft humidity floor when the chamber is warm (see [Humidity floors](#humidity-floors-min-chamber-rh)). Tuning details are in [Cooling Loop](cooling-loop.md).
- **Fan (GPIO5)**: runs **continuously while a cure program is active** (constant air circulation for even drying); otherwise ON when the Peltier is cooling OR the heater is heating, and OFF when idle with no program.

## Humidity Control Mode

The Peltier is driven by **Dew Point** control — the only user-selectable humidity mode:

| Mode | Controls | Setpoint entity | How it works |
|---|---|---|---|
| **Dew Point Mode** (default, always on) | Dew point °C | `Dew Point Setpoint` | Peltier chases dew point; cold plate condenses when below air DP |

> A VPD control mode still exists in the firmware (`use_vpd_control`, `vpd_setpoint`, `vpd_hysteresis`, plus the VPD sensors) but is `internal: true` — hidden from the web UI and Home Assistant, so it can't be selected. Dew Point is the single humidity mode. To re-enable VPD, remove the `internal: true` flags in `espcure.yaml` (see the note in `CLAUDE.md`).

---

## Built-in Program

One automated cure program is available. It needs a valid clock to advance: Home Assistant time or internet time (SNTP), either one. Without a clock the program waits at day 0 (15.6 °C) until one becomes available, then self-heals any missed ticks.

### 10-Day Dry Program

Proven dew-point recipe with a controlled ramp and steady-state holds. This replaces the previous 18-day RH-based program.

Temperature stays at 17.2 °C throughout — the heater holds the floor while the Peltier chases dew point.

| Day (shown) | Dew Point | Temp | Notes |
|---|---|---|---|
| 1 | 15.6 °C | 17.2 °C | Ramp start — set the moment the program is enabled |
| 2 | 13.9 °C | 17.2 °C | Ramp midpoint |
| 3–6 | 12.2 °C | 17.2 °C | Dry hold (4 days) |
| 7–10 | 11.1 °C | 17.2 °C | Cure hold (4 days); program auto-disables after 10 days elapse |

**Enable**: Toggle the **10-Day Dry Program** switch ON. This automatically:
- Enables Dew Point Control Mode
- Sets the temperature target to 17.2 °C
- Sets the dew point to 15.6 °C (ramp start)
- Resets the day counter (shows Day 1)
- Anchors the program start time within a minute, as soon as the clock is valid

**The 2-day ramp**: dew point starts at 15.6 °C on enable, reaches 13.9 °C one day later, and reaches 12.2 °C two days from start — a gentle ramp that lets the Peltier begin condensing without aggressively drying the material.

**Day progression** (every 24 hours from program start, self-healing):
- Day 0: dew point 15.6 °C (ramp origin, set on enable)
- Day 1: dew point 13.9 °C (ramp midpoint)
- Days 2–5: hold 12.2 °C (dry phase, 4 days)
- Days 6–9: hold 11.1 °C (cure phase, 4 days)
- Day ≥10: program auto-disables

Days are true 24-hour periods from program start, not calendar-midnight boundaries. A program started at 11 PM is not "two days old" the next morning; it ages by actual hours elapsed. The day check runs every 60 s against the device clock, which Home Assistant or internet time (SNTP) keeps set; either source is enough.

- **Outages self-heal.** If the device loses its network or power mid-program, the day counter catches up to the right day (jumping any missed days) as soon as the clock is valid again.
- **A reboot resumes** an in-flight program where it left off. It never resets the schedule; only switching the program off and back on starts fresh.
- **Stopping sticks** (v1.7.0+). Starting or stopping the program is written to flash within seconds, so a power cut right after you stop a run can't bring it back.

**Manual day edit**: setting the **10-Day Program Day** number to N re-anchors the schedule, as if the program had started N days ago. Within 60 s:

- that day's dew-point setpoint is applied (for example, jumping to day 6 switches to the 11.1 °C cure hold), and
- setting day 10 completes the program (switch off, LED solid green).

However it finishes (naturally, by a manual day 10, or by catching up after an outage past day 10), completion leaves the **11.1 °C cure hold** active, with Dew Point mode still ON. The chamber keeps holding cure conditions until you change the setpoint.

Before v1.7.0 the new setpoint waited for the next day boundary, up to 24 h later. An edit made before the clock is valid is applied once it is. Edits while the program is off are ignored: switching the program on always starts at day 0.

**Status sensor**: `10-Day Program Status` shows, for example, `Day 3/10 — Dry 12.2°C`, or `Day 1/10 — Ramp to 12.2°C` during the ramp.

---

## Manual Humidity Control

When no program is running, set the dew-point target manually:

**Dew Point Mode** (the only selectable mode):
- **Dew Point Setpoint** — target dew point °C
- **Dew Point Deadband**: the ± band around the target (the full value, not halved); default 0.1 °C. It gates the Allende bias adaptation and the satisfied cutoff; see [Cooling Loop](cooling-loop.md).

The **Dew Point Target** sensor shows what the loop is actually chasing: the setpoint, or higher when the soft humidity floor has raised it. The **Dew Point Error** diagnostic is dew point minus that target (positive = too humid). On the OLED, `SP` shows the target, with a `*` when it is raised.

---


## Safety Controls

### Frost Floor (Min Chamber Temp)

If chamber air temperature (SHT45) drops below the floor (default 4 °C), the Peltier is suspended until the chamber recovers 2 °C above that point. The heater continues running to aid recovery. Adjust in HA via the **Min Chamber Temperature** number entity.

### Humidity floors (Min Chamber RH)

The program's dew-point targets assume a chamber at about 17 °C, and **the same dew point is drier air in a warmer chamber**. EspCure can't actively cool, so a warm room means a warm chamber:

| Chamber temp | RH at the 11.1 °C cure hold |
|---|---|
| 17.2 °C | 67 % |
| 19 °C | 60 % |
| 20 °C | 56.5 % |
| 21 °C | 53 % |
| 22 °C | 50 % |

The **Min Chamber RH (Dry Floor)** setting (default 55 %, range 30–60 %) protects against this in two layers:

- **Soft floor (v1.7.0+).** The cooling loop raises its dew-point target so it never dries the chamber below **floor + 3 %** (58 % by default), using the chamber's 2-hour average temperature. In a warm chamber the Peltier then holds about 58 % instead of drying toward 50 %. The **Dew Point Target** sensor and the OLED `SP …*` show when this is active. In a chamber near 17–19 °C it never engages.
- **Hard floor.** If RH still drops **below the floor itself**, the Peltier is suspended (Chamber Status **Dry Floor**) until RH recovers above floor + 3 %. This also covers drying the Peltier didn't cause, such as a leaky door or a dry room.

Raise the floor if a warm chamber still cures drier than you like (60 % gives a 63 % soft floor). EspCure has no humidifier, so the floors can only stop removing moisture. If the room air or the material is already drier than the floor, RH can still sit below it; keeping the room near 17–19 °C is the real fix.

The dew-point setpoint schedule keeps advancing while either floor is active. Only the Peltier is affected.

### Safety Ceiling (Max Chamber Temp)

If chamber air rises above the ceiling (default 27 °C), the Peltier is forced ON at 100 % (fan ON) whatever the humidity demand, until the chamber is 1 °C below the ceiling. This gives temperature an emergency way down. Chamber Status shows **Over-Temp**. Adjust it from 22 to 32 °C with the **Max Chamber Temperature** number entity. It doesn't normally activate at 17–19 °C. The heater target is held at least 1 °C below the ceiling on the device itself (v1.7.1), so the heater can never be set to fight it; lowering the ceiling pulls the target down with it.

### Sensor Fault

If the chamber sensor stops answering (a loose wire, a failed sensor), its readings turn to "unknown" 95 s after the last good one. Everything then fails safe: the Peltier stops, the heater drops to 0, and Chamber Status shows **Sensor Fault**. The cure program's day schedule keeps running, and control resumes by itself as soon as readings return. Sensor Fault also shows for up to about half a minute after boot, before the first reading.

---

## Home Assistant Automation Examples

### Alert: 10-Day Dry Program Complete

```yaml
alias: "EspCure — 10-Day Dry Complete"
triggers:
  - trigger: state
    entity_id: switch.espcure_10_day_dry_program
    from: "on"
    to: "off"
conditions:
  # Fire only on auto-completion (day counter reached 10) — not on a manual cancel
  - condition: numeric_state
    entity_id: number.espcure_10_day_program_day
    above: 9
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "EspCure"
      message: "10-Day Dry program complete. Chamber is in hold mode at 11.1 °C DP."
mode: single
```

### Alert: Temperature Out of Range

```yaml
alias: "EspCure — Temperature Alert"
triggers:
  - trigger: numeric_state
    entity_id: sensor.espcure_chamber_temperature
    above: 22
    for:
      minutes: 30
  - trigger: numeric_state
    entity_id: sensor.espcure_chamber_temperature
    below: 10
    for:
      minutes: 30
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "EspCure Alert"
      message: >
        Chamber temperature out of range:
        {{ states('sensor.espcure_chamber_temperature') }} °C
mode: single
```

### Alert: Frost Protection Triggered

```yaml
alias: "EspCure — Frost Protection Active"
triggers:
  - trigger: state
    entity_id: binary_sensor.espcure_frost_floor_active
    to: "on"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "EspCure Warning"
      message: "Frost floor active — Peltier suspended until chamber warms."
mode: single
```

### Alert: Chamber Drying Out, Overheating or Sensor Fault

Chamber Status reads `Dry Floor` while the hard humidity floor holds the Peltier off, `Over-Temp` while the safety ceiling forces it on, and `Sensor Fault` while the chamber sensor isn't answering (the chamber is uncontrolled). Any of them lasting a while is worth a look: a warm room, a leaky door, a failed hot-side fan, or a loose sensor wire.

```yaml
alias: "EspCure — Dry Floor / Over-Temp / Sensor Fault"
triggers:
  - trigger: state
    entity_id: sensor.espcure_chamber_status
    to:
      - "Dry Floor"
      - "Over-Temp"
      - "Sensor Fault"
    for:
      minutes: 30
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "EspCure Warning"
      message: >
        Chamber status has been {{ states('sensor.espcure_chamber_status') }}
        for 30 minutes (RH {{ states('sensor.espcure_chamber_humidity') }} %,
        {{ states('sensor.espcure_chamber_temperature') }} °C).
mode: single
```

### Alert: Dew Point Out of Range

```yaml
alias: "EspCure — Dew Point Alert"
triggers:
  - trigger: numeric_state
    entity_id: sensor.espcure_dew_point
    above: 15
    for:
      hours: 1
  - trigger: numeric_state
    entity_id: sensor.espcure_dew_point
    below: 8
    for:
      hours: 1
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "EspCure Alert"
      message: >
        Chamber dew point out of range:
        {{ states('sensor.espcure_dew_point') }} °C
mode: single
```
