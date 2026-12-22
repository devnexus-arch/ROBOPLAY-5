# ROBOPLAY 5 🤖

### A ROS 2-Powered Multi-Agent Educational Robotics Ecosystem

**ROBOPLAY 5** is an interactive educational robotics platform featuring five synchronized desktop robots coordinated by a centralized NVIDIA Jetson computer using ROS 2.

The platform is designed to bring collaborative robotics and artificial intelligence into interactive learning environments. Each robot operates using an ESP32-based embedded controller, enabling independent movement, facial expressions, audio feedback and user interaction.

Through centralized coordination, the five robots can communicate, synchronize their actions and collaboratively perform educational activities, demonstrations and interactive scenarios for children.

---

## 🎯 Project Objectives

- Design and develop five interactive desktop robots.
- Establish distributed communication using ROS 2 and micro-ROS.
- Implement synchronized multi-robot behaviours.
- Develop interactive and collaborative educational scenarios.
- Integrate AI-powered voice and computer vision capabilities.
- Build a centralized monitoring and robot-control dashboard.
- Create a modular and scalable multi-agent robotics architecture.

---

## 🏗️ System Architecture

ROBOPLAY 5 follows a centralized coordination and distributed execution architecture.

The NVIDIA Jetson acts as the central controller, while each ESP32 independently manages its robot's hardware and real-time actions.

### Architecture Overview

```text
                NVIDIA JETSON
             Central ROS 2 Controller
                       |
        +--------------+--------------+
        |              |              |
   Scenario       Synchronization   AI Interaction
   Manager           Manager          Manager
        |              |              |
        +--------------+--------------+
                       |
                  ROS 2 Network
                       |
        +--------------+--------------+
        |              |              |
     Robot 1        Robot 2        Robot 3
      ESP32          ESP32          ESP32
        |              |              |
     Robot 4        Robot 5       Dashboard
      ESP32          ESP32
```

### Core Technologies

| Component | Technology |
|---|---|
| Central Controller | NVIDIA Jetson |
| Embedded Controllers | ESP32-S3 × 5 |
| Robotics Middleware | ROS 2 |
| Embedded Middleware | micro-ROS |
| Simulation | Gazebo |
| Mechanical CAD | Fusion 360 |
| Embedded Programming | C/C++ |
| Robotics and AI | Python |
| Dashboard | React and Python |

---

## 🤖 Robot Features

Each desktop robot is designed with the following capabilities:

- **Animated Facial Expressions:** OLED-based expressive robot faces.
- **Head and Arm Movement:** Servo-controlled head and arm movements.
- **Audio Interaction:** Speaker-based voice output and sound effects.
- **RGB Lighting:** LED-based visual feedback and status indication.
- **User Interaction:** Touch sensors and physical buttons.
- **Wireless Communication:** Communication with the central ROS 2 system.
- **Independent Execution:** Local embedded control of robot hardware.

---

## 🌍 Planned Educational Scenarios

The platform is intended to support collaborative learning through multiple synchronized robots.

| No. | Scenario | Description |
|---|---|---|
| 1 | Interactive Storytelling | Five robots perform different characters in a story. |
| 2 | Traffic Safety | Robots demonstrate traffic rules and road safety. |
| 3 | Solar System | Robots collaboratively explain planets and space. |
| 4 | Robot Orchestra | Robots perform synchronized audio and movement patterns. |
| 5 | Interactive Quiz | Robots participate in educational quizzes. |
| 6 | Collaborative Puzzle | Robots exchange information to solve a shared challenge. |

---

## 📁 Repository Structure

```text
ROBOPLAY-5/
│
├── docs/               # Project and technical documentation
│
├── hardware/
│   ├── electronics/    # Circuit designs, schematics and PCB
│   ├── cad/            # Mechanical CAD models and assemblies
│   └── bom/            # Bill of Materials
│
├── firmware/           # ESP32 embedded firmware
│
├── ros2_ws/            # ROS 2 workspace and packages
│
├── simulation/         # Gazebo simulation and robot models
│
├── scenarios/          # Educational scenario implementations
│
├── dashboard/          # Web-based monitoring and control
│
├── tests/              # Software and hardware testing
│
└── media/              # Project images, videos and demonstrations
```

---

## ⚙️ Development Status

**Current Stage:** Initial project setup, architecture planning and ROS 2 foundation.

| Component | Status |
|---|---|
| GitHub repository and team setup | Completed |
| Project folder structure | Completed |
| System architecture | Planning |
| ROS 2 foundation | In progress |
| Gazebo simulation | Setup in progress |
| ESP32 firmware | Pending |
| Mechanical CAD modelling | Pending |
| First physical robot prototype | Pending |
| micro-ROS integration | Pending |
| Five-robot synchronization | Pending |
| Educational scenario engine | Pending |
| AI integration | Pending |
| Centralized dashboard | Pending |
| System integration and testing | Pending |

---

## 🚀 Future Vision

The long-term vision of ROBOPLAY 5 is to develop an affordable, modular and scalable educational multi-agent robotic ecosystem.

By combining collaborative robotics, embedded systems, ROS 2 and artificial intelligence, the project aims to demonstrate how multiple intelligent robotic agents can work together to create engaging and interactive learning experiences.

---

## 👥 Team

Developed collaboratively by a team of three contributors:
1.Sairam
2.
3.

Contributions include robotics software, embedded systems, electronics, mechanical design and system integration.

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.