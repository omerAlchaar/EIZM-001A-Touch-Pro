# EIZM-001A | Touch Pro

**Compact Capacitive Touch Sensor — Rev. A01**

**Engineering Preview · 24 December 2026**

Developed by **EIZM LAB**, Eizm Teknoloji  
Designed by **Omar Alchaar**

## Overview

Touch Pro is a compact, single-channel capacitive touch sensor hardware design based on the Microchip AT42QT1010. It integrates a circular PCB sensing electrode and provides two digital output interfaces for evaluation with embedded systems.

This revision is shared for educational, research and non-commercial use. No fabricated Touch Pro prototype or physical performance results are available yet.

## Design specifications

| Parameter | Rev. A01 design |
| --- | --- |
| Project ID | EIZM-001A |
| Hardware revision | A01 |
| Sensing IC | Microchip AT42QT1010-TSHR |
| Intended supply | 3.3 V or 5 V DC |
| Sensing method | Single-channel capacitive touch |
| Sensing electrode | Integrated circular PCB electrode, nominal 10 mm diameter |
| PCB dimensions | Approximately 12 × 20.5 mm |
| Copper layers | 2 |
| Component placement | Both sides |
| Connector | 1 × 4, 2.54 mm pitch through-hole header |
| Output PP | Active-high push-pull logic through a 4.7 kΩ series resistor |
| Output OD | Active-low open-drain logic using an AO3400A N-channel MOSFET |
| Default mode | Fast mode, R2 fitted and R3 unpopulated |
| Design environment | EasyEDA Pro |
| Validation status | Engineering preview, physical validation pending |

These values describe the design. They are not measured electrical characteristics or guaranteed product ratings.

## Pin configuration

View the front of the board with the circular electrode above J1. The connector pins run from left to right as follows.

| Pin | PCB label | Signal | Function |
| --- | --- | --- | --- |
| 1 | VCC | VCC | Intended 3.3 V or 5 V DC supply |
| 2 | GND | GND | Supply and signal ground |
| 3 | PP | OUT_PP | Active-high logic output |
| 4 | OD | OUT_OD | Active-low open-drain output, requires an external pull-up |

| Intended state | PP | OD with external pull-up |
| --- | --- | --- |
| No touch | LOW | HIGH |
| Touch detected | HIGH | LOW |

The states above are the intended steady-state behavior. Timing, levels, transient behavior and receiver compatibility have not been measured.

## Design architecture

- **Touch sensing:** U1 (AT42QT1010), C2 (10 nF) and R1 (4.7 kΩ) form the sensing network connected to the integrated electrode E1.
- **Power:** C1 (100 nF) provides local supply decoupling.
- **Push-pull interface:** U1 OUT is routed through R6 (4.7 kΩ) to OUT_PP for a high-impedance logic input.
- **Open-drain interface:** R4, R5 and C3 form the gate network for Q1 (AO3400A), an N-channel MOSFET that pulls OUT_OD low when enabled. The receiving circuit supplies the pull-up.
- **Operating mode:** R2 and R3 are alternative 0 Ω links. Populate exactly one. Rev. A01 uses R2; R3 is DNP (Do Not Populate). Fitting both creates a direct supply-to-ground short.

Use a common ground and match the receiver logic levels to the supply and output interface. OUT_PP is not intended to drive loads directly. When operating the sensor at 5 V, do not connect PP directly to a non-5-V-tolerant 3.3 V input. This revision has no established 24 V industrial interface rating.

## Intended evaluation

- Embedded touch input and button-replacement experiments
- Microcontroller and human-machine-interface prototypes
- Research into compact capacitive sensing hardware

Environmental immunity, ESD, EMI, sensitivity through cover materials, response time, power consumption and long-term reliability remain to be tested. No industrial qualification or regulatory compliance is claimed.

## Development status

| Activity | Status |
| --- | --- |
| Schematic and PCB layout | Provisionally completed |
| DRC and schematic-to-PCB consistency | Passed the last documented check before the latest J1 changes |
| PCB manufacturing review | Internal DFM review completed; manufacturer acceptance pending |
| SMT assembly review | Open Q1 orientation issue in the exported component placement data |
| Fabrication and assembly | Not performed |
| Electrical and functional tests | Pending |
| Environmental and reliability tests | Pending |

## Design files

The current design reference set consists of:

| File | Purpose |
| --- | --- |
| `ProPrj_EIZM-001A_Touch_Pro_EPRO2.epro2` | Editable EasyEDA Pro project |
| `Gerber_Touch_Pro_PCB_EPRO2.zip` | PCB fabrication data for review |
| `BOM_Touch_Pro_Board_Touch_Pro_PCB_2026-12-23(2).xlsx` | Bill of materials |
| `PickAndPlace_Touch_Pro_PCB_2026_12_23(2).xlsx` | Component placement data for review |

Availability of individual downloads depends on the published project package. Review the revision and all applicable design and assembly checks before using these files.

**Manufacturing hold:** Q1 orientation must be resolved in the final placement workflow. A fresh DRC, schematic-to-PCB consistency check and manufacturing review are required for the current board export. E1 is an integral PCB electrode, not a separately placed component. R3 must remain unpopulated in the default configuration.

## Future development

- Prototype fabrication and electrical characterization
- Sensitivity and response optimization
- Noise immunity and ESD protection improvements
- Further miniaturization
- Optional external electrode support in a future revision

## License

The EIZM-001A project materials released under the selected license are licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International license (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

For non-commercial redistribution, credit Omar Alchaar / EIZM LAB, link to the license and identify any modifications. If you distribute a modified version, apply the same license as required by CC BY-NC-SA 4.0. Commercial licensing enquiries may be directed to the project owner. Third-party component documentation, libraries and trademarks retain their respective rights. The Eizm Teknoloji name and logo are brand identifiers and are excluded from the project-material license.

## Reference

- [Microchip AT42QT1010 datasheet (DS40001946A)](https://www.microchip.com/content/dam/mchp/documents/OTH/ProductDocuments/DataSheets/40001946A.pdf)
- [Alpha & Omega Semiconductor AO3400A datasheet](https://aosmd.com/res/data_sheets/AO3400A.pdf)

---

**EIZM LAB · Eizm Teknoloji**  
*Where Innovation Meets Technology*
