# Simplified Solar 18650 & Gated 12V Hit-and-Hold Solenoid Controller — Design Spec (Rev 3)

![Solar 18650 & Gated 12V Hit-and-Hold Solenoid Controller Schematic](./Solar_18650_12V_Solenoid_Controller_Schematic.png)

*(Vector source: [`Solar_18650_12V_Solenoid_Controller_Schematic.svg`](./Solar_18650_12V_Solenoid_Controller_Schematic.svg))*

---

## 1. Overview & Why This Redesign Is So Much Simpler

This controller charges a single **18650 Li-ion cell** from a **5V solar panel** (with safe 5V USB power-bank top-up), runs a **Seeed Studio XIAO ESP32-C3** in Deep Sleep, monitors battery voltage, and holds a **12V normally-closed (NC) solenoid valve** open for **20+ minutes per day** with zero boost idle drain.

Compared to the earlier 5V-UPS + 5V-relay topology, **Rev 3 strips out every redundant power conversion stage** while fixing all critical electrical hazards:

| What Changed | Earlier 5V-UPS + Relay Design | Rev 3 Direct-3.7V + MOSFET Design |
| :--- | :--- | :--- |
| **Always-on 5V rail (`JL-1P` boost)** | Required for 5V relay; wastes `2–20 mA` 24/7 + forces SMD LED removal + needs USB back-feed diode | **Eliminated.** XIAO runs directly off protected `3.7 V` via its rear `BAT+ / BAT-` pads (`~44 µA` sleep, auto USB-C switching). |
| **Cell Protection (`U2`)** | Ground loop risk between `CN3065` `SOL-`/`BAT-` and raw `CELL B-` | Single same-port **`1S 5A/6A BMS`** (`P+ / P-` shared cleanly by charger & loads; raw `B-` stays isolated). *(Or reuse `JL-1P` with boost switch left **OPEN**.)* |
| **12V Boost Gate** | `HK4100F` 5V relay (`3 A` ceiling, contact welding on boost inrush, `40 mA` coil draw) | **`NDP6020P` P-MOSFET** (`24 A`, `≤70 mΩ @ -2.7 V`) with `~1 ms` RC soft-start (`0 µA` sleep, `35 µA` active). |
| **20+ min/day Solenoid Drain** | `100% DC` = `2.25 Wh/day` (`~4 days` autonomy; solenoid runs `60–80 °C`) | **Hit-and-Hold `20 kHz` PWM** via your `FQP30N06L` (`100%` for `0.5 s` → `55%` hold) = **`0.74 Wh/day`** (`~11 days` autonomy, coil stays cool!). |
| **ESP32-C3 Pin Safety** | ADC on `D0 (GPIO2)` boot strapping pin | Clean non-strapping pins: **`D1/A1 (GPIO3)`** ADC, **`D2 (GPIO4)`** Boost Enable, **`D10 (GPIO10)`** Solenoid PWM. |

> [!TIP]
> **If you have not purchased the valve yet:** A **12V (or 5V) motorized ball valve** (e.g., `CR202` 2-wire auto-return or `CR01` 3-wire) or **latching solenoid** draws `0 mA` while held open for 20+ minutes (`~0.01 Wh/day` total — multi-month battery life). If you already have a standard 12V NC solenoid, **Stage 4C (Hit-and-Hold PWM)** below makes it comfortably solar-viable on a single 18650!

---

## 2. Bill of Materials (BOM)

Parts marked **(Keep)** are reused directly from your original parts list.

| Ref | Qty | Component | Specification / Value | Notes & Sourcing |
| :--- | :---: | :--- | :--- | :--- |
| `PV1` | 1 | Solar Panel **(Keep)** | **5V, 2.5W (`500 mA`)** preferred (`1.6W` min) | From solar kit; verify unloaded `Voc ≤ 6.2 V` in direct sun |
| `U1` | 1 | Solar Charger **(Keep)** | Blue `CN3065` Module (`4.4–6.0 V` in, `0.99 A` def.) | `6.5 V` abs max on any pin; `<3 µA` night sleep |
| `U2` | 1 | 1S Li-ion BMS *(Replaces `JL-1P`)* | **`1S 3.7V 5A` or `6A` BMS** (`DW01 + 8205A`, same-port `B±/P±`) | ~$1 compact strip. *(Alternatively reuse `JL-1P` with `UPS输出开关` left **OPEN** and wire to `BATT OUT±` — verify continuity first.)* |
| `BT1` | 1 | 18650 Cell + Holder **(Keep)** | 1× `18650` (`3.7 V`, `3000–3400 mAh`, high-drain `≥5 A`) + solar kit holder | Optional: use a 2-cell parallel (`1S2P`) holder for ~22 days autonomy |
| `U3` | 1 | Microcontroller **(Keep)** | Seeed Studio XIAO ESP32-C3 (+ U.FL Wi-Fi antenna) | Powered via rear **`BAT+ / BAT-`** pads |
| `U4` | 1 | 12V Boost Board **(Keep)** | `LTC1871` Step-Up Module (pre-set to `12.0 V`) | Bench-test under load at **`3.3 V` input**; switch onboard LED voltmeter **OFF** |
| `Q2` | 1 | P-Channel MOSFET *(New)* | **`NDP6020P`** (TO-220, `-20 V, -24 A, ≤70 mΩ @ -2.7 V`) | True low-voltage logic P-FET for 1S Li-ion high-side gating *(do NOT substitute standard `-10 V` P-FETs like `IRF9540`/`IRF4905`)* |
| `Q1` | 1 | Small NPN BJT *(New)* | **`2N3904`** (`E-B-C`) or **`BC547`** (`C-B-E`, Jaycar `ZT2152`) | Pulls `Q2` Gate low cleanly from `3.3 V` GPIO (`0.7 V` `Vbe`) |
| `Q3` | 1 | N-Channel MOSFET **(Keep)** | **`FQP30N06L`** (TO-220, `60 V, 32 A`, logic-level) | Low-side `20 kHz` Hit-and-Hold PWM switch for `M1` |
| `D3, D4` | 2 | Schottky OR-ing Diodes | **`1N5817`** (`20 V 1 A`, `~0.32 V` drop) or **`1N5822`/`SS34`** (`3 A`) | Lower voltage drop than `1N5819` so 5V USB top-up stays well above `CN3065`'s `4.4 V` floor |
| `D2` | 1 | Fast Flyback Diode *(Upgraded)* | **`1N5822`** (`40 V 3 A`) or **`SS34` / `SB340`** Schottky | **Mandatory fast Schottky for `20 kHz` PWM** *(standard `1N4007` is too slow and overheats under PWM; only use `1N4007` if skipping PWM)* |
| `ZD1` | 0–1 | Zener Clamp *(Conditional)* | `5.6 V, 1 W` Zener (`1N4734A`) | Install across `U1 SOL+ / SOL-` **only if** `PV1` unloaded `Voc > 6.2 V` in full sun |
| `F1` | 1 | Inline Fuse | **`4 A` fast-blow** glass/blade fuse + inline holder | Immediately on `BT1 +` wire before `U2 B+` |
| `R1, R2` | 2 | Resistors **(Keep)** | `100 kΩ` (`1/4 W`, 1% metal film) | 2:1 battery voltage divider (`21 µA`) |
| `R3, R7` | 2 | Resistors **(Keep)** | `10 kΩ` (`1/4 W`) | `R3`: `Q1` base drive · `R7`: `Q3` gate pull-down |
| `R4, R8` | 2 | Resistors | `100 kΩ` (`1/4 W`) | `R4`: `Q2` Gate-Source pull-up · `R8`: `Q1` Base pull-down |
| `R5` | 1 | Resistor | `4.7 kΩ` (`1/4 W`) | `Q2` Gate pull-down limiter (forms `~1 ms` soft-start with `C_SS`) |
| `R6` | 1 | Resistor **(Keep)** | `220 Ω` (`1/4 W`) | `Q3` MOSFET gate series resistor |
| `C1` | 1 | Electrolytic Cap **(Keep)** | `470 µF`, `10–16 V` (Low ESR) | Bulk decoupling on `VBAT_PROT+` near `U3` |
| `C2, C3` | 2 | Ceramic Caps **(Keep + 1)** | `0.1 µF` (`104`, X7R/NP0) | `C2`: ADC filter across `R2` · `C3`: HF decoupling at `U3 BAT±` |
| `C_SS` | 1 | Film / Ceramic Cap *(New)* | `0.22 µF` (`224`, `16–50 V`) | Across `Q2` Gate–Source (`~1 ms` soft-start ramp into `U4`) |

> [!NOTE]
> **Want to skip PWM for an ultra-minimal 100% DC build?** Omit `Q3`, `R6`, and `R7`, wire `M1 −` directly to `U4 OUT−`, and use a standard `1N4007` (or `1N5822`) for `D2` across `M1`. Only recommended if daily runtime is short (`<10 min/day`) or you pair with a `1S2P` (2× 18650) pack and `2.5W+` panel.

---

## 3. Pin-to-Pin Wiring Matrix (Grouped by Stage)

### Stage 1 — Solar & Optional 5V USB Top-Up
| From | To | Net | Wire Gauge & Critical Polarity Check |
| :--- | :--- | :--- | :--- |
| `PV1 +` | `D3` Anode (plain black end) | `SOLAR+` | `22 AWG` |
| `5V USB Top-Up +` | `D4` Anode (plain black end) | `TOPUP+` | `22 AWG` (optional top-up port) |
| `D3` & `D4` Cathodes (silver stripes) | `U1 SOL+` (far-left pad of `+ − − +`) | `CHG_IN+` | `22 AWG`; fit `ZD1` (stripe → `SOL+`) here if `Voc > 6.2 V` |
| `PV1 −`, `5V Top-Up −`, `U1 SOL−` | `Common GND` (`U2 P−` bus) | `Common GND` | `22 AWG`; `SOL−` is 2nd pad from left on `U1` |
| `U1 BAT+` (far-right pad of `+ − − +`) | `U2 P+` (`VBAT_PROT+` bus) | `VBAT_PROT+` | `22 AWG` — **DOUBLE-CHECK `U1` bottom pad order: `+ − − +`!** |
| `U1 BAT−` (3rd pad from left of `+ − − +`) | `U2 P−` (`Common GND` bus) | `Common GND` | `22 AWG` — **NEVER wire `U1 BAT−` to raw `BT1 −` (`B−`)!** |

### Stage 2 — 18650 Battery, 4A Fuse & 1S BMS
| From | To | Net | Wire Gauge & Critical Safety Check |
| :--- | :--- | :--- | :--- |
| `BT1 +` (18650 holder red lead) | `F1` (`4 A` fuse) input | `CELL_RAW+` | `20 AWG` — keep lead before fuse as short as possible |
| `F1` (`4 A` fuse) output | `U2 B+` | `CELL_FUSED+` | `20 AWG` |
| `BT1 −` (18650 holder black lead) | `U2 B−` | `CELL_RAW−` | `20 AWG` — **ISOLATED! Must connect ONLY to `U2 B−`** |
| `U2 P+` | `VBAT_PROT+` bus (`U1 BAT+`, `C1+`, `C3`, `U3 BAT+`, `R1`, `Q2 S`) | `VBAT_PROT+` | `20 AWG` to `Q2` Source; `22–24 AWG` to `U3` / `R1` |
| `U2 P−` | `Common GND` star bus (`U1 BAT−`, `C1−`, `C3`, `U3 BAT−/GND`, `R2/C2`, `Q1 E`, `U4 IN−`, `Q3 S`) | `Common GND` | `20 AWG` to `U4 IN−` and `Q3` Source |

### Stage 3 — XIAO ESP32-C3 & Battery ADC Telemetry
| From | To | Net | Notes |
| :--- | :--- | :--- | :--- |
| `VBAT_PROT+` | `U3` Rear **`BAT+`** pad, `C1 +`, `C3` | `VBAT_PROT+` | Keep `C1 (470 µF)` + `C3 (0.1 µF)` close to `U3` |
| `Common GND` | `U3` Rear **`BAT−`** pad & `Pin 13 (GND)` | `Common GND` | Tie rear `BAT−` and header `GND` to star ground |
| `VBAT_PROT+` → `R1 (100 kΩ)` → midpoint | **`U3 Pin 2 (D1 / A1 / GPIO3)`** | `ADC_VBAT` | `R2 (100 kΩ)` & `C2 (0.1 µF)` from midpoint to `Common GND` |
| **`U3 Pin 3 (D2 / A2 / GPIO4)`** | `R8 (100 kΩ)` to `GND` + `R3 (10 kΩ)` → `Q1 Base` | `BOOST_EN` | Clean non-strapping RTC GPIO |
| **`U3 Pin 11 (D10 / GPIO10)`** | `R7 (10 kΩ)` to `GND` + `R6 (220 Ω)` → `Q3 Gate` | `SOL_PWM` | Clean non-strapping `20 mA` GPIO (`20 kHz` PWM) |
| `U3 Pin 1 (D0)`, `Pin 9 (D8)`, `Pin 10 (D9)` | **Leave Unconnected** | — | ESP32-C3 boot strapping pins |

### Stage 4 — Soft-Start Boost Gate, 12V Boost & Hit-and-Hold Solenoid
| From | To | Net | Pinout & Polarity Check |
| :--- | :--- | :--- | :--- |
| `Q1` (`2N3904`/`BC547`) Emitter | `Common GND` | `Common GND` | Facing flat face: **`2N3904` = E-B-C** · **`BC547` = C-B-E** |
| `Q1` Collector | `R5 (4.7 kΩ)` → `Q2` Gate (`Pin 1`) | `PFET_GATE` | Pulls `Q2` Gate to `~0.19 V` when ON (`Vgs ≈ -3.0 V` at `3.2 V` cell) |
| `VBAT_PROT+` | `Q2` Source (`Pin 3`), `R4 (100 kΩ)` → `Q2` Gate, `C_SS (0.22 µF)` → `Q2` Gate | `VBAT_PROT+` | **`NDP6020P` front view: `1=G, 2=D, 3=S` — Source MUST go to battery!** |
| `Q2` Drain (`Pin 2`) | `U4 IN+` | `VBAT_GATED+` | `20 AWG` heavy wire |
| `U4 IN−` & `U4 OUT−` | `Common GND` (star ground) | `Common GND` | `20 AWG` heavy return wire |
| `U4 OUT+` (`+12.0 V`) | `M1 +` (Solenoid) & **`D2` (`1N5822`) Cathode (silver stripe)** | `+12V_RAIL` | `22 AWG` |
| `M1 −` (Solenoid) & `D2` Anode | `Q3` (`FQP30N06L`) Drain (`Pin 2`) | `SOL_DRAIN` | Keep `D2` close to `M1`/`Q3` for clean `20 kHz` freewheeling |
| `Q3` Source (`Pin 3`) | `Common GND` (directly to `U4 OUT− / IN−` ground) | `Common GND` | `20–22 AWG`; `FQP30N06L` front view: `1=G, 2=D, 3=S` |

---

## 4. Energy Budget & Autonomy (12V Solenoid Held Open 20+ min/day)

Calculations assume a typical **12V NC water/dosing solenoid (`0.45 A` / `5.4 W` full DC)**, a **`3000 mAh` (`~9.5 Wh` usable) 18650 cell**, `~78–80%` `LTC1871` boost efficiency, and `~20 mA` active XIAO (Wi-Fi OFF during the hold window):

| Daily Solenoid Runtime | Mode | Solenoid + Boost Draw | Sleep + Wi-Fi Sync | **Total Daily Energy** | **Cloudy Autonomy (`1× 18650`)** | **Cloudy Autonomy (`2× 18650` 1S2P)** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **20 min / day** | **55% Hit-and-Hold PWM** | `0.74 Wh` | `0.06 Wh` | **`0.80 Wh/day`** | **`~11.8 days`** | **`~23.5 days`** |
| **30 min / day** | **55% Hit-and-Hold PWM** | `1.12 Wh` | `0.06 Wh` | **`1.18 Wh/day`** | **`~8.0 days`** | **`~16.0 days`** |
| **60 min / day** | **55% Hit-and-Hold PWM** | `2.23 Wh` | `0.06 Wh` | **`2.29 Wh/day`** | **`~4.1 days`** | **`~8.3 days`** |
| 20 min / day | 100% DC *(no PWM)* | `2.25 Wh` | `0.06 Wh` | `2.31 Wh/day` | `~4.1 days` | `~8.2 days` |
| 30 min / day | 100% DC *(no PWM)* | `3.38 Wh` | `0.06 Wh` | `3.44 Wh/day` | `~2.7 days` | `~5.5 days` |

**Solar Panel Harvest (`CN3065` linear charger ≈ `73%` efficiency after `D3`):**
* **`2.5 W` (`500 mA`) panel (Recommended):** `~3.6 Wh/day` in cloudy winter (`2 PSH`) · `~7.3 Wh/day` in summer (`4 PSH`) → **4.5× winter margin** for 20 min/day PWM, and still positive even at **60 min/day PWM**!
* **`1.6 W` (`250 mA`) panel:** `~1.8 Wh/day` winter · `~3.6 Wh/day` summer → works for 20–30 min/day **with Hit-and-Hold PWM**; **insufficient** for 100% DC!
* **`1.0 W` (`160 mA`) panel:** `~1.1 Wh/day` winter · `~2.3 Wh/day` summer → too tight for 20+ min/day year-round; upgrade to `2.5 W`.

> [!IMPORTANT]
> **Why `55%` PWM saves `~70%` energy:** With a fast Schottky freewheeling diode (`D2 = 1N5822`) across the inductive solenoid coil, coil current flows continuously at $I_{\text{coil}} \approx D \cdot I_{\text{full}}$, and the 12V boost only supplies that current during the ON fraction $D$. Total power scales with the **square** of duty cycle ($P \propto D^2$): at $D = 0.55$, power drops to $0.55^2 \approx 30\%$ of full DC!

---

## 5. Step-by-Step Build & Progressive Bench Testing Guide

Build and verify **one stage at a time** — never power everything at once on the first try!

### Step 1 — Bench-Test Stage 2 (18650 + Fuse + 1S BMS)
1. Check your 18650 cell voltage with a multimeter (`3.5–4.1 V`).
2. Solder `F1` (`4 A` fuse) in series with the battery holder's red `+` wire to `U2 B+`, and the holder's black `−` wire to `U2 B−`.
3. Insert the 18650 cell and measure across `U2 P+ / P−`. If it reads `0 V` (normal BMS shipping latch), momentarily touch `4.2–5.0 V` (via `U1`) across `P+ / P−` to wake the BMS. Confirm `P+ / P−` now matches the cell voltage.
4. *(If reusing `JL-1P` instead of a 1S BMS: leave `UPS输出开关` **OPEN**, confirm `UPS OUT` is `0 V`, and confirm `BATT OUT+ / BATT OUT−` shows cell voltage and `BATT OUT+` has `0 Ω` continuity to `B+`.)*

### Step 2 — Bench-Test Stage 1 (Solar Charger `U1` + OR-ing Diodes)
1. Take `PV1` into direct midday sun and measure open-circuit voltage (`Voc`). If `Voc > 6.2 V`, solder `ZD1` (`5.6 V 1 W` Zener, stripe to `SOL+`) across `U1 SOL+ / SOL−`.
2. Double-check `U1` bottom solder pads left-to-right: **`+` (`SOL+`), `−` (`SOL−`), `−` (`BAT−`), `+` (`BAT+`)**. *(If using `PH2.0-2P` plugs, note left and right sockets have opposite red/black polarity!)*
3. Wire `D3` & `D4` (silver stripes joined to `U1 SOL+`) and connect `U1 BAT+ / BAT−` to `U2 P+ / P−`.
4. Plug a 5V USB power bank into `5V Top-Up` and verify `U1`'s `CH` LED lights and `P+ / P−` rises smoothly toward `4.20 V` (stops at `4.20 V`, `OK` LED lights). Unplug USB top-up. Leave the solar kit's green 4-bar LED battery meter **disconnected**.

### Step 3 — Bench-Test Stage 3 (`U3` XIAO ESP32-C3 + ADC Calibration)
1. Solder `C1 (470 µF)` + `C3 (0.1 µF)` across `VBAT_PROT+ / Common GND` near `U3`, and wire `R1 (100 kΩ)` / `R2 (100 kΩ)` / `C2 (0.1 µF)` midpoint to **`Pin 2 (D1 / A1 / GPIO3)`**.
2. Wire `VBAT_PROT+` and `Common GND` to `U3`'s rear **`BAT+`** and **`BAT−`** pads (and tie `Pin 13 GND` to `Common GND`). Attach the U.FL Wi-Fi antenna!
3. Disconnect solar/USB top-up, plug USB-C into `U3`, and flash a simple test sketch reading `analogReadMilliVolts(A1) * 2.0` (Arduino) or `attenuation: 12db` (ESPHome).
4. Compare the serial reading against your multimeter across `U2 P+ / P−` and fine-tune the `2.0` multiplier (typically `1.97–2.03`). Unplug USB-C and confirm `U3` runs cleanly off the 18650 alone.

### Step 4 — Pre-Set `U4` (`LTC1871`) & Test Stage 4A (Soft-Start Boost Gate)
1. **Before wiring `U4` to `Q2`:** Power `U4` on the bench from `3.3 V – 4.0 V`, turn the blue multi-turn trimpot until `U4 OUT+` reads **`12.00 V`**, and switch OFF any onboard 7-segment LED voltmeter.
2. Wire `Q1` (`2N3904` or `BC547` — verify E-B-C vs C-B-E!), `Q2` (`NDP6020P` — verify `Pin 3 Source → VBAT_PROT+`, `Pin 2 Drain → U4 IN+`), `R3`, `R4`, `R5`, `R8`, and `C_SS`.
3. Power up with `D2 (GPIO4)` **LOW**: confirm `U4 IN+` reads **`0.0 V`** (and total sleep current in series with `BT1` is `< 100 µA`).
4. Drive `D2 (GPIO4)` **HIGH**: confirm `U4 OUT+` ramps cleanly to **`12.0 V`** without resetting `U3`.

### Step 5 — Wire Stage 4C & Tune Hit-and-Hold PWM Under Real Pressure
1. Wire `Q3` (`FQP30N06L`), `R6 (220 Ω)`, `R7 (10 kΩ)`, **`D2` (`1N5822` Schottky, stripe → `+12 V`)**, and `M1` (12V solenoid).
2. Run a bench test firing the exact 5-step firmware sequence below **with actual water line pressure on the valve**:
   * Confirm the solenoid snaps cleanly open during the `500 ms` 100% pull-in pulse.
   * Test hold duty cycle starting at **`60%`**, stepping down in `5%` increments (`55%`, `50%`, `45%`) until you find the drop-out point, then set your production hold duty **+10% above drop-out** (typically **`50–60%`**).
   * Hold open for 20 minutes while checking temperatures: `Q2`, `Q3`, `D2`, and `M1` should all stay comfortably cool/warm to the touch, and `U4` should hold `12.0 V` cleanly down to `3.4 V` battery.
3. **Outdoor Enclosure Note:** Because `CN3065` has no battery NTC thermistor, mount the solar panel with an air gap shading the weatherproof enclosure so the 18650 stays within `0 °C – 45 °C` while charging.

---

## 6. Reference Firmware Firing Sequence (Arduino / ESP-IDF Logic)

```cpp
// Verified XIAO ESP32-C3 non-strapping pin assignments (Rev 3)
constexpr int PIN_ADC_VBAT = D1;   // GPIO3 (ADC1_CH3) — 2:1 battery divider
constexpr int PIN_BOOST_EN = D2;   // GPIO4 (RTC GPIO) — Q1 -> Q2 soft-start boost gate
constexpr int PIN_SOL_PWM  = D10;  // GPIO10 (20mA)    — Q3 20 kHz Hit-and-Hold PWM

constexpr float VBAT_CAL_FACTOR = 2.00f;  // Tune against multimeter at U2 P+/P-
constexpr float VBAT_LVC_VOLTS  = 3.40f;  // Refuse valve fire below 3.40V (prevents BMS latch)
constexpr uint32_t PWM_FREQ_HZ  = 20000;  // 20 kHz (silent)
constexpr uint8_t  PWM_RES_BITS = 8;
constexpr uint8_t  HOLD_DUTY    = 140;    // ~55% of 255 (bench-tune +10% above valve drop-out)

float readBatteryVolts() {
  uint32_t mvSum = 0;
  for (int i = 0; i < 16; ++i) {
    mvSum += analogReadMilliVolts(PIN_ADC_VBAT);
    delay(2);
  }
  return (mvSum / 16.0f / 1000.0f) * VBAT_CAL_FACTOR;
}

bool runSolenoidCycle(uint32_t durationMs) {
  if (readBatteryVolts() < VBAT_LVC_VOLTS) {
    return false; // Low battery lockout
  }

  // 1. Pre-charge 12V boost with ZERO solenoid load
  ledcWrite(PIN_SOL_PWM, 0);
  digitalWrite(PIN_BOOST_EN, HIGH);
  delay(40); // Allow Q2 soft-start (~1ms) + LTC1871 stabilization

  // 2. Full 12V pull-in pulse (500 ms)
  ledcWrite(PIN_SOL_PWM, 255);
  delay(500);

  // 3. Drop to Hit-and-Hold PWM (Wi-Fi should be OFF during hold)
  ledcWrite(PIN_SOL_PWM, HOLD_DUTY);
  if (durationMs > 500) {
    delay(durationMs - 500);
  }

  // 4. Clean reverse shutdown (solenoid OFF first, then boost OFF)
  ledcWrite(PIN_SOL_PWM, 0);
  delay(20);
  digitalWrite(PIN_BOOST_EN, LOW);
  return true;
}
```
