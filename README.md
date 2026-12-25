# Battery Solutions — Solar 18650 & Gated 12V Solenoid Controller

Interactive light-blueprint 2D/3D HTML viewer, vector schematic, live energy budget calculator, BOM tracker, and step-by-step build guide for the **Rev 3 Solar 18650 & Gated 12V Hit-and-Hold Solenoid Controller**.

- **[Launch Interactive Viewer (`index.html`)](https://sgeowen.github.io/battery-solutions/)** *(enable GitHub Pages on `main` / root)*
- **Works locally too:** double-click `index.html` directly via `file://` — no build step required.

## Highlights (Rev 3)

- **Direct 3.7V Architecture:** Runs a **Seeed Studio XIAO ESP32-C3** straight off protected `3.7V` (`BAT+/BAT-` pads) with zero 5V boost and zero relay (**`~73 µA`** sleep drain).
- **Soft-Start High-Side Boost Gate:** `NDP6020P` logic-level P-MOSFET (`≤70 mΩ @ -2.7V`) + `~1 ms` RC soft-start into the `LTC1871` 12V boost module.
- **20 kHz Hit-and-Hold PWM Solenoid Drive:** Uses an `FQP30N06L` low-side N-MOSFET and fast `1N5822` Schottky diode (`100%` for `500 ms` pull-in → `55%` hold), cutting daily solenoid energy by **~70%** (`0.74 Wh/day` vs `2.25 Wh/day` for 20 min/day).
- **Safe Non-Strapping Pinout:** `D1/A1 (GPIO3)` ADC sense · `D2 (GPIO4)` Boost Enable · `D10 (GPIO10)` Solenoid PWM.

## Repository Structure

```text
battery-solutions/
├── index.html                                           # Standalone interactive 2D/3D viewer & calculator
├── README.md
├── .gitignore
└── solar-solenoid-controller/
    ├── Solar_18650_12V_Solenoid_Controller_Design_Spec.md
    ├── Solar_18650_12V_Solenoid_Controller_Schematic.svg
    └── Solar_18650_12V_Solenoid_Controller_Schematic.png
```
