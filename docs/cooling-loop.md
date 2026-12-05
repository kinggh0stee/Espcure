# Peltier Cooling Loop

The Peltier (TEC) dehumidification loop is a **self-tuning proportional controller with adaptive bias** (the Allende method). It is separate from the temperature PID. It chases a dew-point target on its own and learns the duty the chamber needs, so you rarely have to adjust it.

The target is normally the **Dew Point Setpoint**. When the chamber is warm, the **soft humidity floor** raises it (see [Humidity floors](#humidity-floors) below). The live value is shown as the **Dew Point Target** sensor, and on the OLED as `SP`, with a `*` when it has been raised.

## Why Allende?

Earlier versions used an on/off (bang-bang) loop: run the TEC at full power above setpoint and switch it off below. That works, but it wastes power at full duty when partial duty would hold the setpoint just as well. The Allende method runs the TEC at **continuous duty from 0 to 100 %** and **learns its own operating point**, so you can set it and mostly forget it.

## How it works

The loop runs every 20 seconds. Each tick first refreshes four pieces of state that never touch the Peltier directly:

- **The hard dry-floor flag.** It sets when RH falls below `Min Chamber RH (Dry Floor)` and clears above floor + 3 %. It is evaluated every tick, so Chamber Status stays accurate even while a higher-priority guard owns the Peltier.
- **A 2-hour moving average of chamber temperature.** It is seeded from the first valid reading after boot. After 30 minutes with no valid reading it is dropped and re-seeded from the next one, so a long sensor fault can't leave it hours out of date.
- **The effective dew-point target.** This is the setpoint, raised by the soft floor when needed.
- **The over-temp latch.** It sets when the chamber goes above `Max Chamber Temperature` and clears only once it is 1 °C below it, or when the reading is lost.

Then the priority chain runs, and the first matching step wins:

1. **Frost guard**: chamber below the frost floor (default 4 °C), so the Peltier is forced OFF.
2. **High-temp safety ceiling**: while the over-temp latch is set, the Peltier is forced to 100 % with the fan ON. That is from above `Max Chamber Temperature` (default 27 °C) until the chamber is 1 °C below it. Chamber Status shows **Over-Temp**. This beats the dry floor, because the heat-only PID cannot cool. The 1 °C hysteresis keeps a hot room from flipping the TECs between 100 % and off every few minutes.
3. **Mode gate**: Dew Point mode is OFF, so the Peltier is OFF.
4. **Sensor fault**: the temperature, the humidity or the dew point is invalid (NaN), so the Peltier is OFF. A dead or disconnected sensor reads NaN **95 s after its last good reading**, set by a `timeout` filter on both chamber sensors. ESPHome's SHT drivers publish nothing on a failed read, so without the filter the value would freeze and every guard would act on stale data. The heater PID also drops to 0, and Chamber Status shows **Sensor Fault**.
5. **Hard dry floor**: the dry-floor flag is set, so the Peltier is OFF until RH recovers.
6. **Allende math**: proportional output plus adaptive bias, chasing the effective target.

The bias integrator only runs in step 6, so it is **frozen whenever steps 1–5 hold**: during frost, the ceiling, mode off, a sensor fault, or the dry floor.

The Allende formula (step 6):

```
error  = dew point (measured) − dew point target      positive = too humid
output = (0.5 + error × gain) × bias                  clamped to 0–100 %
```

- **Gain** (`Cool Gain (Allende)`, default 0.03125, unit 1/°C) is the proportional term. Each °C of error adds `gain` to the 0.5 baseline before the bias multiplies it. At bias 1.0, the default adds about 3 % duty per °C of error.
- **Bias** (`Cool Bias (Allende)`, 0.0–3.0, starts at 1.0) is the adaptive integrator. It learns how much duty the chamber needs.

**Adaptive bias**, every 20 s while step 6 runs:

- If `error > deadband`, the bias rises by 0.01. If `error < −deadband`, it falls by 0.01.
- Inside ±deadband the bias holds.
- It is clamped to 0.0–3.0 and survives reboots, so the chamber does not re-learn after every power cycle.

**Satisfied cutoff:** once the dew point is more than one deadband **below** the target (already dry enough), the output is forced to 0 %. See [Satisfied cutoff](#satisfied-cutoff).

**No sub-1 % duty:** an output below 1 % is rounded down to 0, and so is an invalid (NaN) output. Every nonzero duty therefore has the fan commanded ON in the same pass (hot-side airflow). If the stored bias is ever invalid, it resets to 1.0.

## Humidity floors

The 10-Day Dry program's dew-point targets were designed for a chamber at about **17 °C**. EspCure can't actively cool: the heater only holds the floor, so a warm room means a warm chamber. **The same dew point is drier air in a warmer chamber.** The program's 11.1 °C cure hold is 67 % RH at 17.2 °C, but only 56.5 % at 20 °C. One knob, `Min Chamber RH (Dry Floor)` (default 55 %, range 30–60 %), drives two layers of protection.

**Soft floor (temperature-aware).** The loop raises its dew-point target to whatever dew point gives **floor + 3 % RH** (default 58 %) at the chamber's **2-hour average temperature**, whenever that is higher than the setpoint. The Peltier then holds RH at about 58 % instead of drying further. In a cool chamber this never engages and the target equals the setpoint.

| Chamber temp | RH at 12.2 °C DP (dry hold) | RH at 11.1 °C DP (cure hold) | Target during the cure hold (default floor) |
|---|---|---|---|
| 17.2 °C | 72 % | 67 % | 11.1 °C (setpoint) |
| 18 °C | 69 % | 64 % | 11.1 °C (setpoint) |
| 19 °C | 65 % | 60 % | 11.1 °C (setpoint) |
| 20 °C | 61 % | 56.5 % | 11.5 °C (raised: holds 58 %) |
| 21 °C | 57 % | 53 % | 12.4 °C (raised) |
| 22 °C | 54 % | 50 % | 13.4 °C (raised) |
| 23 °C | 51 % | 47 % | 14.3 °C (raised) |

With the default floor, the soft floor starts raising the target above about **19.6 °C** during the cure hold and above about **20.8 °C** during the dry hold. At the 60 % maximum (soft floor 63 %), it starts above about 18.3 °C and 19.4 °C.

**Why the 2-hour average, not the live temperature?** The Peltier cools the chamber as it dehumidifies. A target computed from the live temperature drops the moment the Peltier runs, which asks for even more cooling. In simulation that feedback swung the Peltier between full-on and off, and RH dipped below the hard floor several times a day: no better than having no soft floor. The average follows real changes in the room without reacting to the Peltier's own minute-to-minute effect. With it, a 22.5 °C room held RH at 57.9 ± 0.1 % with no hard-floor trips.

The cost is lag in both directions:

- **After a fast warm-up**, the target takes an hour or two to catch up, and the hard floor covers that gap.
- **After a fast cool-down**, the raised target lingers for 2–3 hours. The chamber stays a little wetter than the setpoint until the average catches up. Simulated wet-side peaks stayed within a point of v1.6.1.

Don't try to shorten either lag with a faster average: that brings the Peltier-to-target feedback back.

**Hard floor (backstop).** If RH still falls **below the floor itself**, the Peltier is forced OFF (Chamber Status **Dry Floor**) and the bias is frozen until RH climbs back above floor + 3 %. This also catches drying the Peltier didn't cause, such as a leaky door or a dry room.

The program's dew-point schedule keeps advancing while either floor is active. Only the Peltier is affected.

!!! note "Limits"
    EspCure has no humidifier. The floors can only **stop** removing moisture. If the room air is very dry, or the material itself is already drier than the soft floor, RH can still sit below it. The fix there is physical: a better door seal, a cooler room, or a humidity pack. Keeping the room near 17–19 °C keeps the program on its designed RH curve without the floor having to step in.

## Tuning

| Entity | Default | Range | When to change it |
|---|---|---|---|
| **Cool Gain (Allende)** | 0.03125 | 0.0–0.2 (steps of 0.00625) | Rarely. Raise one or two steps if large errors persist while the bias is still climbing. Lower it if the Peltier cycles between full-on and off around the target. |
| **Dew Point Deadband** | 0.1 °C | 0.1–2.0 °C | Rarely. Widen to 0.2–0.3 °C for fewer bias adjustments and less on/off cycling, at the cost of looser tracking. |
| **Min Chamber RH (Dry Floor)** | 55 % | 30–60 % | Raise it if a warm chamber is still drying the cure more than you like. The soft floor follows at floor + 3 %. |
| **Cool Bias (Allende)** | diagnostic | read-only | Watch it: it shows how hard the Peltier has to work (below). |
| **Reset Cool Bias** | button | — | After a hardware change (new TECs, fans or door seal) or moving the chamber. |

### Interpreting Cool Bias

At steady state the error is near zero, so the output is about `0.5 × bias`. **The bias settles at roughly twice the Peltier duty needed to hold the target.** There is no single "healthy" value, because it reflects the moisture load:

| Cool Bias | Meaning |
|---|---|
| ~0.4–0.6 | Light load: about 20–30 % duty holds the target |
| ~1.0 | Moderate load: about 50 % duty |
| ~2 and up (below 3) | Heavy load: from 2.0 the Peltier already runs at full duty near the target (wet material, warm or humid room) |
| **pinned at 3.0** | **Over capacity**: even 100 % duty can't pull the dew point to the target (the Dew Point Error stays positive). This is normal for most of the first day of a run with wet material. If it persists, check the door seal, the hot-side fan and heatsink, and the TECs. |
| **pinned at 0.0** | **Drying on its own**: the dew point is below the target with the Peltier already off, for example from a dry room or nearly-dry material. Nothing to fix. If RH gets low as well, that is what the floors are for. |

**Changing the gain or deadband does not fix a pinned bias.** It reflects the load and the hardware, not the tuning. In simulation, every gain from 0 to 0.2 left a pinned bias pinned.

### Gain

The default gain (1/32) is deliberately gentle. The bias does most of the work, and the proportional term only adds a nudge proportional to the error. Raising the gain makes the loop answer a large error faster, for example at the start of a run before the bias has caught up. Too much gain makes it overshoot past the bottom of the deadband, hit the satisfied cutoff, and cycle. Change it one or two steps (0.00625 each) at a time, and give it a few hours.

### Deadband

The default and minimum of 0.1 °C tracks tightly. The deadband sets two things: where the bias stops adapting (±deadband), and where the satisfied cutoff switches the Peltier off (target − deadband). Widening it to 0.2–0.3 °C reduces bias hunting and on/off cycling, and lets the dew point wander a little more.

### Manual bias reset

Press **Reset Cool Bias** to set the bias back to 1.0 (about 50 % duty). It is rarely needed, because the bias re-learns by itself at 0.01 per 20 s tick: from 1.0 to 3.0 in about 67 minutes. Use it after a **hardware change** (new TECs, fans or door seal) or after **moving the chamber** somewhere very different, when the learned duty no longer applies.

You do **not** need it after a frost event: the bias is frozen while the frost guard (or any other guard) holds. Nor do you need it after changing the gain.

## Satisfied cutoff

Once the dew point is **more than one deadband below the target**, the Peltier is forced to 0 %. For example, with a target of 12.2 °C and a deadband of 0.1 °C, the cutoff applies at a dew point below 12.1 °C. This is a deliberate refinement of the plain Allende formula. Without it, the 0.5 baseline would keep the TEC running at partial duty while the bias slowly decayed (tens of minutes). The cutoff stops it immediately, because the chamber is already dry enough.

In steady state the loop therefore toggles off for a tick now and then at the bottom edge of the deadband. This is normal. The bias steps down by 0.01 each time, so the duty settles to what the chamber needs. Frequent full-on/full-off cycling instead usually means the gain is too high (see [Gain](#gain)).

## Allende vs. PID

The temperature loop is a **heat-only PID** with fixed Kp/Ki/Kd. The Peltier uses **Allende** (proportional plus learning).

- **PID** (temperature): fixed coefficients and a predictable response; tuned once (see [PID tuning](pid-tuning.md)).
- **Allende** (humidity): adapts its own bias, in keeping with the "set and forget" approach.

The Peltier cold plate is the only dehumidifier; the heater only holds the temperature floor. The two controllers are separate but share one chamber. The Peltier also cools the air, which the heater may then make up. A warmer chamber means lower RH at the same dew point, and that is the coupling the soft floor accounts for.
