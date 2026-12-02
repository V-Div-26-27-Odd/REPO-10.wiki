`
# Team Number - 10: Design Evaluation & Justification

## Activity 1: Design Objectives

| Serial No. | Design Objectives | Priority |
| :---: | :--- | :---: |
| 1 | Safety | 5 |
| 2 | Ease of Use | 5 |
| 3 | Accuracy of Scanning | 5 |
| 4 | Stability of Mechanical System | 4 |
| 5 | Use of Standard Components | 4 |
| 6 | Cost Effectiveness | 4 |
| 7 | Portability | 3 |
| 8 | Ease of Maintenance | 3 |

---

## Activity 2: Design Evaluation Matrix for Alternative Designs

**Reference Design: Design No. 1**

| Design Objectives | Design 1 (Reference) | Design 2 | Design 3 | Design 4 |
| :--- | :---: | :---: | :---: | :---: |
| Safety | 0 | 0 | (-) | (+) |
| Ease of Use | 0 | 0 | (-) | (-) |
| Accuracy of Scanning | 0 | (-) | (+) | (-) |
| Mechanical Stability | 0 | (-) | (+) | (-) |
| Standard Components | 0 | (+) | 0 | (+) |
| Cost Effectiveness | 0 | (+) | (-) | (+) |
| Portability | 0 | 0 | (-) | (+) |
| Ease of Maintenance | 0 | (+) | (-) | (+) |

**Legend:**
- (+) Better than reference design
- (0) Similar to reference design
- (-) Inferior to reference design

---

## Activity 3: Design Evaluation and Justification

### Design No. 1 – Lead Screw and Linear Guide Rail Mechanism

| Objective | Score Allocated | Justification for the Score |
| :--- | :---: | :--- |
| Safety | 0 | Limit switches and an emergency stop can improve operational safety. |
| Ease of Use | 0 | Automated camera movement and platform rotation simplify operation. |
| Accuracy of Scanning | 0 | Controlled vertical movement and camera positioning support consistent image capture. |
| Mechanical Stability | 0 | Linear guide rails provide stable camera movement. |
| Use of Standard Components | 0 | Uses commonly available ESP32, stepper motors and servo motors. |
| Cost Effectiveness | 0 | Provides a balance between cost and scanning performance. |
| Portability | 0 | Compact mechanical construction is possible. |
| Ease of Maintenance | 0 | Standard mechanical and electronic components are relatively easy to maintain. |

### Design No. 2 – Belt Drive Camera Movement

| Objective | Score Allocated | Justification for the Score |
| :--- | :---: | :--- |
| Safety | 0 | Proper belt tension and mounting are required for safe operation. |
| Ease of Use | 0 | Automated movement makes camera positioning convenient. |
| Accuracy of Scanning | (-) | Belt flexibility and possible slipping may affect positioning accuracy. |
| Mechanical Stability | (-) | Belt tension and vibration may affect camera stability. |
| Use of Standard Components | (+) | Belts, pulleys and stepper motors are commonly available. |
| Cost Effectiveness | (+) | The belt drive mechanism may reduce mechanical construction cost. |
| Portability | 0 | The overall system can have a similar size to the reference design. |
| Ease of Maintenance | (+) | Belt replacement and adjustment are relatively simple. |

### Design No. 3 – Rack and Pinion Camera Movement

| Objective | Score Allocated | Justification for the Score |
| :--- | :---: | :--- |
| Safety | (-) | Exposed moving gears require proper guarding. |
| Ease of Use | (-) | Gear alignment and adjustment may increase setup complexity. |
| Accuracy of Scanning | (+) | A properly designed rack and pinion can provide controlled linear movement. |
| Mechanical Stability | (+) | A rigid rack and mounting arrangement can provide stable movement. |
| Use of Standard Components | 0 | Standard gears and motors are available, but suitable rack components may require selection. |
| Cost Effectiveness | (-) | Additional gear components and fabrication may increase cost. |
| Portability | (-) | The mechanism may increase the overall size and weight. |
| Ease of Maintenance | (-) | Gear alignment, lubrication and wear require maintenance. |

### Design No. 4 – Manual Camera Sliding Mechanism

| Objective | Score Allocated | Justification for the Score |
| :--- | :---: | :--- |
| Safety | (+) | A simple mechanism has fewer powered moving parts. |
| Ease of Use | (-) | Manual camera positioning requires user effort and repeated adjustments. |
| Accuracy of Scanning | (-) | Manual movement may cause inconsistent camera positions. |
| Mechanical Stability | (-) | Camera position may vary if the sliding mechanism is not locked properly. |
| Use of Standard Components | (+) | Uses simple and commonly available mechanical components. |
| Cost Effectiveness | (+) | Fewer motors and electronic components reduce the initial cost. |
| Portability | (+) | A simple mechanism can be lightweight and compact. |
| Ease of Maintenance | (+) | Fewer moving and electronic parts make maintenance simpler. |

---

## Activity 4: Final Design Selection

| Parameter | Selected Design |
| :--- | :--- |
| Camera Movement | Lead screw and linear guide rail |
| Platform Rotation | Stepper motor-driven rotating platform |
| Camera Tilt | Servo motor |
| Main Controller | ESP32 |
| Motor Control | Two stepper motors with driver modules |
| Image Acquisition | Camera module |
| Lighting | LED strip |
| Image Processing | Python and OpenCV |
| 3D Reconstruction | COLMAP / Meshroom |
| Digital Twin Visualization | Three.js |

### Final Design Justification

Design No. 1, which uses a lead screw and linear guide rail for vertical camera movement, is selected as the preferred design. It provides controlled camera positioning, good mechanical stability and compatibility with stepper motor control. The rotating platform enables 360° object scanning, while the servo motor allows camera tilt adjustment. The ESP32 coordinates the motors and camera-related operations. This design provides a practical balance between scanning accuracy, stability, ease of operation and cost.

---

**Team Number:** 10

**Project Title:** Automated Photogrammetry and Digital Twin System
`