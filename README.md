# autonomous-agv-dispatch-system
Design and development of a single-AGV autonomous material transport system with multi-station dispatch and centralized task management.
# Distributed Multi-Station Dispatch System for Autonomous Material Transport

**Project Type:** Final-Year Mechatronics Engineering Project  
**Duration:** 2026–2027  
**Project Status:** Prototype Development

## 1. Project Overview

Development of a single Autonomous Guided Vehicle (AGV) system designed for material transportation between multiple workstations.

The system allows multiple stations to submit transport requests through a centralized dispatch platform. Requests are managed using First-Come, First-Served (FCFS) scheduling, while the AGV identifies stations and performs autonomous material transportation.

## 2. Project Objectives

- Develop an autonomous material transportation prototype.
- Enable dispatch requests from multiple stations.
- Implement centralized task management and FCFS scheduling.
- Identify stations using RFID.
- Integrate sensors for navigation and positioning.
- Develop a web-based dashboard for monitoring and dispatch control.

## 3. System Architecture

The system consists of:

- **AGV:** Mobile platform responsible for material transportation.
- **Station Clients:** Devices used to submit transportation requests.
- **Admin System:** Centralized application, database and dispatch scheduler hosted on an admin laptop.
- **Communication:** Local Wi-Fi network and MQTT messaging.

![System Architecture Diagram](block.jpeg)

## 4. My Contribution

Independently handled the technical development of the project, including:

- System planning and architecture.
- Component selection and mechanical CAD design.
- Electrical circuit development and electronics assembly.
- Embedded programming and dispatch logic.
- Web dashboard and mobile application development.
- 3D printing, mechanical assembly and hardware integration.
- Testing, troubleshooting and project demonstration.

## 5. Mechanical Design

Mechanical design and development of the AGV chassis, component arrangement and mounting provisions.

![CAD Isometric View](iso.png)


## 6. Electronics & Hardware Integration

Integration of the controller, motor drivers, sensors, power system and communication hardware.

![Circuit](crt.jpeg)

**Major Components:**
- ESP32 Development Board
- RFID Reader (RC522)
- IR Sensors
- N20 DC Gear Motors with Encoders
- TB6612FNG Motor Driver
- Battery and DC-DC Power Modules

## 7. Software & User Interface

Development of a centralized dispatch platform for station requests, task scheduling and AGV monitoring.

**Software Architecture:**
- Web-based Admin Dashboard
- Station Client Interface
- FCFS Dispatch Scheduler
- SQLite Database
- MQTT Communication using Mosquitto

User Interface and application in under devlopment.

## 8. Prototype & Testing

Mechanical assembly, electronics integration and functional testing of the AGV prototype.

![Final AGV Photograph](ASM.jpeg)

testing of assembly is pending.

## 9. Tools & Technologies

**Design:** SolidWorks

**Programming:** C/C++, Python (where applicable)

**Embedded Systems:** ESP32

**Communication:** MQTT, Wi-Fi

**Database:** SQLite

**Fabrication:** FDM 3D Printing

**Development Tools:** Arduino IDE, VS Code

## 10. Project Outcome

Developed and demonstrated a single-AGV material transportation prototype with centralized multi-station dispatch management and sensor-based station identification.

*Note: This repository contains project documentation, design screenshots and prototype photographs. Native CAD files and source code are not included.*
