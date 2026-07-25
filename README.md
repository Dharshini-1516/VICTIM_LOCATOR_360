# VICTIM_LOCATOR_360
AI-powered disaster search &amp; rescue response system (VL360) using PyTorch, YOLOv5, OpenCV, and Flask-SocketIO for real-time victim detection, thermal stream simulation, GPR radargram inspection, and autonomous rover/drone telemetry.
# 🚀 VICTIM LOCATOR 360 (VL360)
### *AI-Powered Search & Rescue System for Disaster Response*

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Framework-Flask-green.svg)](https://flask.palletsprojects.com/)
[![PyTorch](https://img.shields.io/badge/AI-PyTorch%20%2F%20YOLOv5-red.svg)](https://pytorch.org/)
[![OpenCV](https://img.shields.io/badge/Vision-OpenCV-orange.svg)](https://opencv.org/)
[![Socket.io](https://img.shields.io/badge/Realtime-Flask--SocketIO-black.svg)](https://flask-socketio.readthedocs.io/)
[![License](https://img.shields.io/badge/License-MIT-brightgreen.svg)](LICENSE)

---

## 📌 Project Overview

**Victim Locator 360 (VL360)** is an AI-driven disaster response and search & rescue (SAR) system designed to locate trapped victims in Collapsed Structure Search and Rescue (CSSR) scenarios such as landslides, earthquakes, and structural failures.

Developed for rescue teams (such as National Disaster Response Force - NDRF), **VL360** combines **real-time computer vision (YOLOv5 & PyTorch)**, **thermal imaging filters**, **sub-surface GPR (Ground Penetrating Radar) radargram analysis**, and **WebSocket telemetry control** for autonomous ground rovers and aerial scanning drones.

---

## ✨ Key Features

* **🧠 Real-Time AI Victim Detection**: Leverages **PyTorch** and **YOLOv5** to analyze live camera and RTSP video feeds for instant human detection.
* **🌡️ Thermal Vision Simulation**: Toggleable thermal colormap mode (`COLORMAP_JET`) for thermal contrast enhancement in low-visibility environments.
* **📡 Sub-Surface Radar (GPR) Analysis**: Inspects Ground Penetrating Radar radargrams for victim detection underneath debris.
* **🎮 Multi-Unit Telemetry & Control**: Low-latency WebSocket controls for rovers and drones (acceleration, steering, gear shift, camera mode switching).
* **🔐 Multi-User Session Protocol**: Differentiates between active **Controller** and passive **Viewer** roles, featuring permission request/approval flows for multi-operator coordination.
* **📊 Live Telemetry Analytics**: Generates dynamic state frequency bar charts and state history line graphs using **Matplotlib**.
* **⚙️ Secure & Configurable**: Fully configurable via environment variables (RTSP stream endpoints, secret keys, admin credentials).

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Backend & Core** | Python 3.8+, Flask, Flask-SocketIO, Gevent / Eventlet |
| **Computer Vision & AI** | PyTorch, Ultralytics YOLOv5, OpenCV (`cv2`), NumPy |
| **Database & Analytics** | SQLite3, Matplotlib, Base64 Image Encoding |
| **Frontend** | HTML5, Modern CSS3, JavaScript (ES6+), Socket.IO client, Tailwind CSS |
| **Hardware Interfacing** | ESP32 / Arduino WebSocket telemetry protocol, RTSP / IP Webcams |

---

## 🚀 Getting Started

### 1. Prerequisites
Ensure you have **Python 3.8+** installed on your system along with `pip`.

### 2. Installation
Clone the repository and install the required dependencies:

```bash
git clone https://github.com/YOUR_USERNAME/VICTIM_LOCATOR_360.git
cd VICTIM_LOCATOR_360
pip install flask flask-socketio flask-cors torch torchvision opencv-python matplotlib pytz numpy
