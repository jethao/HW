# AirHealth ID Spec

## Versioning

- Version: v0.5
- Date: 2026-03-27
- Author: ID Agent

| Version | Date | Author | Summary of Changes | Source of Change | Affected Sections |
| --- | --- | --- | --- | --- | --- |
| v0.1 | 2026-03-23 | ID Agent | Initial industrial design spec for the AirHealth handheld device. Defined form factor, dimensions, spatial allocation, ergonomics, airflow-path constraints, packaging limits, and assumptions for EE and ME. | PRD v0.4, `PM/Designs/feature.md`, and `HW/Agents/role-id.md` | Entire document |
| v0.2 | 2026-03-23 | ID Agent | Closed the Phase 1 mouth-end architecture decision. Locked the design to a fixed overmolded TPE mouth-contact lip integrated into the shell, removed removable mouthpiece and hygiene insert ambiguity, and added tooling, sealing, airflow, cleaning, part-count, and risk updates for EE and ME alignment. | `HW/ID/ID_Review_v0.1.md` and ME cross-team mouth-contact finding in `HW/ME/ME_Review_v0.1.md` | Sections 1, 3, 4, 5, 7 |
| v0.3 | 2026-03-23 | ID Agent | Locked the handheld battery-pack baseline to a 650 mAh nominal pouch cell in the defined rear envelope so EE runtime assumptions and mechanical packaging use the same Phase 1 constraint. | `HW/EE/EE_Review_v0.2.md` | Sections 3, 7 |
| v0.5 | 2026-03-27 | ID Agent | Updated the industrial package for PRD v0.7 by locking the visible interaction hardware to one sealed 3-color LED band plus one button, and by clarifying factory-only / HW-ID visibility constraints. | PRD v0.7 in `PM/PRD/PRD.md` | Sections 1, 4, 5, 6, 7 |

## 1. Product Overview

AirHealth should read as a compact handheld breath-analysis wand. The product is not a countertop appliance and not a generic consumer remote. It should feel like a precise, single-purpose instrument that is comfortable to hold, easy to orient, and credible as a connected health device.

Visible interaction hardware for Phase 1:
- The only device-side user-facing controls are one tactile button and one sealed 3-color LED light band.
- The 3-color LED must support orange, green, and red states while remaining visually clean in normal consumer use.
- Factory mode and HW-ID remain internal or manufacturing-only concepts; the industrial design must not expose extra factory-only controls, labels, or consumer-facing affordances for them.

Phase 1 mouth-end architecture:
- The only Phase 1 mouth-contact architecture is a fixed overmolded TPE lip integrated into the front shell.
- No removable mouthpiece, cap, or hygiene insert is allowed in Phase 1.
- The mouth-contact element is part of the shell system and is not intended for consumer removal, replacement, or actuation.

Design intent:
- Keep the enclosure slim enough for one-handed use while still leaving room for sensors, battery, BLE, and a controlled airflow path.
- Make the mouth end obvious and ergonomic so the user can enter a measurement without reading the device.
- Preserve a simple shell architecture with minimal moving parts, consistent with the PRD's preference for passive structures.
- Give EE and ME a stable external envelope so sensor placement, airflow conditioning, and center of mass can be engineered together.
- Remove the remaining mouth-end ambiguity so tooling, validation, and part count can be finalized against a single baseline.

## 2. Dimensions

Target external envelope:
- Length: 154 mm
- Width: 57 mm
- Thickness: 30 mm
- Target mass: 165-185 g

Critical geometry targets:
- Mouth-contact opening: 28 mm x 14 mm nominal oval
- Mouth-contact face width: 36 mm maximum at the outer lip
- Grip zone width: 43-47 mm where the hand naturally wraps
- Grip thickness: 24-27 mm at the palm contact zone
- Rear taper width: 50-53 mm to keep the device visually slim while preserving battery volume
- Corner radii: 4-8 mm on exterior edges, with 3-4 mm radii at the mouth rim

Hard constraints:
- The main grip region should not exceed 30 mm thickness.
- No exterior feature should project more than 1 mm beyond the shell envelope except a flush button crown or sealed indicator lens.
- The device should remain stable on a table without rolling.
- The center of mass should sit around 82-90 mm from the front face so the front mouth end does not feel nose-heavy.

## 3. Spatial Allocation

Recommended front-to-back allocation:

1. Mouth interface zone, 0-20 mm from the front face
- One fixed overmolded TPE lip integrated into the front shell
- No moving parts
- No exposed fasteners, removable cap, or consumer-replaceable insert
- Smooth transition into the intake channel

2. Airflow conditioning zone, 20-52 mm
- Passive expansion chamber and baffle geometry
- Minimum effective channel height: 6-8 mm
- At least one offset turn before the first sensor surface
- Condensation pocket below the main flow line

3. Sensor zone, 52-88 mm
- Sensor cluster for hydrogen sulfide, methyl mercaptan, acetone, and CO2
- Minimum axial offset from the mouth opening to first sensor face: 18 mm
- No direct line-of-sight from the mouth opening to the sensor inlet
- Keep sensors thermally isolated from battery and charge circuitry

4. Core electronics zone, 88-128 mm
- Main PCB, BLE radio, MCU, power management, charge circuit, indicator driver
- Reserve antenna keep-out at the upper rear spine
- Keep noisy power components away from the sensor bay

5. Battery zone, 104-144 mm
- Selected Phase 1 battery pack baseline: single-cell 650 mAh nominal Li-poly pouch cell
- Battery should sit low and slightly rear-biased for balance
- Locked battery envelope baseline: 46 mm x 24 mm x 8-10 mm, sized to support the 650 mAh nominal pack used by the EE runtime model

Suggested component footprints for downstream teams:
- Main PCB: about 88 mm x 24 mm
- Sensor module cluster: about 22 mm x 18 mm minimum
- Antenna keep-out: about 18 mm x 8 mm at the upper rear spine
- USB-C daughter or connector keep-out: about 12 mm x 10 mm at the rear underside

## 4. Industrial Constraints

Packaging limits:
- The device should pack as a single handheld product with no loose mouth cap, removable mouthpiece, or hygiene insert in Phase 1.
- The shell should remain within the envelope above so the retail carton can stay compact and simple.
- A practical retail package target is 220 mm x 120 mm x 65 mm or smaller, including the device and cable, without forcing a complex insert stack.
- Protective packaging should immobilize the mouth end without depending on a user-removable cover.

Surface and clearance requirements:
- Mouth-facing surfaces should use skin-safe, saliva-resistant materials such as food-contact grade TPE or silicone.
- The lip edge should be soft or lightly compliant, with no sharp transition from the outer shell to the intake.
- All user-touch edges should have at least a 1.5 mm radius, and the mouth rim should be smoother than that.
- The indicator window should be sealed or lensed so condensation cannot enter the electronics cavity.
- The bottom face should include a stable flat plane so the device can rest without rolling or rocking.

Indicator and visibility requirements:
- The top-spine indicator window should be designed around a single 3-color LED or equivalent light engine behind a sealed light band.
- Orange, green, and red states must be visible from the user's natural grip angle and from the factory operator's inspection angle during open-box verification.
- The indicator architecture should not require a second consumer-facing lens, display, or separate factory-only visual feature.
- HW-ID markings, if any physical marking is used at all, must be hidden from the consumer exterior and limited to internal manufacturing/service surfaces or non-user-facing packaging labels.

Tooling and sealing implications of the fixed mouth lip:
- The front mouth lip should be implemented as a two-shot overmold or equivalent fixed overmold operation tied to the shell tool family.
- The mouth rim should not require a secondary user-assembled part or serviceable gasket.
- Mold parting lines should stay on the side rails and away from the lip contact surface.
- The lip-to-shell interface must be sealed against saliva ingress and condensation migration into the air path.
- Tooling must support consistent lip geometry across the full perimeter so oral sealing feels uniform from unit to unit.

Cleaning and hygiene expectations:
- Phase 1 cleaning is consumer wipe-down only with standard non-abrasive household cleaning behavior.
- The product should not require disassembly, cleaning brush insertion, or consumer access to the air channel.
- The fixed lip should be smooth enough to wipe dry after use and should not trap residue at visible edges.
- The internal condensation pocket is non-serviceable in Phase 1 and must be validated through lab testing rather than consumer access.

Ergonomics:
- The body should taper slightly toward the rear to make the mouth end feel precise rather than bulky.
- The weight distribution should keep the mouth end light enough that a user can hold it in the mouth without excessive clench force.
- The device should support a one-handed grip while the other hand operates the phone.
- The grip cross-section should be oval or softly flattened rather than fully cylindrical so the device does not spin in the hand.

## 5. Layout Guidance

Exterior placement:
- Front end: fixed overmolded mouth lip and intake only
- Top spine: sealed 3-color status light pipe or light band, 12-14 mm long and 2.5-3 mm tall
- One side face: tactile power/control button centered 20-26 mm from the rear edge and 10-12 mm above the bottom plane
- Rear or lower face: USB-C charging port centered on the bottom face, 12-15 mm from the rear edge

Internal placement:
- Sensors should sit behind the conditioning chamber, not directly behind the mouth opening.
- The air path should use a straight intake into an expansion chamber followed by an offset turn into the sensor bay.
- The battery should sit below or behind the sensor bay so the center of mass stays rear-biased but not tail-heavy.
- The BLE antenna should stay away from the battery pack, dense shielding, and carbon-loaded plastics.
- The charge circuit should be isolated from the sensor zone to reduce thermal and electrical noise coupling.
- Leave enough internal clearance around the side button so a deliberate 10-second long press is comfortable without requiring a second switch or unusually high force.

Placement rules for EE and ME:
- Do not place any sensor inlet directly on the axial centerline of the mouth opening.
- Keep the first sensing surface behind at least one passive airflow-conditioning feature.
- Keep the mouth-contact shell split line on the side rails, not across the mouth rim.
- Avoid any design that requires a hinged cover, sliding intake, removable mouthpiece, or consumer hygiene insert in Phase 1.
- Preserve enough front-shell structure around the fixed overmold so the lip bonds consistently during molding and remains sealed after thermal cycling.
- Do not add an exterior factory-only icon, label, or recess that would teach consumers how to enter a manufacturing flow.

## 6. User Considerations

Interaction geometry:
- Oral mode should support a shallow mouth seal with closed lips, not a deep insertion.
- Fat Burning mode should support a short exhale into the mouth end after the 10-second hold without feeling like the user must blow through a narrow tube.
- The mouth opening should feel larger than a straw and smaller than a mask opening.
- The device should be usable without requiring the user to bite down or clamp hard with the jaw.

Comfort and usability:
- The fixed TPE lip should feel forgiving when used after brushing teeth.
- The product should remain comfortable with light hand moisture.
- The button should be reachable without changing the grip or lowering the device from the mouth.
- The status indication should be readable without depending on color alone because the user may be looking at the phone instead of the device.
- The same button geometry must support both routine consumer presses and the manufacturing-only 10-second hold without feeling like a hidden multi-button system.

Accessibility and behavior:
- The device should communicate state through shape, tactile button location, and a visible indicator band.
- The enclosure should not depend on small text or tiny icons for the primary interaction.
- The user should be able to orient the device in one glance and one hand motion.
- The industrial design should make the button and light band obvious, while keeping Factory mode and HW-ID behavior invisible to the normal consumer mental model.

## 7. Risks & Assumptions

Risks:
- Passive airflow conditioning may need one or more geometry revisions if the sensor consistency target is not met.
- The compact handheld envelope may force tradeoffs between battery size, antenna keep-out, and air-path length.
- The fixed overmolded TPE lip increases tooling complexity relative to a snap-in insert and may require tighter process control to hold cosmetic and sealing quality.
- Over-compressing the body to make it look slimmer could create thermal or acoustic issues around the sensor bay.
- Because Phase 1 has no removable mouthpiece, the hygiene validation burden shifts to cleaning test evidence, condensation control, and wipe-down usability.
- The 3-color light band could become hard to read in bright ambient light if the lens geometry or diffusion stack is not tuned early.
- Factory-only interactions could leak into consumer understanding if exterior markings or packaging language make the long-press gesture too visible.

Assumptions:
- The device launches without a consumer-facing screen, and the mobile app carries the instructional and status burden.
- Phase 1 uses a single sealed 3-color indicator band or LED behind a light pipe instead of a display.
- A passive or minimally mechanical airflow path can satisfy the PRD requirement to stabilize air before it reaches the sensors.
- A fixed overmolded TPE lip integrated into the shell is sufficient for Phase 1 and does not require consumer replacement.
- The device can stay inside the dimensional envelope above and still support the $199 retail target from the PRD source material.
- HW-ID remains an internal manufacturing/support identifier and does not require consumer-visible industrial-design treatment.

Validation and downstream implications:
- EE and ME should treat the front lip as a permanent shell feature when planning assembly, sealing, and verification.
- The air-channel cleaning and condensation tests must assume no consumer access to the internal flow path.
- Tooling should be planned around a two-shot or equivalent overmolded front-shell strategy rather than a separate mouthpiece part.
- Part count is reduced relative to any removable mouth-end concept, but the shell mold and cosmetic inspection requirements become more critical.

Open questions for downstream teams:
- Qualify the selected 650 mAh nominal pouch-cell supplier against certification, aging, and pack-assembly requirements.
- Confirm whether the 3-color light band is implemented with one RGB LED, a small light engine, or a short segmented light pipe that still reads as one status element.
- Confirm whether the rear USB-C port needs a dust door or can remain exposed within the shipping tray.
