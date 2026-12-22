# ROBOPLAY 5 – Software Architecture

## 1. Introduction

ROBOPLAY 5 uses a distributed embedded robotics architecture coordinated by a centralized ROS 2 system running on an NVIDIA Jetson computer.

The system consists of five ESP32-S3-based desktop robots. Each robot executes local hardware operations while the Jetson manages communication, synchronization, educational scenarios and higher-level intelligence.

The software architecture is designed to be modular, scalable, maintainable and suitable for future expansion.

## 2. Software Architecture Overview

The software system is divided into four major layers:

1. Central Robotics Layer
2. Communication Layer
3. Embedded Firmware Layer
4. User Interface and AI Layer

### 2.1 High-Level Software Architecture

```text
                 USER
                  |
           Web Dashboard
                  |
            Dashboard API
                  |
          NVIDIA JETSON
                  |
        +---------+---------+
        |         |         |
    Robot      Scenario    AI
    Manager    Manager   Interaction
        |         |         |
        +---------+---------+
                  |
           Synchronization
               Manager
                  |
                ROS 2
                  |
           micro-ROS Agent
                  |
              Wi-Fi
                  |
       +----------+----------+
       |          |          |
    Robot 1    Robot 2    Robot 3
     ESP32      ESP32      ESP32
       |          |          |
    Robot 4    Robot 5
     ESP32      ESP32
```

## 3. Central Robotics Layer

**Platform:** NVIDIA Jetson  
**Middleware:** ROS 2  
**Primary Language:** Python

The central robotics layer manages the entire multi-robot ecosystem.

### 3.1 Robot Manager

Responsibilities:

- Maintain information about all five robots.
- Track robot connectivity.
- Monitor robot status.
- Manage robot availability.
- Send high-level commands.
- Handle robot registration and identification.

### 3.2 Synchronization Manager

Responsibilities:

- Coordinate multiple robot actions.
- Check readiness before execution.
- Distribute common execution timestamps.
- Monitor action completion.
- Handle delayed or unavailable robots.
- Cancel coordinated actions when necessary.

### 3.3 Scenario Manager

Responsibilities:

- Load educational scenarios.
- Assign roles to robots.
- Organize action sequences.
- Coordinate scenario execution.
- Manage scenario start, pause and stop.
- Communicate with the synchronization manager.

### 3.4 Robot Controller

Responsibilities:

- Convert high-level instructions into robot commands.
- Validate command parameters.
- Send commands through ROS 2.
- Process acknowledgements.
- Monitor command execution.

## 4. Communication Layer

**Technologies:** ROS 2 and micro-ROS.

The communication layer connects the central Jetson software with the embedded ESP32 controllers.

### 4.1 ROS 2

ROS 2 provides:

- Node-based software architecture.
- Publisher and subscriber communication.
- Services and actions.
- Custom message interfaces.
- Namespaces.
- Quality of Service configuration.
- Launch-based system startup.

### 4.2 micro-ROS

micro-ROS connects the ESP32-S3 firmware with ROS 2.

Responsibilities:

- Establish communication with the micro-ROS Agent.
- Receive robot commands.
- Publish robot status.
- Publish sensor information.
- Report execution results.

The initial implementation will evaluate Wi-Fi and UDP transport.

## 5. Embedded Firmware Layer

**Hardware:** ESP32-S3 × 5  
**Language:** C/C++

Each robot runs a common firmware codebase with an individual robot identifier and configuration.

### 5.1 Firmware Modules

| Module | Responsibility |
|---|---|
| Communication Manager | micro-ROS communication |
| Servo Controller | Head and arm movement |
| Display Manager | OLED facial expressions |
| Audio Manager | Speaker output |
| LED Manager | RGB lighting |
| Input Manager | Buttons and touch sensors |
| Status Manager | Robot status reporting |
| Safety Manager | Local safety and fault handling |

### 5.2 Firmware Execution

The ESP32 receives high-level commands and executes the required hardware operations locally.

Examples:

- `WAVE`
- `LOOK_LEFT`
- `HAPPY`
- `CELEBRATE`
- `PLAY_AUDIO`

This approach avoids sending individual servo PWM updates continuously over the wireless network.

## 6. ROS 2 Workspace Structure

The ROS 2 workspace will be organized as follows:

```text
ros2_ws/
│
└── src/
    │
    ├── roboplay_interfaces/
    │   ├── msg/
    │   ├── srv/
    │   └── action/
    │
    ├── roboplay_bringup/
    │   ├── launch/
    │   └── config/
    │
    ├── robot_manager/
    │   └── robot_manager/
    │
    ├── synchronization_manager/
    │   └── synchronization_manager/
    │
    ├── scenario_manager/
    │   └── scenario_manager/
    │
    ├── robot_controller/
    │   └── robot_controller/
    │
    └── ai_interaction/
        └── ai_interaction/
```

Each package will be created using ROS 2 package-generation commands with the appropriate build system and dependencies.

### 6.1 Package Responsibilities

| Package | Purpose |
|---|---|
| `roboplay_interfaces` | Custom messages, services and actions |
| `roboplay_bringup` | Launch files and system configuration |
| `robot_manager` | Manage five robot instances |
| `synchronization_manager` | Coordinate multi-robot actions |
| `scenario_manager` | Manage educational scenarios |
| `robot_controller` | Process and dispatch commands |
| `ai_interaction` | Future AI interaction capabilities |

The dashboard backend may be developed as a separate application integrated with ROS 2 through an appropriate interface.

## 7. ROS 2 Communication Design

Each robot will use an independent namespace.

```text
/robot_1/
/robot_2/
/robot_3/
/robot_4/
/robot_5/
```

### Planned Communication Topics

| Topic | Function |
|---|---|
| `/robot_N/command` | Robot command |
| `/robot_N/status` | Robot status |
| `/robot_N/heartbeat` | Connectivity monitoring |
| `/robot_N/sensor_data` | Sensor information |
| `/classroom/scenario` | Scenario information |
| `/classroom/start` | Start activity |
| `/classroom/stop` | Stop activity |

Final topic types and QoS profiles will be defined in the interface implementation.

## 8. Scenario Execution Architecture

The scenario manager controls educational activities through structured action sequences.

### Example: Interactive Storytelling

1. Load the storytelling scenario.
2. Assign character roles to the five robots.
3. Send preparation commands.
4. Wait for robot readiness.
5. Schedule the required actions.
6. Execute the story sequence.
7. Monitor action completion.
8. Complete the scenario.

The initial scenario engine will use a state-machine-based approach. More advanced behaviour-tree execution can be considered later.

## 9. AI Integration Layer

AI capabilities will be integrated as a separate software module.

Potential technologies and functions:

| Capability | Purpose |
|---|---|
| Speech Recognition | Convert speech into text |
| Text-to-Speech | Generate spoken responses |
| Large Language Model | Generate educational interactions |
| Computer Vision | Visual input processing |
| Gesture Recognition | Recognize user gestures |

AI-generated instructions must pass through the scenario manager and command validation layer.

The AI system must not directly issue unrestricted actuator commands.

## 10. Dashboard Architecture

**Frontend:** React  
**Backend:** Python

The dashboard will provide a centralized interface for monitoring and controlling the five robots.

Planned features:

- Display robot connectivity.
- Show individual robot status.
- Start and stop educational scenarios.
- Monitor active actions.
- Display errors and communication status.
- Provide manual testing controls.
- Display synchronization information.

The dashboard backend will communicate with ROS 2 through a suitable interface, such as a ROS 2 integration service or WebSocket bridge.

## 11. Simulation Architecture

**Simulator:** Gazebo

Simulation will support development before all physical robots are assembled.

Planned simulation components:

- Robot description models.
- Robot joint definitions.
- Servo-controlled joint simulation.
- Five-robot simulation environment.
- Educational demonstration worlds.
- Multi-robot coordination testing.

URDF or Xacro will be used to describe the robot model where appropriate.

## 12. Testing Architecture

Testing will be performed at multiple levels.

### 12.1 Unit Testing

Test individual software modules and firmware functions.

### 12.2 Integration Testing

Test communication between:

- ROS 2 and micro-ROS.
- Jetson and individual robots.
- Dashboard and ROS 2.
- Scenario manager and robot controller.

### 12.3 Synchronization Testing

Verify:

- Readiness acknowledgements.
- Scheduled execution.
- Timing differences.
- Delayed messages.
- Disconnected robots.
- Recovery behaviour.

### 12.4 Hardware Testing

Verify servo operation, display updates, audio playback, LED control, sensor inputs and power stability.

## 13. Software Development Principles

The project will follow these principles:

- Modular software design.
- Reusable embedded firmware.
- Independent robot namespaces.
- Typed ROS 2 interfaces.
- Separation of high-level commands and low-level hardware control.
- Centralized scenario coordination.
- Fault detection and safe-state handling.
- Version-controlled development.
- Documented interfaces between contributors.

## 14. Development Status

This document defines the proposed software architecture.

Package implementation, message definitions, launch configurations and integration details will be finalized during development.

**Project:** ROBOPLAY 5  
**Central Platform:** NVIDIA Jetson  
**Robotics Middleware:** ROS 2  
**Embedded Middleware:** micro-ROS  
**Embedded Controllers:** ESP32-S3 × 5  
**Programming Languages:** Python and C/C++  
**Dashboard:** React and Python  
**Simulation:** Gazebo