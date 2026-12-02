`
# Team Number - 10: Activity & Architecture Overview

## Activity 1: Functions Analysis

| # | Functions from User Perspective | Functions from Designer Perspective |
| :---: | :--- | :--- |
| 1 | Place the object on the rotating platform. | Design a stable rotating platform. |
| 2 | Start the scanning process. | Develop the system initialization and control mechanism. |
| 3 | Rotate the object through 360°. | Design the platform rotation mechanism using a stepper motor. |
| 4 | Move the camera vertically. | Design the lead screw and linear guide rail assembly. |
| 5 | Adjust the camera angle. | Integrate a servo motor for camera tilt adjustment. |
| 6 | Capture images of the object. | Select and mount a suitable camera module. |
| 7 | Capture images at different heights. | Coordinate vertical camera movement with image acquisition. |
| 8 | Capture images from different directions. | Program the required angular positions of the rotating platform. |
| 9 | Obtain clear images. | Provide suitable camera settings and LED illumination. |
| 10 | Check image quality. | Develop image-quality checking using OpenCV. |
| 11 | Store the captured images. | Develop an image storage and file management system. |
| 12 | Check whether all object surfaces are covered. | Develop a viewpoint coverage checking mechanism. |
| 13 | Process the captured images. | Implement image processing and feature matching. |
| 14 | Generate a 3D model. | Integrate photogrammetry reconstruction software. |
| 15 | Improve the quality of the 3D model. | Refine and optimize the reconstructed mesh. |
| 16 | View the generated 3D model. | Develop an interactive 3D visualization interface. |
| 17 | Inspect the Digital Twin. | Provide model rotation, zooming and viewing functions. |
| 18 | Stop the scanning process safely. | Integrate limit switches and an emergency stop mechanism. |

---

## Activity 2: Need Identification and Design Requirements

| # | Need / Requirement | Design Requirement |
| :---: | :--- | :--- |
| 1 | Automatic scanning | The system should automate image acquisition. |
| 2 | Complete object coverage | The platform should support 360° rotation. |
| 3 | Vertical camera movement | The camera should move along a linear guide rail. |
| 4 | Controlled camera tilt | A servo motor should adjust the camera angle. |
| 5 | Stable object positioning | The rotating platform should hold the object securely. |
| 6 | Clear image acquisition | The camera and lighting should provide suitable image quality. |
| 7 | Motor coordination | The ESP32 should control both stepper motors and the servo motor. |
| 8 | Safe operation | Limit switches and an emergency stop should be provided. |
| 9 | Image processing | Captured images should be processed using suitable software. |
| 10 | 3D reconstruction | The system should generate a 3D model from multiple images. |
| 11 | Digital visualization | The reconstructed model should be viewable interactively. |
| 12 | Compact construction | The mechanical assembly should use an organized and stable structure. |

---

## Activity 3: Morphological Chart

| Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | Power Supply | 12V DC Adapter | Battery | Rechargeable Battery | USB Power |
| 2 | Main Controller | ESP32-WROOM | Arduino Mega | Arduino Uno | Raspberry Pi |
| 3 | Platform Rotation | Stepper Motor | DC Motor | Servo Motor | Manual Rotation |
| 4 | Vertical Camera Movement | Lead Screw | Belt Drive | Rack and Pinion | Manual Sliding |
| 5 | Camera Tilt Adjustment | SG90 Servo | MG996R Servo | Manual Adjustment | Fixed Camera |
| 6 | Motor Driver | A4988 Driver | DRV8825 Driver | TB6600 Driver | Integrated Driver |
| 7 | Image Acquisition | 3MP Camera Module | USB Webcam | DSLR Camera | Action Camera |
| 8 | Lighting | LED Strip | LED Ring Light | LED Panel | Natural Lighting |
| 9 | Object Support | Circular Platform | Acrylic Platform | Wooden Platform | Metal Platform |
| 10 | Camera Guidance | Linear Guide Rail | Smooth Rod | Aluminium Profile | Sliding Track |
| 11 | Image Processing | OpenCV | MATLAB | Python Image Processing | ImageJ |
| 12 | 3D Reconstruction | COLMAP | Meshroom | RealityCapture | 3DF Zephyr |
| 13 | 3D Model Editing | Blender | MeshLab | Autodesk Meshmixer | CloudCompare |
| 14 | Digital Twin Display | Three.js | Unity | Unreal Engine | WebGL |
| 15 | System Programming | Arduino IDE | PlatformIO | ESP-IDF | Python |

---

## System Architecture: Automated Photogrammetry and Digital Twin System

```mermaid
flowchart TD
    A([Start]) --> B[Power ON the System]
    B --> C[Initialize ESP32 Controller]
    C --> D[Initialize Camera, Motors and Servo]
    D --> E[Place Object on Rotating Platform]
    E --> F[Set Scanning Parameters]

    F --> G[Rotate Platform using Stepper Motor]
    G --> H[Move Camera Vertically using Lead Screw]
    H --> I[Adjust Camera Tilt using Servo]
    I --> J[Capture Images]

    J --> K[Store Images and Position Data]
    K --> L[Check Image Quality and Coverage]

    L --> M{Are Images Clear and Coverage Sufficient?}
    M -- No --> N[Adjust Camera Position or Lighting]
    N --> J

    M -- Yes --> O[Process Images using OpenCV]
    O --> P[Feature Extraction and Matching]
    P --> Q[3D Reconstruction using COLMAP or Meshroom]
    Q --> R[Generate 3D Model]
    R --> S[Refine Model using Blender]
    S --> T[Create Interactive Digital Twin]
    T --> U[Display Model using Three.js]
    U --> V([End])
```

---

## System Architecture Description

| Stage | System Operation | Components / Software Used |
| :---: | :--- | :--- |
| 1 | System initialization | ESP32 |
| 2 | Object positioning | Rotating platform |
| 3 | Horizontal scanning | Stepper motor and motor driver |
| 4 | Vertical camera movement | Stepper motor, lead screw and linear guide rail |
| 5 | Camera tilt adjustment | SG90 servo motor |
| 6 | Image acquisition | Camera module and LED lighting |
| 7 | Image quality checking | Python and OpenCV |
| 8 | Image processing | OpenCV |
| 9 | 3D reconstruction | COLMAP / Meshroom |
| 10 | Model refinement | Blender |
| 11 | Digital Twin visualization | Three.js |

---

## Expected Outcome

The proposed system aims to automate the process of capturing images of physical objects from multiple viewpoints. The captured images will be processed using photogrammetry techniques to generate a 3D model. The final model will be refined and displayed as an interactive Digital Twin.

---

**Team Number:** 10  
**Project Title:** Automated Photogrammetry and Digital Twin System
`