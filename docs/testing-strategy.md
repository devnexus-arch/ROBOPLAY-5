# ROBOPLAY 5 – Testing Strategy

## 1. Introduction

This document defines the testing strategy for ROBOPLAY 5, a multi-robot educational platform consisting of five interactive desktop robots coordinated by a central NVIDIA Jetson running ROS 2.

The objective is to ensure that individual components, communication interfaces, synchronization mechanisms and complete system functionality operate reliably.

## 2. Testing Objectives

- Verify individual robot functionality.
- Validate ESP32-S3 firmware operations.
- Test ROS 2 node communication.
- Verify micro-ROS communication between Jetson and robots.
- Evaluate synchronization across five robots.
- Validate safety mechanisms and error recovery.
- Ensure reliable scenario execution.
- Test the complete system under realistic operating conditions.

## 3. Testing Levels

### 3.1 Unit Testing

Tests individual software modules independently.

Examples:
- Servo controller.
- OLED display manager.
- LED controller.
- Audio manager.
- Robot command parser.
- ROS 2 robot controller.
- Scenario state machine.

### 3.2 Integration Testing

Tests communication and interaction between connected modules.

Examples:
- ESP32-S3 with OLED display.
- ESP32-S3 with servo motors.
- ESP32-S3 with micro-ROS Agent.
- ROS 2 robot manager with robot controllers.
- Scenario manager with synchronization manager.

### 3.3 System Testing

Tests the complete ROBOPLAY 5 system.

Examples:
- Starting all five robots.
- Executing a shared scenario.
- Coordinated movement.
- Audio and animation playback.
- Dashboard-based control.
- Handling robot disconnections.

### 3.4 Acceptance Testing

Evaluates whether the final system meets its intended educational and operational requirements.

Examples:
- Greeting scenario.
- Storytelling scenario.
- Traffic safety demonstration.
- Solar system demonstration.
- Robot orchestra.
- Interactive quiz.

## 4. Hardware Testing

| Component | Test | Expected Result |
|---|---|---|
| ESP32-S3 | Boot test | Controller starts correctly |
| OLED | Display test | Face animations render correctly |
| Servo motors | Movement test | Smooth and controlled movement |
| RGB LEDs | Colour test | Correct colours and patterns |
| Speaker | Audio test | Clear audio output |
| Buttons | Input test | Inputs detected correctly |
| Touch sensor | Touch test | Touch events detected |
| Power supply | Load test | Stable voltage under expected load |

All actuator tests should include appropriate movement limits and safe power handling.

## 5. Firmware Testing

Firmware modules should be tested independently before complete robot integration.

Key test cases:

- Controller initialization.
- Wi-Fi connection and reconnection.
- micro-ROS communication.
- Command validation.
- Servo movement limits.
- OLED animation execution.
- Audio playback.
- LED pattern execution.
- Button and touch input handling.
- Heartbeat generation.
- Emergency-stop handling.

## 6. ROS 2 Testing

ROS 2 functionality should be tested in stages.

### 6.1 Node Testing

Verify that each ROS 2 node starts, operates and shuts down correctly.

### 6.2 Topic Testing

Verify expected topics:

- `/robot_1/command`
- `/robot_1/status`
- `/robot_1/heartbeat`
- `/robot_1/sensor_data`
- `/classroom/scenario`
- `/classroom/start`
- `/classroom/stop`
- `/classroom/status`

Repeat robot-specific tests for namespaces `/robot_2` through `/robot_5`.

### 6.3 Communication Testing

Verify:
- Publisher and subscriber communication.
- Message type compatibility.
- Message delivery and update rates.
- micro-ROS Agent connectivity.
- Handling of lost connections.

## 7. Multi-Robot Synchronization Testing

Synchronization is a major feature of ROBOPLAY 5.

Test the following:

1. All five robots connect to the central controller.
2. All robots report their readiness.
3. The scenario manager sends a common execution timestamp.
4. Each robot prepares its assigned action.
5. Robots execute their actions according to the scheduled time.
6. Execution status is reported to the central controller.

Measure:
- Execution timing difference between robots.
- Command delivery latency.
- Missed execution events.
- Recovery after temporary disconnection.

Synchronization accuracy targets must be established through prototype measurements rather than assumed in advance.

## 8. Scenario Testing

| Scenario | Main Test |
|---|---|
| Greeting | All robots greet together |
| Storytelling | Robots execute assigned expressions and actions |
| Traffic Safety | Robots coordinate a traffic-safety demonstration |
| Solar System | Robots execute synchronized educational animations |
| Robot Orchestra | Audio and movement playback are coordinated |
| Interactive Quiz | Robots respond to user inputs |

## 9. Safety Testing

Safety tests must verify:

- Emergency-stop operation.
- Invalid command rejection.
- Servo movement limit enforcement.
- Safe behaviour after communication loss.
- Power interruption recovery.
- Robot restart and reconnection.
- Prevention of unintended actuator movement.

An emergency stop should be designed to reach the relevant hardware safely, not depend solely on an ordinary network command.

## 10. Performance Testing

Measure the following system characteristics:

| Metric | Purpose |
|---|---|
| Command latency | Time between command transmission and execution |
| Synchronization error | Difference in execution time across robots |
| Communication reliability | Successful communication rate |
| Reconnection time | Time required to recover connectivity |
| CPU utilization | Jetson processing load |
| Memory utilization | ROS 2 system memory usage |
| Power consumption | Robot operating power requirements |

Record actual measurements and compare them against targets defined during prototype validation.

## 11. Simulation Testing

Before physical integration, use Gazebo and ROS 2 simulation to test:

- Robot description and joint configurations.
- Head and arm movements.
- ROS 2 control interfaces.
- Scenario execution.
- Multi-robot coordination.
- Error-handling behaviour.

Simulation results do not replace physical hardware testing.

## 12. Test Documentation

Every test should record:

- Test ID.
- Test name.
- Test date.
- Hardware and software versions.
- Test procedure.
- Expected result.
- Actual result.
- Pass or fail status.
- Observations and issues.

## 13. Testing Workflow

1. Test individual hardware components.
2. Validate one complete robot.
3. Test firmware modules.
4. Validate ROS 2 nodes.
5. Test Jetson-to-ESP32 communication.
6. Test two-robot coordination.
7. Expand to all five robots.
8. Run complete educational scenarios.
9. Perform safety and performance testing.
10. Document results and resolve failures.

## 14. Completion Criteria

The system can be considered ready for a demonstration when:

- All five robots operate correctly.
- Central communication is reliable.
- Required scenarios execute successfully.
- Synchronization performance meets measured project targets.
- Safety mechanisms have been tested.
- Critical issues are resolved.
- Test results are documented.

---

**Project:** ROBOPLAY 5  
**Testing principle:** Test individual components first, integrate progressively, and validate the complete five-robot system.