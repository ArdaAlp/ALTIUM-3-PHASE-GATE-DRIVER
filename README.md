# 3-Phase 24V Gate Driver PCB

![Altium Designer](https://img.shields.io/badge/ECAD-Altium%20Designer-A5915F?style=flat-square&logo=altiumdesigner&logoColor=white)
![Layers](https://img.shields.io/badge/Layers-2--Layer%20PCB-00599C?style=flat-square)
![Status](https://img.shields.io/badge/Status-Design%20Completed-success?style=flat-square)

A compact, symmetrical **3-phase motor gate driver** board designed in **Altium Designer** using **IR2104** half-bridge gate drivers, optimized for **24V DC** power systems.

| 3D Top View |
| :---: |
| ![3D Top View](Docs/render_3d.jpeg) |

## Overview

This board takes 3-phase PWM logic signals and drives six N-channel power MOSFETs in a three half-bridge configuration. The layout emphasizes clean zoning, short gate drive loops, thermal relief, and manufacturability.

### Key Specifications
- **Bus Voltage:** 24V DC
- **Gate Driver Supply ($V_{CC}$):** 12V DC
- **Gate Drivers:** 3 × IR2104 (SOIC-8) with internal dead-time (~520 ns)
- **Bootstrap Circuit:** 10 µF capacitor & Schottky diode per phase
- **Power Stage MOSFETs:** N-Channel Power MOSFETs (IRFZ44NPBF)

## PCB Layout & Design Rules
- **Power & Phase Routing:** Thick traces and polygon pours for `+24VDC`, `GND`, and motor phases (`PH_1`, `PH_2`, `PH_3`).
- **Gate & Logic Routing:** 15–25 mil for gate drive and `+12VDC` supply lines; 10 mil for PWM logic inputs.
- **Clearance:** Minimum 10 mil clearance across the board for safe 24V operation and clean DRC compliance.
- **Placement:** IR2104 drivers placed close to their respective MOSFET pairs to minimize parasitic inductance and ringing.

## Repository Structure
```text
3-Phase-24V-Gate-Driver/
├── Altium_Project/      # Source .PrjPcb, .SchDoc, and .PcbDoc files
├── Docs/                # Smart PDF schematic, 2D layer views, and 3D renders
├── Production/          # (.zip) -> Gerber files, NC Drill, BOM, and DRC
└── README.md            # Project documentation
```

## Author
**Arda Alp**
