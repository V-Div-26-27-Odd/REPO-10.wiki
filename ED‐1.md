`
# Team Number-10: Automated Photogrammetry and Digital Twin System

> **Project Overview:** An automated photogrammetry system designed to capture images of physical objects from multiple viewpoints and generate 3D models. The system uses a 360° rotating platform, a vertically moving camera assembly controlled by a lead screw mechanism, and a servo motor for camera tilt adjustment. The captured images are processed to create an interactive Digital Twin of the object.

---

## Technical Specifications

| Feature | Details |
| :--- | :--- |
| Project Type | Automated Photogrammetry and Digital Twin System |
| Controller | ESP32-WROOM Wi-Fi and Bluetooth microcontroller |
| Object Rotation | 360° rotating platform |
| Vertical Camera Movement | Lead screw mechanism with linear guide rail |
| Vertical Motion Control | NEMA 17 stepper motor |
| Platform Rotation Control | NEMA 17 stepper motor |
| Camera Tilt Adjustment | SG90 servo motor |
| Motor Drivers | A4988 stepper motor driver modules |
| Camera | 3MP camera module |
| Lighting | LED strip illumination |
| Power Supply | 12V DC adapter (proposed) |
| Image Processing | Python and OpenCV |
| 3D Reconstruction | COLMAP / Meshroom |
| 3D Model Editing | Blender |
| Digital Twin Visualization | Three.js |
| CAD Design | Onshape |
| Documentation | GitHub Pages |

---

## Functional Requirements Matrix

| Objective | Function | Constraint |
| :--- | :--- | :--- |
| Object scanning | Capture images of the object | Camera resolution and image quality |
| Complete object coverage | Rotate the platform through 360° | Rotation accuracy and stability |
| Vertical camera movement | Move the camera along the linear guide rail | Lead screw travel range |
| Camera positioning | Adjust camera height | Mechanical alignment |
| Camera angle adjustment | Control camera tilt using servo motor | Servo angular range |
| Image acquisition | Capture images from multiple viewpoints | Camera compatibility |
| Consistent illumination | Illuminate the object using LED strips | Lighting intensity and reflections |
| Automated operation | Control motors using ESP32 | Controller pin availability |
| Motor control | Drive two stepper motors using A4988 drivers | Motor current and driver ratings |
| Image quality checking | Evaluate captured images using OpenCV | Image clarity and lighting conditions |
| Image storage | Save captured images for reconstruction | Available storage capacity |
| Image matching | Identify common features between images | Image overlap and texture |
| 3D reconstruction | Generate a 3D model from captured images | Image quality and processing time |
| Model refinement | Edit and optimize the reconstructed mesh | Mesh quality and computer resources |
| Digital Twin creation | Display the reconstructed 3D model | Model compatibility |
| System safety | Stop movement when required | Emergency stop and travel limits |

---

## Design Objectives and Constraints

| Design Objective | Description | Design Constraint |
| :--- | :--- | :--- |
| Automation | Reduce manual effort during image capture | Requires proper motor coordination |
| 360° scanning | Capture the object from all horizontal directions | Platform must rotate smoothly |
| Vertical scanning | Capture images at different heights | Limited by guide rail length |
| Camera flexibility | Adjust the camera tilt for different viewpoints | Limited by servo movement range |
| Image quality | Obtain clear images for reconstruction | Depends on camera resolution and lighting |
| Mechanical stability | Maintain stable camera and platform movement | Requires rigid mechanical construction |
| Cost effectiveness | Develop the system using affordable components | Limited by project budget |
| Easy operation | Provide a simple scanning process | Requires reliable control software |
| 3D visualization | Generate an interactive Digital Twin | Depends on reconstruction quality |

---

## System Functions

| Sl. No. | Function | Description |
| :---: | :--- | :--- |
| 1 | Object Placement | Place the object securely on the rotating platform. |
| 2 | System Initialization | Initialize the ESP32, motors, camera and scanning parameters. |
| 3 | Platform Rotation | Rotate the object through selected angular positions. |
| 4 | Camera Movement | Move the camera vertically using the lead screw mechanism. |
| 5 | Camera Tilt | Adjust the camera angle using the SG90 servo motor. |
| 6 | Image Capture | Capture images from different heights and orientations. |
| 7 | Image Evaluation | Check image clarity and viewpoint coverage. |
| 8 | Image Processing | Process and match captured images. |
| 9 | 3D Reconstruction | Generate a 3D model using photogrammetry software. |
| 10 | Digital Twin Display | Visualize the reconstructed model interactively. |

---

## Frequently Asked Questions (FAQ)

<details>
<summary>1. What is the system?</summary>

It is an automated photogrammetry system that captures images of physical objects and generates 3D digital models.

</details>

<details>
<summary>2. What is the main purpose of this project?</summary>

The main purpose is to automate image acquisition and reduce the manual effort involved in photogrammetry and 3D reconstruction.

</details>

<details>
<summary>3. How does the system work?</summary>

The object rotates on a platform while the camera moves vertically along a guide rail. The camera tilt is adjusted using a servo motor. Images are captured and processed to generate a 3D model.

</details>

<details>
<summary>4. Why is a rotating platform used?</summary>

The rotating platform allows images of the object to be captured from different horizontal angles.

</details>

<details>
<summary>5. Why is vertical camera movement required?</summary>

Vertical movement allows the camera to capture images at different heights and improves object coverage.

</details>

<details>
<summary>6. How is the camera moved vertically?</summary>

A stepper motor rotates a lead screw, which moves the camera carriage along a linear guide rail.

</details>

<details>
<summary>7. Why is a servo motor used?</summary>

The servo motor adjusts the camera tilt to capture images from different viewing angles.

</details>

<details>
<summary>8. Why are two stepper motors used?</summary>

One stepper motor controls the vertical lead screw mechanism, while the other controls the rotating platform.

</details>

<details>
<summary>9. Why is ESP32 selected?</summary>

ESP32 is used as the main controller because it provides programmable GPIO pins and Wi-Fi and Bluetooth connectivity.

</details>

<details>
<summary>10. What is the purpose of the A4988 driver?</summary>

The A4988 driver controls the movement of the stepper motors by providing the required motor-driving signals.

</details>

<details>
<summary>11. Which camera is used?</summary>

A 3MP camera module is included in the proposed Bill of Materials for image acquisition.

</details>

<details>
<summary>12. Why is LED lighting used?</summary>

LED lighting provides illumination to improve image visibility and maintain consistent lighting during scanning.

</details>

<details>
<summary>13. How are images captured?</summary>

The camera captures images at selected platform angles and camera heights during the scanning process.

</details>

<details>
<summary>14. How is image quality checked?</summary>

OpenCV can be used to evaluate image clarity, brightness and other image-quality conditions.

</details>

<details>
<summary>15. What is photogrammetry?</summary>

Photogrammetry is a technique used to create 3D models by analyzing overlapping photographs of an object.

</details>

<details>
<summary>16. Which software is used for 3D reconstruction?</summary>

COLMAP or Meshroom can be used to process captured images and generate 3D reconstructions.

</details>

<details>
<summary>17. What is a Digital Twin?</summary>

A Digital Twin is a digital representation of a physical object that can be viewed and inspected in a virtual environment.

</details>

<details>
<summary>18. Why is Blender used?</summary>

Blender can be used to edit, refine and optimize the reconstructed 3D model.

</details>

<details>
<summary>19. How is the final 3D model displayed?</summary>

Three.js can be used to display the reconstructed model as an interactive 3D object on a web page.

</details>

<details>
<summary>20. What factors affect reconstruction accuracy?</summary>

Camera resolution, image overlap, lighting, object texture, camera positioning and image quality can affect reconstruction accuracy.

</details>

<details>
<summary>21. Can the system scan different types of objects?</summary>

The system is intended to scan suitable physical objects that fit on the rotating platform. Scanning performance depends on object size, shape, surface texture and lighting.

</details>

<details>
<summary>22. What is the estimated component cost?</summary>

The estimated cost of the major electronic and motion-control components listed in the current BOM is ₹4,715. Additional mechanical and miscellaneous expenses may apply.

</details>

---

## Project Cost Estimation

| Sl. No. | Component | Quantity | Estimated Cost (₹) |
| :---: | :--- | :---: | :---: |
| 1 | ESP32-WROOM | 1 | 500 |
| 2 | A4988 Stepper Motor Drivers | 2 | 170 |
| 3 | NEMA 17 Stepper Motors | 2 | 1,500 |
| 4 | 3MP Camera | 1 | 2,000 |
| 5 | LED Strip (½ metre) | 1 | 145 |
| 6 | 12V DC Adapter | 1 | 250 |
| 7 | SG90 Servo Motor | 1 | 150 |
| | **GRAND TOTAL** | | **₹4,715** |

---

## Expected Project Outcome

The system aims to provide an automated scanning platform that captures images from multiple viewpoints and converts them into a 3D digital representation. The final Digital Twin can be visualized and inspected interactively, demonstrating the integration of mechanical design, embedded systems, image processing and 3D reconstruction.

---

**Team Number:** 10  
**Project Title:** Automated Photogrammetry and Digital Twin System
`