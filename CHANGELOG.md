# Changelog

**EIZM-001A | Touch Pro**  
Developed by EIZM LAB · Designed by Omar Alchaar

This file records notable changes to the hardware and its accompanying
documentation. Hardware revision identifiers refer to PCB design revisions.
Development milestones are recorded within the same revision unless a new
hardware revision is explicitly assigned.

## Rev. A01 — Engineering Preview

**Record date:** 2026-12-24  
**Status:** Initial digital release candidate; public publication and physical validation pending.

### Added

- Single-channel capacitive touch sensor design based on the Microchip
  AT42QT1010-TSHR.
- Integrated circular PCB sensing electrode (nominal diameter: 10 mm).
- Intended regulated 3.3 V / 5 V DC supply.
- Active-high push-pull (PP) and active-low open-drain (OD) outputs.
- Four-pin, 2.54 mm pitch J1 connector: VCC, GND, PP and OD.
- Fast-mode default configuration (R2 fitted, R3 unpopulated), with an
  alternative low-power configuration for evaluation.

### Changed during design development

- 2026-12-20 to 2026-12-21: developed the PCB in EasyEDA Pro and adopted
  two-sided component placement to fit a compact two-layer board.
- 2026-12-21 to 2026-12-23: refined routing, component positions,
  pad clearance and silkscreen as part of the internal design-for-
  manufacture review.
- 2026-12-23: revised the board outline from approximately 12 × 20 mm
  to 12 × 20.5 mm to improve J1 body-to-edge clearance. The latest
  Gerber outline is approximately 11.999 × 20.498 mm.
- 2026-12-23: increased all four J1 plated through-hole diameters from
  approximately 1.10 mm to 1.20 mm (47.2 mil in the design) while
  retaining their centers.
- 2026-12-23: regenerated the EasyEDA project, Gerber, BOM and
  pick-and-place files for the current review set.

### Review and verification

- The last documented DRC and schematic-to-PCB consistency checks
  passed before the final J1 outline and hole revisions. Repeat both
  checks on the current files before fabrication.
- The internal PCB DFM review was closed on 2026-12-23; manufacturer
  acceptance remains unconfirmed.
- J1 edge-clearance and through-hole warnings were absent in the
  subsequent SMT DFM screenshot after the J1 changes.
- The assembly BOM identifies 11 fitted components across 9 line items.
  R3 is DNP (Do Not Populate); E1 is an integral PCB electrode.
  Neither should be placed as a separate component.

### Documentation

- 2026-12-24: prepared and approved the project cover and visual identity,
  README, preliminary Datasheet, preliminary User Guide, Pinout Diagram
  and LICENSE notice for the proposed digital release.
- Selected CC BY-NC-SA 4.0 for the original project materials covered
  by the license notice. The Eizm Teknoloji name and logo are excluded;
  third-party materials retain their applicable rights.

### Open issues and limitations

- Q1 orientation in the assembly preview recurs on re-import of the
  raw component placement data. A local visual correction was
  demonstrated, but it is not preserved in the raw CPL. Resolve and
  verify the final assembly orientation before PCBA.
- Final DRC, package-level DFM and manufacturer review are pending.
- No fabricated or assembled Touch Pro prototype, electrical
  characterization or environmental qualification is documented.
  No manufacturing approval or product compliance is claimed.

### Planned next steps

- Finalize release documentation and review the public project package.
- Before a future prototype order, close the assembly and manufacturing
  review issues and verify the final production files.
- Perform first power-up, functional testing and electrical
  characterization when assembled hardware becomes available.

---

Copyright (c) 2026 Omar Alchaar / EIZM LAB.  
See LICENSE.txt for the project-material license and exclusions.
