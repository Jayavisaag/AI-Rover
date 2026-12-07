# 🤖 SAHAY — Autonomous AI Tactical Surveillance Rover

**SAHAY** is an autonomous and teleoperated surveillance rover built to see, think, and navigate on its own—completely offline. Combining **ESP32** robotics, **YOLOv8n** computer vision, a **FastAPI** mission control backend, and a **local LLM** decision engine, SAHAY delivers real-time situational awareness through a sleek tactical command dashboard.

---

## ✨ Key Features

- **100% Local AI Autonomous Brain:** Zero cloud dependency. A local LLM evaluates live sensor telemetry, visual detections, and environmental scans to make real-time navigation and patrol decisions.
- **Real-Time Computer Vision:** Low-latency **ESP32-CAM** MJPEG video streaming paired with **YOLOv8n** object detection for instant obstacle, person, and hazard awareness.
- **180° Environmental Scanning & 2D Radar:** Sweeps its surroundings using an ultrasonic sensor on a pan servo to build a live, egocentric 2D obstacle and object map rendered on an HTML5 Canvas.
- **Dual-Mode Operations:** Seamlessly switch between manual teleoperation (keyboard & on-screen D-pad) and full AI autonomous mode with a single click.
- **Multi-Layer Safety Interlocks:** Hardware and software proximity guardrails, instant emergency stop, active braking, and connection-loss failsafes keep the rover safe in unpredictable environments.
- **Tactical Mission Control HUD:** Dark-mode web & native desktop interface featuring live bounding-box overlays, real-time telemetry, an AI reasoning terminal, and automated incident logging with visual evidence snapshots.

---

## 🛠️ Tech Stack

- **Hardware & Embedded:** ESP32, ESP32-CAM, L298N Motor Driver, HC-SR04 Ultrasonic Sensor, SG90 Pan Servo
- **Backend & AI:** Python, FastAPI, WebSockets, OpenCV, Ultralytics YOLOv8n, Local LLM
- **Frontend:** Vanilla HTML5, CSS3, JavaScript, HTML5 Canvas

---

## 🚧 Project Status

> **Active Development** — Core rover hardware, autonomous AI loop, vision pipeline, and tactical dashboard are operational. Source code is currently kept private while the platform is being refined.

---

*Built for robotics, edge AI, and autonomous surveillance.*
```[cite: 2, 3, 4, 5]
