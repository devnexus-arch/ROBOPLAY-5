# ROBOPLAY 5 – Software and Hardware Requirements Specification

## 1. Introduction

### 1.1 Purpose

This document defines the functional, non-functional, hardware and software requirements of ROBOPLAY 5.

ROBOPLAY 5 is a multi-robot educational platform consisting of five interactive desktop robots coordinated by a central NVIDIA Jetson running ROS 2.

### 1.2 Scope

The system will support:
- Centralized coordination of five robots.
- Independent robot control.
- Synchronized movements and expressions.
- Audio and visual interactions.
- Interactive educational scenarios.
- Dashboard-based monitoring and control.
- Future AI-powered interactions.

### 1.3 System Overview

Each robot uses an ESP32-S3 for local control. The central Jetson coordinates the robots using ROS 2 and communicates with their firmware through micro-ROS.

## 2. Functional Requirements

Functional requirements describe what the system must do.

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | The system shall support five individual robots. | High |
| FR-02 | Each robot shall have a unique namespace and identity. | High |
| FR-03 | The central controller shall monitor robot connectivity. | High |
| FR-04 | The system shall send commands to individual robots. | High |
| FR-05 | The system shall support commands to multiple robots. | High |
| FR-06 | Each robot shall report its operational status. | High |
| FR-07 | Robots shall support head and arm movements. | High |
| FR-08 | Robots shall support OLED facial expressions. | High |
| FR-09 | Robots shall support RGB LED effects. | Medium |
| FR-10 | Robots shall support audio playback. | Medium |
| FR-11 | The system shall execute predefined educational scenarios. | High |
| FR-12 | The system shall support synchronized robot actions. | High |
| FR-13 | The system shall provide a mechanism to stop robot actions. | Critical |
| FR-14 | The system shall detect communication failures. | High |
| FR-15 | The dashboard shall display robot status. | Medium |
| FR-16 | The dashboard shall support scenario selection and execution. | Medium |
| FR-17 | The system should support interactive user inputs. | Medium |
| FR-18 | The architecture should allow future AI integration. | Medium |

## 3. Non-Functional Requirements

These define how well the system should operate.

### 3.1 Performance

- Robot commands should execute within defined response-time targets.
- Multi-robot synchronization error should be measured and kept within an established tolerance.
- The Jetson should support coordination of all five robots.
- The dashboard should provide timely status updates.

### 3.2 Reliability

- Robots should recover safely from temporary communication failures.
- The central controller should detect unavailable robots.
- Firmware should handle invalid commands without unintended movement.
- The system should support controlled recovery after restart.

### 3.3 Safety

- Servo movements must remain within configured limits.
- Emergency-stop behaviour must be defined and tested.
- Power distribution must support the expected actuator load.
- Communication failures must not cause uncontrolled actuator behaviour.

### 3.4 Maintainability

- Software should be modular.
- Each robot should be independently configurable.
- ROS 2 packages should have clearly defined responsibilities.
- Hardware and software changes should be documented.

### 3.5 Scalability

- The architecture should allow additional robots in the future.
- Robot-specific configurations should be reusable.
- Scenario definitions should support different robot combinations.

## 4. Hardware Requirements

### 4.1 Central Controller

| Component | Requirement |
|---|---|
| NVIDIA Jetson | Central ROS 2 controller |
| Network interface | Wi-Fi or suitable network connectivity |
| Storage | Sufficient space for ROS 2, simulation and application data |
| Power supply | Compatible with the selected Jetson model |

### 4.2 Individual Robot

Each robot is provisionally expected to contain:

| Component | Quantity | Function |
|---|---:|---|
| ESP32-S3 | 1 | Local controller |
| OLED display | 1 | Animated facial expressions |
| SG90 servo | 4 | Head and arm movement |
| WS2812B LEDs | 2–4 | RGB lighting |
| MAX98357A | 1 | I2S audio amplification |
| Speaker | 1 | Audio output |
| Push buttons | 2 | User input |
| TTP223 sensor | 1 | Touch interaction |

Final component models, ratings and quantities must be validated before PCB design and procurement.

## 5. Software Requirements

| Software | Purpose |
|---|---|
| Ubuntu Linux | Central development and execution environment |
| ROS 2 | Robot coordination and communication |
| micro-ROS | ESP32 integration with ROS 2 |
| micro-ROS Agent | Communication bridge |
| Gazebo | Robot simulation |
| URDF/Xacro | Robot description |
| Python | ROS 2 nodes and application logic |
| C/C++ | Embedded firmware and ROS 2 components |
| React | Dashboard frontend |
| Python backend | Dashboard integration and application services |
| Git and GitHub | Version control and collaboration |
| Fusion 360 | Mechanical design |

Exact versions and compatibility requirements should be recorded during implementation.

## 6. Communication Requirements

- Each robot shall have a unique identifier.
- Each robot shall use a dedicated ROS 2 namespace.
- Commands and status information shall use documented interfaces.
- The central controller shall monitor robot heartbeats.
- Communication failures shall be detected.
- The architecture shall support command acknowledgements.
- The communication protocol shall support synchronized action scheduling.

## 7. Scenario Requirements

The initial system shall support these educational scenarios:

1. Greeting.
2. Storytelling.
3. Traffic Safety.
4. Solar System.
5. Robot Orchestra.
6. Interactive Quiz.

Each scenario should define participating robots, actions, timing, expected status and failure-handling behaviour.

## 8. Safety Requirements

- The system shall provide an emergency-stop mechanism.
- Invalid commands shall be rejected.
- Servo movement limits shall be enforced locally.
- Robots shall enter a defined safe state after communication loss.
- Restarting a robot shall not automatically resume an interrupted scenario without appropriate validation.
- Electrical power distribution shall be designed for peak expected loads.

## 9. Constraints and Assumptions

### Constraints
- Five robots are planned for the initial implementation.
- ESP32-S3 is the proposed local controller.
- NVIDIA Jetson is the proposed central controller.
- ROS 2 and micro-ROS are the planned robotics communication technologies.
- Initial communication is planned over Wi-Fi.

### Assumptions
- All robots have compatible firmware and communication interfaces.
- The network can support the required communication load.
- Required hardware components are available.
- The team can access the necessary development and manufacturing tools.

These assumptions must be verified during prototyping.

## 10. Requirement Verification

| Verification Method | Description |
|---|---|
| Inspection | Examine hardware, documentation and configuration |
| Demonstration | Verify functionality through actual operation |
| Testing | Execute defined test procedures |
| Analysis | Evaluate measurements and performance results |

Every requirement should eventually be associated with a test case or another appropriate verification method.

## 11. Acceptance Criteria

The initial system will be considered ready for demonstration when:

- Five robots can connect to the central controller.
- Individual and group commands work correctly.
- Required movements and expressions operate reliably.
- Educational scenarios execute successfully.
- Synchronization meets validated performance targets.
- Communication failures are detected and handled safely.
- Emergency-stop behaviour has been validated.
- Test results and documentation are maintained.

---

**Project:** ROBOPLAY 5  
**Document:** Requirements Specification  
**Status:** Initial requirements baseline – subject to revision after prototyping.