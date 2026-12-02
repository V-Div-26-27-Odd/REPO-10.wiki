`
`
# 2. List of Components Required

The following components are required for the development of **SMARTSCAN – Automated Photogrammetry and Digital Twin System**. The components are categorized into mechanical components, motors and actuators, camera and image acquisition components, electronic components, software requirements and project cost estimation.

## 2.1 Mechanical Components

**Table 1: Mechanical Components**

| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | Base Enclosure / Chassis | 1 | Supports the complete system. |
| 2 | Rotating Platform | 1 | Rotates the object through 360°. |
| 3 | Linear Guide Rail | 1–2 | Provides stable vertical camera movement. |
| 4 | Lead Screw | 1 | Moves the camera carriage vertically. |
| 5 | Lead Screw Nut | 1 | Connects the camera carriage to the lead screw. |
| 6 | Camera Carriage | 1 | Holds the camera assembly. |
| 7 | Camera Mounting Bracket | 1 | Supports the camera. |
| 8 | Servo Mounting Bracket | 1 | Holds the camera tilt servo motor. |
| 9 | Motor Mounting Brackets | As Required | Mounts the motors securely. |
| 10 | Fasteners (Nuts, Bolts and Screws) | As Required | Used for mechanical assembly. |
| 11 | Pulleys and Timing Belt | As Required | Used if required for the platform drive mechanism. |

## 2.2 Motors and Actuators

**Table 2: Motors and Actuators**

| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | NEMA 17 Stepper Motor | 2 | One drives the vertical lead screw and the other rotates the platform. |
| 2 | SG90 Servo Motor | 1 | Adjusts the camera tilt. |
| 3 | Motor Coupler | 1 | Connects the vertical stepper motor to the lead screw. |
| 4 | A4988 Stepper Motor Driver | 2 | Controls the two stepper motors. |

## 2.3 Camera and Image Acquisition Components

**Table 3: Camera and Image Acquisition Components**

| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | 3MP Camera Module | 1 | Captures images of the object from multiple viewpoints. |
| 2 | Camera Mounting Holder | 1 | Secures the camera to the carriage. |
| 3 | Camera Connecting Cable | 1 | Connects the camera to its compatible processing system. |
| 4 | LED Strip (½ metre) | 1 | Provides illumination during image capture. |

## 2.4 Electronic Components and Control System

**Table 4: Electronic Components**

| Sl. No. | Component | Quantity | Purpose |
| :---: | :--- | :---: | :--- |
| 1 | ESP32-WROOM Development Board | 1 | Controls the motors and scanning operations. |
| 2 | A4988 Stepper Motor Driver Modules | 2 | Drives the two stepper motors. |
| 3 | 12V DC Adapter | 1 | Supplies power to the system. |
| 4 | Voltage Regulator / Buck Converter | 1 | Provides suitable voltage to electronic components where required. |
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

## 2.6 Bill of Material (BOM) – Cost Estimation

The following table provides the approximate component cost estimation for the SMARTSCAN project.

**Table 6: Bill of Material (BOM)**

| Sl. No. | Components and Specifications | Quantity | Approx. Price (₹) | Estimated Total (₹) |
| :---: | :--- | :---: | :---: | :---: |
| 1 | ESP32-WROOM – Wi-Fi and Bluetooth microcontroller | 1 | 487 | 500 |
| 2 | A4988 Stepper Motor Driver – Stepper motor control module | 2 | 158 | 170 |
| 3 | NEMA 17 Stepper Motor – 2-phase stepper motor | 2 | 1,438 | 1,500 |
| 4 | 3MP Camera – Image capturing module | 1 | 1,888 | 2,000 |
| 5 | LED Strip – ½ metre, lighting indicator | 1 | 145 | 145 |
| 6 | 12V DC Adapter – Power supply | 1 | 243 | 250 |
| 7 | SG90 Servo Motor – 9g micro servo motor | 1 | 150 (est.) | 150 |
| | **GRAND TOTAL** | | | **₹4,715** |

## 2.7 Overall Component Summary

**Table 7: Component Summary**

| Sl. No. | Category | Major Components |
| :---: | :--- | :--- |
| 1 | Mechanical | Base enclosure, rotating platform, linear guide rail, lead screw, lead screw nut, camera carriage and mounting brackets. |
| 2 | Motion Control | Two NEMA 17 stepper motors, one SG90 servo motor, two A4988 drivers and motor coupler. |
| 3 | Camera System | 3MP camera module, camera holder and connecting cable. |
| 4 | Electronics | ESP32-WROOM, 12V DC adapter, voltage regulator, limit switches, emergency stop switch and connecting wires. |
| 5 | Lighting | ½ metre LED strip. |
| 6 | Software | Arduino IDE, Python, OpenCV, COLMAP / Meshroom, Blender and Three.js. |
| 7 | CAD and Documentation | Onshape and GitHub Pages. |

## 2.8 Working Principle of the System

The system operates through the coordinated movement of a rotating platform and a vertically moving camera assembly. The ESP32-WROOM controls two stepper motors and one servo motor. One NEMA 17 stepper motor drives the lead screw to move the camera carriage vertically along the linear guide rail, while the second stepper motor rotates the object platform through 360°. The SG90 servo motor adjusts the camera tilt to capture images from different elevations and orientations.

The camera captures images of the object from multiple viewpoints, while the LED strip provides illumination. The captured images are transferred to a compatible processing system for image-quality evaluation, photogrammetric processing and 3D reconstruction. The resulting 3D model is processed and displayed as an interactive Digital Twin for visualization and inspection.

## 2.9 Estimated Project Cost

The estimated cost of the major electronic and motion-control components is **₹4,715**.

**Note:** This estimate is based on the listed BOM components. Mechanical fabrication, fasteners, additional wiring, voltage regulation and other miscellaneous expenses may add to the final project cost. Prices are approximate and may vary depending on the supplier.
`