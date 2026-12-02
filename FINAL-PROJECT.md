`# TEAM NUMBER – 10

# Automated Photogrammetry and Digital Twin System

---

## 1. Team Members

| Sl. No. | Team Member Name |
|:---:|---|
| 1 | Abhilash |
| 2 | Neha |
| 3 | Apeksha |
| 4 | Shivanand |
| 5 | Deepika |

---

## 2. Problem Definition

Traditional 3D scanning methods often require expensive scanning equipment, manual camera positioning and time-consuming measurements. Capturing an object from multiple viewpoints manually can result in inconsistent image angles and affect the accuracy of 3D reconstruction.

Therefore, our project aims to develop an **Automated Photogrammetry and Digital Twin System** that captures multiple images of an object using controlled camera movement and a motorized rotating platform.

The proposed system uses a lead screw and linear guide rail for vertical camera movement, a servo motor for camera angle adjustment and stepper motors for controlled movement of the scanning mechanism.

The captured images are processed using Python and OpenCV, followed by 3D reconstruction using COLMAP or Meshroom to generate a digital model of the physical object.

### Project Objectives

- To develop an automated 3D scanning system.
- To capture images from multiple viewpoints.
- To provide controlled vertical camera movement.
- To rotate the object automatically during scanning.
- To improve image capture consistency.
- To generate a 3D digital model using photogrammetry.

---

## 3. Subsystem List

The complete system is divided into three major subsystems.

| Sl. No. | Subsystem | Function |
|:---:|---|---|
| 1 | Camera Position | Controls vertical camera movement and camera angle. |
| 2 | Image Capture | Captures photographs of the object from different viewpoints. |
| 3 | 3D Reconstruction | Processes captured images and generates the final 3D model. |

---

## 4. Subsystem Interaction Details

### Subsystem 1 – Camera Position

**Interaction with Image Capture and 3D Reconstruction:**

- Spatial: Camera position and computer placement.
- Data: Timing signals and control signals.
- Material: No material transfer.

**Interaction Details:**

- Controls stepper motor movement.
- Moves the camera vertically using a lead screw and guide rail.
- Adjusts the camera angle using a servo motor.
- Helps capture images from different viewpoints.

### Subsystem 2 – Image Capture

**Interaction with Camera Position and 3D Reconstruction:**

- Spatial: Object position and camera connection.
- Data: Image timing and image transfer.
- Material: No material transfer.

**Interaction Details:**

- Captures photographs of the object using a camera.
- Takes images from different angles.
- Coordinates image capture with object rotation.
- Transfers captured images to the processing system.

### Subsystem 3 – 3D Reconstruction

**Interaction with Camera Position and Image Capture:**

- Spatial: Computer placement and camera connection.
- Data: Position information and image files.
- Material: No material transfer.

**Interaction Details:**

- Receives captured image files.
- Processes images using photogrammetry software.
- Combines multiple images to form a 3D model.
- Generates the final digital model for visualization and export.

---

## 5. Connected Display

The system integrates mechanical, electronic and software components to automate the scanning process.

### Component Connection Details

| Component | Connected To | Function |
|---|---|---|
| ESP32 Controller | Motor Driver Modules | Controls motor operation. |
| Stepper Motor | Lead Screw Mechanism | Controls vertical camera movement. |
| Stepper Motor | Rotating Platform | Rotates the object. |
| Servo Motor | Camera Mount | Adjusts camera angle. |
| Camera Module / Webcam | Computer | Captures and transfers images. |
| LED Strip | Power Supply | Provides illumination during image capture. |
| Computer | ESP32 / Camera | Coordinates processing and image capture. |

### Software Used

- **Python:** Main programming language.
- **OpenCV:** Image processing and camera handling.
- **COLMAP / Meshroom:** 3D reconstruction from captured images.
- **Three.js:** Visualization of the generated 3D model.

---

## 6. Structural Frame

The structural frame provides support, stability and proper alignment for the complete scanning system.

### Main Structural Components

| Sl. No. | Structural Component | Function |
|:---:|---|---|
| 1 | Base Plate / Frame | Provides a stable foundation for the system. |
| 2 | Vertical Support Structure | Supports the camera movement mechanism. |
| 3 | Lead Screw | Enables controlled vertical movement. |
| 4 | Linear Guide Rail | Maintains smooth and stable camera movement. |
| 5 | Horizontal Support Bar | Supports the camera mounting arrangement. |
| 6 | Camera Mount | Holds the camera in position. |
| 7 | Rotating Platform | Holds and rotates the object during scanning. |
| 8 | Motor Mount | Holds the motor securely. |
| 9 | Electronics Enclosure | Protects the controller and electronic components. |
| 10 | LED Support | Holds the lighting arrangement. |

### Structural Frame Functions

- Provides mechanical stability to the scanning system.
- Maintains proper alignment of the camera and object.
- Supports vertical camera movement.
- Holds the rotating platform securely.
- Provides mounting points for motors and electronic components.
- Supports consistent image capture during scanning.

---

## 7. Working Principle

1. The object is placed on the rotating platform.
2. The ESP32 controls the motors and camera positioning mechanism.
3. The camera moves vertically using the lead screw and linear guide rail.
4. The servo motor adjusts the camera angle.
5. The rotating platform rotates the object to expose different sides.
6. The camera captures multiple images under LED illumination.
7. The captured images are transferred to the computer.
8. Python and OpenCV are used for image processing.
9. COLMAP or Meshroom reconstructs the 3D model.
10. Three.js can be used to visualize the generated digital model.

---

## 8. Conclusion

The **Automated Photogrammetry and Digital Twin System** provides an automated approach to capturing images and generating 3D digital models of physical objects.

By integrating mechanical movement, electronic control, image processing and 3D reconstruction, the project aims to reduce manual effort and improve consistency in the 3D scanning process.

The system combines camera positioning, automated image capture and photogrammetry to create a digital representation of a physical object.

---

**TEAM NUMBER – 10**  
**PROJECT: AUTOMATED PHOTOGRAMMETRY AND DIGITAL TWIN SYSTEM**`
![alt](url)# My Drawing

Here is my drawing:

![My Drawing](5362.jpg)
