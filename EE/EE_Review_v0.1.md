# AirHealth EE Review

## 1. Document Info
- Reviewed version: `HW/EE/EE_Design_Spec_v0.1.md` v0.1
- Date: 2026-03-23

## 2. Status
- FAIL

## 3. Summary
The EE spec is directionally aligned with the PRD, ID, and ME inputs, but it is not yet ready for implementation handoff. The main gaps are feasibility evidence for the fat-burning sensing stack, a quantified power/runtime budget that proves the handheld battery architecture, and a calibration/test plan detailed enough to support the PRD consistency target.

## 4. Findings
- EE-001 | Major | The fat-burning acetone solution is still too speculative for a buildable EE spec. It relies on a generic `MOX/VOC` sensor class plus compensation tables, but it does not define a vendor choice, sensitivity floor, cross-sensitivity mitigation, or validation path for breath acetone trend sensing. That leaves the core feature-2 sensor path without enough evidence of feasibility. See [HW/EE/EE_Design_Spec_v0.1.md](/Users/haohua/coding/AirHealth/HW/EE/EE_Design_Spec_v0.1.md):124-137 and 294-299.
- EE-002 | Major | The power architecture does not show a quantified current budget or worst-case runtime analysis that supports both the `7 days` standby target and `20 completed sessions per charge` claim. With NDIR CO2, MOX/VOC sensing, electrochemical AFEs, BLE, and charging overhead all competing inside a small battery envelope, the spec needs hard numbers before the chosen `450 to 700 mAh` range can be considered feasible. See [HW/EE/EE_Design_Spec_v0.1.md](/Users/haohua/coding/AirHealth/HW/EE/EE_Design_Spec_v0.1.md):144-168 and 331-339.
- EE-003 | Major | The validation plan is not yet specific enough to prove the PRD's 5% same-source consistency goal or to close manufacturing variability. It lists bring-up and environmental tests, but it does not define calibration steps, acceptance thresholds, sensor aging/re-zero behavior, or end-of-line verification for the flow sensor and compensation stack. See [HW/EE/EE_Design_Spec_v0.1.md](/Users/haohua/coding/AirHealth/HW/EE/EE_Design_Spec_v0.1.md):240-268 and [PM/PRD/PRD.md](/Users/haohua/coding/AirHealth/PM/PRD/PRD.md):371-372.
- EE-004 | Minor | The factory/debug access description leaves open how production access is physically or logically locked out in the consumer build. The spec says `factory UART or pogo pads` and `factory only`, but it does not state the consumer anti-tamper boundary or final test-access restriction, which can create ambiguity during manufacturing and certification review. See [HW/EE/EE_Design_Spec_v0.1.md](/Users/haohua/coding/AirHealth/HW/EE/EE_Design_Spec_v0.1.md):170-181 and 308-313.

## 5. Change Suggestions
- Replace the generic acetone sensor class with a concrete vendor strategy and a validation plan that shows how breath acetone will be detected reliably enough for consumer trend sensing.
- Add a current-budget table and a worst-case runtime calculation that proves the battery target, standby duration, and session count are realistic together.
- Expand the verification plan with explicit calibration, acceptance, and aging tests for every sensor channel and the flow-validation path.
- Define production-only debug access more precisely so the consumer build has a clear lockout boundary.

## 6. Required Actions
- Provide a sensor feasibility justification for the acetone channel before review can pass.
- Provide a power-budget and battery-runtime analysis tied to the selected sensors and target battery capacity.
- Add calibration and end-of-line test requirements that map directly to the PRD repeatability metric.
- Clarify factory/debug access controls for production hardware.
