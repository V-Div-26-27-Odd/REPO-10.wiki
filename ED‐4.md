`# TEAM NUMBER – 10
# Automated Photogrammetry 3D Scanning System

---

# 1. Subsystem List

| SL. No. | Subsystem |
|:---:|---|
| 1 | Camera Position |
| 2 | Image Capture |
| 3 | 3D Reconstruction |

---

# 2. Subsystem Interaction Details

## Subsystem 1

| Parameter | Subsystem 2 | Subsystem 3 |
|---|---|---|
| Spatial | Camera Position | Computer Placement |
| Data | Timing Signals | Control Signals |
| Material | No Transfer | No Transfer |

**Interaction Details:**
- Rotation control controls the stepper motor rotation.
- Rotates the object platform at fixed angles.
- Helps capture images from different viewpoints.

## Subsystem 2

| Parameter | Subsystem 1 | Subsystem 3 |
|---|---|---|
| Spatial | Object Position | Camera Connection |
| Data | Image Timing | Image Transfer |
| Material | No Transfer | No Transfer |

**Interaction Details:**
- Image capture takes photographs of the object.
- Takes photos from different angles.
- Provides images for 3D processing.

## Subsystem 3

| Parameter | Subsystem 1 | Subsystem 2 |
|---|---|---|
| Spatial | Computer Placement | Camera Connection |
| Data | Position Feedback | Image Files |
| Material | No Transfer | No Transfer |

**Interaction Details:**
- Combines images to form a 3D model.
- Generates the final digital model.

---

# 3. Connected Display

The system consists of three interconnected subsystems: Camera Position, Image Capture and 3D Reconstruction.

| Component | Connected Component | Function |
|---|---|---|
| ESP32 Controller | Stepper Motor Driver | Motor control |
| Stepper Motor | Lead Screw | Vertical camera movement |
| Stepper Motor | Rotating Platform | Object rotation |
| Servo Motor | Camera Holder | Camera angle adjustment |
| Camera | Computer | Image acquisition |
| LED Lighting | Scanning Area | Proper illumination |
| Computer | Python and OpenCV | Image processing |
| COLMAP / Meshroom | 3D Model | 3D reconstruction |
| Three.js | Display Interface | 3D visualization |

### Connected System Flow

```mermaid
flowchart TD
    A["ESP32 Controller"]
    B["Stepper Motor Driver"]
    C["Servo Motor"]
    D["Camera"]
    E["LED Lighting"]
    F["Lead Screw Mechanism"]
    G["Rotating Platform"]
    H["Computer / Laptop"]
    I["Python and OpenCV"]
    J["COLMAP / Meshroom"]
    K["3D Model"]
    L["Three.js Display"]

    A --> B
    A --> C
    A --> D
    A --> E
    B --> F
    B --> G
    C --> D
    D --> H
    E --> H
    H --> I
    I --> J
    J --> K
    K --> L
```

---

# 4. Structural Frame

The structural frame is designed to support the camera movement mechanism and rotating platform.

| SL. No. | Structural Component | Function |
|:---:|---|---|
| 1 | Base Plate | Provides the foundation and mechanical support. |
| 2 | Mounting Holes | Used for fastening components. |
| 3 | Central Mounting Hole | Provides a central mounting location. |
| 4 | Vertical Threaded Rod | Supports vertical positioning. |
| 5 | Linear Guide Structure | Maintains stable vertical movement. |
| 6 | Cylindrical Support | Supports the mechanical assembly. |
| 7 | Horizontal Support Bar | Provides mounting support for the camera assembly. |
| 8 | Rotating Platform | Holds and rotates the object during scanning. |
| 9 | Washers and Spacers | Maintain proper mounting and spacing. |

### Structural Frame Description

The structural frame consists of a base plate with mounting holes, a vertical threaded rod and cylindrical supporting components. The camera movement mechanism is arranged along the vertical structure, while the object is placed on the rotating platform.

The structure provides:
- Mechanical stability.
- Controlled camera movement.
- Proper component alignment.
- Stable object rotation.
- Support for the scanning assembly.

---

**TEAM NUMBER: 10**`