# AirHealth Electrical Design Spec

## Versioning

- Version: v0.1
- Date: 2026-03-23
- Author: EE Designer

### Change History

| Version | Date | Author | Summary of Changes | Affected Sections |
| --- | --- | --- | --- | --- |
| v0.1 | 2026-03-23 | EE Designer | Initial electrical design spec for the handheld AirHealth device. Defined architecture, component strategy, power tree, interfaces, performance targets, validation plan, compliance considerations, risks, and BOM summary. | Entire document |

## 1. Overview

### Design intent

Create a feasible electrical architecture for a compact handheld BLE breath-analysis device that supports the two PRD modes:

- Oral & Dental Health
- Fat Burning

The device must pair to a phone, guide the user through session-based breath measurements, and provide stable sensing with the airflow conditioned before it reaches the sensors. The electrical design must fit a slick handheld enclosure, avoid unnecessary mechanical complexity, and remain compatible with a $199 retail target.

### Scope

This specification covers:

- BLE compute and firmware platform
- Sensor stack and analog front end
- Battery, charging, and regulation
- User input and status indicators
- Device/app interfaces and session state reporting
- Validation, certification, and BOM planning

This spec assumes the enclosure and mechanical airflow path are handled by the industrial/mechanical design, but the electrical architecture must be compatible with a passive or near-passive conditioning path and must not require direct breath impingement on the sensing elements.

## 2. Requirements Traceability

| PRD reference | Electrical requirement | Design response |
| --- | --- | --- |
| Section 5, feature definition | One active session at a time | Firmware session lock, mode lock, and session ID enforcement |
| Section 5, feature definition | Oral mode uses hydrogen sulfide and methyl mercaptan | Two dedicated electrochemical sensor channels with low-noise AFEs |
| Section 5, feature definition | Fat Burning uses acetone and CO2 | CO2 NDIR sensor plus acetone-sensitive MOX/VOC sensor with humidity and temperature compensation |
| Section 5, scope constraints | Handheld device and compact internal architecture | Single main PCB, low-profile battery, no baseline blower/pump, minimal user controls |
| Section 5, scope constraints | Airflow must be stabilized before sensors | Passive conditioning chamber, hydrophobic membrane, and flow-sense validation before sample acceptance |
| Section 6, setup and measurement | App shows ready, measuring, complete, canceled, failed | Device reports all session states and fault codes over BLE and LED states locally |
| Section 6, failure and recovery | Pairing failures, disconnects, low battery, warm-up failures | Fault detection, reconnect support, battery telemetry, and invalid-sample rejection |
| Section 7, software and hardware requirements | BLE, power control, state reporting, one session at a time | BLE SoC, power button, sensor health reporting, and session-state machine |
| Section 8, system states | Powered off, ready, measuring, paused, complete, failed | Device state machine mirrors the PRD states and exposes transitions deterministically |
| Section 12, success metrics | 5% same-source variance target | Stable timing, repeatable warm-up, environmental compensation, and flow validation to support the product-level metric |

## 3. System Architecture

### Electrical system overview

The device is a single-cell rechargeable handheld instrument built around a BLE MCU/SoC, a sensing subsystem for the oral and fat-burning modes, a regulated battery-powered supply tree, and a minimal user interface. The phone app owns most of the user experience, while the device owns sensing, session control, and result generation.

### Subsystems

1. BLE application processor and session control
2. Oral sensing subsystem
3. Fat-burning sensing subsystem
4. Environmental compensation and flow validation
5. Power management and charging
6. Status indication and user input
7. Factory service and debug access

### Design principles

- Keep the baseline airflow path passive and mechanically simple.
- Use separate analog sensing and digital compute domains to reduce noise.
- Do not rely on a display or multiple physical buttons in Phase 1.
- Fail safe: invalid samples must be rejected rather than converted into a result.
- Keep all production-critical calibration data in protected nonvolatile storage.

## 4. Block Diagram

```text
USB-C 5V
   |
   v
ESD/EMI Protection -> Charger / Power-Path IC -> 1S Li-ion Battery
                                   |
                                   +-> System Rail / Regulators
                                           |
                                           +-> BLE SoC / MCU <-> Secure Element
                                           |        |
                                           |        +-> QSPI Flash / NVM
                                           |        +-> Button scan / LED control
                                           |        +-> Battery gauge / NTC
                                           |        +-> OTA update over BLE
                                           |
                                           +-> Temp / Humidity Sensor
                                           +-> Differential Pressure / Flow Sensor
                                           +-> CO2 NDIR Sensor
                                           +-> Acetone-sensitive MOX/VOC Sensor
                                           +-> Electrochemical AFE #1 -> H2S Sensor
                                           +-> Electrochemical AFE #2 -> Methyl Mercaptan Sensor

Air path:
Mouthpiece -> Passive flow conditioner -> Hydrophobic membrane / saliva trap
           -> Sample plenum -> Sensors downstream of conditioned flow -> Exhaust vent
```

## 5. Component Selection

### Selection approach

The part numbers below are candidate selections or representative classes. Final sourcing can change during procurement without changing the architecture.

| Subsystem | Candidate component(s) | Rationale |
| --- | --- | --- |
| BLE MCU | Nordic nRF5340-class BLE SoC or equivalent | Strong low-power BLE platform with enough headroom for session logic, OTA, sensor orchestration, and secure operation |
| Secure identity | ATECC608B-class secure element | Protects device identity, pairing trust, and signed firmware validation |
| Main flash | 8 to 16 MB QSPI NOR flash | Holds OTA images, calibration tables, logs, and session metadata |
| CO2 sensor | Sensirion SCD41-class NDIR CO2 sensor | Compact, mature NDIR option that fits breath session validation needs |
| Temp/humidity sensor | Sensirion SHT4x-class sensor | Essential for compensation of electrochemical and MOX sensing and for warm-up validation |
| Pressure/flow sensor | Sensirion SDP3x-class low-range differential pressure sensor | Detects exhale onset, sample validity, and flow stability so the firmware can reject malformed samples |
| Oral H2S sensor | Electrochemical H2S sensor with dedicated potentiostat AFE | Mature approach for oral sulfide sensing with stable analog conditioning |
| Oral methyl mercaptan sensor | Electrochemical methyl mercaptan sensor with dedicated potentiostat AFE | Separates the second oral gas channel and supports mode-specific scoring |
| Electrochemical AFE | LMP91000-class potentiostat AFE or equivalent | Low-noise biasing and readout for the two oral gas channels |
| Acetone sensing | Acetone-sensitive MOX/VOC sensor class, calibrated with humidity and temperature compensation | Consumer-feasible breath acetone trend sensing approach when paired with CO2 and compensation tables |
| Battery charger / power path | TI BQ25180-class charger or equivalent | Suitable for a single-cell handheld product with low quiescent current and compact power-path support |
| Battery gauge | MAX17048/MAX1726x-class fuel gauge | Improves battery state reporting, low-battery gating, and end-of-session protection |
| Status LEDs | Dual or tri-color low-current LEDs | Minimal user feedback for ready, measuring, complete, fault, charging, and low-battery states |
| Button | Single tactile power/session button | Keeps the device aligned with the app-led workflow and minimal controls |
| External connector | USB-C receptacle, charge-only in Phase 1 | Standard, familiar charging interface with simple certification impact |
| ESD protection | USB and exposed-line ESD diodes | Protects the port and any accessible test or accessory lines |

### Selection rationale

- NDIR CO2 is a better fit than a proxy-only approach for the fat-burning mode because it provides a stable digital signal with predictable integration behavior.
- The oral gas channels should be separate electrochemical inputs so the two markers can be compensated and validated independently.
- The acetone channel is best implemented as a compensated MOX/VOC stack in Phase 1 to keep the design feasible and affordable while still supporting trend sensing.
- A pressure/flow sensor is important because repeatability depends as much on sample acceptance as it does on raw chemistry.
- The secure element is optional from a pure BLE standpoint, but it is prudent for signed firmware, device identity, and future-proofing.

## 6. Power Architecture

### Power sources

- Primary source: 1S Li-ion or Li-poly battery
- Target battery capacity: 450 to 700 mAh, subject to enclosure volume and runtime validation
- Charging source: 5V USB-C input

### Regulation and distribution

1. USB-C 5V enters ESD and EMI protection.
2. A single-cell charger/power-path IC charges the battery and powers the system when plugged in.
3. The battery feeds a regulated system rail, with local conversion to:
   - 3.3V digital rail for the MCU and digital sensors
   - 1.8V or sensor-specific analog rail if required by the sensor stack
   - Dedicated bias/drive rail for the MOX or electrochemical sensing elements if needed
4. The MCU supervises battery voltage, charge status, and low-battery behavior.

### Power targets

- Standby should be low enough to support at least 7 days of normal consumer use between charges.
- The device should support at least 20 completed sessions per charge in a typical use profile.
- Charge time target: under 3 hours from empty to full with a reasonable USB source.

### Power safety

- Include over-charge, over-discharge, over-current, and short-circuit protection either in the battery pack or on the PCB.
- Block session start when battery state cannot support a reliable measurement window.
- Brownout must never produce a completed result.

## 7. Interfaces

### Internal interfaces

| Interface | Direction | Purpose |
| --- | --- | --- |
| BLE GATT | Device to phone | Session control, state reporting, battery status, fault codes, measurement summary, OTA update transport |
| I2C / SPI | MCU to digital sensors | CO2, temperature, humidity, and accessory detection |
| Analog / potentiostat lines | Sensors to AFE to MCU | H2S and methyl mercaptan channels |
| ADC | MCU to battery and analog monitors | Battery level, NTC, and diagnostics |
| GPIO / PWM | MCU to LEDs and button | Button scan and indicator control |
| SWD / factory UART or pogo pads | Factory only | Programming, calibration, and debug |

### External interfaces

- USB-C charge input only in Phase 1
- BLE connection to the mobile app
- No exposed service port for the consumer enclosure

### Device/app contract

The device must report:

- powered off / asleep
- ready
- session armed
- measuring
- paused or interrupted
- complete
- canceled
- failed
- sensor warm-up pending
- low battery
- charging
- pair / reconnect status

The device should also expose:

- current mode
- session ID
- sample-valid / sample-invalid flag
- sensor health flags
- battery percent
- last fault code
- completed-session summary

## 8. Performance

### Key performance targets

| Target | Requirement |
| --- | --- |
| BLE reconnect latency | Reconnect in 5 seconds or less from a typical wake/reconnect condition |
| Ready time | Reach usable ready state within 30 seconds for oral mode and 45 seconds for fat mode, including sensor warm-up |
| Sample onset detection | Detect valid breath onset within 1 second of the user beginning the required action |
| Invalid sample rejection | Reject incomplete, low-flow, or malformed samples rather than generating a result |
| Repeatability support | Hardware, timing, and compensation must support the PRD goal that 90% of repeated same-source measurement pairs fall within 5% variance |
| Drift control | Warm-up and short-term drift must remain stable enough that user variation dominates electronics variation |
| Low-battery behavior | Prevent session start when battery state cannot support a full measurement window |
| OTA integrity | Signed firmware must be validated before activation |

### Performance reasoning

- The 5% variance target is a system metric, but the hardware must reduce avoidable error from power noise, sensor drift, and inconsistent sample windows.
- The pressure/flow sensor and passive conditioning chamber are the key tools for stabilizing the sample before it reaches the sensors.
- Temperature and humidity compensation are critical because breath measurements are sensitive to moisture and ambient conditions.
- Dedicated AFEs for the oral gas channels reduce noise and cross-talk relative to a direct MCU-ADC approach.

## 9. Test Specifications

### Validation plan

1. Electrical bring-up
   - Verify rail sequencing, current draw, charger behavior, button response, and LED states
   - Confirm battery and low-voltage behavior across the full operating range
2. Sensor bring-up
   - Validate each sensor channel individually, then as a full stack
   - Check warm-up timing, baseline settling, and fault handling
3. BLE and app integration
   - Pairing, reconnect, disconnect, and reconnect-under-load testing
   - Session control, state reporting, and summary payload verification
4. Airflow and repeatability
   - Bench testing with a breath simulator and standardized flow profiles
   - Human repeatability testing with repeated same-source sessions aligned to the PRD 5% consistency expectation
5. Environmental robustness
   - Temperature, humidity, condensation, and contamination tests
   - Long-run baseline drift and sensor fouling checks
6. Power and battery
   - Charge/discharge cycle testing
   - Session completion under low-battery and brownout conditions
7. Pre-compliance
   - EMC, ESD, and radiated emissions pre-scan before tooling freeze

### Coverage expectations

- Every sensor channel must have a pass/fail bring-up test.
- Every state transition in the device state machine must be exercised.
- Firmware must prove that incomplete sessions cannot be marked complete.
- The low-battery guard must prevent a session from starting if the battery cannot support the expected measurement window.

## 10. Certification

### Compliance considerations

- FCC Part 15, CE EMC, and UKCA unintentional radiator compliance
- Bluetooth SIG qualification for the BLE platform
- USB-C electrical safety and charger compliance
- Battery transport and safety: UN 38.3 and IEC 62133 or equivalent applicable standard
- RoHS and REACH material compliance
- ESD robustness at the USB-C port and any exposed seams or test points
- Mouth-contact materials and seals should be reviewed for hygiene and contact-surface suitability if the enclosure uses a reusable mouthpiece or insert

### Design impact

- Keep the PCB compact and well-shielded to reduce EMI risk.
- Avoid unnecessary high-speed clocks near the sensor analog front end.
- Use a conservative charger and battery-protection approach to simplify certification.
- Keep the mouth-contact path compatible with hygiene cleaning requirements.
- Avoid diagnostic or medical claims in hardware labeling and behavior; the electrical design supports a wellness product.

## 11. Risks & Assumptions

### Risks

- Breath acetone sensing may be noisier than the oral gas channels if humidity compensation is insufficient.
- The passive airflow path may not fully stabilize variance on the first hardware revision.
- Condensation and saliva may affect sensor drift and service life.
- The slim handheld envelope may constrain battery size more than expected.
- Analog cross-talk can hurt repeatability if the oral channels are not physically and electrically isolated enough.
- Certification scope can expand if the product language drifts toward medical interpretation.

### Assumptions

- The industrial design can provide enough internal volume for a passive sample chamber and a single-cell battery.
- The mechanical team can implement a passive airflow-conditioning path without requiring a blower in Phase 1.
- The mobile app and cloud services own entitlement, history, and recommendation logic.
- The product remains a wellness device, not a medical diagnostic device.

### Open issues

- Final acetone sensor vendor selection after characterization
- Whether a removable hygiene insert is needed for the mouth-contact path
- Final battery capacity after enclosure and thermal studies
- Whether haptics are needed for accessibility or can remain out of scope

## 12. Key BOM Summary

| Item | Approx. count | Notes |
| --- | --- | --- |
| BLE SoC | 1 | Main compute and BLE platform |
| Secure element | 1 | Identity and signing support |
| QSPI flash | 1 | OTA, logs, calibration |
| CO2 sensor | 1 | Fat-burning mode sensor |
| Acetone-sensitive MOX/VOC sensor | 1 | Fat-burning mode sensor |
| Temp/humidity sensor | 1 | Compensation and validation |
| Differential pressure sensor | 1 | Flow and sample validation |
| H2S electrochemical sensor | 1 | Oral mode sensor |
| Methyl mercaptan electrochemical sensor | 1 | Oral mode sensor |
| Electrochemical AFEs | 2 | One per oral sensor channel |
| Charger / power-path IC | 1 | USB-C charging and battery management |
| Fuel gauge | 1 | Battery reporting and low-power protection |
| Battery cell | 1 | Single-cell Li-ion/polymer |
| USB-C receptacle | 1 | Charging input |
| LEDs | 2 to 3 | Status indication |
| Button | 1 | Power/session control |
| ESD protection parts | Several | Port and exposed-line protection |

### BOM notes

- Sensor cost and calibration are the primary BOM risks, not the BLE MCU.
- The Phase 1 design should avoid a display, blower, or other high-cost mechanical/optical elements to stay aligned with the $199 target.
- If sensor sourcing forces a revision, the first fallback should be analog simplification and airflow refinement, not increased mechanical complexity.

