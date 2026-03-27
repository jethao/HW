# AirHealth Mechanical Design Spec

## Versioning

- Version: v0.5
- Date: 2026-03-27
- Author: ME Designer

| Version | Date | Author | Summary of Changes | Source of Change | Affected Sections |
| --- | --- | --- | --- | --- | --- |
| v0.1 | 2026-03-23 | ME Designer | Initial mechanical design spec for the AirHealth handheld device. Defined the enclosure concept, ID-envelope compliance, structure, airflow conditioning, EE support, materials, assembly, tolerance, certification, and risk assumptions. | PRD v0.4, `HW/ID/ID_Spec_v0.1.md`, `HW/EE/EE_Design_Spec_v0.1.md`, and `HW/Agents/role-me.md` | Entire document |
| v0.2 | 2026-03-23 | ME Designer | Revised the mechanical spec after `HW/ME/ME_Review_v0.1.md`. Committed the Phase 1 mouth-contact architecture, tightened the drain and dry-out strategy, reconciled sealing/tooling language with ID and EE, and updated assumptions and risks now that the hygiene decision is closed. | `HW/ME/ME_Review_v0.1.md` | Sections 1, 3, 4, 5, 7, 8, 9 |
| v0.3 | 2026-03-23 | ME Designer | Refreshed upstream references to the current ID and EE revisions and aligned the battery cradle with the locked 650 mAh Phase 1 baseline. | `HW/ME/ME_Review_v0.2.md` and `HW/EE/EE_Review_v0.2.md` | Sections 1, 2, 5, 9 |
| v0.5 | 2026-03-27 | ME Designer | Updated the mechanical package for PRD v0.7 to support the sealed 3-color LED light band, long-press button behavior, manufacturing-only Factory mode, and internal HW-ID handling without exposing those flows in consumer hardware. | PRD v0.7 in `PM/PRD/PRD.md` | Sections 1, 2, 4, 5, 6, 7, 8, 9 |

## 1. Overview

### Mechanical design concept

AirHealth is a slim handheld breath-analysis wand with a calm, slick exterior and a mechanically simple interior. The Phase 1 architecture is fixed and committed:

- a two-shell clamshell enclosure
- a fixed overmolded TPE mouth-contact lip integrated into the front shell
- a sealed 3-color LED light band visible from the top-spine viewing angle
- a passive airflow-conditioning path with no fan or pump
- a rear electronics bay and low-mounted battery cavity

Phase 1 does not include a removable hygiene insert. The mouth-contact lip is part of the sealed front-shell system and is intended to be durable, cleanable, and manufacturable without additional consumer-service parts.

The design avoids hinges, sliders, and other moving parts. It must support a handheld grip, a visible status band, and a mouth-end geometry that feels precise rather than bulky. The same single button must support normal consumer input and the deliberate 10-second manufacturing hold for Factory mode, without introducing a second hidden button or exposed factory-only switch.

### Explicit ID-envelope compliance

This design is constrained to the ID envelope defined in `HW/ID/ID_Spec_v0.5.md`:

- Length: 154 mm
- Width: 57 mm
- Thickness: 30 mm
- Target mass: 165-185 g

The proposed mechanical structure is compatible with that envelope and keeps the main grip region at or below the 30 mm thickness limit. It also preserves the requested slim handheld shape, flat table stability, and rear-biased balance.

## 2. Requirements Traceability

| PRD / ID / EE reference | Mechanical requirement | Mechanical response |
| --- | --- | --- |
| PRD v0.4, Section 5 | Handheld product with compact internal architecture | Slim wand enclosure with front mouth zone, mid airflow zone, rear electronics zone, and low battery placement |
| PRD v0.4, Section 5 | Airflow must be stabilized before it reaches the sensors | Passive expansion chamber, baffle geometry, membrane/splash barrier, and sensor placement downstream of conditioned flow |
| PRD v0.7, Section 7 | Minimize moving or serviceable mechanical parts | No active airflow hardware in Phase 1; passive geometry only |
| PRD v0.7, Sections 7 and 14 | Cost target and Phase 1 manufacturability | Low part count, no display, no blower, no articulated mouthpiece |
| PRD v0.7, Sections 5, 7, and 8 | 3-color LED supports state feedback and factory pass/fail | Sealed top-spine light band with enough volume for orange / green / red readability |
| PRD v0.7, Sections 5, 7, and 8 | Factory mode is manufacturing-only and one-time use | No dedicated exterior factory control beyond the main button; no exposed factory-only opening or label |
| PRD v0.7, Sections 5, 7, and 11 | HW-ID is internal-only but must support downstream routing and service | Preserve internal service/manufacturing identifier region without consumer-facing labeling |
| `HW/ID/ID_Spec_v0.5.md` | 154 x 57 x 30 mm envelope and 165-185 g mass target | Mechanical stack sized to stay inside the envelope and preserve balanced feel |
| `HW/ID/ID_Spec_v0.5.md` | Mouth-contact opening, grip zone, rear taper, and one-button / one-light-band guidance | Fixed overmolded TPE lip, oval mouth opening, rear taper, and broad grip cross-section |
| `HW/ID/ID_Spec_v0.5.md` | No rolling, no sharp user edges, visible 3-color indicator, reachable button, bottom USB-C | Flat underside, radiused shell edges, top-spine light band, side button boss, bottom/rear port opening |
| `HW/EE/EE_Design_Spec_v0.5.md` | Main PCB, sensors, battery, charger, BLE, and factory metadata must fit the enclosure | Internal bosses, sensor carrier plane, battery cradle, and port shelf sized for the EE stack |
| `HW/EE/EE_Design_Spec_v0.5.md` | Passive conditioning chamber and no direct breath impingement | Separated mouth cavity, conditioned plenum, and sensor bay with no direct line of sight |
| `HW/EE/EE_Design_Spec_v0.5.md` | Reduce EMI and protect battery, port, sensors, and indicator path | Structural support for shielding, port retention, and thermal separation of hot and wet zones |

## 3. Structure Design

### System structure concept

The baseline mechanical stack is organized front to back as:

1. Fixed overmolded TPE mouth-contact lip integrated with the front shell
2. Passive airflow-conditioning chamber
3. Sensor bay
4. Core electronics bay
5. Battery cradle
6. Rear USB-C / service region

The shell itself is the primary load-bearing structure. Internal ribs, posts, and pocketed walls carry the PCB, sensor module, and battery loads without requiring a metal chassis. A small internal sensor carrier is acceptable if needed to hold sensor alignment, but the Phase 1 design remains shell-driven and low-part-count.

### Assembly strategy

Recommended baseline assembly:

- left and right outer shells
- front shell with integrated overmolded TPE mouth lip
- one sealed light pipe or indicator lens for the 3-color LED band
- one main PCB
- one sensor carrier or sensor subframe
- one battery pack with mechanical stops and adhesive restraint
- one USB-C port support feature tied to the lower shell

Assembly should proceed from the rear or mid-body outward so the mouth-contact interface remains protected until final closure. The shell split lines should stay on the side rails and not cross the mouth rim. The front overmold must be tooling-coordinated with the shell so the mouth seal and external cosmetic edge are controlled as a single architectural feature.

### Structural behavior

- The enclosure must resist normal one-handed squeeze loads without deforming the mouth opening.
- The front intake must not collapse under lip pressure or mild bite contact.
- The battery, PCB, and sensor carrier must remain fixed under drop, vibration, and repeated hand use.
- The bottom face must remain flat enough for desk placement without rocking.

## 4. EE Integration

### Mounting strategy

The enclosure must physically support the EE architecture as follows:

- Main PCB: mounted on molded bosses in the core electronics bay with at least three hard locating points and one anti-rotation feature
- Sensors: mounted on a dedicated sensor carrier or standoff plane in the sensor bay, isolated from direct mouth-contact loads
- Battery: seated in a low rear cradle with foam or elastomer restraint and a positive stop against forward movement
- USB-C receptacle: supported by the lower shell and backed by a structural port shelf so insertion force does not load the PCB alone
- Button and indicator: aligned to the outer shell with molded plungers, a sealed 3-color light pipe, or tactile bosses as needed
- Factory/service support: preserve internal clearance for non-consumer-accessible factory fixture use and any internal HW-ID or service labeling required by operations

### Protection

- The sensor bay is separated from the user-contact cavity by a passive plenum wall and a drip-managed floor.
- The PCB is shielded from condensation paths originating at the mouthpiece and exhaust vent.
- The battery is isolated from the warmest electronics and from any region where saliva or condensate can collect.
- The USB-C port area includes local reinforcement so repeated cable insertion does not crack the shell.

### Thermal considerations

- No active thermal hardware is assumed in Phase 1.
- The battery must not sit directly adjacent to the CO2 sensor or any heater-bearing sensor package without an insulating rib or air gap.
- The electronics bay uses a vented but guarded thermal path to avoid trapping heat in the rear cavity.
- If the EE stack needs localized thermal relief for MOX sensing, the mechanical design allows that heat to remain in the sensor zone rather than spreading into the battery cavity or mouth-contact area.

## 5. Packaging Strategy

### Space usage

The package complies with the ID envelope of 154 x 57 x 30 mm and preserves the target handheld feel. The same front-to-back zones from the ID spec are used here:

- 0-20 mm: mouth interface
- 20-52 mm: passive airflow conditioning
- 52-88 mm: sensor zone
- 88-128 mm: electronics zone
- 104-144 mm: battery zone

The mechanical design keeps the main grip thickness at or below 30 mm and targets the 24-27 mm grip thickness band where possible.
The rear battery cradle is sized around the locked Phase 1 650 mAh nominal pouch-cell baseline shared with the EE runtime model and ID battery envelope.

### Internal layout alignment with ID

- The mouth opening remains broad enough for shallow lip sealing, not a straw-like nozzle.
- The front third of the product stays slim and free of bulky seams or access doors.
- The battery sits low and rear-biased to support balance.
- The indicator remains visible from the user’s natural viewing angle without forcing wrist rotation.
- The 3-color indicator remains visible enough for factory pass/fail readout during open-box verification without adding a second indicator lens.
- The USB-C port stays on the lower rear face or bottom face so cable insertion does not interfere with the grip.

### Airflow and condensation path

The sample path follows a passive, downward-managed route:

- mouth-contact opening
- expansion chamber
- flow straightener / baffle section
- hydrophobic membrane or splash barrier
- sensor plenum
- exhaust path with a condensation trap or drain pocket

This arrangement breaks direct line-of-sight from the mouth opening to the sensors and gives condensate a lower collection point away from the board and battery. The drain pocket is non-serviceable in Phase 1, but it is designed to dry out passively between uses and not retain standing liquid after normal sessions.

Dry-out and cleanliness assumptions:

- The condensation pocket uses smooth, low-retention surfaces so droplets can migrate to the lowest point and evaporate after use.
- The pocket geometry avoids sharp corners, deep undercuts, and hidden ledges that would trap saliva residue.
- Internal wet surfaces are limited to materials that tolerate repeated wipe-down and moisture exposure, with the TPE mouth lip and adjacent wetted channel surfaces specified for saliva contact.
- The mouth-contact lip and the first section of the intake path are intended to be cleaned externally by the user with standard wipe-down behavior; the internal drain volume itself is not consumer-serviceable.

Validation expectations:

- The drain geometry must be verified with condensation, humidity, and repeated-session testing to show that it does not accumulate standing liquid under normal use.
- The mouth-contact path must remain visually inspectable from the exterior for residue, and the design must support factory inspection of seal quality and drain performance.
- Validation should confirm that the non-serviceable cavity dries within an expected recovery window between sessions and does not create odor, pooling, or visible contamination after normal cleaning cycles.

## 6. Materials & Process

### Suggested materials

- Main shells: PC/ABS or equivalent impact-resistant thermoplastic
- Mouth-contact insert: food-contact grade TPE overmolded to the front shell
- Sensor carrier: glass-filled nylon or rigid PC/ABS, depending on thermal and dimensional needs
- Battery retention pads: closed-cell foam or silicone bumper material
- Light pipe / indicator lens: clear PC or PMMA with matte texturing where needed
- Any internal HW-ID label or service identifier surface: non-cosmetic internal wall, PCB label zone, or packaging-linked identifier area outside the consumer view path

### Manufacturing approach

- Two-shot molding or overmolded mouth lip is the Phase 1 baseline because it closes the hygiene architecture and removes removable-part ambiguity.
- The front overmold must be tool-drafted and gated so the visible seam does not fall across the mouth rim or user lip line.
- Shell texture should hide fingerprints and condensation marks.
- Part count should stay low to protect the $199 retail target and reduce assembly time.
- Fasteners should be limited to the minimum required for serviceability and certification robustness.

### Surface treatment

- Use a matte, slightly soft-touch exterior only if it does not introduce hygiene or durability risk.
- Mouth-facing surfaces should be smooth and saliva-resistant.
- All exposed user edges should have radii large enough to avoid sharp-edge feel.
- The mouth lip must remain visually integrated with the shell so the product reads as one coherent handheld device rather than a removable accessory system.

## 7. Certification Considerations

### Structural compliance risks

- Drop and squeeze loads may shift the sensor carrier if bosses or ribs are under-designed.
- USB-C insertion force can crack the rear shell if the port shelf does not share load with the main structure.
- Battery swelling must be accommodated without forcing the mouthpiece or distorting the electronics bay.
- Condensation ingress can compromise the sensor bay if the drain path is not physically lower than the electronics and battery regions.

### Safety concerns

- Mouth-contact materials must be suitable for repeated oral contact and easy cleaning.
- No sharp internal edges may be exposed in the mouth path or at the sample inlet.
- The battery cavity must prevent puncture or compression from external squeeze loads.
- The design supports the EE compliance plan for FCC, CE, Bluetooth qualification, battery safety, and ESD by keeping the structural and port interfaces stable.
- The enclosure must not create a confusing user-service path that could expose the battery or electronics to consumer tampering.
- The indicator window must stay sealed so the 3-color LED is visible without creating a new ingress path near the electronics cavity.
- Factory mode must not require a mechanical access feature that survives into consumer use as an obvious hidden function.

### Hygiene and claim boundaries

- The mouth-contact overmold must be cleanable with standard consumer wipe-down behavior.
- Phase 1 assumes the consumer cleans the exterior mouth lip and the visible intake surfaces only; the internal drain pocket is cleaned by air-drying and factory inspection, not by user disassembly.
- If later validation shows that a removable hygiene insert is needed, that becomes a later-phase change and not part of the Phase 1 baseline.
- The mechanical system supports a wellness product, not a medical device enclosure.

## 8. Tolerance & Assembly

### Tolerance strategy

Recommended starting tolerances:

- External cosmetic shell mismatch: keep joint steps as low as practical and visually controlled at side seams
- Mouth-contact opening: hold to a tight tolerance so the oral seal feels consistent across units
- Overmold-to-shell transition: control the seam so it remains flush and does not create a lip-catching edge
- PCB boss height and sensor carrier heights: controlled so sensors and connector alignment do not stack tolerance into the mouth rim
- LED light pipe to PCB alignment: controlled tightly enough that orange / green / red states remain centered and readable through the top-spine window
- USB-C port opening: generous enough for cable compatibility but tight enough to preserve structural stiffness

The tolerance stack should be managed around three critical alignments:

1. Mouth overmold to shell
2. PCB to button and indicator features
3. Port shell opening to USB-C receptacle

### Assembly sequence

1. Install button, indicator optic, and any port reinforcement into the lower shell
2. Mount the main PCB into the electronics bay
3. Mount sensors and sensor carrier into the sensor bay
4. Place battery into the rear cradle and secure with adhesive and mechanical stops
5. Route any required flex or harness connections through protected channels
6. Close the two shells and seal the mouth-contact interface
7. Perform cosmetic and functional inspection, including port fit, button travel, mouth-contact alignment, and visible drain-path cleanliness

### Serviceability

- The consumer should not need to open the device for normal use.
- Factory service should be possible without disturbing the mouth-contact overmold if a board or battery replacement is required.
- Any service fasteners should be hidden from routine user touch points and should not pierce the mouth-facing surfaces.
- The drain path is not serviceable by the user; instead, it is supported by dry-out behavior, inspection criteria, and cleanable external surfaces.

## 9. Risks & Assumptions

### Risks

- The handheld envelope is tight enough that the battery, sensor stack, and airflow path may compete for the same volume.
- Passive airflow conditioning may require one iteration to get repeatability and condensation behavior right.
- The fixed overmolded mouth lip could require tooling refinement if the seam or durometer does not meet comfort expectations.
- USB-C port reinforcement may force a local thickening that needs to be balanced against the ID thickness target.
- Aggressive enclosure slimming could reduce stiffness enough to affect sensor alignment or button feel.

### Assumptions

- The ID dimensions in `HW/ID/ID_Spec_v0.5.md` remain the controlling external envelope.
- The EE architecture in `HW/EE/EE_Design_Spec_v0.5.md` remains single-board, battery-powered, and fan-free in Phase 1.
- A passive or minimally mechanical airflow-conditioning path is sufficient for the first release.
- The product can ship without a device display or complex moving mouthpiece.
- Phase 1 uses a fixed overmolded TPE mouth-contact lip integrated into the shell, with no removable hygiene insert.
- The internal drain pocket is non-serviceable but designed to dry out between sessions and remain hygienic under normal cleaning and inspection conditions.
- The product will use one sealed 3-color LED light band and one main button, with no second consumer-visible control for Factory mode.

### Open questions

- Whether the final TPE durometer needs adjustment after comfort and seal testing
- Whether additional localized gasketing is required around the sensor bay after condensation testing
- Whether final drop testing requires a small internal structural insert near the USB-C port
- Whether any late-stage cleaning validation indicates a need for a future removable hygiene accessory, which would be a later-phase change rather than a Phase 1 assumption
- Whether HW-ID is implemented only as programmed metadata or also needs a non-consumer-visible internal label for service triage
