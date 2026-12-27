# 555 Timer Night Safety Beacon Light (PCB)

A custom single-sided PCB implementing an **NE555 astable multivibrator** LED beacon, designed and fabricated in **EasyEDA** as part of *21ECC101J – Electronic System and PCB Design* (Semester II, 2025–26) at SRM Institute of Science and Technology, Kattankulathur.

![3D PCB Render](images/pcb-3d.png)
![PCB Layout](images/pcb-layout.png)

## Overview
- **Operating Mode:** Astable multivibrator (continuous square-wave output, no external trigger)
- **Supply Voltage:** 5 V – 9 V DC (via 2-pin screw terminal `P1`)
- **Design Tool:** EasyEDA (schematic capture, PCB routing, top/bottom layers, and drill/CAM files)
- **Board Fabrication:** Through-hole DIP-8 layout with labeled silkscreen and team markings (`38 35 22`)

## Circuit Schematic & Operation
![EasyEDA Schematic](images/schematic.png)

1. Timing capacitor charges through `R1` and `R2`.
2. Once capacitor voltage reaches $\frac{2}{3}V_{CC}$, the 555 Timer discharges it through `R2`.
3. When it drops below $\frac{1}{3}V_{CC}$, the charging cycle restarts automatically.
4. This produces a continuous square wave on **Pin 3 (OUT)** driving `LED1` through current-limiting resistor `R3`.

**Frequency formula:**
$$f = \frac{1.44}{(R_1 + 2R_2) \times C}$$

## Bill of Materials (BOM)
| Designator | Component | Value / Package |
| :--- | :--- | :--- |
| `U2` | 555 Timer IC | NE555, DIP-8 |
| `R1` | Resistor | 10 kΩ |
| `R2` | Resistor | 1 kΩ |
| `R3` | Resistor (LED current limiter) | 1 kΩ |
| `C1` | Electrolytic Capacitor (Control) | 1 µF |
| `C2` | Electrolytic Capacitor (Timing) | 1 µF |
| `LED1` | Indicator LED | Red, through-hole |
| `P1` | Power Connector | 2-pin screw terminal (`VCC` / `GND`) |

## PCB Copper / Etching Artwork
![PCB Artwork](images/pcb-artwork.jpg)

## Bench Observations & Measurements
- **Operating range:** 5 V – 9 V DC
- **LED forward voltage:** ~2 V
- **LED current:** 10 – 15 mA
- **Measured blink frequency:** ~12 Hz *(visually clear continuous blink)*

## Team
- **Jayanee R S** (`RA2511052010022`)
- **A Dhayashree** (`RA2511052010035`)
- **Jananee R** (`RA2511052010038`)

## References
- NE555 Timer Datasheet
- Sedra & Smith, *Microelectronic Circuits*
- Floyd, *Electronic Devices*
