# PID Tuning Log

The temperature control loop is a heat-only `climate.pid` component in ESPHome. It drives the PTC heater SSR through LEDC at 15 Hz. The Peltier is **not PID-driven**. A separate 20 s self-tuning "Allende" loop (proportional plus adaptive bias) controls it and chases the dew-point target: the setpoint, raised by the soft humidity floor when the chamber is warm. See [Cooling Loop](cooling-loop.md). It replaced the previous 30 s bang-bang loop in v1.5.0.

## Current Parameters

```yaml
control_parameters:
  kp: 0.35
  ki: 0.005
  kd: 1.2
  max_integral: 1.0
  output_averaging_samples: 5
  derivative_averaging_samples: 5
deadband_parameters:
  threshold_high: 0.5
  threshold_low: -0.5
  kp_multiplier: 0.1
  ki_multiplier: 0.05
  kd_multiplier: 0.0
```

These are initial defaults. Run the autotune procedure after install to get values specific to your fridge.

## Live PID Tuning (no reflash needed)

EspCure exposes `PID Kp`, `PID Ki`, and `PID Kd` as number entities — available on both the device web UI (`http://espcure.local`) and in Home Assistant. Changing any value instantly applies it to the running PID controller via `climate.pid.set_control_parameters`.

Values are persisted across reboots (`restore_value: true`) and automatically re-applied at boot. You no longer need to edit the YAML or reflash to tune the PID.

**After tuning**: Update the `control_parameters` block in `espcure.yaml` to match your tuned values so the YAML stays the source of truth, and log them below.

## Autotune Procedure

The `PID Autotune` button in HA / web UI triggers ESPHome's built-in relay-feedback autotune. This characterises the **heater only** — the Peltier is controlled by the separate 20 s Allende loop and is **not** part of the heat PID.

### Allende cooling-loop parameters (v1.5.0+)

The Peltier (cooling) loop is a proportional+adaptive-bias controller, **not** a PID. Its tuning entities are separate from the heater PID:

| Entity | Default | Role |
|---|---|---|
| `Cool Gain (Allende)` | 0.03125 (1/32) | Proportional gain (1/°C): duty = (0.5 + error × gain) × bias. Rarely needs changing. |
| `Dew Point Deadband` | 0.1 °C (also the minimum) | ±band that gates bias adaptation and sets the satisfied cutoff. Widen it (0.2–0.3 °C) for less on/off cycling and looser tracking. |
| `Cool Bias (Allende)` | diagnostic | Live integrator (0.0–3.0). Settles at about **2× the duty** needed to hold the target. Pinned at 3 means over capacity (normal on day 1 with wet material); pinned at 0 means the chamber is drying on its own. Gain and deadband don't change either. |
| `Reset Cool Bias` | button | Resets the integrator to 1.0. Rarely needed: use it after a hardware change or moving the chamber, not after frost (the bias is frozen while a guard holds). |

Full details are in [Cooling Loop](cooling-loop.md).

> **Heat-only loop — what to expect:** The relay-feedback autotune oscillates between two output levels: `positive_output: 1.0` (heater full on) and `negative_output: 0.0` (heater off, chamber drifts down passively). This matches how the loop works in production. Because passive cool-down is slow, the downward half-cycles are much longer than the upward half-cycles — expect the test to take **60–120 minutes** for a small thermoelectric fridge. The asymmetry means the resulting gains are approximate; if they produce oscillation or overshoot, follow the diagnostic table below to adjust manually. The heater rarely runs in normal curing operation, so very precise gains are not essential.

> **Prefer manual tuning** if you're impatient: the default values (Kp 0.35 / Ki 0.005 / Kd 1.2) are a reasonable starting point and the heater runs so infrequently that fine-tuning matters less than for an active heating/cooling loop.

1. Make sure the chamber **cools below the target on its own** when the heater is off, either because the room is colder than the target or because the Peltier is running for humidity control. A heat-only loop can only be autotuned if the chamber drifts down between heater pulses. If your chamber floats above the target, the heater never runs, autotune can't finish, and you don't need it.
2. Leave the target temperature at the temperature you actually cure at (default 17.2 °C / 63 °F; the 10-Day Dry program sets it on start).
3. Press **PID Autotune** in the HA device page or device web UI.
4. Wait. The heater will cycle on and off deliberately. Expect 60–120 minutes.
5. Watch ESPHome logs (`esphome logs espcure.yaml`) for:
   ```
   [I][pid.autotune:xxx]: PID Autotune finished!
   [I][pid.autotune:xxx]:   Calculated kp=X, ki=Y, kd=Z
   ```
6. Apply the new values via the **PID Kp / Ki / Kd** sliders in the web UI or HA — takes effect immediately, no reflash needed.
7. Update `control_parameters` in `espcure.yaml` to match and log the session below.

## Diagnostic Quick Reference

| Symptom | Likely cause | Fix |
|---|---|---|
| Oscillates around setpoint ±2 °C | kp too high | Reduce kp 20–30 % |
| Overshoots then slowly recovers | ki too high (integral windup) | Reduce ki, verify `max_integral: 1.0` |
| Never reaches setpoint (offset) | ki too low | Increase ki 50 % |
| Very slow approach (> 1 h) | kp too low | Increase kp 25 % |
| Spiky noise on output | kd too high or sensor noise | Increase `derivative_averaging_samples` |
| Heater surges briefly after a sensor fault clears | ESPHome's PID integrates the whole outage in one step when readings return (bounded by `max_integral: 1.0`) | Normal and short-lived in a room colder than the target; it settles within a few cycles. Not a tuning problem. |
| Heater never activates | Chamber is above the target temperature | Normal. The heater only pulls the chamber up to the target (default 17.2 °C) and never cools. The Peltier is driven by humidity, not temperature, except above the safety ceiling. |

---

## Tuning Log

### Initial defaults — 2026-06-11

**Source**: Estimated from typical small thermoelectric fridge (30–50 L).
**Conditions**: Not yet installed; baseline values pending autotune.

```yaml
kp: 0.35
ki: 0.005
kd: 1.2
```

*Replace this entry with autotune results after first install.*
