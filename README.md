# Foil Adjustment System

> Foil adjustment system of the BME Solar Boat Team (KiCad hardware project).

## About the project

The Rear Foil Adjustment System is an electronically controlled actuator system designed to adjust the angle of incidence of the boat's rear hydrofoil.

The rear foil angle directly influences the boat's longitudinal trim (pitch). As the boat's speed changes, the hydrodynamic forces acting on the foil also change. The adjustment system allows the driver to compensate for these variations and optimise the boat's trim during operation.

A compact linear actuator moves a metal pushrod parallel to the propulsion assembly. The pushrod operates the linkage connected to the rear foil, changing its angle of incidence.

The system is controlled by an STM32 microcontroller, which receives position commands via CAN bus, drives a brushed DC gearmotor through an integrated H-bridge driver, and uses encoder feedback for closed-loop position control.

### Key features

- **Microcontroller:** STM32G431CBT6 – handles motor control, position feedback and CAN communication.
- **Power supply:** 12 V auxiliary DC input, with onboard DC-DC and LDO regulators generating the required 5 V and 3.3 V supply rails.
- **Actuator / motor drive:**
  - Motor: Pololu 37D #4754, 12 V brushed DC gearmotor with integrated 70:1 gearbox.
  - Motor driver: DRV8873SPWPR integrated H-bridge.
  - PWM-based bidirectional motor control with current sensing and fault diagnostics.
- **Sensors:**
  - Integrated quadrature Hall-effect encoder for motor position feedback (4480 counts per output revolution).
  - Two normally closed (NC) limit switches for MIN/MAX position detection, homing and end-of-travel protection.
- **Communication:** CAN bus communication with the boat's central control system. Receives steering-wheel commands and transmits position and diagnostic information.
- **Connectors / interfaces:**
  - USB-C interface for data communication and firmware-related functions.
  - 5-pin SWD connector for programming and debugging.
  - CAN bus interface.
  - Motor, encoder and power connections.

## Repository structure

```
FoilAdjustmentSystem/
├── README.md
├── .gitignore
├── Actuator_controller.kicad_pro
├── Actuator_controller.kicad_sch
├── Actuator_controller.kicad_pcb
├── fp-lib-table
└── sym-lib-table
```

## Usage

- KiCad version: 10.0.8
- Open the project: `Actuator_controller.kicad_pro`
- Manufacturing files: see the [Releases](../../releases) page

## Contributors

| Name | GitHub |
|------|--------|
| Gábor Prill | [@ThePriller](https://github.com/ThePriller)|
| _Name_ | _@username_ |

## Supervisor

| Name | GitHub |
|------|--------|
| Balázs Finaczy | [@Blaseus](https://github.com/Blaseus) |

---

**BME Solar Boat Team** · [github.com/BME-SBT](https://github.com/BME-SBT)
