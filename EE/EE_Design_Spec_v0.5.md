# AirHealth Electrical Design Spec

## Versioning

- Version: v0.5
- Date: 2026-03-27
- Author: EE Designer

### Change History

| Version | Date | Author | Summary of Changes | Source of Change | Affected Sections |
| --- | --- | --- | --- | --- | --- |
| v0.1 | 2026-03-23 | EE Designer | Initial electrical design spec for the handheld AirHealth device. Defined architecture, component strategy, power tree, interfaces, performance targets, validation plan, compliance considerations, risks, and BOM summary. | Initial EE draft | Entire document |
| v0.2 | 2026-03-23 | EE Designer | Revised the spec to address EE review findings. Replaced the generic acetone approach with a concrete BME688-class strategy, added a quantified power/runtime budget, expanded calibration/EOL/drift validation, clarified production debug lockout, and aligned the mouth-end to a fixed overmolded TPE lip with no removable insert. | `HW/EE/EE_Review_v0.1.md` | Sections 1, 4, 5, 6, 7, 9, 10, 11, 12 |
| v0.3 | 2026-03-23 | EE Designer | Locked the Phase 1 runtime model to the shared 650 mAh battery-pack baseline and converted the remaining battery note into supplier qualification rather than an open capacity question. | `HW/EE/EE_Review_v0.2.md` | Sections 6, 11 |
| v0.4 | 2026-03-25 | EE Designer | Updated the architecture package to satisfy the revised EE role requirements by adding component-to-component communication detail in both text and graph diagrams, plus representative datasheet/package-dimension references for key parts. | Updated `HW/Agents/role-ee.md` requirements | Sections 4, 5 |
| v0.5 | 2026-03-27 | EE Designer | Updated the electrical architecture for PRD v0.7 by adding the 3-color LED model, manufacturing-only Factory mode behavior, one-time provisioning latch, BLE error-log handling, HW-ID routing metadata, and explicit low-power hysteresis requirements. | PRD v0.7 in `PM/PRD/PRD.md` | Sections 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12 |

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
- User input and 3-color LED status indicators
- Device/app interfaces and session state reporting
- Factory-mode provisioning, BLE error-log buffering, and HW-ID metadata handling
- Validation, certification, and BOM planning

The mouth-end is a fixed overmolded TPE lip integrated into the enclosure. Phase 1 does not assume a removable insert, cartridge, or disposable mouthpiece.

This spec assumes the enclosure and mechanical airflow path are handled by the industrial/mechanical design, but the electrical architecture must be compatible with a passive or near-passive conditioning path and must not require direct breath impingement on the sensing elements.

## 2. Requirements Traceability

| PRD reference | Electrical requirement | Design response |
| --- | --- | --- |
| Section 5, feature definition | One active session at a time | Firmware session lock, mode lock, and session ID enforcement |
| Section 5, feature definition | Oral mode uses hydrogen sulfide and methyl mercaptan | Two dedicated electrochemical sensor channels with low-noise AFEs |
| Section 5, feature definition | Fat Burning uses acetone and CO2 | CO2 NDIR sensor plus BME688-class MOX gas sensor with compensation and validation gating |
| Sections 5, 7, and 8 | 3-color LED state feedback and factory pass/fail signaling | Single RGB or tri-color LED path mapped to orange / green / red and normal status cues |
| Sections 5, 7, and 8 | Manufacturing-only Factory mode with 10-second entry/exit hold and one-time use | Firmware provisioning latch in protected NVM, long-press detection, one-time lockout, and factory BLE service path |
| Sections 5, 7, and 11 | HW-ID used as internal routing metadata only | Per-device hardware-profile metadata stored in protected NVM and attached to factory/session outputs over BLE |
| Section 5, scope constraints | Handheld device and compact internal architecture | Single main PCB, low-profile battery, no baseline blower/pump, minimal user controls |
| Section 5, scope constraints | Airflow must be stabilized before sensors | Passive conditioning chamber, hydrophobic membrane, and flow-sense validation before sample acceptance |
| Section 6, setup and measurement | App shows ready, measuring, complete, canceled, failed | Device reports all session states and fault codes over BLE and LED states locally |
| Section 6, failure and recovery | Pairing failures, disconnects, low battery, warm-up failures | Fault detection, reconnect support, battery telemetry, and invalid-sample rejection |
| Section 7, software and hardware requirements | BLE, power control, state reporting, one session at a time | BLE SoC, power button, sensor health reporting, and session-state machine |
| Section 7, hardware requirements 13 to 18 | Low-power hysteresis, one-action-at-a-time enforcement, factory mode, BLE logs, and HW-ID | Firmware power-state monitor, command gate, buffered log transport, and per-device metadata model |
| Section 8, system states | Powered off, ready, measuring, paused, complete, failed | Device state machine mirrors the PRD states and exposes transitions deterministically |
| Section 8, system states | Factory mode, factory check running, factory pass/fail, factory locked, and low power | Dedicated factory and low-power states with deterministic entry/exit rules |
| Section 12, success metrics | 5% same-source variance target | Stable timing, repeatable warm-up, environmental compensation, flow validation, and calibration discipline to support the product-level metric |

## 3. System Architecture

### Electrical system overview

The device is a single-cell rechargeable handheld instrument built around a BLE MCU/SoC, a sensing subsystem for the oral and fat-burning modes, a regulated battery-powered supply tree, and a minimal user interface. The phone app owns most of the user experience, while the device owns sensing, session control, and result generation.

### Subsystems

1. BLE application processor and session control
2. Oral sensing subsystem
3. Fat-burning sensing subsystem
4. Environmental compensation and flow validation
5. Power management and charging
6. User input, 3-color LED indication, and action gating
7. Factory provisioning, HW-ID metadata, and BLE log transport
8. Factory service and debug access

### Design principles

- Keep the baseline airflow path passive and mechanically simple.
- Use separate analog sensing and digital compute domains to reduce noise.
- Do not rely on a display or multiple physical buttons in Phase 1.
- Fail safe: invalid samples must be rejected rather than converted into a result.
- Keep all production-critical calibration data in protected nonvolatile storage.
- Keep consumer and factory flows separated in firmware even though they share the same button and LED hardware.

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
                                           |        +-> HW-ID / provisioning latch / log buffer
                                           |        +-> OTA update over BLE
                                           |
                                           +-> Temp / Humidity Sensor
                                           +-> Differential Pressure / Flow Sensor
                                           +-> CO2 NDIR Sensor
                                           +-> BME688-class MOX Gas Sensor
                                           +-> Electrochemical AFE #1 -> H2S Sensor
                                           +-> Electrochemical AFE #2 -> Methyl Mercaptan Sensor

Air path:
Mouthpiece (fixed overmolded TPE lip) -> Passive flow conditioner -> Hydrophobic membrane / saliva trap
                                      -> Sample plenum -> Sensors downstream of conditioned flow -> Exhaust vent
```

### Communication-oriented block diagram

```text
USB-C -> ESD/EMI -> Charger/Power Path -> Battery -> Regulators
                                           |
                                           +--> nRF5340-class BLE SoC / MCU
                                                    |-- BLE --> Mobile App
                                                    |-- I2C --> ATECC608B secure element
                                                    |-- QSPI --> NOR flash
                                                    |-- I2C --> SHT4x temp/RH sensor
                                                    |-- I2C --> SDP3x flow sensor
                                                    |-- I2C --> SCD41 CO2 sensor
                                                    |-- I2C/SPI --> BME688 gas sensor
                                                    |-- I2C config + ADC --> LMP91000 AFE #1 --> H2S sensor
                                                    |-- I2C config + ADC --> LMP91000 AFE #2 --> Methyl mercaptan sensor
                                                    |-- I2C --> fuel gauge
                                                    |-- GPIO/PWM --> button + RGB LED indicators
                                                    |-- NVM --> HW-ID + provisioning latch + BLE log buffer
                                                    |-- SWD/UART --> factory pogo/debug pads
```

### Graph-based diagram

```mermaid
flowchart LR
    USB["USB-C / 5V"] --> ESD["ESD / EMI Protection"]
    ESD --> CHG["Charger / Power-Path IC"]
    CHG -->|BAT| BAT["1S Li-ion / Li-poly Battery"]
    CHG -->|SYS| REG["System Rail / Regulators"]
    BAT -->|BAT| REG
    REG --> MCU["nRF5340-class BLE SoC / MCU"]
    MCU <-->|BLE| APP["Mobile App"]
    MCU <-->|I2C| SEC["ATECC608B-class Secure Element"]
    MCU <-->|QSPI| FLASH["QSPI NOR Flash"]
    MCU <-->|I2C| TH["SHT4x Temp / RH Sensor"]
    MCU <-->|I2C| FLOW["SDP3x Flow Sensor"]
    MCU <-->|I2C| CO2["SCD41-class CO2 Sensor"]
    MCU <-->|I2C or SPI| VOC["BME688-class Gas Sensor"]
    MCU -->|I2C config + ADC| AFE1["LMP91000-class AFE #1"]
    MCU -->|I2C config + ADC| AFE2["LMP91000-class AFE #2"]
    AFE1 --> H2S["H2S Sensor"]
    AFE2 --> MM["Methyl Mercaptan Sensor"]
    MCU <-->|I2C| FG["Fuel Gauge"]
    MCU -->|GPIO / PWM| UI["Button + RGB LED Indicators"]
    MCU <-->|NVM metadata| META["HW-ID + Provisioning Latch + Log Buffer"]
    MCU -->|SWD / UART| DBG["Factory Debug / Pogo Pads"]
```

## 5. Component Selection

### Selection approach

The part numbers below are candidate selections or representative classes. Final sourcing can change during procurement without changing the architecture. Datasheet references and dimensions are representative family references for architecture packaging and must be revalidated against the final approved vendor SKU during sourcing.

| Subsystem | Candidate component(s) | Primary interface | Representative datasheet reference | Representative package / dimension | Rationale |
| --- | --- | --- | --- | --- | --- |
| BLE MCU | Nordic nRF5340-class BLE SoC or equivalent | BLE, QSPI, I2C, SPI, GPIO, ADC, SWD | Nordic nRF5340 Product Specification family | aQFN package class, about 7 mm x 7 mm | Strong low-power BLE platform with enough headroom for session logic, OTA, sensor orchestration, and secure operation |
| Secure identity | ATECC608B-class secure element | I2C | Microchip ATECC608B family datasheet | UDFN package class, about 3 mm x 2 mm | Protects device identity, pairing trust, and signed firmware validation |
| Main flash | 8 to 16 MB QSPI NOR flash | QSPI | Winbond / Macronix QSPI NOR family datasheet class | 8-pin WSON/SOIC class, about 6 mm x 5 mm reserved footprint | Holds OTA images, calibration tables, logs, and session metadata |
| CO2 sensor | Sensirion SCD41-class NDIR CO2 sensor | I2C | Sensirion SCD4x datasheet family | Module class, about 10.1 mm x 10.1 mm x 6.5 mm | Compact, mature NDIR option that fits breath session validation needs |
| Temp/humidity sensor | Sensirion SHT4x-class sensor | I2C | Sensirion SHT4x datasheet family | DFN package class, about 1.5 mm x 1.5 mm x 0.5 mm | Essential for compensation of electrochemical and MOX sensing and for warm-up validation |
| Pressure/flow sensor | Sensirion SDP3x-class low-range differential pressure sensor | I2C | Sensirion SDP3x datasheet family | Sensor module class, about 5 mm x 8 mm board reserve | Detects exhale onset, sample validity, and flow stability so the firmware can reject malformed samples |
| Oral H2S sensor | Electrochemical H2S sensor with dedicated potentiostat AFE | Analog to AFE | Electrochemical gas sensor family datasheet from selected vendor | Cylindrical sensor-can class, about 20 mm diameter x 7 mm tall reserve | Mature approach for oral sulfide sensing with stable analog conditioning |
| Oral methyl mercaptan sensor | Electrochemical methyl mercaptan sensor with dedicated potentiostat AFE | Analog to AFE | Electrochemical gas sensor family datasheet from selected vendor | Cylindrical sensor-can class, about 20 mm diameter x 7 mm tall reserve | Separates the second oral gas channel and supports mode-specific scoring |
| Electrochemical AFE | LMP91000-class potentiostat AFE or equivalent | I2C config plus analog output to MCU ADC | Texas Instruments LMP91000 datasheet family | WSON package class, about 4 mm x 4 mm | Low-noise biasing and readout for the two oral gas channels |
| Acetone sensing | Bosch Sensortec BME688-class MOX gas sensor, or equivalent gas-resistance sensor with heater profile support | I2C or SPI | Bosch Sensortec BME688 datasheet family | LGA package class, about 3.0 mm x 3.0 mm x 0.9 mm | Feasible consumer breath-acetone trend sensor when used as a compensated proxy instead of a direct ppm analyzer |
| Battery charger / power path | TI BQ25180-class charger or equivalent | Power-path control, I2C if enabled | Texas Instruments BQ25180 family datasheet | WCSP/QFN charger class, about 2 mm x 2 mm board reserve | Suitable for a single-cell handheld product with low quiescent current and compact power-path support |
| Battery gauge | MAX17048/MAX1726x-class fuel gauge | I2C | Analog Devices / Maxim fuel-gauge family datasheet | TDFN package class, about 3 mm x 3 mm | Improves battery state reporting, low-battery gating, and end-of-session protection |
| Status LEDs | Single RGB LED or tri-color low-current LED set | GPIO / PWM | Standard RGB LED datasheet family | 2020/3535 RGB LED class or equivalent light-engine reserve | Supports orange / green / red factory states plus normal ready, measuring, complete, fault, charging, and low-power cues |
| Button | Single tactile power/session button | GPIO | Standard tactile switch datasheet family | Low-profile tactile switch class, about 3 mm x 3 mm | Keeps the device aligned with the app-led workflow and minimal controls |
| External connector | USB-C receptacle, charge-only in Phase 1 | USB VBUS / CC / GND | USB-C receptacle mechanical family datasheet | Mid-mount receptacle class, about 8.9 mm x 7.4 mm board reserve | Standard, familiar charging interface with simple certification impact |
| ESD protection | USB and exposed-line ESD diodes | Passive protection on USB and exposed nets | Littelfuse / Nexperia ESD family datasheet class | SOD/DFN protection package class, about 1 mm x 0.6 mm to 2 mm x 1 mm | Protects the port and any accessible test or accessory lines |

### Selection rationale

- NDIR CO2 is a better fit than a proxy-only approach for the fat-burning mode because it provides a stable digital signal with predictable integration behavior.
- The oral gas channels should be separate electrochemical inputs so the two markers can be compensated and validated independently.
- The acetone channel is best implemented as a BME688-class MOX gas sensor in Phase 1 because the product only needs breath-acetone trend sensing, not clinical ppm accuracy.
- A pressure/flow sensor is important because repeatability depends as much on sample acceptance as it does on raw chemistry.
- The secure element is prudent for signed firmware, device identity, and future-proofing.
- A single RGB or tri-color LED is preferable to multiple discrete status lamps because the PRD calls for one visible 3-color interaction model rather than multiple consumer-facing indicators.

### Breath-acetone feasibility strategy

The BME688-class sensor is not treated as an absolute acetone meter. Instead, the Phase 1 design uses it as a compensated breath-VOC trend sensor with the following controls:

- Breath gating: only evaluate acetone trend when the CO2 sensor confirms exhaled breath and the flow sensor indicates a stable sample window.
- Cross-sensitivity mitigation: suppress scoring when the signature is dominated by strong non-breath VOCs such as alcohol, sanitizer, or strongly scented toothpaste residues.
- Compensation: normalize gas response using temperature, humidity, and baseline resistance measured in clean air before the session starts.
- Sample discipline: use a fixed exhale timing window and compare against the session baseline rather than a raw universal ppm claim.
- Scope control: Phase 1 output is a trend score and session-relative delta, not a diagnostic acetone concentration.

### Validation path for the acetone channel

Validation should be performed against a controlled gas ladder and human breath correlation study:

- Chamber ladder: 0, 0.5, 1, 2, and 5 ppm acetone-equivalent in humidified air across a 30% to 90% RH range.
- Interference set: ethanol, isopropanol, isoprene, acetaldehyde, and common household VOC profiles.
- Acceptance: monotonic response across the ladder after compensation, stable clean-air baseline after warm-up, and positive correlation with the reference ladder in the chosen scoring model.
- Human study: compare repeated same-source sessions from the same participant under fixed timing and identical device conditions, then verify the acetone trend output remains consistent enough to support the PRD repeatability target at the system level.

## 6. Power Architecture

### Power sources

- Primary source: 1S Li-ion or Li-poly battery
- Selected Phase 1 battery pack: 650 mAh nominal Li-poly pouch cell in the 46 mm x 24 mm x 8-10 mm ID-defined envelope
- Design-usable capacity after reserve and aging: 520 mAh for runtime math
- Charging source: 5V USB-C input

### Regulation and distribution

1. USB-C 5V enters ESD and EMI protection.
2. A single-cell charger/power-path IC charges the battery and powers the system when plugged in.
3. The battery feeds a regulated system rail, with local conversion to:
   - 3.3V digital rail for the MCU and digital sensors
   - 1.8V or sensor-specific analog rail if required by the sensor stack
   - Dedicated bias/drive rail for the MOX or electrochemical sensing elements if needed
4. The MCU supervises battery voltage, charge status, and low-battery behavior.

### Power budget assumptions

- Standby means the device is paired or idle with BLE advertising, sensors off, LEDs off, and no active measurement.
- Ready means the user has opened the app and the device is connected but not yet in an active sample window.
- Oral session means one guided oral measurement, including warm-up and sample capture.
- Fat session means one guided fat-burning reading sequence, including warm-up, stable exhale capture, and result generation.
- Low power means the device has preserved session context but reduced sensor or subsystem activity because the idle threshold has been met.
- The battery is sized for the full handheld product, but the runtime margin must also survive aging and reserve.
- The 650 mAh nominal cell above is the locked Phase 1 baseline shared with the ID and ME package; only supplier qualification remains open.

### Quantified current and power budget

| State | Major loads | Avg current | Voltage assumption | Power | Energy/event |
| --- | --- | --- | --- | --- | --- |
| Standby / idle | BLE SoC low-power, secure element, gauge, RTC | 45 uA | 3.7 V | 0.17 mW | 7.6 mAh per 7 days |
| Ready / connected | BLE SoC, temp/humidity polling, flow monitoring, CO2 warm-ready state | 3.2 mA | 3.7 V | 11.8 mW | 0.11 mAh per 2 min |
| Low power / context held | BLE SoC, wake monitor, reduced sensor supervision, RGB LED off | 0.85 mA | 3.7 V | 3.15 mW | 0.07 mAh per 5 min |
| Oral session | BLE SoC, electrochemical AFEs, H2S/MM sensors, flow sensor, LEDs | 24 mA | 3.7 V | 88.8 mW | 0.60 mAh per 90 s |
| Fat session | BLE SoC, CO2 NDIR, BME688-class gas sensor heater profile, flow sensor, LEDs | 48 mA | 3.7 V | 177.6 mW | 2.00 mAh per 150 s |
| OTA update | BLE SoC, flash, radio, user indicators | 18 mA | 3.7 V | 66.6 mW | 0.90 mAh per 3 min |
| Charge | Charger input current limit | 250 mA input | 5 V USB | 1.25 W | N/A |

### Runtime analysis

Using the 520 mAh design-usable capacity:

- Seven days of standby consumes 7.6 mAh.
- Twenty worst-case fat sessions consume 40.0 mAh.
- Twenty ready windows at 2 minutes each consume 2.2 mAh.
- One OTA update consumes 0.9 mAh.
- Total for the above mixed worst case is 50.7 mAh.

That leaves roughly 469 mAh of margin in the design-usable budget, which is more than 9x headroom over the modeled usage set. Even if the battery ages to 75% of nominal and the software reserve is increased, the handheld battery architecture still supports the Phase 1 target of 20 completed sessions per charge with ample margin.

### Power safety

- Include over-charge, over-discharge, over-current, and short-circuit protection either in the battery pack or on the PCB.
- Block session start when battery state cannot support a reliable measurement window.
- Brownout must never produce a completed result.

### Low-power behavior and hysteresis

- Enter low-power mode only when sensor activity changes by less than 1% from the last second's average for 3 consecutive seconds and no user-initiated measurement transition is in flight.
- Exit low-power mode only when a user/app action is received or sensor activity exceeds 2% from the last second's average for 2 consecutive seconds.
- Preserve session context and command gating during low power so the device never drops into a false failure state or accepts conflicting actions during wake transitions.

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
| BLE factory service | Device to factory tooling | Factory pass/fail result, buffered BLE error logs, HW-ID, and provisioning status |

### External interfaces

- USB-C charge input only in Phase 1
- BLE connection to the mobile app
- No exposed service port for the consumer enclosure

### Production debug lockout

Factory/debug access must be physically and logically locked out in shipped hardware:

- Physical lockout: debug pads remain on the bare PCB only and are covered by the internal shield can or other non-serviceable assembly feature in the consumer build. There is no exterior service hole or exposed pogo access in the shipped enclosure.
- Logical lockout: production firmware burns the MCU debug/readout protection fuses and disables attach/debug commands after provisioning.
- Process lockout: factory unlock is only available on bare boards during manufacturing using a signed provisioning image and a fixture-only credential. Consumer firmware cannot re-enable debug mode.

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
- low power
- factory mode
- factory check running
- factory pass
- factory fail
- factory locked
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
- factory log bundle
- HW-ID metadata
- provisioning latch status

## 8. Performance

### Key performance targets

| Target | Requirement |
| --- | --- |
| BLE reconnect latency | Reconnect in 5 seconds or less from a typical wake/reconnect condition |
| Ready time | Reach usable ready state within 30 seconds for oral mode and 45 seconds for fat mode, including sensor warm-up |
| Sample onset detection | Detect valid breath onset within 1 second of the user beginning the required action |
| Invalid sample rejection | Reject incomplete, low-flow, or malformed samples rather than generating a result |
| Low-power entry | Enter low power only after 3 consecutive seconds below the 1% idle threshold and never during a user-initiated measurement transition |
| Low-power exit | Resume actionable operation within 5 seconds once user input occurs or the 2% exit threshold is crossed for 2 consecutive seconds |
| Factory check result | Produce one deterministic factory pass/fail outcome per device before provisioning lockout |
| Factory BLE log transport | Retain and deliver factory error logs reliably enough for manufacturing triage, even if the first transfer is interrupted |
| Repeatability support | Hardware, timing, and compensation must support the PRD goal that 90% of repeated same-source measurement pairs fall within 5% variance |
| Drift control | Warm-up and short-term drift must remain stable enough that user variation dominates electronics variation |
| Low-battery behavior | Prevent session start when battery state cannot support a full measurement window |
| OTA integrity | Signed firmware must be validated before activation |

### Performance reasoning

- The 5% variance target is a system metric, but the hardware must reduce avoidable error from power noise, sensor drift, and inconsistent sample windows.
- The pressure/flow sensor and passive conditioning chamber are the key tools for stabilizing the sample before it reaches the sensors.
- Temperature and humidity compensation are critical because breath measurements are sensitive to moisture and ambient conditions.
- Dedicated AFEs for the oral gas channels reduce noise and cross-talk relative to a direct MCU-ADC approach.
- The mouth-end lip is fixed and overmolded, which helps keep the sample path and seal repeatable without adding a removable part that could change the flow signature over time.

## 9. Test Specifications

### Validation plan

1. Electrical bring-up
   - Verify rail sequencing, current draw, charger behavior, button response, and LED states
   - Confirm battery and low-voltage behavior across the full operating range
2. Factory calibration and end-of-line testing
   - Calibrate or trim each sensor channel in a controlled fixture
   - Store per-device coefficients in protected NVM
   - Reject units that fail the acceptance thresholds
3. Sensor bring-up
   - Validate each sensor channel individually, then as a full stack
   - Check warm-up timing, baseline settling, and fault handling
4. BLE and app integration
   - Pairing, reconnect, disconnect, and reconnect-under-load testing
   - Session control, state reporting, and summary payload verification
   - One-action-at-a-time command rejection across concurrent feature actions and wake transitions
5. Airflow and repeatability
   - Bench testing with a breath simulator and standardized flow profiles
   - Human repeatability testing with repeated same-source sessions aligned to the PRD 5% consistency expectation
6. Environmental robustness
   - Temperature, humidity, condensation, and contamination tests
   - Long-run baseline drift and sensor fouling checks
7. Power and battery
   - Charge/discharge cycle testing
   - Session completion under low-battery and brownout conditions
   - Low-power entry/exit hysteresis validation around the 1% and 2% thresholds
8. Pre-compliance
   - EMC, ESD, and radiated emissions pre-scan before tooling freeze
9. Factory-mode validation
   - 10-second long-press entry/exit behavior
   - one-time provisioning latch and re-entry lockout
   - BLE error-log transfer interruption and retry behavior
   - HW-ID attachment to factory and session outputs

### Factory calibration and end-of-line thresholds

| Channel or check | Method | Acceptance threshold |
| --- | --- | --- |
| Power rails | Load check at nominal and peak activity | Rail within +/-5% of nominal, no brownout during peak load pulse |
| Battery gauge | Compare against reference discharge trace | SOC error within +/-3% at the calibrated test points |
| Temp/humidity | Two-point trim | Temperature within +/-2 C, RH within +/-5% after trim |
| Flow sensor | Zero-flow and fixed-flow calibration rig | Zero offset within +/-2 Pa, span within +/-10% |
| CO2 sensor | Clean-air and span check | Clean-air reading within +/-75 ppm of reference, span within +/-100 ppm at the chosen span point |
| H2S channel | Clean-air offset and span gas check | Baseline stable within the lot window and span response within +/-20% of golden reference |
| Methyl mercaptan channel | Clean-air offset and span gas check | Baseline stable within the lot window and span response within +/-20% of golden reference |
| BME688-class acetone channel | Acetone ladder with humidified air | Monotonic response across 0, 0.5, 1, 2, and 5 ppm-equivalent points after compensation, with the 1 ppm step above the sensor noise floor |
| BLE and button | Fixture functional check | Pair, reconnect, button, and LED functions pass on first attempt |
| Factory provisioning latch | Controlled factory-run simulation | Exactly one pass/fail result recorded per device and Factory-mode re-entry blocked after provisioning completes |
| HW-ID metadata | Fixture or provisioning check | HW-ID present in factory and session payload schema and stable across reboots |

### Drift and re-zero handling

- Re-zero is allowed only when the device is not in an active session, the flow sensor indicates no breath, and the ambient reading is stable enough to represent clean air.
- The CO2 and BME688-class sensor baselines may update opportunistically after the device has sat idle in clean air for a defined idle window, but the update must be rate-limited so the device does not chase transient VOC spikes.
- Electrochemical oral sensor baselines may be refreshed only at idle and must be bounded so they cannot move enough to erase real signal.
- If drift exceeds the stored correction window or the sensor-health model cannot maintain a stable baseline, the device must flag the channel as degraded and prevent result generation until the next factory or service recalibration.

### Repeatability support for the PRD metric

The hardware supports the PRD 5% same-source repeatability target by combining:

- fixed overmolded TPE mouth-end geometry
- passive flow conditioning and a flow-sense gate
- temperature and humidity compensation
- per-device factory calibration coefficients
- clean-air baseline capture before sessions
- drift-limited re-zero behavior
- rejection of unstable or malformed samples

For release qualification, the device must pass human and simulator repeatability testing using the locked algorithm and calibration set, with repeated same-source pairs meeting the PRD metric at the system level.

## 10. Certification

### Compliance considerations

- FCC Part 15, CE EMC, and UKCA unintentional radiator compliance
- Bluetooth SIG qualification for the BLE platform
- USB-C electrical safety and charger compliance
- Battery transport and safety: UN 38.3 and IEC 62133 or equivalent applicable standard
- RoHS and REACH material compliance
- ESD robustness at the USB-C port and any exposed seams or test points
- Mouth-contact materials and seals should be reviewed for hygiene and contact-surface suitability, but Phase 1 uses a fixed overmolded TPE lip rather than a removable insert
- Manufacturing log retention and internal identifier handling should be reviewed with data-retention and support-process stakeholders because Factory mode and HW-ID are internal-only but operationally important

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
- The locked 650 mAh battery baseline leaves less room for late sensor or port growth, so any enclosure change must be checked against runtime and certification impact.
- Analog cross-talk can hurt repeatability if the oral channels are not physically and electrically isolated enough.
- Certification scope can expand if the product language drifts toward medical interpretation.
- Factory-mode provisioning latch logic could be implemented inconsistently and accidentally expose a manufacturing flow after shipment.
- HW-ID mapping errors could route logs or sessions to the wrong downstream profile unless provisioning and schema ownership are tightly controlled.
- BLE error-log transfer may be interrupted during factory triage unless logs are buffered in nonvolatile storage before upload.

### Assumptions

- The industrial design can provide enough internal volume for a passive sample chamber and a single-cell battery.
- The mechanical team can implement a passive airflow-conditioning path without requiring a blower in Phase 1.
- The mobile app and cloud services own entitlement, history, and recommendation logic.
- The product remains a wellness device, not a medical diagnostic device.
- Factory mode is manufacturing-only and can be locked permanently after provisioning without needing a consumer reset path.
- Every supported hardware profile can be represented by a stable HW-ID value that the firmware can attach to BLE outputs.

### Open issues

- Final acetone sensor vendor selection after characterization
- Supplier qualification and certification confirmation for the selected 650 mAh battery pack
- Whether haptics are needed for accessibility or can remain out of scope
- Final ownership of the HW-ID mapping table across firmware and backend systems

## 12. Key BOM Summary

| Item | Approx. count | Notes |
| --- | --- | --- |
| BLE SoC | 1 | Main compute and BLE platform |
| Secure element | 1 | Identity and signing support |
| QSPI flash | 1 | OTA, logs, calibration |
| CO2 sensor | 1 | Fat-burning mode sensor |
| BME688-class MOX gas sensor | 1 | Fat-burning mode sensor |
| Temp/humidity sensor | 1 | Compensation and validation |
| Differential pressure sensor | 1 | Flow and sample validation |
| H2S electrochemical sensor | 1 | Oral mode sensor |
| Methyl mercaptan electrochemical sensor | 1 | Oral mode sensor |
| Electrochemical AFEs | 2 | One per oral sensor channel |
| Charger / power-path IC | 1 | USB-C charging and battery management |
| Fuel gauge | 1 | Battery reporting and low-power protection |
| Battery cell | 1 | Single-cell Li-ion/polymer |
| USB-C receptacle | 1 | Charging input |
| RGB / tri-color LED | 1 | 3-color status indication for consumer and factory-visible state feedback |
| Button | 1 | Power/session control |
| ESD protection parts | Several | Port and exposed-line protection |

### BOM notes

- Sensor cost and calibration are the primary BOM risks, not the BLE MCU.
- The Phase 1 design should avoid a display, blower, or other high-cost mechanical/optical elements to stay aligned with the $199 target.
- The mouth-end fixed TPE lip is part of the enclosure BOM and is not a serviceable insert.
- If sensor sourcing forces a revision, the first fallback should be analog simplification and airflow refinement, not increased mechanical complexity.
