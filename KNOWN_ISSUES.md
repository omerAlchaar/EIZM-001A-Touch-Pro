# Known Issues and Validation Status

**EIZM-001A | Touch Pro — Rev. A01**  
**Engineering Preview · 24 December 2026**  
EIZM LAB | Designed by Omar Alchaar

This document records open design-review items, assembly constraints and
unverified operating characteristics for the initial digital release
candidate. The hardware is provided for educational and non-commercial
evaluation. No fabricated or assembled prototype has been validated.

## 1. Open engineering issues

| ID | Issue | Status | Required before |
| --- | --- | --- | --- |
| KI-01 | Q1 orientation in assembly preview | Open; correction not retained in raw CPL | PCBA order |
| KI-02 | Final design checks after J1 changes | Pending verification | PCB fabrication / PCBA |
| KI-03 | Mixed SMT/THT manufacturing review | Manufacturer acceptance pending | PCB fabrication / PCBA |
| KI-04 | Physical electrical and functional validation | Not performed | Application deployment |

### KI-01 — Q1 assembly orientation

**Affected component:** Q1, AO3400A, SOT-23, bottom side.

When the raw component placement file (CPL) is imported into the
assembly preview, the Q1 model is rotated relative to its three pads.
A 180-degree adjustment of the model in JLCDFM produced visible alignment,
including the pin-1 marker. The mismatch recurred when the new package was
loaded. The current raw CPL still reports 180 degrees.

The cause has not been conclusively established. A difference in the
assembly model's rotation convention is suspected. An electrical footprint
error has not been demonstrated.

**Required action:** Verify the manufacturer's rotation convention and the
gate/source/drain mapping against the schematic, footprint and assembly
preview. Apply a manufacturer-specific placement correction only after
verification. Preserve the raw source export and verify all three leads,
pin 1, and the final assembly review. Do not rotate the electrical
footprint solely to compensate for the assembly model.

**Closure:** Correct alignment verified in the actual order configuration,
with the correction retained and a fresh assembly review completed.

### KI-02 — Final DRC and schematic-to-PCB consistency

The last documented check on 23 December 2026 reported zero DRC issues
across 126 check items. The schematic matched the PCB at that checkpoint.

The J1 body-to-edge and plated through-hole changes were made afterward.
The current Gerber outline is approximately 11.999 x 20.498 mm, and the
four J1 plated through-holes are approximately 1.20 mm (47.2 mil).
Those dimensions were checked in the exported files; a complete post-change
DRC and schematic-to-PCB check have yet to be documented.

**Closure:** Run and record fresh DRC and schematic-to-PCB consistency
checks on the exact current design. Regenerate and review the corresponding
Gerber, drill, BOM and placement files if further changes are made.

### KI-03 — Manufacturing and assembly review

The internal PCB DFM review was closed on 23 December 2026. The later
SMT DFM screenshot no longer showed the earlier J1 edge-distance and
lead-to-hole warnings. This confirms improvement in the displayed
checks, but does not establish manufacturer acceptance or a complete
warning-free final report.

The board uses two-sided SMT placement and a through-hole J1 connector.
The mixed-assembly process, THT-to-SMD clearances, finished hole
tolerances, solder mask and silkscreen must be reviewed on the final
package. A complete Gerber layer review and successful import of the
current design package have not been documented.

**Closure:** Confirm the manufacturer's assembly method and acceptance
of the actual files, including the final J1 and Q1 configuration.

### KI-04 — Physical validation

No Touch Pro Rev. A01 prototype has been fabricated, assembled or tested.
Component datasheet characteristics and design calculations do not
constitute module-level measurements.

The following are pending:
- Power-up, supply current and operating voltage checks at the intended
  regulated 3.3 V and 5 V DC supply settings.
- Touch/release behavior, output voltage levels and response time.
- Repeatability, sensitivity and cover-material evaluation.
- Noise susceptibility, ESD/EMI, environmental and reliability testing.

**Closure:** Obtain an assembled prototype and record actual measured
results under defined test conditions. Establish application-specific
acceptance criteria before deployment.

## 2. Configuration and interface constraints

These are design constraints, not reported failures.

### Assembly population

- The default Fast mode uses R2 (0 ohm) fitted and R3 unpopulated (DNP).
- For Low Power mode evaluation, fit R3 only; remove R2 first.
  Fitting both links shorts VCC to GND. Change links with power removed.
- E1 is the integrated PCB sensing electrode and is not a separate
  component to place.
- The raw CPL includes 13 designators; the assembly BOM specifies 11
  fitted components across 9 line items. Exclude R3 and E1 from the
  default placement list.

### Electrical interface

- The intended supply is regulated 3.3 V or 5 V DC. Do not apply a
  9 V battery directly or connect the board to mains.
- PP is designed as active-high push-pull logic. Use a high-impedance
  receiver; do not connect PP at a 5 V supply directly to a
  non-5-V-tolerant 3.3 V input.
- OD is designed as active-low open-drain logic and requires an external
  pull-up to a compatible logic rail. A 10 kohm pull-up is a proposed
  starting value for evaluation, not a measured requirement.
- Use a shared ground. Output drive capability and allowable external
  load current have not been characterized at module level.
- No 24 V industrial interface rating, safety certification, regulatory
  compliance or industrial qualification is claimed.

## 3. Release readiness

The digital documentation describes an engineering preview. The current
hardware files are a design review reference, not an approved
manufacturing or production package.

Before a future fabrication or assembly order, close KI-01 through
KI-03 as applicable. Complete KI-04 before making performance claims or
using the module in a deployed application.

Related project documents: README.md, preliminary Datasheet, User Guide,
Pinout Diagram, CHANGELOG.md and LICENSE.txt.

---

Copyright (c) 2026 Omar Alchaar / EIZM LAB.  
See LICENSE.txt for the project-material license and exclusions.
