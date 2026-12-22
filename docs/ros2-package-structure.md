# ROBOPLAY 5 – ROS 2 Package Structure

## 1. Introduction

### 1.1 Purpose

This document defines the ROS 2 workspace architecture, package organization, node responsibilities, communication interfaces and execution structure of ROBOPLAY 5.

ROBOPLAY 5 consists of five ESP32-S3-controlled educational robots coordinated by a central NVIDIA Jetson running ROS 2.

### 1.2 Objectives

- Establish a modular ROS 2 workspace.
- Separate robot management, scenario execution and synchronization.
- Support five independently identified robots.
- Provide reusable ROS 2 interfaces.
- Integrate micro-ROS communication.
- Support Gazebo simulation.
- Allow future AI and dashboard integration.

## 2. ROS 2 Workspace Architecture

The ROS 2 workspace will be located at:

```text
ROBOPLAY-5/
└── ros2_ws/
    └── src/
```

The workspace will contain the following packages.

## 3. Proposed Package Structure

```text
ros2_ws/
└── src/
    ├── roboplay_interfaces/
    ├── roboplay_robot_manager/
    ├── roboplay_robot_controller/
    ├── roboplay_sync_manager/
    ├── roboplay_scenario_manager/
    ├── roboplay_bringup/
    ├── roboplay_description/
    ├── roboplay_gazebo/
    └── roboplay_ai/
```

These are proposed package names. Each package will be created as a valid ROS 2 package using the appropriate build type.

## 4. Package Responsibilities

### 4.1 roboplay_interfaces

**Purpose:** Define custom ROS 2 messages, services and actions.

Proposed interfaces:

Messages:
- `RobotStatus.msg`
- `RobotHeartbeat.msg`
- `RobotCommand.msg`
- `RobotSensorData.msg`

Services:
- `SetRobotMode.srv`
- `ResetRobot.srv`

Actions:
- `ExecuteRobotAction.action`

This package provides common interfaces used by other packages.

### 4.2 roboplay_robot_manager

**Purpose:** Manage the five robots centrally.

Responsibilities:
- Maintain robot identities.
- Track connection status.
- Monitor heartbeat messages.
- Manage robot availability.
- Provide robot readiness information.
- Report robot failures.

Proposed node:

`robot_manager_node`

### 4.3 roboplay_robot_controller

**Purpose:** Handle robot-specific commands and status.

Responsibilities:
- Send high-level commands.
- Validate robot command requests.
- Track command execution.
- Process robot status updates.
- Handle command failures.
- Interface with the micro-ROS communication layer.

Proposed node:

`robot_controller_node`

### 4.4 roboplay_sync_manager

**Purpose:** Coordinate scheduled execution across multiple robots.

Responsibilities:
- Manage synchronization requests.
- Collect readiness acknowledgements.
- Select common future execution times.
- Monitor execution deadlines.
- Detect missed execution events.
- Track timing differences.

Proposed node:

`sync_manager_node`

### 4.5 roboplay_scenario_manager

**Purpose:** Execute educational scenarios.

Responsibilities:
- Load scenario definitions.
- Validate participating robots.
- Manage scenario states.
- Assign robot actions.
- Coordinate scenario execution.
- Handle failures and cancellation.

Proposed node:

`scenario_manager_node`

Initial scenarios:
- Greeting.
- Storytelling.
- Traffic Safety.
- Solar System.
- Robot Orchestra.
- Interactive Quiz.

### 4.6 roboplay_bringup

**Purpose:** Provide launch files and system startup configuration.

Responsibilities:
- Launch required ROS 2 nodes.
- Load configuration files.
- Configure robot namespaces.
- Start simulation or hardware deployments.
- Provide system-level launch configurations.

Proposed launch files:

```text
roboplay_bringup/
├── launch/
│   ├── roboplay_system.launch.py
│   ├── simulation.launch.py
│   └── hardware.launch.py
└── config/
    ├── robots.yaml
    └── system.yaml
```

### 4.7 roboplay_description

**Purpose:** Describe the physical robot model.

Responsibilities:
- Maintain URDF/Xacro files.
- Define robot links and joints.
- Define visual and collision geometry.
- Define joint limits.
- Provide robot descriptions for simulation.

### 4.8 roboplay_gazebo

**Purpose:** Integrate ROBOPLAY 5 with Gazebo.

Responsibilities:
- Spawn robot models.
- Configure simulation environments.
- Validate joint movements.
- Test robot interactions.
- Support multi-robot simulation.

### 4.9 roboplay_ai

**Purpose:** Provide future AI-powered interaction capabilities.

Responsibilities:
- Speech-to-text integration.
- Text-to-speech integration.
- AI-generated educational content.
- Gesture recognition.
- Natural-language interaction.

AI-generated actions must pass through scenario validation and command safety checks before reaching robots.

## 5. ROS 2 Node Architecture

The initial node architecture is:

| Node | Package | Responsibility |
|---|---|---|
| `robot_manager_node` | robot_manager | Manage robot availability |
| `robot_controller_node` | robot_controller | Handle commands |
| `sync_manager_node` | sync_manager | Coordinate timing |
| `scenario_manager_node` | scenario_manager | Execute scenarios |

Additional nodes may be introduced when implementation requires them.

## 6. ROS 2 Topic Design

### 6.1 Robot-Specific Topics

Each robot uses a dedicated namespace.

| Topic | Direction | Purpose |
|---|---|---|
| `/robot_N/command` | Controller → Robot | Send commands |
| `/robot_N/status` | Robot → Controller | Report status |
| `/robot_N/heartbeat` | Robot → Controller | Report connectivity |
| `/robot_N/sensor_data` | Robot → Controller | Send sensor information |

`N` represents robot numbers 1 through 5.

### 6.2 Classroom Topics

| Topic | Purpose |
|---|---|
| `/classroom/scenario` | Selected scenario |
| `/classroom/start` | Start scenario |
| `/classroom/stop` | Stop scenario |
| `/classroom/status` | Overall execution status |

### 6.3 Synchronization Topics

Proposed topics:

- `/classroom/sync/prepare`
- `/classroom/sync/ready`
- `/classroom/sync/schedule`
- `/classroom/sync/result`

The final topic and interface design will be determined during implementation.

## 7. Services and Actions

### 7.1 Services

Services are intended for short request-response operations.

| Service | Purpose |
|---|---|
| `/robot_N/reset` | Reset a robot |
| `/robot_N/set_mode` | Change operating mode |
| `/classroom/load_scenario` | Load a scenario |

### 7.2 Actions

Actions are appropriate for long-running operations that require feedback, completion results or cancellation.

Proposed actions:

| Action | Purpose |
|---|---|
| `/robot_N/execute_action` | Execute a robot action |
| `/classroom/execute_scenario` | Execute an educational scenario |

## 8. Custom Interface Design

### RobotCommand.msg

Proposed logical fields:

```text
string robot_id
string command_id
string command
builtin_interfaces/Time execution_time
string parameters_json
uint8 priority
```

### RobotStatus.msg

```text
string robot_id
string state
string current_action
string error_code
string firmware_version
```

### RobotHeartbeat.msg

```text
string robot_id
builtin_interfaces/Time timestamp
bool connected
```

### ExecuteRobotAction.action

```text
# Goal
string robot_id
string command
builtin_interfaces/Time execution_time

---
# Result
bool success
string message

---
# Feedback
string execution_state
float32 progress
```

These are initial interface proposals. Field types, naming, validation and timing semantics must be reviewed before creating the actual interface package.

## 9. Namespace Management

Each robot must use a separate namespace.

```text
/robot_1
/robot_2
/robot_3
/robot_4
/robot_5
```

Namespaces prevent topic-name conflicts and allow reusable robot-control logic.

## 10. Configuration Files

Proposed configuration structure:

```text
config/
├── robots.yaml
├── system.yaml
├── synchronization.yaml
└── scenarios.yaml
```

Example `robots.yaml`:

```yaml
robots:
  robot_1:
    namespace: /robot_1
    enabled: true

  robot_2:
    namespace: /robot_2
    enabled: true

  robot_3:
    namespace: /robot_3
    enabled: true

  robot_4:
    namespace: /robot_4
    enabled: true

  robot_5:
    namespace: /robot_5
    enabled: true
```

## 11. Build System

The ROS 2 workspace will use `colcon` for building packages.

Basic workflow:

```bash
cd ~/ROBOPLAY-5/ros2_ws

colcon build

source install/setup.bash
```

For testing:

```bash
colcon test
colcon test-result --verbose
```

## 12. System Launch Architecture

The main launch file should start:

1. Robot Manager.
2. Robot Controller.
3. Synchronization Manager.
4. Scenario Manager.
5. micro-ROS Agent, when configured for hardware deployment.

Simulation launch should additionally start the Gazebo environment and robot models.

## 13. Development Order

ROS 2 implementation should follow this sequence:

1. Create the ROS 2 workspace.
2. Create `roboplay_interfaces`.
3. Implement basic robot status and command communication.
4. Create `roboplay_robot_manager`.
5. Create `roboplay_robot_controller`.
6. Integrate the micro-ROS Agent.
7. Create `roboplay_sync_manager`.
8. Create `roboplay_scenario_manager`.
9. Create robot description and Gazebo integration.
10. Create system launch files.
11. Integrate dashboard and AI modules.

## 14. Testing Requirements

Every package should be tested independently before complete system integration.

Testing should cover:
- Package compilation.
- Node startup.
- Topic communication.
- Message compatibility.
- Service requests.
- Action execution.
- Namespace isolation.
- Multi-robot coordination.
- Error handling.

## 15. Future Extensions

The ROS 2 architecture should allow:
- Additional robots.
- More educational scenarios.
- AI interaction nodes.
- Voice recognition.
- Gesture recognition.
- Advanced synchronization.
- Remote monitoring and control.

---

**Project:** ROBOPLAY 5  
**Document:** ROS 2 Package Structure  
**Status:** Initial ROS 2 architecture specification – subject to implementation and testing.