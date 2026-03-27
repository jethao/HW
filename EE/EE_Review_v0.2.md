# AirHealth EE Review

## 1. Document Info
- Reviewed version: `HW/EE/EE_Design_Spec_v0.2.md` v0.2
- Date: 2026-03-23

## 2. Status
- PASS WITH COMMENTS

## 3. Summary
The updated EE package closes the prior feasibility gaps around the acetone channel, battery/runtime support, calibration and EOL criteria, and production debug lockout. The design is now implementation-ready from an EE review perspective, with one remaining dependency on final battery-cell selection and enclosure/certification confirmation.

## 4. Findings
- EE-001 | Minor | The runtime analysis is now quantified against a `650 mAh nominal / 520 mAh design-usable` battery assumption, but that assumption is still contingent on final enclosure and certification constraints in the cross-team package. If the final cell selection changes, the runtime math and session-count claim will need to be revalidated before release. See [HW/EE/EE_Design_Spec_v0.2.md](/Users/haohua/coding/AirHealth/HW/EE/EE_Design_Spec_v0.2.md):166-210 and [HW/ID/ID_Spec_v0.2.md](/Users/haohua/coding/AirHealth/HW/ID/ID_Spec_v0.2.md):79-82.

## 5. Change Suggestions
- Lock the final battery cell selection early enough that the runtime model does not drift under later enclosure or certification changes.
- Keep the EOL calibration thresholds synchronized with any future sensor vendor swap, especially for the BME688-class acetone path.

## 6. Required Actions
- Re-run the runtime analysis if the final battery cell changes.
- Preserve the production debug lockout as a manufacturing requirement in downstream build and test documentation.
