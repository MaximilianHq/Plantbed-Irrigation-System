# Plantbed Irrigation System (`MPIS v1.0`)

![Altium Designer](https://img.shields.io/badge/CAD-Altium%20Designer-A5915F?style=flat-square)
![LTspice](https://img.shields.io/badge/Simulation-LTspice-2E7D32?style=flat-square)
![Hardware](https://img.shields.io/badge/Logic-100%25%20Discrete%20Hardware-0277BD?style=flat-square)
![Course](https://img.shields.io/badge/LiU-TNE087-00B9E7?style=flat-square)

An automated, **microcontroller-free** plantbed irrigation controller designed, fabricated, and assembled from scratch in-house at Linköping University (TNE087). Instead of off-the-shelf 555 timers or an MCU, all timing, sensing, and pump-control logic is built using custom discrete 555-style oscillators, comparators, logic gates, and solid-state relays.

<p align="center">
  <img src="assets/pcb_3d.png" alt="MPIS v1.0 3D PCB Render" width="680"/>
</p>

---

## System Architecture

<p align="center">
  <img src="assets/block_diagram.png" alt="System Block Diagram" width="750"/>
</p>

The system periodically polls soil moisture and triggers a timed watering cycle when the soil is dry:

1. **Power Stage (`9 V` → `5 V`)**  
   Powered via a 9 V DC barrel jack (PP3 battery or wall adapter) for optimal oscillator headroom, stepped down to 5 V via an `L78S05CV` linear regulator for logic ICs and the moisture sensor.
2. **Timer A — Polling Interval (Astable Oscillator + Counter)**  
   A custom-built astable 555-style oscillator using `LM339AN` comparators, `SN74HCT02N` NOR gates (SR latch), and a `2N3904BU` discharge BJT drives a 12-bit ripple counter (`CD4040BE`) to generate long periodic sampling intervals.
3. **Sensor Front-End & Trigger Logic**  
   An analog soil moisture sensor (0–5 V via Grove B4B) is compared against a reference voltage using an `LM311P` comparator. The comparator output and Timer A's output feed two series-connected `2N3904BU` BJTs acting as a discrete NAND gate to trigger Timer B.
4. **Timer B — Pump Duration (Monostable Oscillator & Relay Driver)**  
   A custom monostable 555-style oscillator (`LM339AN` + `SN74HCT02N`) sets the watering duration and drives two photovoltaic solid-state relays (`PVT412LPBF`) switching the DC water pump output.

---

## PCB Design & In-House Fabrication

The 2-layer board (`MPIS v1.0`) was designed in **Altium Designer** specifically around the constraints of manual university lab manufacturing:

| Parameter | Specification |
| :--- | :--- |
| **Trace Widths** | `0.5 mm` signal traces / `1.0 mm` power rails |
| **SMD Package Size** | `3216` metric (`1206` imperial) for reliable manual assembly |
| **Manufacturing Process** | Negative photolithography (Gerber2Bitmap + Run-Photo-USB) & RoutePro 3000 CNC drilling |
| **Assembly** | Top SMD via solder paste + hotplate; bottom SMD via hot air; DIP hand-soldered |
| **Design Rules** | Avoided routing under SMD/DIP pads and minimized signal vias for manual electroplating reliability |

<p align="center">
  <img src="assets/pcb_layout.png" alt="MPIS v1.0 2-Layer PCB Layout" width="600"/>
</p>

---

## Measured Performance & Lessons Learned

Testing verified clean, stable periodic waveforms from both custom oscillators — a noticeable improvement over earlier `uA741` op-amp prototypes thanks to switching to dedicated `LM339AN` comparators:

| Subsystem | Calculated | Measured |
| :--- | :---: | :---: |
| **Astable Oscillator (Timer A)** | `1.45 Hz` | `1.86 Hz` |
| **Monostable Pulse (Timer B)** | `11.3 s` | `11 ± 1 s` |

**Engineering Takeaways:**
- **Trimpot Footprints:** Miswired trimpot footprints in Altium were resolved during bring-up by replacing them with fixed SMD resistors/capacitors (`33 kΩ / 10 µF` for Timer A, `47 kΩ / 220 µF` for Timer B).
- **Comparator Polarity:** Swapped inverting/non-inverting inputs on the `LM311P` inverted the moisture trigger condition, and the fixed `VCC/2` divider sat too high relative to the sensor's ~1 V wet-soil output — a clear lesson in thorough schematic & footprint review prior to fab.
- **Manual Vias:** Despite initial concerns about hand-electroplated vias, they held up reliably throughout testing.

---

## Repository Structure

```text
Plantbed-Irrigation-System/
├── Bevattningssystem/      # Altium Designer project, schematics, PCB layout, BOM & STEP models
├── Libraries/              # Custom Altium schematic & PCB libraries (Grove, connectors, headers)
├── Model/                  # Autodesk Inventor 3D assembly & printable enclosure/pump mount (.stl, .3mf)
├── RoutePro3000/           # CNC PCB drilling files
├── Simulation/             # LTspice schematics, models (LM339, uA741) & PDF plots
└── Fabrication limits LIU 2020.pdf