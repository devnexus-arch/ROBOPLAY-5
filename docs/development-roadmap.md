# ROBOPLAY 5 – Development Roadmap

## 1. Introduction

This document defines the development roadmap for ROBOPLAY 5, a five-robot educational multi-agent robotics platform coordinated by an NVIDIA Jetson computer using ROS 2.

The project will be developed through structured phases, beginning with software foundations and hardware prototyping and progressing towards complete multi-robot integration.

The development approach prioritizes building and validating one complete robot before replicating the design across all five robots.

## 2. Development Strategy

The project follows an incremental development approach.

Key principles:

- Establish the central ROS 2 architecture.
- Develop and test embedded firmware independently.
- Design the mechanical structure using CAD.
- Build one complete physical robot.
- Integrate the first robot with ROS 2.
- Replicate the validated design for the remaining four robots.
- Implement multi-robot synchronization.
- Develop educational scenarios.
- Integrate AI and dashboard capabilities.
- Perform complete system testing.

## 3. Development Team

The project consists of three primary contributors.

| Contributor | Primary Responsibility |
|---|---|
| Contributor 1 – ROS 2 Developer | ROS 2 architecture, Jetson, simulation and synchronization |
| Contributor 2 – Embedded Developer | ESP32 firmware, electronics, micro-ROS and power systems |
| Contributor 3 – Mechanical Developer | Fusion 360, CAD, 3D printing and mechanical assembly |

All contributors will collaborate on documentation, integration, testing and final demonstrations.

## 4. Development Phases

### Phase 0 – Project Planning and Architecture

**Objective:** Establish the technical foundation.

Tasks:

- Define project requirements.
- Finalize high-level system architecture.
- Define hardware and software responsibilities.
- Establish GitHub repository and team access.
- Create project folder structure.
- Prepare technical documentation.

Expected outcome:

A documented project architecture and organized development repository.

### Phase 1 – ROS 2 Foundation

**Objective:** Establish the central robotics software environment.

Tasks:

- Understand Linux and ROS 2 fundamentals.
- Learn nodes, topics, services and actions.
- Understand publishers and subscribers.
- Learn ROS 2 namespaces and parameters.
- Implement basic Python ROS 2 nodes.
- Create custom ROS 2 interfaces.
- Learn launch files and QoS.
- Understand TF2 fundamentals.
- Explore Gazebo integration.
- Establish the ROS 2 workspace.

Expected outcome:

A functioning ROS 2 development environment with basic communication between nodes.

### Phase 2 – ESP32 and Electronics Development

**Objective:** Develop the embedded control system.

Tasks:

- Select the ESP32-S3 development board.
- Configure the embedded development environment.
- Learn GPIO, PWM and I2C.
- Interface with OLED displays.
- Implement servo control.
- Implement RGB LED control.
- Configure I2S audio.
- Interface with touch sensors and buttons.
- Design power distribution.
- Establish Wi-Fi communication.
- Develop reusable firmware modules.

Expected outcome:

An ESP32 firmware prototype capable of controlling the robot's electronic components independently.

### Phase 3 – Mechanical CAD Design

**Objective:** Design the physical desktop robot.

Tasks:

- Finalize approximate robot dimensions.
- Design the robot head.
- Design the OLED mounting structure.
- Design the neck and servo brackets.
- Design the robot body.
- Design the arms.
- Design the base.
- Plan cable routing.
- Verify component clearances.
- Prepare the complete assembly.
- Export printable models.

Expected outcome:

A complete mechanical CAD design ready for prototyping.

### Phase 4 – First Physical Robot Prototype

**Objective:** Build and validate one robot.

Tasks:

- Procure the required components.
- Assemble the ESP32 electronics.
- Install the OLED display.
- Mount the four servos.
- Integrate RGB LEDs and audio.
- Connect buttons and touch sensors.
- Print and assemble the enclosure.
- Test individual subsystems.
- Test simultaneous hardware operation.
- Resolve mechanical and electrical issues.

Expected outcome:

One fully assembled and independently functional ROBOPLAY robot.

### Phase 5 – ROS 2 and ESP32 Integration

**Objective:** Establish communication between the Jetson and the first physical robot.

Tasks:

- Install and configure the micro-ROS Agent.
- Configure the ESP32 micro-ROS client.
- Establish Wi-Fi and UDP communication.
- Implement robot command messages.
- Implement robot status messages.
- Implement command acknowledgements.
- Implement heartbeat monitoring.
- Test communication recovery.
- Execute high-level commands from ROS 2.

Expected outcome:

The first physical robot can receive commands and report status through ROS 2.

### Phase 6 – Five-Robot Integration

**Objective:** Connect and manage all five robots.

Tasks:

- Replicate the validated robot hardware.
- Configure unique robot identifiers.
- Configure independent ROS 2 namespaces.
- Connect all five ESP32 clients.
- Implement robot registration and monitoring.
- Implement readiness acknowledgements.
- Implement scheduled execution.
- Test simultaneous movements.
- Test delayed and disconnected robots.
- Implement recovery and stop mechanisms.

Expected outcome:

Five robots operating as one coordinated multi-agent system.

### Phase 7 – Scenario Engine

**Objective:** Develop coordinated educational activities.

Tasks:

- Implement the scenario manager.
- Define scenario configuration formats.
- Implement scenario state machines.
- Assign roles to individual robots.
- Implement action sequencing.
- Implement scenario start, pause and stop.
- Develop storytelling.
- Develop traffic safety demonstrations.
- Develop solar system demonstrations.
- Develop robot orchestra and quiz scenarios.

Expected outcome:

Multiple educational scenarios executed through coordinated robot behaviour.

### Phase 8 – AI Integration

**Objective:** Introduce intelligent interaction capabilities.

Tasks:

- Integrate speech recognition.
- Implement text-to-speech.
- Evaluate suitable language models.
- Develop AI-assisted storytelling.
- Explore computer vision.
- Explore gesture recognition.
- Implement AI-generated scenario content.
- Add command validation and safety restrictions.

Expected outcome:

A platform capable of supporting intelligent educational interactions.

### Phase 9 – Dashboard Development

**Objective:** Build a centralized monitoring and control interface.

Tasks:

- Develop the React frontend.
- Develop the Python backend.
- Integrate the backend with ROS 2.
- Display all five robot statuses.
- Display communication health.
- Implement scenario controls.
- Implement manual testing controls.
- Display errors and execution information.

Expected outcome:

A functional dashboard for monitoring and controlling ROBOPLAY 5.

### Phase 10 – System Testing and Optimization

**Objective:** Validate the complete system.

Tasks:

- Perform individual robot testing.
- Perform multi-robot integration testing.
- Measure synchronization accuracy.
- Test network reliability.
- Test long-duration operation.
- Test power stability.
- Test mechanical durability.
- Test communication failure recovery.
- Test emergency-stop behaviour.
- Optimize system performance.

Expected outcome:

A stable and tested five-robot platform.

### Phase 11 – Final Documentation and Demonstration

**Objective:** Prepare the completed project for evaluation and demonstration.

Tasks:

- Finalize hardware schematics.
- Finalize CAD files.
- Document ROS 2 packages.
- Document embedded firmware.
- Prepare installation instructions.
- Prepare system architecture diagrams.
- Record demonstration videos.
- Prepare technical presentation.
- Document limitations and future improvements.

Expected outcome:

A fully documented ROBOPLAY 5 system with a working demonstration.

## 5. Estimated Timeline

The following is an initial planning estimate, not a fixed deadline.

| Phase | Estimated Duration |
|---|---:|
| Phase 0 – Planning | 1 week |
| Phase 1 – ROS 2 Foundation | 2–3 weeks |
| Phase 2 – ESP32 and Electronics | 2–3 weeks |
| Phase 3 – Mechanical CAD | 2–3 weeks |
| Phase 4 – First Robot | 2–3 weeks |
| Phase 5 – ROS 2 Integration | 1–2 weeks |
| Phase 6 – Five-Robot Integration | 2 weeks |
| Phase 7 – Scenario Engine | 2 weeks |
| Phase 8 – AI Integration | 2–3 weeks |
| Phase 9 – Dashboard | 2 weeks |
| Phase 10 – Testing | 2 weeks |
| Phase 11 – Finalization | 1 week |

Some phases can run in parallel. The actual schedule will depend on component procurement, team availability and integration results.

## 6. Development Milestones

| Milestone | Completion Criteria |
|---|---|
| M1 – Architecture Ready | Project requirements and architecture documented |
| M2 – ROS 2 Ready | Basic ROS 2 nodes communicate successfully |
| M3 – Firmware Ready | ESP32 controls all selected peripherals |
| M4 – CAD Ready | Robot assembly is ready for printing |
| M5 – First Robot Ready | One assembled robot operates independently |
| M6 – ROS Integration Ready | Jetson controls the first robot |
| M7 – Five Robots Ready | All five robots connect to the central controller |
| M8 – Synchronization Ready | Robots execute scheduled actions together |
| M9 – Scenario Ready | Educational scenarios execute successfully |
| M10 – AI and Dashboard Ready | AI and dashboard features are integrated |
| M11 – Final Demonstration | Complete system tested and demonstrated |

## 7. Development and Version Control Workflow

The project uses GitHub for source-code management and collaboration.

### Branch Strategy

- `main` – Stable and tested releases.
- `develop` – Main integration branch.
- `feature/*` – Individual feature development branches.

### Collaboration Rules

1. Contributors work on their assigned feature branches.
2. Feature branches are created from the latest `develop`.
3. Changes are submitted through Pull Requests.
4. Integration is tested before merging.
5. Stable versions are merged into `main`.

## 8. Risk Management

| Risk | Mitigation |
|---|---|
| Servo power instability | Separate regulated servo power rail |
| Wi-Fi communication failure | Heartbeat monitoring and safe-state handling |
| Synchronization delays | Common time reference and scheduled execution |
| Mechanical fitting issues | Validate one prototype before replication |
| Firmware incompatibility | Maintain common communication interfaces |
| Integration delays | Test each subsystem independently |
| Hardware procurement delays | Identify alternatives and procure critical parts early |

## 9. Final Project Goal

The final objective is to develop five interactive desktop robots capable of communicating, coordinating and executing educational scenarios through a centralized ROS 2-based multi-agent robotics architecture.

The platform will combine:

- Collaborative robotics.
- Embedded systems.
- ROS 2 and micro-ROS.
- Mechanical design and 3D printing.
- Artificial intelligence.
- Interactive educational applications.

**Project:** ROBOPLAY 5  
**Robot Count:** 5  
**Central Controller:** NVIDIA Jetson  
**Embedded Controllers:** ESP32-S3 × 5  
**Robotics Middleware:** ROS 2  
**Embedded Middleware:** micro-ROS