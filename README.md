# Writing Machine (Hardware Prototype)

![Status](https://img.shields.io/badge/Status-Hardware%20Prototype-orange)
![Platform](https://img.shields.io/badge/Platform-Arduino%20Uno-00979D?logo=arduino&logoColor=white)
![Domain](https://img.shields.io/badge/Domain-Embedded%20Systems%20%7C%20Mechatronics-6F42C1)
![Milestone](https://img.shields.io/badge/Built-Diploma%201st%20Year-blue)

> Mechanical assembly and electromechanical hardware prototype for an automated 2-axis CNC pen plotter built around the Arduino Uno microcontroller.

![Prototype Build](Hardware_Module.png)

## Project Overview & Scope
This repository documents an early foundational Diploma (1st-year) hardware build designed to automate 2D writing and vector drawing using X-Y linear motion and a Z-axis pen-lift actuator.

- **Completed:** Hand-fabricated two-tier plywood gantry, X and Y leadscrew carriage assembly, motor mounting, Z-axis pen-clamp mechanism, and baseline electronics wiring.
- **Pending / Unfinished:** Final microcontroller firmware flashing, steps-per-mm calibration, and end-to-end G-code streaming.
- **Purpose:** Preserved as an early hands-on electromechanical prototyping milestone prior to building full-stack embedded, DSP, and ML systems.

## Mechanical & Hardware Build
- **Chassis & Gantry:** Laminated plywood frame featuring a two-tier layout—lower X-Y linear motion base and an elevated top deck isolating the control electronics.
- **Linear Actuation:** Threaded-rod leadscrews paired with smooth guide rods driving the sliding X and Y carriages.
- **Z-Axis Pen Mechanism:** Carriage-mounted servo motor coupled to a pen clamp holding a ballpoint pen perpendicular to the writing surface.
- **Control & Power:** Arduino Uno with a stacked expansion/driver shield powered via USB (logic) and an external battery pack (actuators).

## System Architecture

    [ PC (Inkscape + G-Code Sender) ]
                   │ USB Serial
                   ▼
          [ Arduino Uno R3 ]
            ├──► [ X-Axis Driver ] ──► X-Axis Leadscrew Motor (Horizontal Motion)
            ├──► [ Y-Axis Driver ] ──► Y-Axis Leadscrew Motor (Vertical Motion)
            └──► [ PWM Signal ]    ──► Z-Axis Servo Motor     (Pen Up / Down)

## Bill of Materials (BOM)

| Component | Qty | Function / Role |
| :--- | :---: | :--- |
| **Arduino Uno R3** | 1 | Main microcontroller interfacing with PC via USB |
| **Arduino Motor / Expansion Shield** | 1 | Stacked power distribution and actuator interface |
| **X & Y Axis Motors** | 2 | Drives the X and Y leadscrews for 2D carriage positioning |
| **Z-Axis Servo Motor** | 1 | Raises and lowers the ballpoint pen clamp |
| **External Battery Pack** | 1 | Dedicated power supply for the motor/servo rails |
| **Threaded Rods, Hex Nuts & Guide Rods** | 1 set | Leadscrew linear drive and sliding axis support |
| **Laminated Plywood Frame & Pen Clamp** | 1 set | Custom structural gantry, electronics deck, and pen mount |
| **3-Pin Servo Jumper Cables** | 1 set | Signal and power routing between top deck and moving axes |

## Planned Firmware & Software Workflow
1. **Firmware:** Flash a servo-enabled **GRBL** build onto the Arduino Uno R3 via the Arduino IDE.
2. **Vector Generation:** Draft text or line art in **Inkscape** and export `.gcode` toolpaths.
3. **Execution:** Stream G-code over USB serial via **Universal G-Code Sender (UGS)** after tuning axis steps-per-mm and servo angle limits.

## Repository Structure

    Writing-Machine-Hardware/
    ├── Hardware_Module.png   # Physical prototype photo
    └── README.md             # Hardware specifications, BOM, and project documentation

## Contributors
- **Gottumukkala Sri Vaishnavi** ([@Sri-Vaishnavi-G](https://github.com/Sri-Vaishnavi-G)) — Mechanical assembly, hardware wiring, and documentation
- **Varikuppala Srividya** ([@Srividya1089](https://github.com/Srividya1089)) — Mechanical assembly, component integration, and hardware testing
