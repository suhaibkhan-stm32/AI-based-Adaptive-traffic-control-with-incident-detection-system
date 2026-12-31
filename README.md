# 🚦 AI-Based Adaptive Traffic Control and Incident Detection System

An AI-powered intelligent traffic management system designed to optimize traffic flow and improve road safety through real-time vehicle detection, adaptive signal control, and automated incident detection.

## 📌 Project Overview

Traditional traffic signals operate using fixed timing, which can lead to unnecessary waiting times and traffic congestion.

This project uses Artificial Intelligence and Computer Vision to monitor traffic conditions across three roads, estimate vehicle density, and dynamically adjust traffic signal timings. It also detects potential road incidents and sends alerts through Telegram.

## ✨ Key Features

- **Real-Time Vehicle Detection:** Detects and counts vehicles using YOLO.
- **Traffic Density Analysis:** Estimates traffic density across three roads.
- **Adaptive Traffic Signal Control:** Dynamically adjusts green signal duration based on traffic density.
- **AI-Based Incident Detection:** Identifies potential accidents, fights, and person-fall events.
- **Automatic Signal Control:** Communicates with Arduino to control traffic LEDs.
- **Incident Alerts:** Sends notifications through Telegram.
- **Manual and Automatic Modes:** Supports traffic signal management through Telegram controls.
- **Emergency Safety Response:** Switches the affected road signal to RED when an incident is detected.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| YOLO11 | Vehicle and incident detection |
| OpenCV | Real-time video processing |
| Arduino | Traffic signal control |
| PySerial | Python-Arduino communication |
| Telegram Bot API | Alerts and remote control |
| NumPy | Numerical operations |

## ⚙️ System Architecture

1. **Camera Input:** Three USB cameras capture traffic from Roads A, B, and C.
2. **Video Processing:** OpenCV captures and processes live video frames.
3. **Vehicle Detection:** YOLO detects and counts vehicles.
4. **Density Estimation:** The system calculates traffic density for each road.
5. **Adaptive Signal Control:** Signal timings are selected according to traffic density.
6. **Incident Detection:** AI models monitor video feeds for potential incidents.
7. **Arduino Control:** Commands are transmitted through serial communication to control traffic LEDs.
8. **Telegram Integration:** Sends incident alerts and provides remote signal controls.

## 🚦 Adaptive Traffic Signal Timing

| Traffic Density | Green Signal Duration |
|---|---:|
| Low | 5 Seconds |
| Medium | 10 Seconds |
| High | 15 Seconds |

*Prototype timing values.*

## 💻 Hardware Requirements

- Laptop or PC
- Three USB Cameras
- Arduino Board
- Red, Yellow, and Green LEDs
- 220Ω Resistors
- Breadboard and Jumper Wires

## 💻 Software Requirements

- Python 3
- Visual Studio Code
- Arduino IDE
- OpenCV
- Ultralytics YOLO
- PySerial
- Telegram Bot API

## 🚀 Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

**2. Open the project folder**

```bash
cd YOUR-REPOSITORY
```

**3. Create a virtual environment**

```bash
python -m venv .venv
```

**4. Activate the environment**

Windows:

```bash
.venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install opencv-python ultralytics pyserial requests numpy
```

**6. Configure the project**

- Connect the three USB cameras.
- Upload the Arduino program.
- Configure the correct Arduino COM port and baud rate.
- Configure the Telegram Bot Token and Chat ID.
- Ensure the required YOLO model weights are available.

**7. Run the application**

```bash
python main.py
```

## 📂 Project Structure

```text
AI-Based-Adaptive-Traffic-Control/
│
├── main.py
├── camera_test.py
├── yolo11n.pt
├── epoch61.pt
├── yolo11n-pose.pt
├── requirements.txt
├── arduino/
│   └── traffic_signal.ino
│
├── screenshots/
│
└── README.md
```

*Adjust the structure and filenames to match the actual files in your repository.*

## 📊 Project Applications

- Smart City Traffic Management
- Intelligent Transportation Systems
- AI-Based Road Safety Monitoring
- Automated Traffic Signal Control
- Real-Time Incident Monitoring

## 🔮 Future Enhancements

- Integration with IoT-based traffic monitoring.
- Emergency vehicle priority management.
- Cloud-based traffic data analytics.
- Deployment with IP cameras and edge AI devices.
- Improved detection performance under different weather and lighting conditions.

## ⚠️ Disclaimer

This project is an academic proof-of-concept prototype. It is intended for educational and demonstration purposes and is not certified for direct deployment on public roads.

## 👨‍💻 Developed By

**Suhaib Khan and Team**

Department of Electronics and Communication Engineering

ATME College of Engineering

Academic Year: 2026–2027

---

⭐ If you find this project interesting, consider giving this repository a star!
