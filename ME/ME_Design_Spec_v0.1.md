# AirHealth Mechanical Design Spec

## Versioning

- Version: v0.1
- Date: 2026-03-23
- Author: ME Designer

| Version | Date | Author | Summary of Changes | Source of Change | Affected Sections |
| --- | --- | --- | --- | --- | --- |
| v0.1 | 2026-03-23 | ME Designer | Initial mechanical design spec for the AirHealth handheld device. Defined the enclosure concept, ID-envelope compliance, structure, airflow conditioning, EE support, materials, assembly, tolerance, certification, and risk assumptions. | PRD v0.4, `HW/ID/ID_Spec_v0.1.md`, `HW/EE/EE_Design_Spec_v0.1.md`, and `HW/Agents/role-me.md` | Entire document |

## 1. Overview

### Mechanical design concept

AirHealth should be built as a slim handheld breath-analysis wand with a calm, slick exterior and a mechanically simple interior. The baseline concept is:

- a two-shell clamshell enclosure
- a fixed mouth-contact insert or overmolded lip
- a passive airflow-conditioning path with no fan or pump
- a rear electronics bay and low-mounted battery cavity

The design intentionally avoids hinges, sliders, or other moving parts in Phase 1. It must support a handheld grip, a visible status band, and a mouth-end geometry that feels precise rather than bulky.

### Explicit ID-envelope compliance

This design is constrained to the ID envelope defined in `HW/ID/ID_Spec_v0.1.md`:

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
| PRD v0.4, Section 7 | Minimize moving or serviceable mechanical parts | No active airflow hardware in Phase 1; passive geometry only |
| PRD v0.4, Sections 7 and 14 | Cost target and Phase 1 manufacturability | Low part count, no display, no blower, no articulated mouthpiece |
| `HW/ID/ID_Spec_v0.1.md` | 154 x 57 x 30 mm envelope and 165-185 g mass target | Mechanical stack sized to stay inside the envelope and preserve balanced feel |
| `HW/ID/ID_Spec_v0.1.md` | Mouth-contact opening, grip zone, and rear taper guidance | Front lip insert, oval mouth opening, rear taper, and broad grip cross-section |
| `HW/ID/ID_Spec_v0.1.md` | No rolling, no sharp user edges, visible indicator, reachable button, bottom USB-C | Flat underside, radiused shell edges, top-spine light band, side button boss, bottom/rear port opening |
| `HW/EE/EE_Design_Spec_v0.1.md` | Main PCB, sensors, battery, charger, and BLE must fit the enclosure | Internal bosses, sensor carrier plane, battery cradle, and port shelf sized for the EE stack |
| `HW/EE/EE_Design_Spec_v0.1.md` | Passive conditioning chamber and no direct breath impingement | Separated mouth cavity, conditioned plenum, and sensor bay with no direct line of sight |
| `HW/EE/EE_Design_Spec_v0.1.md` | Reduce EMI and protect battery, port, and sensors | Structural support for shielding, port retention, and thermal separation of hot and wet zones |

## 3. Structure Design

### System structure concept

The baseline mechanical stack is organized front to back as:

1. Mouth-contact insert or overmold
2. Passive airflow-conditioning chamber
3. Sensor bay
4. Core electronics bay
5. Battery cradle
6. Rear USB-C / service region

The shell itself is the primary load-bearing structure. Internal ribs, posts, and pocketed walls carry the PCB, sensor module, and battery loads without requiring a metal chassis. A small internal sensor carrier is acceptable if needed to hold sensor alignment, but the Phase 1 design should remain shell-driven and low-part-count.

### Assembly strategy

Recommended baseline assembly:

- left and right outer shells
- one front mouth insert or overmolded lip
- one main PCB
- one sensor carrier or sensor subframe
- one battery pack with mechanical stops and adhesive restraint
- one USB-C port support feature tied to the lower shell

Assembly should proceed from the rear or mid-body outward so the mouth-contact interface remains protected until final closure. The shell split lines should stay on the side rails and not cross the mouth rim.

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
- Button and indicator: aligned to the outer shell with molded plungers, light pipes, or tactile bosses as needed

### Protection

- The sensor bay should be separated from the user-contact cavity by a passive plenum wall and a drip-managed floor.
- The PCB should be shielded from condensation paths originating at the mouthpiece and exhaust vent.
- The battery should be isolated from the warmest electronics and from any region where saliva or condensate can collect.
- The USB-C port area should include local reinforcement so repeated cable insertion does not crack the shell.

### Thermal considerations

- No active thermal hardware is assumed in Phase 1.
- The battery must not sit directly adjacent to the CO2 sensor or any heater-bearing sensor package without an insulating rib or air gap.
- The electronics bay should use a vented but guarded thermal path to avoid trapping heat in the rear cavity.
- If the EE stack needs localized thermal relief for MOX sensing, the mechanical design should allow that heat to remain in the sensor zone rather than spreading into the battery cavity or mouth-contact area.

## 5. Packaging Strategy

### Space usage

The package must comply with the ID envelope of 154 x 57 x 30 mm and preserve the target handheld feel. The same front-to-back zones from the ID spec are used here:

- 0-20 mm: mouth interface
- 20-52 mm: passive airflow conditioning
- 52-88 mm: sensor zone
- 88-128 mm: electronics zone
- 104-144 mm: battery zone

The mechanical design must keep the main grip thickness at or below 30 mm and should target the 24-27 mm grip thickness band where possible.

### Internal layout alignment with ID

- The mouth opening must remain broad enough for shallow lip sealing, not a straw-like nozzle.
- The front third of the product must stay slim and free of bulky seams or access doors.
- The battery should sit low and rear-biased to support balance.
- The indicator must remain visible from the user’s natural viewing angle without forcing wrist rotation.
- The USB-C port should stay on the lower rear face or bottom face so cable insertion does not interfere with the grip.

### Airflow and condensation path

The sample path should follow a passive, downward-managed route:

- mouth-contact opening
- expansion chamber
- flow straightener / baffle section
- hydrophobic membrane or splash barrier
- sensor plenum
- exhaust path with a condensation trap or drain pocket

This arrangement breaks direct line-of-sight from the mouth opening to the sensors and gives condensate a lower collection point away from the board and battery. Any drain volume should be non-serviceable in Phase 1 and reachable only during factory service, not by the consumer.

## 6. Materials & Process

### Suggested materials

- Main shells: PC/ABS or equivalent impact-resistant thermoplastic
- Mouth-contact insert: food-contact grade TPE or silicone
- Sensor carrier: glass-filled nylon or rigid PC/ABS, depending on thermal and dimensional needs
- Battery retention pads: closed-cell foam or silicone bumper material
- Light pipe / indicator lens: clear PC or PMMA with matte texturing where needed

### Manufacturing approach

- Two-shot molding or overmolded mouth insert is preferred if cost and tooling allow it.
- If two-shot is not economical, use a snap-fit front insert with a sealed interface to the shell.
- Shell texture should hide fingerprints and condensation marks.
- Part count should stay low to protect the $199 retail target and reduce assembly time.
- Fasteners should be limited to the minimum required for serviceability and certification robustness.

### Surface treatment

- Use a matte, slightly soft-touch exterior only if it does not introduce hygiene or durability risk.
- Mouth-facing surfaces should be smooth and saliva-resistant.
- All exposed user edges should have radii large enough to avoid sharp-edge feel.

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
- The design should support the EE compliance plan for FCC, CE, Bluetooth qualification, battery safety, and ESD by keeping the structural and port interfaces stable.
- The enclosure must not create a confusing user-service path that could expose the battery or electronics to consumer tampering.

### Hygiene and claim boundaries

- The mouth-contact assembly must be cleanable with standard consumer wipe-down behavior.
- If later validation shows that a removable hygiene insert is needed, the Phase 1 shell architecture should allow it without changing the core structure.
- The mechanical system must support a wellness product, not imply a medical device enclosure.

## 8. Tolerance & Assembly

### Tolerance strategy

Recommended starting tolerances:

- External cosmetic shell mismatch: keep joint steps as low as practical and visually controlled at side seams
- Mouth-contact opening: hold to a tight tolerance so the oral seal feels consistent across units
- PCB boss height and sensor carrier heights: controlled so sensors and connector alignment do not stack tolerance into the mouth rim
- USB-C port opening: generous enough for cable compatibility but tight enough to preserve structural stiffness

The tolerance stack should be managed around three critical alignments:

1. Mouth insert to shell
2. PCB to button and indicator features
3. Port shell opening to USB-C receptacle

### Assembly sequence

1. Install button, indicator optic, and any port reinforcement into the lower shell
2. Mount the main PCB into the electronics bay
3. Mount sensors and sensor carrier into the sensor bay
4. Place battery into the rear cradle and secure with adhesive and mechanical stops
5. Route any required flex or harness connections through protected channels
6. Close the two shells and seal the mouth-contact interface
7. Perform cosmetic and functional inspection, including port fit, button travel, and mouth-contact alignment

### Serviceability

- The consumer should not need to open the device for normal use.
- Factory service should be possible without disturbing the mouth-contact insert if a board or battery replacement is required.
- Any service fasteners should be hidden from routine user touch points and should not pierce the mouth-facing surfaces.

## 9. Risks & Assumptions

### Risks

- The handheld envelope is tight enough that the battery, sensor stack, and airflow path may compete for the same volume.
- Passive airflow conditioning may require one iteration to get repeatability and condensation behavior right.
- The mouth-contact insert may need a later hygiene refinement if comfort or cleanability is weaker than expected.
- USB-C port reinforcement may force a local thickening that needs to be balanced against the ID thickness target.
- Aggressive enclosure slimming could reduce stiffness enough to affect sensor alignment or button feel.

### Assumptions

- The ID dimensions in `HW/ID/ID_Spec_v0.1.md` remain the controlling external envelope.
- The EE architecture in `HW/EE/EE_Design_Spec_v0.1.md` remains single-board, battery-powered, and fan-free in Phase 1.
- A passive or minimally mechanical airflow-conditioning path is sufficient for the first release.
- The product can ship without a device display or complex moving mouthpiece.
- The mouth-contact insert can be realized as either a fixed overmold or a fixed snap-in insert without changing the core enclosure concept.

### Open questions

- Whether the mouth-contact insert should be overmolded or separately assembled
- Whether a removable hygiene accessory is required before launch
- Whether the battery capacity chosen by EE creates any local interference with the rear shell thickness
- Whether additional internal gasketing is required around the sensor bay after condensation testing
- Whether final drop testing requires a small internal structural insert near the USB-C port

