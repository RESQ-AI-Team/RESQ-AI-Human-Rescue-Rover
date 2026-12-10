# -RESQ-AI-Human-Rescue-Rover Intelligent Search and Rescue System
AI-Based Human Detection and Rescue Rover

**RESQ-AI** is an AI-based human rescue rover designed to support search and rescue operations in challenging environments such as flood-affected areas, collapsed buildings, and locations that may be unsafe for direct human access.

The system combines computer vision, embedded systems, wireless communication, GPS tracking, and sensor monitoring to assist rescue teams in identifying and locating people.

## Project Dashboard

Live Project Dashboard:  
https://resq-ai-robot-dashboard-0825.bolt.host/#/overview

## Project Objectives

- Develop a remotely controlled search and rescue rover.
- Detect humans using an ESP32-CAM and an Edge Impulse AI model.
- Monitor the surrounding environment using onboard sensors.
- Obtain GPS coordinates for location tracking.
- Display detection results and sensor information through a web dashboard.
- Provide a practical, low-cost prototype for search and rescue applications.

## Hardware and Technologies

| Component | Purpose |
|---|---|
| ESP32-CAM | AI-based human detection and camera streaming |
| Arduino UNO | Main rover controller |
| Arduino Nano | Wireless joystick controller |
| HC-05 Bluetooth | Rover control communication |
| NEO-6M GPS | Location tracking |
| PIR Sensor | Motion detection |
| Vibration Sensor | Vibration monitoring |
| Microphone Sensor | Sound-level monitoring |
| Motor Driver Shield | DC motor control |
| Servo Motors | Camera pan and tilt movement |

**Software and Development Tools**

- Arduino IDE
- Embedded C/C++
- Edge Impulse
- ESP32 Camera Framework
- HTML, CSS and JavaScript
- Bolt Dashboard

## System Working

1. **Human Detection:** The ESP32-CAM captures images and runs the trained AI model to identify humans.
2. **Rover Control:** The Arduino Nano joystick controller sends movement and camera positioning commands through Bluetooth to the Arduino UNO.
3. **Environmental Monitoring:** Sensors collect motion, vibration and sound-related information.
4. **GPS Tracking:** The NEO-6M GPS module provides geographical coordinates.
5. **Dashboard Monitoring:** The web dashboard presents camera streaming, AI detection information, GPS location and sensor readings.

## Repository Contents

- `Arduino_Code/` – UNO, Nano and ESP32-CAM programs.
- `Circuit_Diagrams/` – Circuit diagrams and wiring references.
- `System_Architecture/` – Block diagrams and flowcharts.
- `Project_Documentation/` – Project report and technical documents.
- `Working_Outputs/` – Test results, screenshots and demonstration outputs.
- `Project_Images/` – Prototype and hardware photographs.

## Project Team

**Project Title:** RESQ-AI – AI-Based Human Rescue Rover

**Team Members:**
1. [Team Member 1 – K. Varshini Chowdary]
2. [Team Member 2 – M. MD Munaf]
3. [Team Member 3 – M. Revanth]
4. [Team Member 4 – Y. Madhav Krishna]

## Faculty Guidance

**Project Guide:** [Ms. Divya, M.Tech.]  
**Department:** Electronics and Communication Engineering  
**Institution:** Mohan Babu University, Tirupati

## Project Links

- **Live Dashboard:** https://resq-ai-robot-dashboard-0825.bolt.host/#/overview
- **GitHub Organization:** [https://github.com/RESQ-AI-Team/]

## Disclaimer

RESQ-AI is an academic prototype developed for educational and research purposes. It is intended to demonstrate AI-assisted search and rescue concepts and is not a certified emergency response system.

## License

This project is intended for educational and research use. Refer to the repository license for reuse and distribution terms.
