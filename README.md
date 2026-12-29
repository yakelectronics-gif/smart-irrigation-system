# Smart Irrigation System 🌱💧

**An IoT-based intelligent irrigation system combining real-time soil monitoring, automated water management, weather data, and crop-specific irrigation strategies.**

> **Project status:** Design and development phase. The hardware architecture, functional requirements, and initial system design are being defined. Features described as planned are not yet implemented or validated.

## 1. Project Overview

The Smart Irrigation System is an intelligent agriculture project designed to optimize water consumption and simplify irrigation management.

The system combines embedded electronics, environmental sensors, wireless communication, weather information, and crop-specific parameters to make more informed irrigation decisions.

The physical prototype will initially manage **two independent irrigation zones**. However, the software architecture is intended to support multiple crops and irrigation zones, allowing the system to evolve beyond the initial prototype.

The system will also monitor a water storage tank, manage its automatic filling, and provide both local and remote supervision.

## 2. Project Objectives

The main objectives are to:

- Automate irrigation according to soil moisture and crop requirements.
- Monitor environmental conditions in real time.
- Manage water storage and prevent tank overflow or critical water shortages.
- Integrate weather forecasts into irrigation decisions.
- Adapt irrigation strategies to different crops and growth stages.
- Reduce unnecessary water consumption.
- Provide local and remote monitoring and control.
- Maintain essential irrigation functions when Internet access is unavailable.

## 3. Planned Features

### 3.1. Smart Irrigation Management

The prototype will initially include two independently controlled irrigation zones.

Each zone will have its own soil moisture sensor and irrigation valve.

Planned capabilities:

- Real-time soil moisture monitoring.
- Independent control of each irrigation zone.
- Automatic irrigation based on configurable thresholds and crop requirements.
- Manual irrigation control.
- Configurable irrigation schedules.
- Irrigation duration management.
- Automatic stopping when irrigation conditions are no longer satisfied.
- Irrigation history and event logging.

### 3.2. Crop Profiles Library

A crop profile system will allow irrigation strategies to be adapted to different agricultural plants.

Initial crop examples:

- Maize
- Cassava
- Yam
- Tomato

Each crop profile is intended to contain:

- Crop identification.
- Growth stages.
- Reference water requirements.
- Recommended soil moisture ranges.
- Crop coefficient (Kc), where applicable.
- Irrigation recommendations.
- Relevant soil and environmental parameters.

The software will be designed to support the addition of new crops without requiring changes to the physical hardware.

Crop parameters will be configurable and should be validated against reliable agronomic references and local growing conditions.

### 3.3. Weather and Location Engine

The system is planned to integrate geographical and weather information into irrigation decisions.

Location may be configured through:

- Manual coordinate entry.
- GPS coordinates obtained from a connected mobile device.

Planned weather data:

- Air temperature.
- Relative humidity.
- Rainfall.
- Precipitation probability.
- Wind speed.
- Solar radiation, where available.
- Reference evapotranspiration (ET₀), where available.

A weather API such as [Open-Meteo](https://open-meteo.com/) may be used for this integration.

The system will consider weather information before starting irrigation. For example, an upcoming rainfall event may justify reducing, postponing, or cancelling a scheduled irrigation cycle.

Precipitation probability alone will not determine an irrigation decision. The expected rainfall amount, timing, and reliability of the forecast must also be considered.

### 3.4. Smart Irrigation Decision Engine

One of the main software components will be the Smart Irrigation Decision Engine.

Its purpose is to combine several sources of information before making an irrigation recommendation.

Planned inputs:

- Soil moisture.
- Crop profile.
- Crop growth stage.
- Irrigation schedule.
- Weather conditions.
- Forecast rainfall.
- Reference evapotranspiration (ET₀).
- Crop coefficient (Kc).
- Water availability in the storage tank.

Where sufficient data is available, crop evapotranspiration may be estimated using:

**ETc = ET₀ × Kc**

The engine will be designed to make decisions such as:

- Start irrigation.
- Continue irrigation.
- Reduce irrigation.
- Postpone irrigation.
- Cancel irrigation.

Each automatic decision should be recorded with its reason, allowing users to understand why the system acted.

The decision engine must also distinguish between normal operating conditions and safety conditions. Safety rules always take priority over irrigation recommendations.

### 3.5. Water Tank Monitoring and Automatic Filling

The system will monitor the water storage tank independently from the irrigation zones.

The planned configuration includes:

- An ultrasonic distance sensor for continuous water-level measurement.
- Two independent float switches for low-level and high-level safety detection.
- Automatic tank filling.
- Automatic stopping when the maximum level is reached.
- Low-water warnings.
- Water-level visualization in litres and percentage.

The tank volume will be calculated from its internal dimensions and geometry. Sensor readings will require calibration to obtain reliable volume measurements.

The high-level float switch will act as an independent overflow protection mechanism.

### 3.6. Day and Night Detection

A light-dependent resistor (LDR) will be used to detect ambient light conditions.

One important operating rule is that the borehole filling pump must not start at night.

This restriction applies specifically to the borehole pump.

Irrigation from the storage tank may still be permitted at night when the configured irrigation rules allow it.

### 3.7. Local Display

An I²C LCD display will provide basic information directly at the installation site.

Planned information includes:

- Soil moisture for each zone.
- Temperature and humidity.
- Water tank level.
- Current irrigation status.
- Pump status.
- Network connection status.
- System warnings and errors.

The local display will remain useful even when remote connectivity is unavailable.

### 3.8. Web and Mobile Interface

A web-based interface, designed for mobile and desktop screens, is planned for system supervision and control.

Planned capabilities:

- Real-time system dashboard.
- Soil moisture visualization.
- Tank-level monitoring.
- Temperature and humidity display.
- Irrigation zone management.
- Manual control.
- Automatic mode configuration.
- Crop profile management.
- Weather information.
- Irrigation schedules.
- Event history and decision explanations.
- System alerts.

The interface will communicate with the embedded controller through a wireless communication layer.

## 4. System Architecture

The proposed architecture is divided into five main layers.

| Layer | Main responsibility |
|---|---|
| Sensor Layer | Collect soil, environmental, water-level, and light measurements. |
| Embedded Control Layer | Process sensor data and execute local control and safety rules. |
| Decision Layer | Evaluate crop requirements, soil conditions, schedules, and weather information. |
| Communication Layer | Exchange data between the ESP32 and the remote interface. |
| User Interface Layer | Display system information and provide configuration and control features. |

### 4.1. Embedded Controller

The ESP32 is the proposed main controller because it provides integrated Wi-Fi connectivity and is suitable for IoT applications.

It will handle:

- Sensor acquisition.
- Local decision processing.
- Irrigation valve control.
- Borehole pump control requests.
- Tank-level monitoring.
- Safety checks.
- LCD communication.
- Data exchange with the remote interface.

The system should retain its essential local functions if the Internet connection is lost.

### 4.2. Irrigation Zones

The initial physical prototype will include:

- Zone 1: independent soil moisture monitoring and irrigation control.
- Zone 2: independent soil moisture monitoring and irrigation control.

Each zone will use a normally closed 12 V solenoid valve, subject to final compatibility checks.

The software architecture will not be limited to two zones.

### 4.3. Water Supply Architecture

The proposed water supply consists of:

1. An existing borehole and 220 V AC pump.
2. A storage tank.
3. Two independently controlled irrigation lines.
4. A water-level monitoring system.

The existing borehole pump will be controlled indirectly through a suitably rated motor contactor and an isolated control interface.

The actual water pressure and flow available from the tank must be tested before finalizing the hydraulic design. If gravity-fed distribution is insufficient, an additional distribution pump may be required.

## 5. Planned Hardware

The following components represent the current proposed hardware configuration. Final selections will depend on electrical compatibility, availability, and testing.

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 development board | 1 | Main embedded controller |
| Capacitive soil moisture sensor | 2 | Soil monitoring for two zones |
| DHT22 | 1 | Temperature and humidity |
| JSN-SR04T waterproof ultrasonic sensor | 1 | Continuous tank-level measurement |
| Float switch | 2 | Low- and high-level safety detection |
| LDR and resistors | 1 set | Day/night detection |
| 12 V normally closed solenoid valve | 2 | Independent irrigation control |
| Motor contactor | 1 | Indirect borehole pump control |
| Isolated control interface | 1 | Electrical separation for pump control |
| Protective enclosure | 1 | Electronics protection |
| Wiring and connectors | As needed | Electrical connections |
| Hydraulic filter and accessories | As needed | Water distribution |

### 5.1. Existing Equipment

The following equipment is already available and intended for reuse where compatible:

- Arduino Uno.
- Breadboard.
- Relay module.
- LCD display with I²C adapter.
- 5 V and 12 V power supplies.
- Water tank.
- Existing 220 V AC borehole pump and its control box.
- Pipes and hydraulic fittings.
- Additional electronic components.

The Arduino Uno is available for development and testing, but the ESP32 is the intended main controller for the final prototype.

## 6. Software Architecture

The software will be developed using a modular approach to separate hardware management, irrigation logic, communication, and user interaction.

Proposed embedded software modules:

- `SensorManager` — sensor acquisition and validation.
- `SoilMoistureManager` — soil moisture processing and calibration.
- `EnvironmentManager` — temperature and humidity monitoring.
- `TankManager` — tank-level measurement and filling logic.
- `LightManager` — day/night detection.
- `ZoneManager` — independent irrigation zone management.
- `PumpManager` — borehole pump control requests.
- `CropProfileManager` — crop data and growth-stage parameters.
- `WeatherManager` — weather data integration.
- `IrrigationDecisionEngine` — irrigation recommendations and decisions.
- `SafetyManager` — safety rules and fault handling.
- `DisplayManager` — local LCD interface.
- `CommunicationManager` — communication with the web/mobile interface.
- `EventLogger` — system events and decision history.

The exact implementation and communication protocol will be defined during development.

## 7. Safety and Reliability

Safety is a fundamental design requirement.

The following principles will guide the implementation:

- The ESP32 must never be directly connected to 220 V AC.
- The borehole pump must be controlled through an appropriately rated contactor and isolated interface.
- Existing motor protections must be retained and checked.
- Proper earthing and electrical protection must be maintained.
- Electrical enclosures must be suitable for the installation environment.
- The irrigation valves should default to the closed position when control power is lost.
- The high-level float switch must provide independent overflow protection.
- Low-water conditions must prevent unsafe pump operation.
- Sensor faults must be detected where possible.
- Loss of Internet connectivity must not disable essential local safety rules.
- Manual control must not bypass critical safety protections.

**Electrical safety note:** The 220 V AC pump circuit and its protection devices must be installed or modified by a qualified electrician. The final contactor, protection, and wiring specifications must be selected according to the actual motor characteristics, including starting current.

## 8. Development Roadmap

The project will be developed incrementally.

| Phase | Planned work |
|---|---|
| 1. System Design | Finalize architecture, requirements, and component selection. |
| 2. Hardware Preparation | Acquire missing components and prepare the prototype. |
| 3. Sensor Integration | Connect and calibrate sensors. |
| 4. Basic Irrigation Control | Implement independent control of the two irrigation zones. |
| 5. Tank Management | Implement water-level measurement and automatic filling logic. |
| 6. Embedded Safety | Integrate protection rules and fault handling. |
| 7. Local Interface | Implement LCD monitoring. |
| 8. Wireless Communication | Establish ESP32 communication with the remote interface. |
| 9. Web/Mobile Interface | Develop monitoring and control features. |
| 10. Crop Profiles | Implement crop-specific parameters and growth stages. |
| 11. Weather Integration | Integrate weather data and location configuration. |
| 12. Decision Engine | Combine soil, crop, and weather data for irrigation decisions. |
| 13. System Testing | Perform functional, reliability, and field tests. |
| 14. Documentation | Publish test results, diagrams, photos, and demonstration videos. |

## 9. Testing and Validation

The system will require several stages of testing before being considered operational.

Planned tests include:

- Soil moisture sensor calibration.
- Temperature and humidity measurement validation.
- Tank-level measurement calibration.
- Float-switch safety testing.
- Independent irrigation zone testing.
- Pump control and electrical safety verification.
- Automatic filling and overflow prevention tests.
- Day/night operating rule verification.
- Network interruption and reconnection tests.
- Weather-data availability and failure handling.
- Irrigation decision validation under different scenarios.
- Field testing under real agricultural conditions.

Measured results and observed limitations will be documented as development progresses.

## 10. Repository Structure

The repository is organized to separate hardware documentation, embedded software, interface development, testing, and project documentation.

```text
smart-irrigation-system/
│
├── docs/
│   ├── architecture/
│   ├── diagrams/
│   ├── hardware/
│   ├── software/
│   └── testing/
│
├── firmware/
│   ├── include/
│   ├── src/
│   └── platformio.ini
│
├── hardware/
│   ├── schematics/
│   ├── wiring/
│   ├── components/
│   └── enclosure/
│
├── software/
│   ├── web-app/
│   ├── mobile/
│   └── shared/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── field/
│
├── media/
│   ├── photos/
│   ├── diagrams/
│   └── videos/
│
├── .gitignore
├── LICENSE
└── README.md
```

Some directories and files are initial project placeholders and will be populated as implementation progresses.

## 11. Expected Outcomes

At completion, the project is expected to demonstrate:

- An operational two-zone smart irrigation prototype.
- Automated tank-level monitoring and filling.
- Independent irrigation control.
- Embedded control with local safety mechanisms.
- Remote monitoring and configuration.
- Crop-specific irrigation management.
- Weather-aware irrigation recommendations.
- Documented hardware and software architecture.
- Experimental results from real-world testing.

The project is intended to demonstrate practical skills in:

- Embedded systems engineering.
- Electronics and sensor integration.
- IoT communication.
- Automation and control systems.
- Software architecture.
- Environmental monitoring.
- Applied agricultural technology.

## 12. References

- [Espressif — Arduino ESP32 Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [Espressif — ESP32 Wi-Fi API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html)
- [Open-Meteo — Weather API](https://open-meteo.com/)

---

**Project:** Smart Irrigation System  
**Category:** Embedded Systems · IoT · Smart Agriculture · Automation  
**Main Controller:** ESP32  
**Initial Prototype:** Two independent irrigation zones  
**Development Status:** Design and preparation phase
