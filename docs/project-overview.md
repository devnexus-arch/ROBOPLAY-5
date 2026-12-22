# ROBOPLAY 5 – Project Overview

## 1. Project Introduction

ROBOPLAY 5 is a multi-agent educational robotics platform consisting of five interactive desktop robots coordinated by a centralized NVIDIA Jetson computer using ROS 2.

Each robot operates through an ESP32-S3 embedded controller and is designed to support physical movement, animated facial expressions, audio output, visual feedback and user interaction.

The five robots work collaboratively as a coordinated robotic ecosystem, allowing them to participate in interactive educational activities, demonstrations, storytelling and group-based learning experiences.

The project combines robotics, embedded systems, distributed communication, mechanical design and artificial intelligence to create an engaging educational platform.

## 2. Project Motivation

Traditional educational demonstrations often rely on static models, presentations and individual learning tools.

ROBOPLAY 5 explores a more interactive approach by using multiple physical robots that can communicate, respond and collaborate during educational activities.

The motivation behind the project is to demonstrate how coordinated robotic agents can make educational concepts more engaging through physical interaction, synchronized behaviour and intelligent responses.

## 3. Problem Statement

There is an opportunity to develop affordable and modular educational robotics platforms that demonstrate collaborative behaviour through multiple physical robotic agents.

Many simple educational robot demonstrations focus on individual robot operation rather than coordinated multi-robot interaction.

ROBOPLAY 5 aims to address this opportunity by developing a centralized multi-agent system in which five independent desktop robots can communicate, synchronize their actions and collaboratively deliver educational experiences.

## 4. Project Objectives

The primary objectives are:

1. Design and develop five interactive desktop robots.
2. Establish centralized robot coordination using ROS 2.
3. Implement embedded hardware control using ESP32-S3.
4. Establish communication through micro-ROS.
5. Implement synchronized multi-robot behaviours.
6. Develop interactive educational scenarios.
7. Integrate AI-based voice and vision capabilities.
8. Develop a centralized monitoring and control dashboard.
9. Create a modular and reusable robotics architecture.
10. Evaluate system reliability, synchronization and scalability.

## 5. Proposed System

The proposed system consists of five independent desktop robots connected to a central NVIDIA Jetson computer.

The Jetson manages the robotics software, communication, scenario execution and coordination.

Each ESP32-S3 independently controls its robot's hardware components, including servos, displays, LEDs, speakers and interaction sensors.

ROS 2 provides the central communication framework, while micro-ROS connects the embedded controllers to the ROS 2 ecosystem.

### Main System Components

| Component | Description |
|---|---|
| NVIDIA Jetson | Central coordination and processing |
| ESP32-S3 × 5 | Independent robot controllers |
| ROS 2 | Robotics middleware |
| micro-ROS | Embedded ROS 2 communication |
| Gazebo | Robot simulation |
| Fusion 360 | Mechanical design |
| React and Python | Monitoring dashboard |

## 6. Key Features

### 6.1 Multi-Robot Coordination

Five robots operate as a coordinated system using centralized instructions and independent embedded execution.

### 6.2 Interactive Robot Behaviour

Each robot supports:

- Head and arm movements.
- Animated facial expressions.
- Audio output.
- RGB lighting.
- Touch and button interaction.

### 6.3 Synchronized Execution

The robots can prepare for activities, acknowledge readiness and execute scheduled actions using a common time reference.

### 6.4 Educational Interaction

The platform supports collaborative activities in which individual robots perform different roles within a shared learning scenario.

### 6.5 AI-Powered Capabilities

Future development will explore speech recognition, text-to-speech, AI-assisted storytelling and computer vision.

### 6.6 Centralized Monitoring

A web dashboard will provide robot connectivity information, execution status, scenario controls and system monitoring.

## 7. Planned Applications and Demonstrations

The platform is designed around the following educational scenarios:

| Application | Description |
|---|---|
| Interactive Storytelling | Multiple robots act as different characters. |
| Traffic Safety | Robots demonstrate road safety concepts. |
| Solar System Education | Robots collaboratively explain planets. |
| Robot Orchestra | Robots perform synchronized sounds and movements. |
| Interactive Quiz | Robots participate in educational question-and-answer activities. |
| Collaborative Puzzle | Robots exchange information to solve a shared challenge. |

## 8. Project Scope

### Included in the Project

- Five stationary interactive desktop robots.
- ESP32-S3-based embedded control.
- ROS 2 centralized coordination.
- micro-ROS communication.
- Servo-controlled head and arm movements.
- OLED facial expressions.
- Audio and RGB lighting.
- Multi-robot synchronization.
- Gazebo simulation.
- Educational scenario development.
- Centralized monitoring dashboard.
- Future AI interaction capabilities.

### Outside the Initial Scope

The initial implementation does not require:

- Autonomous mobile navigation.
- Wheeled robot movement.
- Robotic manipulation of external objects.
- Fully autonomous physical interaction with children.

These capabilities may be evaluated as future extensions if project requirements and resources permit.

## 9. Expected Outcomes

The expected outcomes include:

1. Five functional interactive desktop robots.
2. A centralized ROS 2-based coordination system.
3. Embedded firmware for independent robot control.
4. Reliable Jetson-to-ESP32 communication.
5. Coordinated multi-robot action execution.
6. Multiple educational demonstration scenarios.
7. A functional robot monitoring dashboard.
8. Technical documentation and reusable software modules.
9. A validated prototype demonstrating multi-agent educational robotics.

## 10. Innovation and Future Scope

The project explores the combination of multiple physical robotic agents, centralized coordination and interactive educational applications.

Potential future improvements include:

- Dynamic assignment of robot roles.
- AI-generated educational stories.
- Voice-based conversations.
- Gesture-based interaction.
- Adaptive quiz difficulty.
- Computer vision-based user interaction.
- Advanced multi-agent behaviour.
- Expansion beyond five robots.

The project may also provide a foundation for further research into distributed robotics, multi-agent coordination and interactive learning systems.

## 11. Technology Stack

| Domain | Technology |
|---|---|
| Central Computing | NVIDIA Jetson |
| Embedded Hardware | ESP32-S3 |
| Robotics Middleware | ROS 2 |
| Embedded Middleware | micro-ROS |
| Simulation | Gazebo |
| Programming | Python, C/C++ |
| Mechanical Design | Fusion 360 |
| Frontend | React |
| Backend | Python |
| Version Control | Git and GitHub |

## 12. Project Team

ROBOPLAY 5 is being developed by a team of three contributors.

The development responsibilities include:

- ROS 2 architecture and multi-robot coordination.
- Embedded systems and electronics.
- Mechanical CAD and physical robot integration.

All contributors collaborate on system integration, documentation, testing and demonstration.

## 13. Conclusion

ROBOPLAY 5 aims to demonstrate how multiple interactive robotic agents can work together through centralized coordination and distributed embedded control.

By combining ROS 2, micro-ROS, ESP32-based hardware, mechanical design and artificial intelligence, the project seeks to establish a modular educational robotics platform that can be expanded with additional capabilities and applications.

**Project Name:** ROBOPLAY 5  
**Category:** Multi-Agent Educational Robotics  
**Robot Count:** 5  
**Central Controller:** NVIDIA Jetson  
**Embedded Controllers:** ESP32-S3 × 5  
**Primary Middleware:** ROS 2 and micro-ROS