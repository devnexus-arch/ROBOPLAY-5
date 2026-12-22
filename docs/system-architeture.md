# ROBOPLAY 5 – System Architecture

## 1. Introduction

ROBOPLAY 5 is a centralized multi-agent educational robotics platform consisting of five interactive desktop robots coordinated by a central NVIDIA Jetson computer.

The system uses ROS 2 as its primary robotics middleware and micro-ROS to connect embedded ESP32-S3 controllers with the ROS 2 ecosystem.

Each robot independently controls its hardware while receiving high-level instructions from the central controller.

The architecture is designed to support coordinated movements, interactive communication, educational activities and future AI-powered capabilities.

## 2. High-Level Architecture

The system consists of three primary layers:

1. Central Control Layer
2. Communication Layer
3. Robot Execution Layer

### 2.1 Central Control Layer

**Hardware:** NVIDIA Jetson

The Jetson acts as the main processing and coordination unit.

Responsibilities:

- Manage all five robots.
- Execute ROS 2 nodes.
- Coordinate synchronized robot behaviours.
- Manage educational scenarios.
- Process AI-based interactions.
- Monitor robot connectivity and status.
- Communicate with the monitoring dashboard.

### 2.2 Communication Layer

**Technologies:** ROS 2, micro-ROS and Wi-Fi networking.

The communication layer connects the Jetson with all five ESP32-based robots.

Responsibilities:

- Transfer high-level robot commands.
- Receive robot status information.
- Manage communication between ROS 2 and ESP32.
- Handle robot availability and connectivity.
- Support coordinated execution of actions.

### 2.3 Robot Execution Layer

**Hardware:** Five ESP32-S3 controllers.

Each robot has an independent embedded controller responsible for local hardware operations.

Responsibilities:

- Control servo motors.
- Update OLED facial expressions.
- Control RGB LEDs.
- Play audio through the speaker.
- Read touch sensors and buttons.
- Execute received movement commands.
- Report robot status to the central controller.

## 3. Hardware Architecture

### 3.1 Central Controller

| Component | Purpose |
|---|---|
| NVIDIA Jetson | Central processing and coordination |
| Wi-Fi Router | Local network connectivity |
| Storage | Project data and system files |
| Power Supply | Jetson power |

### 3.2 Individual Robot Hardware

Each of the five robots is expected to contain:

| Component | Quantity per robot | Purpose |
|---|---:|---|
| ESP32-S3 | 1 | Embedded controller |
| OLED Display | 1 | Animated facial expressions |
| SG90 Servo Motors | 4 | Head and arm movement |
| RGB LEDs | 2–4 | Visual indicators |
| MAX98357A | 1 | Audio amplifier |
| Speaker | 1 | Sound output |
| Push Buttons | 2 | Physical interaction |
| Touch Sensor | 1 | Touch interaction |

The final component selection and electrical specifications will be documented in the hardware design.

## 4. Software Architecture

### 4.1 ROS 2 on NVIDIA Jetson

ROS 2 acts as the central robotics communication and coordination framework.

Planned software modules:

| Module | Responsibility |
|---|---|
| Robot Manager | Manage five robot instances |
| Synchronization Manager | Coordinate simultaneous actions |
| Scenario Manager | Execute educational scenarios |
| Robot Controller | Manage high-level robot commands |
| AI Interaction | Handle future AI capabilities |
| Dashboard Backend | Provide monitoring and control interfaces |

### 4.2 ESP32 Firmware

Each ESP32 runs embedded firmware responsible for local hardware control.

The firmware will handle:

- Servo positioning.
- OLED display animations.
- RGB LED effects.
- Audio playback.
- Sensor input.
- Command execution.
- Robot status reporting.

The firmware should use a common codebase with individual robot configurations wherever possible.

## 5. Communication Architecture

The communication architecture uses ROS 2 and micro-ROS.

### 5.1 Communication Flow

```text
       NVIDIA JETSON
             |
           ROS 2
             |
      micro-ROS Agent
             |
         Wi-Fi Network
             |
   +---------+---------+
   |         |         |
 ESP32     ESP32     ESP32
 Robot 1   Robot 2   Robot 3
   |         |         |
 ESP32     ESP32
 Robot 4   Robot 5
```

### 5.2 Communication Responsibilities

**Jetson to ESP32:**

- Movement commands.
- Facial expression commands.
- Audio commands.
- LED control commands.
- Scenario execution instructions.

**ESP32 to Jetson:**

- Robot readiness.
- Execution status.
- Sensor information.
- Connectivity status.
- Error notifications.

### 5.3 Communication Transport

The initial implementation will evaluate micro-ROS over Wi-Fi using a supported UDP transport.

The micro-ROS Agent will run on the Jetson and connect embedded clients to the ROS 2 system.

The exact transport configuration will be finalized during integration testing.

## 6. ROS 2 Namespace and Topic Structure

Each robot will use an independent namespace.

```text
/robot_1/
/robot_2/
/robot_3/
/robot_4/
/robot_5/
```

### 6.1 Planned Topics

| Topic | Purpose |
|---|---|
| `/classroom/scenario` | Publish scenario information |
| `/classroom/start` | Start a coordinated activity |
| `/classroom/stop` | Stop an activity |
| `/classroom/status` | Overall system status |
| `/robot_N/command` | Send robot-specific commands |
| `/robot_N/status` | Receive robot status |

Here, `N` represents robot IDs from 1 to 5.

The final message types, topic types and QoS settings will be defined in the ROS 2 interface design.

## 7. Multi-Robot Synchronization

Synchronization is a core feature of ROBOPLAY 5.

The system should coordinate all five robots so that they can perform actions together.

### 7.1 Proposed Synchronization Process

1. The scenario manager selects an activity.
2. The Jetson sends preparation commands to all five robots.
3. Each robot prepares its local hardware and reports readiness.
4. The synchronization manager verifies robot availability.
5. The controller distributes a common future execution time.
6. Robots execute the scheduled actions locally.
7. Robots report their execution status.

### 7.2 Synchronization Considerations

- Use synchronized clocks or a suitable common time reference.
- Do not depend on simultaneous Wi-Fi packet arrival.
- Use readiness acknowledgements.
- Monitor communication delays.
- Define behaviour for delayed or disconnected robots.
- Support cancellation and emergency stop.

The acceptable timing tolerance will be established through practical testing.

## 8. Fault Handling and Safety

The system should implement fault-handling mechanisms at both central and embedded levels.

### 8.1 Communication Failure

If a robot loses communication:

- The robot should detect communication loss.
- The ESP32 should transition to a predefined safe state.
- The Jetson should mark the robot as disconnected.
- The scenario manager should apply the configured recovery policy.

### 8.2 Emergency Stop

An emergency-stop mechanism should allow the system to stop robot movements.

The implementation should prioritize local actuator safety and prevent unexpected movement after communication failures.

### 8.3 Hardware Protection

- Use a separate regulated servo power supply.
- Maintain a common ground between the controller and servo supply.
- Avoid powering multiple servos directly from the ESP32.
- Apply safe servo movement limits.
- Prevent mechanical obstruction and excessive motor load.

## 9. Future Expansion

The architecture is intended to support future additions such as:

- AI-based storytelling.
- Voice interaction.
- Speech recognition and text-to-speech.
- Computer vision.
- Gesture recognition.
- Dynamic educational scenarios.
- Advanced multi-agent coordination.
- Additional robots and sensors.

## 10. Development Status

This document defines the proposed architecture.

Implementation details, communication parameters, timing tolerances and hardware specifications will be finalized as development and testing progress.

**Project:** ROBOPLAY 5  
**Architecture:** Centralized Multi-Agent Robotics  
**Primary Middleware:** ROS 2  
**Embedded Middleware:** micro-ROS  
**Central Controller:** NVIDIA Jetson  
**Robot Controllers:** ESP32-S3 × 5