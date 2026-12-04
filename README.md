# ESP32-CAM Smart Surveillance Rover

![ESP32](https://img.shields.io/badge/MCU-ESP32--CAM-blue) ![Language](https://img.shields.io/badge/Code-C%2B%2B%20%7C%20Python-green) ![Vision](https://img.shields.io/badge/Vision-OpenCV%20%7C%20cvlib-orange) ![Interface](https://img.shields.io/badge/Control-Wi--Fi%20Web%20UI-red)

> A 4-wheel Wi-Fi surveillance rover built around an **ESP32-CAM**, **L298N motor driver**, and **MG995 pan servo**, featuring real-time MJPEG video streaming, browser/mobile manual control, and parallel **Python OpenCV + cvlib** object detection.

![Rover Circuit Diagram](media/circuit_rover.png)

## Overview
Designed for remote inspection in hazardous or inaccessible environments, this 4WD metal-chassis rover streams live video over Wi-Fi directly from an onboard ESP32-CAM web server while allowing remote directional, speed, flash, and camera-servo control from a smartphone or PC browser. A companion Python pipeline pulls live frames from the rover to run real-time object detection in parallel.

## Key Features
* **Onboard HTTP & MJPEG Stream Server (C++ / ESP-IDF HTTP Server):** Hosts a responsive touch-friendly web control panel (`/`) and a dedicated live MJPEG camera stream (`/stream` on port 81).
* **PWM Drive & Pan Control (`/control` API):** Supports Forward, Backward, Turn Left, Turn Right, Stop, variable PWM motor speed (`0–255`), onboard flash LED dimming (`0–255`), and MG995 camera servo positioning.
* **Real-Time Object Detection (`vision/object_detection.py`):** Uses `OpenCV`, `cvlib`, and `ProcessPoolExecutor` to display the raw live feed alongside real-time bounding-box object detection.

---

## Hardware Architecture & BOM

| Component | Purpose |
| :--- | :--- |
| **ESP32-CAM (AI-Thinker)** | Wi-Fi microcontroller, onboard OV2640 camera, HTTP web server & PWM generation |
| **L298N Dual H-Bridge (2A)** | Drives the 4× 60 RPM DC motors (left/right differential skid-steer) |
| **MG995 Metal-Gear Servo** | Pans the ESP32-CAM mount for wider field-of-view inspection |
| **CP2102 USB-to-TTL Converter** | Serial flashing interface for programming the ESP32-CAM |
| **4WD Metal Chassis + 12 V Supply** | Mechanical platform and power delivery for motors and 5 V logic rail |

### ESP32-CAM Flashing Wiring (CP2102)
![ESP32-CAM Programming Wiring](media/circuit_cp2102.png)

*(Connect `GPIO0` to `GND` while uploading firmware via the CP2102 adapter, then disconnect `GPIO0` from `GND` and press Reset to run.)*

---

## Repository Structure

```text
├── firmware/                  # ESP32-CAM Arduino/C++ web server & PWM motor/servo control
├── vision/
│   └── object_detection.py    # Python OpenCV + cvlib live object detection client
├── media/                     # Fritzing wiring diagrams & hardware visuals
├── .gitignore
├── LICENSE
└── README.md
```

---

## Getting Started

### 1. Flash the ESP32-CAM Firmware
1. Open the firmware sketch in **Arduino IDE** with the **ESP32 board package** installed.
2. Update your Wi-Fi credentials (`ssid` and `password`) in the main `.ino` file.
3. Wire the CP2102 adapter as shown above (`GPIO0` → `GND`), select **AI Thinker ESP32-CAM**, and click **Upload**.
4. Remove the `GPIO0–GND` jumper, press **Reset**, and open the Serial Monitor (`115200` baud) to get the rover's IP address.
5. Open `http://<ESP32_IP>` in any mobile or desktop browser to drive the rover.

### 2. Run Python Object Detection
```bash
git clone [https://github.com/](https://github.com/)AniketSherigar/esp32-smart-surveillance-rover.git
cd esp32-smart-surveillance-rover

pip install opencv-python cvlib tensorflow numpy
# Update ESP32_CAM_URL inside vision/object_detection.py with your rover's IP
python vision/object_detection.py
```

---

## Team Credits
Built as a B.E. Mechatronics Engineering project at **New Horizon Institute of Technology and Management (2021–2022)** under the guidance of **Prof. Chandraprakash Zode**, by Aniket Anil Sherigar, Ashish Wadkar, Chinmay Yeole, and Suyash Satam.
