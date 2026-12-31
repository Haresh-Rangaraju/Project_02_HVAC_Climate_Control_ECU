# System Architecture — HVAC Climate Control ECU

## 1. Overview

The HVAC Climate Control ECU is a bench-scale automotive embedded system designed to demonstrate automatic temperature regulation using physical heating, cooling and airflow mechanisms.

The system uses an STM32 microcontroller to monitor cabin temperature, receive a user-selected temperature setpoint, make control decisions and operate the corresponding actuators through driver circuits.

The architecture is modular and designed to support future CAN integration in Projects 3 and 4.

## 2. System Objectives

- Measure the temperature inside an insulated demonstration cabin.
- Allow the user to select a desired temperature using a physical interface.
- Display the measured temperature and selected setpoint.
- Automatically control heating and cooling based on temperature feedback.
- Provide controlled airflow inside the demonstration cabin.
- Maintain separation between sensing, control, driver and actuator subsystems.
- Allow future integration with CAN-based communication.

## 3. Overall System Architecture

```mermaid
flowchart TD
    A[Temperature Sensor] --> C[STM32 HVAC ECU]
    B[Physical Setpoint Input] --> C
    C --> D[Temperature Display]
    C --> E[Heater Driver]
    C --> F[Cooling Driver]
    C --> G[Blower Driver]
    E --> H[Heating Actuator]
    F --> I[Cooling Actuator]
    G --> J[Airflow Blower]
    H --> K[Demonstration Cabin]
    I --> K
    J --> K
    K --> A
    L[Power Supply and Protection] --> C
    L --> E
    L --> F
    L --> G
    M[Future CAN Interface] -. Future integration .-> C
```

## 4. Major Subsystems

### 4.1 Temperature Sensing Subsystem

- Measures the actual temperature inside the demonstration cabin.
- Supplies temperature information to the STM32 controller.
- Provides the feedback required for automatic temperature regulation.

### 4.2 User Interface Subsystem

- Provides physical temperature setpoint selection.
- Allows the user to specify the desired cabin temperature.
- Includes a separate display for temperature indication.

### 4.3 Embedded Controller Subsystem

- Uses an STM32 microcontroller as the central HVAC controller.
- Acquires temperature sensor information.
- Processes the selected temperature setpoint.
- Compares actual temperature against the desired temperature.
- Determines whether heating, cooling or idle operation is required.
- Controls the corresponding actuator driver circuits.
- Handles abnormal operating conditions.

### 4.4 Driver Subsystem

- Interfaces the microcontroller with the physical actuators.
- Provides the required electrical switching or control.
- Prevents high-current actuator loads from being driven directly by microcontroller GPIO pins.

### 4.5 Actuator Subsystem

The actuator subsystem consists of:

- Heating actuator.
- Cooling actuator.
- Airflow blower.

These actuators physically influence the temperature and airflow inside the demonstration cabin.

### 4.6 Power Distribution and Protection

- Supplies the embedded controller and actuator subsystems.
- Provides appropriate power distribution and protection.
- Keeps actuator power requirements separate from the microcontroller's direct GPIO capabilities.

Exact voltage, current, protection ratings and wiring specifications will be determined during detailed hardware design.

## 5. Automatic Temperature Control

The system uses closed-loop feedback control.

1. The temperature sensor measures the actual cabin temperature.
2. The STM32 receives the measured temperature.
3. The controller compares it with the user-selected setpoint.
4. The controller determines the required operating condition.
5. The appropriate actuator driver is activated.
6. The actuator changes the cabin temperature or airflow.
7. The sensor measures the updated temperature.
8. The process continues automatically.

The operating conditions include:

- **Heating:** Activated when the cabin temperature is below the required setpoint.
- **Cooling:** Activated when the cabin temperature is above the required setpoint.
- **Idle:** Heating and cooling are inactive when the temperature is within the defined control range.
- **Fault:** Actuator operation is disabled or placed in a safe condition when a relevant fault is detected.

A suitable control deadband or hysteresis will be implemented to prevent unnecessary rapid switching. Heating and cooling will not operate simultaneously during normal operation.

## 6. Firmware Architecture

The firmware will follow a modular structure with responsibilities separated logically.

Proposed modules:

- Temperature sensing
- User interface
- HVAC control logic
- Heating control
- Cooling control
- Blower control
- System monitoring and fault handling

The final source-file organization will be established during firmware development.

## 7. Physical Construction

The system will be constructed as a portable, insulated demonstration unit.

The physical arrangement will accommodate:

- An insulated demonstration cabin.
- Temperature sensing inside the cabin.
- Physical heating and cooling arrangements.
- Airflow generation and circulation.
- An accessible electronic control section.
- A separate power distribution and protection arrangement.

The physical construction must provide suitable separation between electronic components and thermal or moisture-related risks.

Detailed dimensions, mechanical design and component placement will be determined during hardware design.

## 8. Safety Considerations

- High-current actuators must use suitable driver circuits.
- Heating arrangements must include appropriate independent thermal protection.
- Power distribution must include suitable electrical protection.
- Hot surfaces must be guarded against accidental contact.
- Cooling arrangements must account for heat dissipation and possible condensation.
- Wiring and connectors must be properly secured.
- Sensor faults must be detected and handled safely.
- Firmware must not be the only protection against hazardous heater conditions.

## 9. Future Expansion

The architecture will accommodate future CAN integration.

CAN communication is not part of Project 2 implementation. It is reserved for the subsequent project involving communication between the Instrument Cluster ECU and HVAC Climate Control ECU.

The HVAC control logic should remain independent of the source of the setpoint so that future communication-based setpoint input can be integrated without redesigning the complete control system.

## 10. Project Scope and Limitations

This project is a bench-scale educational and engineering demonstration.

It does not aim to implement:

- A production-ready vehicle HVAC system.
- A complete automotive refrigerant circuit.
- Production automotive certification or qualification.
- Advanced multi-zone climate control.
- AUTOSAR implementation.
- CAN communication in Project 2.

## 11. Stage 2 Approval

**Stage:** Technical Scope and System Architecture

**Status:** Approved

The physical construction, automatic feedback control, user interface, modular subsystem architecture and provision for future CAN integration have been approved.

**Next stage:** Detailed hardware design and component selection.
