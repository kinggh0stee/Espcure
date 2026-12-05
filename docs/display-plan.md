# Display

The SSD1306 0.96" OLED is the implemented display option. It is live in `espcure.yaml` and wired to the existing I²C bus. This document covers the current behavior, wiring, and the upgrade path to a color TFT.

---

## Current Implementation — SSD1306 OLED

| Spec | Value |
|---|---|
| Size | 0.96" (128×64) |
| Interface | I²C (shares GPIO21/22 with SHT45 — no extra wires) |
| Colors | Monochrome |
| Voltage | 3.3 V |
| ESPHome platform | `ssd1306_i2c` |
| I²C address | 0x3C (no conflict with SHT45 at 0x44) |

---

## Wiring

```
OLED VCC → ESP32-C6 3.3V
OLED GND → ESP32-C6 GND
OLED SDA → GPIO21  (same wire as SHT45 SDA)
OLED SCL → GPIO22  (same wire as SHT45 SCL)
```

Both devices share the I²C bus. No pull-up resistors needed if the SHT45 breakout already has them (most do).

---

## 3-Page Display

The display starts on the main page and refreshes its content every 5 s. Pages don't change on their own: press the **BOOT button** (GPIO9, built into the DevKitC-1) to step to the next page. A short press (≤ 350 ms) switches pages, and the new page is drawn immediately.

| Page | Content |
|---|---|
| **Main** | Temperature °C (large) + RH % (large); dew point vs target (`SP`, marked `*` when the soft humidity floor has raised the target above the Dew Point Setpoint); DP error + chamber status; bottom row: frost banner, program day + temp target, or standby |
| **Control** | Humidity control mode, temp setpoint (°C), frost and dry floors, WiFi signal |
| **Programs** | 10-Day Dry program status, DP error |

The OLED font is Roboto with ESPHome's default glyph set. It covers Latin text, `°`, `—` and `*` but **not** arrows such as `→`: a missing glyph draws an empty box and logs a warning on every refresh. Keep OLED strings to those characters.

---

## Upgrading to a 1.3" SH1106 OLED

Wiring is identical. Change one line in `espcure.yaml`:

```yaml
display:
  - platform: ssd1306_i2c
    model: "SH1106 128x64"   # was "SSD1306 128x64"
```

---

## Upgrade Path — ST7789 1.69" Color TFT

For a richer UI with color coding:

| Spec | Value |
|---|---|
| Size | 1.69" (240×280 px) |
| Interface | SPI (needs 5 new GPIO connections) |
| Colors | Full color (65 K) |
| ESPHome platform | `ili9xxx` with `model: ST7789V` |

### SPI Wiring

| TFT Pin | ESP32-C6 GPIO |
|---|---|
| VCC | 3.3V |
| GND | GND |
| SCL / SCK | GPIO2 |
| SDA / MOSI | GPIO6 |
| RES / RST | GPIO7 |
| DC | GPIO10 |
| CS | GPIO11 |

> Pins to avoid on the ESP32-C6:
>
> - **GPIO24–30** belong to the SPI flash (ESPHome rejects them).
> - **GPIO12/13** are the USB-Serial-JTAG D−/D+.
> - **GPIO16/17** are UART0 TX/RX, wired to the DevKitC-1's USB-UART bridge.
> - **GPIO4, 5, 8, 9 and 15** are strapping pins, read at reset. ESPHome warns about them, and EspCure already uses 5, 8 and 9 with care. That's why SCK goes on GPIO2 rather than GPIO4.
>
> **GPIO10 is shared:** the optional cold-plate DS18B20 (commented section in `espcure.yaml`) also uses GPIO10. Pick one — the TFT DC line *or* the DS18B20 — not both. If you want both, move the DS18B20 to GPIO20.

### ESPHome Config Skeleton

```yaml
spi:
  clk_pin: GPIO2
  mosi_pin: GPIO6

display:
  - platform: ili9xxx
    model: ST7789V
    cs_pin: GPIO11
    dc_pin: GPIO10
    reset_pin: GPIO7
    id: tft_display
    rotation: 90°
    pages:
      - id: page_main
        lambda: |-
          auto bg    = Color(0x1a1a2e);
          auto white = Color(0xffffff);
          auto teal  = Color(0x00bcd4);
          auto yellow = Color(0xffd54f);
          auto red   = Color(0xff5252);
          it.fill(bg);
          it.printf(10, 8,   id(font_l), white,  "EspCure");
          it.printf(10, 40,  id(font_l), teal,   "%.1f C",   id(chamber_temp).state);
          it.printf(160, 40, id(font_l), teal,   "%.0f%%",   id(chamber_rh).state);
          it.printf(10, 100, id(font_m), white,  "Dew Pt: %.1f C", id(dew_point).state);
          it.printf(10, 120, id(font_m), yellow, "Target: %.1f C", id(dp_target));
          auto sc = id(frost_active) ? red : white;
          it.printf(10, 160, id(font_s), sc,     "%s", id(chamber_status).state.c_str());
          it.printf(10, 178, id(font_s), white,  "%s", id(humidity_control_mode).state.c_str());
          it.printf(10, 210, id(font_s), yellow, "%s", id(dry10_program_status).state.c_str());
```

Color coding convention:
- **Teal** — live sensor readings
- **Yellow** — setpoints and program status
- **Red** — frost guard active, alarms
- **White** — labels and mode strings
- **Dark navy background** — matches EspCure dark theme

---

## GPIO Budget

| GPIO | Function |
|---|---|
| 5 | Fan SSR |
| 8 | WS2812 RGB LED (built-in DevKitC-1) |
| 9 | BOOT button — display page cycle (built-in DevKitC-1) |
| 18 | TEC SSR |
| 19 | Heater SSR |
| 21 | I²C SDA (SHT45 + OLED) |
| 22 | I²C SCL (SHT45 + OLED) |
| 23 | **Free** (formerly dehumidifier relay) |
| **Free** | GPIO0–3, 6–7, 10–11, 20, 23; also GPIO4 and 15 (strapping pins: usable, but ESPHome warns) |

GPIO2, 6, 7, 10 and 11 cover all five TFT lines without reassigning anything. GPIO10 is also the pin the optional cold-plate DS18B20 would use, so the TFT and the DS18B20 can't both have it. Move the DS18B20 to GPIO20 if you need both.
