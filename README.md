# ASME IAM3D R.O.V.E.R. (Remote Operations Vehicle for the Excavation of Resources)

**Team Mavericks** | Netaji Subhas University of Technology (NSUT)

This repository contains the design, documentation, and source files for an extraterrestrial excavator rover designed for the **ASME EFx IAM3D Competition**. The rover is engineered to explore subsurface areas, navigate uneven sandy terrain, and retrieve partially hidden objects.

![Final Rover Model](images/FINAL_ROVER.jpeg)

## Overview

The rover features a modular four-track drive system with dynamic suspension, a multi-link articulated excavation arm, and a dedicated lifting mechanism. Built primarily using Fused Deposition Modeling (FDM) with **ABS Fusion+** filament, the design emphasizes manufacturability (DFMA), additive manufacturing (DFAM), and robust field performance.

The project is split into separate control systems for mobility and manipulation, both operated via FPV (First Person View) to simulate real remote-operation missions.

## Hardware & Mechanics

### The Base (Mobility & Suspension)
* **Configuration:** 4 independent tracked drive units with articulated flippers for obstacle traversal.
* **Motors:** 4x Johnson Geared Motors (12V DC, 100 RPM, Grade B).
* **Suspension:** Dynamic suspension-integrated tracks to prevent high-centering and maintain traction.
* **Drivers:** L298N Dual Motor Drivers for robust track control (Skid-steer configuration).

![Rover Base](images/rover_base.jpeg)

### The Excavator Arm & Lift
* **Excavation Arm:** Multi-link boom, dipper, and bucket with a rotating base.
* **Actuators:** 
  * 3x N20 Threaded DC Motors (6V, 1000 RPM, 100mm lead screw) for boom and dipper.
  * 1x N20 Threaded DC Motor (6V, 1000 RPM, 55mm lead screw) for the lift mechanism.
* **Gripper/Thumb:** TowerPro SG90 Servo motor for controlled material handling.
* **Drivers:** 3x TB6612FNG Dual Motor Drivers (Compact and efficient for N20 motors).

![Arm base](images/arm_base.jpeg)

### Electronics & FPV
* **Microcontroller:** Arduino Mega 2560 R3 (Handles PWM logic, motor mixing, and sensor input).
* **RC Control:** FlySky FS-i6X 2.4GHz Transmitter with FS-iA10B Receiver (AFHDS 2A protocol).
* **Vision System:** RunCam/Foxeer Analog FPV Camera with HGLRC Zeus 5.8GHz VTX and a 5.8GHz OTG Receiver.
* **Power:** 4S LiPo Battery (14.8V, 2200mAh 40C) connected to a PDB-XT60 (5V/12V BEC).
* **Safety:** Integrated physical Kill Switch to immediately cut power in emergencies.

![Rover Electronics](images/rover_electronics.jpeg)

## Design and Fabrication

The mechanical parts (chassis, arm linkages, tracks) were designed in SolidWorks/Fusion360 and 3D printed using **ABS Fusion+** to provide high impact resistance, thermal stability, and low warping. Key design principles included:
* **DFMA (Design for Manufacture and Assembly):** Modular sub-assemblies, standardized fasteners (M3/M4), and clevis-type pin joints for rapid disassembly.
* **DFAM (Design for Additive Manufacturing):** Grid infill (40% for chassis, 60% for bucket), support-minimization, and anisotropic strength optimization by printing parts flat.

![Model](images/ROVER_FINAL_MODEL.jpeg)

## Wiring & Power Distribution

To combat electrical noise from the DC motors interfering with receiver signals:
* **Power Distribution:** The PDB-XT60 splits power securely, ensuring the 12V rails feed the drivers and the 5V BEC powers the microcontroller and VTX.


![Wirings](images/ROVER_WIRINGS.jpeg)
![Schematic](images/ROVER_KICAD_SCHEMATIC.png)

## Software & Control Logic

The main control firmware is written in C++ for the Arduino Mega 2560 and is located in the [`src/FINAL_ROVER_CODE.ino`](src/FINAL_ROVER_CODE.ino) file. 

**Key Software Features:**
* **Dual Receiver Integration:** Parses multi-channel i-BUS data simultaneously from two separate receivers (Mobility vs. Arm control).
* **Fail-safes:** Implements signal loss detection and an emergency kill switch routine to instantly halt all motors.
* **Dead Reckoning & Calibration:** Tracks approximate arm position using speed-over-time integration, enabling a return-to-zero calibration function.
* **PWM Motor Mixing:** Maps raw RC pulse signals into smooth, constrained PWM values for the L298N and TB6612FNG drivers.

## Project Scale and Final Build

The rover was a massive collaborative team effort, designed from scratch, manufactured, and successfully tested for real-world deployment. The image below demonstrates the final scale of the completed physical prototype.


![Scale of the completed rover](images/Rover%20Testing.jpeg)

---
*Developed by Team Mavericks (ASME NSUT)*
