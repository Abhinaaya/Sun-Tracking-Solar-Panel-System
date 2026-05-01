# ☀️ Sun Tracking Solar Panel System

[![Demo Video]([https://img.shields.io/badge/Watch-Demo_Video-red?style=for-the-badge&logo=youtube](https://drive.google.com/file/d/178vqlB7g3sxEw7Z0QA-vxViTcyW6nHe9/view?usp=sharing))](YOUR_VIDEO_LINK_HERE)
> *Click the badge above to watch the project demo video.*

## 📌 Overview

This project implements a sun-tracking solar panel system that automatically adjusts its position to face the direction of maximum sunlight. By continuously aligning with the sun, the system improves energy absorption and increases efficiency compared to fixed solar panels.

## 🎯 Objective

*   Maximize solar energy capture.
*   Automatically track sunlight throughout the day.
*   Improve efficiency over static solar panels.

## ⚙️ Components Used

*   **Arduino UNO**
*   **Solar Panel**
*   **SG90 Servo Motor**
*   **LDR Sensors** (x2)
*   **10kΩ Resistors**
*   **Jumper Wires**
*   **Mounting Structure** (Thermocol/Cardboard)

## 🔄 Working Principle

The system uses Light Dependent Resistors (LDRs) to detect light intensity, mimicking the natural sun-tracking behavior of sunflowers:

1.  Two LDRs are placed on opposite sides of the solar panel.
2.  The Arduino reads analog values from both sensors.
3.  It compares the light intensity difference between the two sides.
4.  The system rotates the servo motor towards the side with higher light intensity.
5.  It continuously adjusts to track the sunlight in real-time.

## 🛠️ Implementation

### 🔧 Hardware Setup
*   The solar panel is mounted on a rotating base.
*   LDRs are connected to the Arduino via voltage divider circuits.
*   A servo motor is attached to the base for panel rotation.
*   The Arduino serves as the central brain, controlling the entire system.

### 💻 Software Logic
*   Read analog values from the LDRs.
*   Compare the difference in sensor readings.
*   Apply a defined threshold to avoid jitter and unnecessary movement.
*   Control the servo motor angle accordingly.

## 📊 Results

*   Successfully tracked the light source in real-time.
*   Improved alignment with the strongest light source.
*   Demonstrated better overall energy capture compared to a fixed-position setup.

## ⚠️ Challenges & Solutions

| Challenge | Solution |
| :--- | :--- |
| **Uneven sensitivity** of LDR sensors. | Calibrated sensor values in the software setup. |
| **Inconsistent tracking response** and jitter. | Adjusted the threshold in the Arduino code to ensure stable, intentional movement. |

## 🚀 Applications

*   Solar energy systems
*   Smart grids
*   IoT-based energy solutions
*   Remote/off-grid power setups

## 🔮 Future Improvements

*   **Dual-axis tracking:** Implement tracking on both horizontal and vertical axes for maximum efficiency.
*   **RTC Integration:** Add a Real-Time Clock (RTC) for time-based control (predictive tracking).
*   **Sensor Upgrades:** Utilize more precise light sensors.
*   **Mechanical Structure:** Upgrade the physical build using 3D printed parts or acrylic for durability.

## 📚 Learnings

*   Sensor-based feedback and control systems.
*   Embedded programming with Arduino (C/C++).
*   Real-time decision making in microcontrollers.
*   Integrating hardware components with software logic.

---
*If you find this project interesting or helpful, feel free to star the repository!*
