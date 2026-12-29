# Smart Irrigation System

A connected, crop-aware irrigation and water-management prototype combining embedded control, soil and tank sensing, weather-aware scheduling, and a local/remote user interface.

> **Project status:** Architecture and budgeting phase — implementation and validation pending.  
> **Documentation language:** English  
> **Target prototype:** Small garden, initially two independently controlled irrigation zones.

## Overview

The Smart Irrigation System is designed to manage both the water reserve and irrigation of a small garden. It will monitor soil conditions, estimate the water level in an existing tank, control irrigation zones, and supervise an existing 220 V AC borehole pump through an appropriately rated and isolated control interface.

The software is intended to go beyond fixed timers. Users will be able to select crop profiles, specify crop growth stages and plot location, and let a decision engine adapt irrigation plans using local sensor readings and weather forecasts.

The repository documents the proposed design. Hardware choices and software behaviour remain subject to implementation, calibration, and testing. No performance claims are considered validated until measured results are recorded.

## Main Objectives

- Monitor soil moisture in multiple irrigation zones.
- Monitor ambient temperature and light conditions.
- Measure tank water level and display estimated volume in litres and percentage.
- Automatically fill the tank while respecting operating and safety conditions.
- Control irrigation independently by zone.
- Provide crop-specific irrigation profiles and configurable growth stages.
- Use plot geolocation and weather forecasts to adapt irrigation scheduling.
- Provide local LCD feedback and remote application monitoring/control.
- Keep essential control and safety functions available when internet access is unavailable.
- Record decisions, events, faults, and user actions for traceability.

## Functional Architecture

### 1. Water Tank Management

The prototype will use the existing water tank and borehole installation.

**Proposed sensing and control:**
- One waterproof ultrasonic distance sensor (for example, JSN-SR04T) as the primary continuous level measurement.
- Two independent float switches: low-level and high-level safety thresholds.
- Tank geometry and sensor offset configured during commissioning.
- ESP32 calculates estimated water height, volume in litres, and fill percentage.
- The borehole pump is controlled indirectly through a properly rated contactor and isolated driver/interface, while retaining the existing pump controller and electrical protections.

**Automatic filling sequence:**
1. A low-level condition requests tank filling.
2. The controller checks daylight permission, sensor validity, high-level safety, and other configured interlocks.
3. If all conditions are valid, it requests pump operation through the contactor interface.
4. Filling stops at the high-level threshold or immediately when a safety fault occurs.
5. The event and reason are recorded and displayed.

The float switches are safety inputs; they do not replace the continuous ultrasonic measurement. A sensor disagreement, invalid reading, or high-level safety activation must prevent unsafe filling and raise an alert.

### 2. Smart Irrigation Control

- Initial physical prototype: two independently controlled irrigation zones.
- Two capacitive soil-moisture sensors, one per zone.
- Two normally closed irrigation solenoid valves, subject to hydraulic pressure and flow verification.
- Existing borehole pump and tank are reused; no additional irrigation pump is assumed in the initial budget.
- Irrigation decisions consider crop profile, growth stage, soil moisture, schedule, available water, and weather information.
- Manual commands remain subject to safety interlocks.

The software architecture should support more than two logical zones in the future, even though the first hardware prototype has two.

### 3. Agricultural Crop Profiles Library

The application will provide reusable crop profiles (also called crop presets or crop knowledge profiles). Initial candidate crops include:

- Tomato
- Maize
- Cassava
- Yam

A profile may include:
- Crop name and reference information.
- Growth stages and stage-specific crop coefficients or water-demand parameters.
- Reference irrigation method and efficiency assumptions.
- Soil-moisture thresholds and operational constraints.
- Reference scheduling parameters.
- Source, region, assumptions, and date of review for agronomic values.

Crop profiles must be based on credible agronomic references and be configurable. Water requirements are not fixed universal values: they vary with growth stage, soil, climate, planting density, irrigation method, and local conditions. The system must not present illustrative values as validated agronomic recommendations.

### 4. Weather and Geolocation Engine

The plot location can be provided through phone geolocation (with user permission) or manual latitude/longitude entry. The location is used to request weather data for the plot, not merely the phone's current position.

A weather provider such as Open-Meteo may be integrated, subject to its current API terms and usage limits.

Potential inputs:
- Forecast precipitation amount and timing.
- Probability of precipitation.
- Temperature.
- Relative humidity.
- Wind speed.
- Solar radiation and reference evapotranspiration (ET₀), when available.

Weather forecasts are advisory inputs, not guarantees. A high probability of rain alone must not cancel irrigation. Decisions should consider expected rainfall amount, timing, forecast freshness, soil moisture, and crop needs. If weather data is unavailable or stale, the controller falls back to local sensors and the last valid safe schedule.

### 5. Smart Irrigation Decision Engine

The decision engine combines:
- Selected crop profile and growth stage.
- Soil moisture measurements.
- Weather forecast and effective rainfall estimate.
- Plot location and local conditions.
- Tank water availability.
- Configured schedule and user constraints.

A future agronomic calculation may use the crop evapotranspiration relationship:

    ETc = ET₀ × Kc

where ET₀ is reference evapotranspiration and Kc is the crop coefficient for the relevant stage. Net irrigation demand must then account for effective rainfall, soil-water status, irrigation efficiency, and system limits.

Possible decisions include:
- Keep a scheduled irrigation event.
- Reduce its duration or target volume.
- Postpone and reassess after forecast rainfall.
- Skip an event when measured soil moisture and effective rainfall indicate sufficient water.
- Raise an alert when inputs are unreliable or conflicting.

Every automatic change should be logged with its reason, input snapshot, and timestamp.

### 6. Day/Night Detection

An LDR (photoresistor) will provide a local light-level signal. A configurable threshold and hysteresis will classify the environment as DAY or NIGHT and show that state in both the LCD and application.

The initial operating rule is that the **borehole tank-filling pump must not be started at night**. This rule is distinct from irrigation using water already stored in the tank: irrigation from the tank may still be allowed at night if the crop schedule and safety conditions permit it.

The LDR is not a safety-rated device. Its threshold must be calibrated to avoid false transitions caused by shadows, clouds, or artificial lighting. A manual test mode must not bypass electrical, tank-level, or motor protections.

### 7. Local Display and Application

The existing character LCD and its 4-pin I²C adapter will be reused.

The LCD is expected to display:
- Day/night state.
- Tank level in litres and percentage.
- Borehole filling state.
- Zone states and soil-moisture readings.
- System status and important warnings.

The connected application is expected to provide:
- Tank level and system dashboard.
- Zone configuration and manual control.
- Crop profile selection and growth-stage configuration.
- Plot geolocation settings.
- Weather information and last synchronization time.
- Irrigation schedule and automatic decision explanations.
- Event history, alerts, and sensor fault indications.

## Proposed Hardware

| Subsystem | Proposed component | Quantity | Status |
|---|---|---:|---|
| Main controller | ESP32 DevKit with Wi-Fi | 1 | To purchase |
| Soil sensing | Capacitive soil-moisture sensor | 2 | To purchase |
| Temperature | DHT22 or equivalent | 1 | To purchase |
| Tank measurement | Waterproof ultrasonic sensor, e.g. JSN-SR04T | 1 | To purchase |
| Tank safety | Float switches (low and high) | 2 | To purchase |
| Day/night | LDR and resistor network | 1 set | To purchase |
| Borehole pump switching | Properly rated contactor and isolated control interface | 1 set | To purchase / size after motor data check |
| Irrigation | Normally closed solenoid valves | 2 | To purchase / verify hydraulic compatibility |
| Filtration | Irrigation filter and fittings | 1 set | To purchase |
| Local display | LCD with I²C adapter | 1 | Already available |
| Prototype wiring | Breadboard, existing relay, power supply, pipes and fittings | As needed | Partly available |
| Water source | Existing solar-powered borehole installation and tank | 1 | Available |

**Electrical safety:** The existing pump is a 220 V AC motor with its own control box. The ESP32 must never switch mains voltage directly. The final interface, contactor, overload protection, isolation, earthing, enclosure, and wiring must be selected and checked by a qualified electrician using the pump nameplate and existing controller documentation. The original pump protections must not be bypassed.

**Hydraulic validation:** Confirm tank outlet pressure, pump/valve compatibility, flow rate, pipe dimensions, and filtration before purchasing or installing valves. If gravity pressure is insufficient, an additional irrigation pump may be required and is not included in the current estimate.

## Preliminary Budget

The current planning estimate for additional purchases is approximately **47,000–81,500 FCFA** for hardware, with transport and contingency bringing the overall planning envelope to approximately **55,000–94,500 FCFA**. A working target of **75,000 FCFA** is proposed, subject to local quotations and compatibility checks.

Existing items assumed available:
- Arduino Uno (kept for tests or secondary tasks; not the primary Wi-Fi controller).
- Breadboard.
- Existing relay module (reuse only if electrically suitable).
- Existing 5 V / 12 V power supply (verify output ratings and isolation).
- LCD and I²C adapter.
- Existing tank, borehole pump and pump control box.
- Existing pipes and fittings.

The estimate is provisional. Contactor sizing, valve voltage, tank geometry, hydraulic pressure, and the existing power-supply ratings must be confirmed before purchase. Weather/geolocation integration is primarily software and is not included as a new hardware cost.

## Proposed Software Modules

- **crop_profiles:** crop presets, growth stages, agronomic references, and editable parameters.
- **weather_location:** plot coordinates, weather provider integration, forecast freshness, and caching.
- **sensor_manager:** sensor acquisition, filtering, calibration, and fault detection.
- **tank_manager:** level-to-volume conversion, filling state machine, and tank safety logic.
- **irrigation_scheduler:** schedules, zone configuration, and manual overrides.
- **decision_engine:** crop demand, soil-water status, effective rainfall, and irrigation decisions.
- **device_gateway:** communication between application and ESP32.
- **lcd_interface:** local status and warning display.
- **event_logger:** decision explanations, faults, and operating history.

## Reliability and Safety Principles

- Essential control must continue locally when internet or weather services are unavailable.
- Invalid or stale sensor readings must be detected and surfaced.
- Tank high-level and low-level protections must be independent of cloud services.
- The pump must stop on high-level safety activation or invalid critical tank sensing.
- Weather forecasts must never override physical safety interlocks.
- Manual commands must not bypass motor, electrical, or tank protections.
- Mains-voltage wiring must remain isolated from low-voltage electronics.
- All thresholds and calibration values must be documented and adjustable.

## Repository Structure

    smart-irrigation-system/
    ├── README.md
    ├── docs/
    ├── hardware/
    │   └── BOM/
    ├── firmware/
    ├── application/
    ├── simulations/
    ├── tests/
    ├── media/
    └── .github/

## Development Roadmap

- [ ] Confirm tank dimensions, sensor mounting, and volume calibration.
- [ ] Record pump nameplate data and inspect existing pump control/protection box.
- [ ] Verify hydraulic pressure, flow, valve compatibility, and irrigation layout.
- [ ] Confirm ESP32, sensor, relay/driver, and contactor interface specifications.
- [ ] Build and test tank-level measurement and float safety logic.
- [ ] Implement day/night detection and filling state machine.
- [ ] Implement two-zone soil monitoring and irrigation control.
- [ ] Develop LCD interface.
- [ ] Develop application dashboard and device communication.
- [ ] Build initial crop profiles from documented agronomic references.
- [ ] Integrate plot geolocation and weather forecasts.
- [ ] Implement and test weather-aware irrigation decisions.
- [ ] Perform subsystem and integrated-system validation.
- [ ] Record measured results, limitations, and demonstration media.

## Testing and Validation

Tests will be documented before results are claimed. Planned validation includes:
- Tank level calibration against measured water volumes.
- Float-switch fault and high/low safety tests.
- Pump start/stop request tests using a safe isolated test setup.
- LDR day/night threshold and hysteresis tests.
- Soil sensor calibration and comparison across zones.
- Valve operation, leakage, and flow tests.
- Offline operation and stale-weather-data tests.
- Crop profile and weather decision scenario tests.
- End-to-end logging and application/LCD consistency tests.

## Results

No measured performance results are published yet. Results will be added after repeatable tests have been performed.

## Author

**COGNYAX DIGITAL**

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
