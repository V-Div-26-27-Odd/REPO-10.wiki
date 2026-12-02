`
# 2. List of Components Required

The following components are required for the development of the **SMARTSCAN – Automated Photogrammetry and Digital Twin System**. The components are categorized into mechanical components, motors and actuators, camera and image acquisition components, electronic components and software requirements.

## 2.1 Mechanical Components

**Table 1: Mechanical Components**

| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | Base Enclosure / Chassis | 1 | Supports the complete system and houses electronic components. |
| 2 | Rotating Platform | 1 | Rotates the object through 360°. |
| 3 | Linear Guide Rail | 1–2 | Provides stable vertical camera movement. |
| 4 | Lead Screw | 1 | Moves the camera carriage vertically. |
| 5 | Lead Screw Nut | 1 | Connects the camera carriage to the lead screw. |
| 6 | Camera Carriage | 1 | Holds the camera assembly. |
| 7 | Camera Mounting Bracket | 1 | Supports the camera. |
| 8 | Servo Mounting Bracket | 1 | Holds the camera tilt servo motor. |
| 9 | Motor Mounting Brackets | As Required | Mounts the motors securely. |
| 10 | Fasteners (Nuts, Bolts and Screws) | As Required | Used for mechanical assembly. |
| 11 | Pulleys and Timing Belt | As Required | Provides rotary transmission, if used in the platform drive. |

## 2.2 Motors and Actuators

**Table 2: Motors and Actuators**

| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | Stepper Motor (NEMA 17) | 2 | One drives the vertical lead screw and the other rotates the platform. |
| 2 | Servo Motor (MG996R or Equivalent) | 1 | Adjusts the camera tilt. |
| 3 | Motor Coupler | 1 | Connects the vertical stepper motor to the lead screw. |
| 4 | Stepper Motor Driver (A4988 / TMC2208 or Equivalent) | 2 | Controls the two stepper motors. |

## 2.3 Camera and Image Acquisition Components

**Table 3: Camera and Image Acquisition Components**

| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | USB Webcam / Dashcam | 1 | Captures images of the object from multiple viewpoints. |
| 2 | Camera Mounting Holder | 1 | Secures the camera to the carriage. |
| 3 | USB Cable | 1 | Transfers captured images to the computer. |
| 4 | LED Lighting | 1 Set | Provides consistent illumination during scanning. |

## 2.4 Electronic Components and Control System

**Table 4: Electronic Components**

| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | ESP32 Development Board | 1 | Controls the stepper motors, servo motor and scanning operations. |
| 2 | Stepper Motor Driver Modules | 2 | Drives the two stepper motors. |
| 3 | 12V Power Supply | 1 | Supplies power to the motor system. |
| 4 | Voltage Regulator / Buck Converter | 1 | Provides the required voltage to electronic components. |
| 5 | Limit Switches | 2 | Detects the camera travel limits. |
| 6 | Emergency Stop Switch | 1 | Stops system operation during emergencies. |
| 7 | Connecting Wires | As Required | Provides electrical connections. |
| 8 | Breadboard / PCB | 1 | Supports circuit connections. |
| 9 | Power Switch | 1 | Controls the system power supply. |

## 2.5 Software Requirements

**Table 5: Software and Development Tools**

| Sl. No. | Software / Tool | Purpose |
| :---: | :--- | :--- |
| 1 | Onshape | Mechanical CAD design and assembly. |
| 2 | Arduino IDE | ESP32 programming and motor control. |
| 3 | Python | Automation and image-processing control. |
| 4 | OpenCV | Image capture and quality checking. |
| 5 | COLMAP / Meshroom | Photogrammetry and 3D reconstruction. |
| 6 | Blender | 3D mesh processing and editing. |
| 7 | Three.js | Interactive 3D model visualization. |
| 8 | GitHub Pages | Project documentation and web hosting. |

## 2.6 Overall Component Summary

**Table 6: Component Summary**

| Sl. No. | Category | Major Components |
| :---: | :--- | :--- |
| 1 | Mechanical | Base enclosure, rotating platform, linear guide rail, lead screw, lead screw nut, camera carriage and mounting brackets. |
| 2 | Motion Control | Two NEMA 17 stepper motors, one servo motor, one motor coupler and two motor drivers. |
| 3 | Camera System | USB webcam / dashcam, camera holder and USB cable. |
| 4 | Electronics | ESP32, power supply, voltage regulator, limit switches, emergency stop switch and connecting wires. |
| 5 | Lighting | LED lights. |
| 6 | Software | Arduino IDE, Python, OpenCV, COLMAP / Meshroom, Blender and Three.js. |
| 7 | CAD and Documentation | Onshape and GitHub Pages. |

## 2.7 Working Principle of the System

The SMARTSCAN system operates through the coordinated movement of a rotating platform and a vertically moving camera assembly. The ESP32 controls two stepper motors and one servo motor. One stepper motor drives the lead screw to move the camera carriage vertically along the linear guide rail, while the second stepper motor controls the rotation of the object platform. The servo motor adjusts the camera tilt to capture images from different elevations and orientations.

The captured images are transferred to a computer for image-quality evaluation, photogrammetric processing and 3D reconstruction. The reconstructed model is then processed and displayed as an interactive Digital Twin for visualization, inspection and dimensional measurement.

---

**Note:** The final component quantities and specifications may be modified according to the selected hardware, mechanical design and available project budget.
`