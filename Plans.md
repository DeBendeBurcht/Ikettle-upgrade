# SMKET01 (iKettle 3.0) — ESPHome Firmware & Hardware Upgrade Plans

## 1. Architecture & Core Goals
- **Drop-in ESP32-C3 Replacement:** Replace the dead Electric Imp module with an **ESP32-C3 SuperMini** (or custom drop-in PCB) running native ESPHome.
- **Zero-Touch End-User Experience:** Support **Improv Wi-Fi** (BLE + Serial) for effortless Wi-Fi onboarding and **HTTP Request OTA** pointing to GitHub Releases so updates appear natively in Home Assistant without compiling.
- **Clean Home Assistant Entities:** Polish all entity names, `device_class` attributes, `min_value`/`max_value` bounds, and `mdi:` icons (`mdi:kettle`, `mdi:thermometer-water`, `mdi:silverware-fork-knife`, etc.).

---

## 2. Planned Features & Modes
- **Standard Boil:** Heat to `100 °C` (or user-defined boil target) and shut off with completion chime.
- **Custom Target Heating:** Heat to any selectable temperature (`40 °C – 100 °C`, e.g., green tea at `80 °C`, French press at `93 °C`).
- **Keep Warm Mode:**
  - Hold target temperature (`40 °C – 95 °C`) for a configurable duration (`1 – 120 min`).
  - Use `±1.5 °C` hysteresis band to minimize relay wear.
- **Sous Vide Mode:**
  - Precision water bath hold (`40 °C – 90 °C`) with tight `±0.4 °C` hysteresis and an extended timer (`1 – 720 min` / 12 hours).
  - Account for 2400W element thermal inertia (cut power slightly ahead of target or use slow time-proportioned pulses to avoid overshoot).
- **Water Level / Weight Sensing (HX711):**
  - Read the base strain gauge via HX711 to report live water weight (`g` / `mL`), cup count, and kettle-on-base status (`has_kettle`).
  - Auto-start or wake UI when kettle is placed back on the base (optional toggle).
- **Audio & Visual Feedback (Piezo + RGB):**
  - RTTTL buzzer melodies for boil complete, errors, and **SNTP holiday tunes** (e.g., Christmas jingle in December, birthday/New Year easter eggs) with a mute/quiet-hours toggle.
  - Status LED ring animations (heating pulse, temperature color gradient, ready solid, error blink).
  - Optional external **WS2812B RGB underglow header** (`5V` + data) for base lighting effects.

---

## 3. Code Audit & Safety Checklist (EE Guardrails)
- **Boot State Safety:** Explicitly set `restore_mode: ALWAYS_OFF` on the heater relay switch + add a **`10kΩ` hardware pulldown resistor** on the relay GPIO so boot/brownout glitches never energize the 2400W element.
- **Anti-Chatter Relay Guard:** Enforce a minimum relay toggle interval (`5000 ms` min on/off time) so Sous Vide / Keep Warm hysteresis never chatters mechanical relay contacts.
- **Independent Hardware-Style Watchdogs:**
  - **Boil-Dry / Lift-Off Cutoff:** Immediately kill relay if `has_kettle` is false (weight drops below empty kettle threshold) or if temperature rises abnormally fast (`dT/dt` spike).
  - **Sensor Fault Cutoff:** Immediately kill relay if NTC reading is `NaN`, `< 0 °C`, or `> 105 °C` (open/shorted thermistor protection).
  - **Hard Max Runtime:** Hard ceiling timer (`15 min` for Boil, `120 min` for Keep Warm, `720 min` for Sous Vide) independent of climate state.
  - **Enclosure Over-Temp Cutoff:** Monitor ESP32-C3 internal die temperature sensor and kill heater + alert HA if internal base temp exceeds `75 °C`.
- **Timer Math Audit:** Ensure all `millis()` duration calculations use `uint32_t` and `60000UL` (unsigned long) to prevent 16-bit integer overflow on timers longer than ~32 minutes.
- **Moisture Protection:** Conformal coat the finished PCB (masking JST headers and USB-C) to protect against steam/condensation inside the base.

---

## 4. Target ESP32-C3 SuperMini GPIO Map (Verify Against SMKET01 PCB)

| Pin | Function | Notes / Hardware Detail |
| :--- | :--- | :--- |
| **GPIO0** | NTC Thermistor (ADC1) | Voltage divider with precision `47kΩ` / `50kΩ` (`0.1%`) resistor; check beta curve on bench |
| **GPIO1** | *Spare / Reserved* | Available for extra sensor or expansion |
| **GPIO2** | Piezo Buzzer | PWM `ledc` output for RTTTL tones & alerts |
| **GPIO3** | Status LED Ring / Front LED | PWM or NeoPixel data depending on SMKET01 front board |
| **GPIO4** | HX711 `DT` (Data) | Strain gauge load cell data line |
| **GPIO5** | HX711 `SCK` (Clock) | Strain gauge load cell clock line |
| **GPIO6** | Heater Relay Control | **Must have `10kΩ` hardware pulldown** + `restore_mode: ALWAYS_OFF` |
| **GPIO7** | *Spare / I2C SDA* | Reserved for future expansion |
| **GPIO8** | Onboard Status LED | Built-in blue LED on C3 SuperMini (active low) |
| **GPIO9** | Front Touch / Push Button | Dual-purpose: strapping pin (`BOOT` during reset) + user button at runtime (`INPUT_PULLUP`) |
| **GPIO10** | External RGB Underglow | WS2812B data out via `330Ω` series resistor (paired with `5V` & `GND` JST header) |
| **3V3 / GND** | Power Input | Add `100µF–220µF` low-ESR bulk cap across `3V3`/`GND` for Wi-Fi TX current spikes |

---

## 5. Bench Verification To-Dos Before Finalizing Pinout
- [ ] Confirm NTC resistance at `20 °C` and `100 °C` + existing divider resistor value on `SMKET01` board.
- [ ] Confirm whether the front button is a direct dome switch or capacitive pad (requires `TTP223` if bare capacitive).
- [ ] Confirm whether the factory base LEDs are single-color PWM or addressable RGB.
- [ ] Measure `5V` and `3.3V` rail headroom on the factory PSU board under Wi-Fi load.
