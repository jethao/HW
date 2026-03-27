# AirHealth ID Spec

## Versioning

- Version: v0.1
- Date: 2026-03-23
- Author: ID Agent

| Version | Date | Author | Summary of Changes | Source of Change | Affected Sections |
| --- | --- | --- | --- | --- | --- |
| v0.1 | 2026-03-23 | ID Agent | Initial industrial design spec for the AirHealth handheld device. Defined form factor, dimensions, spatial allocation, ergonomics, airflow-path constraints, packaging limits, and assumptions for EE and ME. | PRD v0.4, `PM/Designs/feature.md`, and `HW/Agents/role-id.md` | Entire document |

## 1. Product Overview

AirHealth should read as a compact handheld breath-analysis wand. The product is not a countertop appliance and not a generic consumer remote. It should feel like a precise, single-purpose instrument that is comfortable to hold, easy to orient, and credible as a connected health device.

Design intent:
- Keep the enclosure slim enough for one-handed use while still leaving room for sensors, battery, BLE, and a controlled airflow path.
- Make the mouth end obvious and ergonomic so the user can enter a measurement without reading the device.
- Preserve a simple shell architecture with minimal moving parts, consistent with the PRD's preference for passive structures.
- Give EE and ME a stable external envelope so sensor placement, airflow conditioning, and center of mass can be engineered together.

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
- One-piece mouth-contact collar or overmolded TPE lip
- No moving parts
- No exposed fasteners or seam lines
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
- Single-cell Li-ion or Li-poly battery pack
- Battery should sit low and slightly rear-biased for balance
- Battery envelope target: 46 mm x 24 mm x 8-10 mm, subject to final capacity and certification limits

Suggested component footprints for downstream teams:
- Main PCB: about 88 mm x 24 mm
- Sensor module cluster: about 22 mm x 18 mm minimum
- Antenna keep-out: about 18 mm x 8 mm at the upper rear spine
- USB-C daughter or connector keep-out: about 12 mm x 10 mm at the rear underside

## 4. Industrial Constraints

Packaging limits:
- The device should pack as a single handheld product with no loose mouth cap in Phase 1.
- The shell should remain within the envelope above so the retail carton can stay compact and simple.
- A practical retail package target is 220 mm x 120 mm x 65 mm or smaller, including the device and cable, without forcing a complex insert stack.
- Any protective packaging should immobilize the mouth end rather than rely on a removable user-facing cover.

Surface and clearance requirements:
- Mouth-facing surfaces should use skin-safe, saliva-resistant materials such as food-contact grade TPE or silicone.
- The lip edge should be soft or lightly compliant, with no sharp transition from the outer shell to the intake.
- All user-touch edges should have at least a 1.5 mm radius, and the mouth rim should be smoother than that.
- The indicator window should be sealed or lensed so condensation cannot enter the electronics cavity.
- The bottom face should include a stable flat plane so the device can rest without rolling or rocking.

Ergonomics:
- The body should taper slightly toward the rear to make the mouth end feel precise rather than bulky.
- The weight distribution should keep the mouth end light enough that a user can hold it in the mouth without excessive clench force.
- The device should support a one-handed grip while the other hand operates the phone.
- The grip cross-section should be oval or softly flattened rather than fully cylindrical so the device does not spin in the hand.

## 5. Layout Guidance

Exterior placement:
- Front end: mouth interface and intake only
- Top spine: sealed status light pipe or light band, 12-14 mm long and 2.5-3 mm tall
- One side face: tactile power/control button centered 20-26 mm from the rear edge and 10-12 mm above the bottom plane
- Rear or lower face: USB-C charging port centered on the bottom face, 12-15 mm from the rear edge

Internal placement:
- Sensors should sit behind the conditioning chamber, not directly behind the mouth opening.
- The air path should use a straight intake into an expansion chamber followed by an offset turn into the sensor bay.
- The battery should sit below or behind the sensor bay so the center of mass stays rear-biased but not tail-heavy.
- The BLE antenna should stay away from the battery pack, dense shielding, and carbon-loaded plastics.
- The charge circuit should be isolated from the sensor zone to reduce thermal and electrical noise coupling.

Placement rules for EE and ME:
- Do not place any sensor inlet directly on the axial centerline of the mouth opening.
- Keep the first sensing surface behind at least one passive airflow-conditioning feature.
- Keep the mouth-contact shell split line on the side rails, not across the mouth rim.
- Avoid a design that requires a hinged cover, sliding intake, or other moving mouth-piece mechanism in Phase 1.

## 6. User Considerations

Interaction geometry:
- Oral mode should support a shallow mouth seal with closed lips, not a deep insertion.
- Fat Burning mode should support a short exhale into the mouth end after the 10-second hold without feeling like the user must blow through a narrow tube.
- The mouth opening should feel larger than a straw and smaller than a mask opening.
- The device should be usable without requiring the user to bite down or clamp hard with the jaw.

Comfort and usability:
- The mouth-contact surface should feel forgiving when used after brushing teeth.
- The product should remain comfortable with light hand moisture.
- The button should be reachable without changing the grip or lowering the device from the mouth.
- The status indication should be readable without depending on color alone because the user may be looking at the phone instead of the device.

Accessibility and behavior:
- The device should communicate state through shape, tactile button location, and a visible indicator band.
- The enclosure should not depend on small text or tiny icons for the primary interaction.
- The user should be able to orient the device in one glance and one hand motion.

## 7. Risks & Assumptions

Risks:
- Passive airflow conditioning may need one or more geometry revisions if the sensor consistency target is not met.
- The compact handheld envelope may force tradeoffs between battery size, antenna keep-out, and air-path length.
- A fixed mouth-contact collar may be less hygienic than a removable insert, but a removable insert adds complexity that the PRD prefers to avoid.
- Over-compressing the body to make it look slimmer could create thermal or acoustic issues around the sensor bay.

Assumptions:
- The device launches without a consumer-facing screen, and the mobile app carries the instructional and status burden.
- Phase 1 can use a single sealed indicator band or LED behind a light pipe instead of a display.
- A passive or minimally mechanical airflow path can satisfy the PRD requirement to stabilize air before it reaches the sensors.
- A two-shell clamshell with one mouth-contact overmold is sufficient for Phase 1 unless validation proves a different hygiene strategy is required.
- The device can stay inside the dimensional envelope above and still support the $199 retail target from the PRD source material.

Open questions for downstream teams:
- Confirm the final battery capacity after power, charging, and certification constraints are modeled.
- Confirm whether the mouth-contact insert should remain fixed or become user-replaceable in a later phase.
- Confirm whether the indicator is a single RGB LED, a short light bar, or a segmented light pipe.
- Confirm whether the rear USB-C port needs a dust door or can remain exposed within the shipping tray.

