# ROBOPLAY 5 – Communication Protocol

## 1. Introduction

This document defines the communication protocol between the central NVIDIA Jetson controller and the five ESP32-S3-based robots in the ROBOPLAY 5 ecosystem.

The system uses ROS 2 as its primary communication middleware and micro-ROS to connect embedded ESP32 controllers to the ROS 2 network.

The protocol defines command delivery, robot status reporting, acknowledgements, heartbeat monitoring, synchronization and error handling.

## 2. Communication Architecture

### 2.1 Communication Components

| Component | Responsibility |
|---|---|
| NVIDIA Jetson | Central coordination |
| ROS 2 | Robotics communication middleware |
| micro-ROS Agent | Connects embedded clients to ROS 2 |
| Wi-Fi Router | Local wireless network |
| ESP32-S3 | Local robot controller |

### 2.2 Communication Flow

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
 Robot 1   Robot 2   Robot 3
 ESP32     ESP32     ESP32
    |         |         |
 Robot 4   Robot 5
 ESP32     ESP32
```

### 2.3 Communication Transport

The initial implementation will use micro-ROS over Wi-Fi with UDP transport, subject to compatibility and integration testing.

The micro-ROS Agent will run on the Jetson.

## 3. Robot Identification

Every robot must have a unique identifier.

| Robot | Robot ID | ROS 2 Namespace |
|---|---|---|
| Robot 1 | `robot_1` | `/robot_1` |
| Robot 2 | `robot_2` | `/robot_2` |
| Robot 3 | `robot_3` | `/robot_3` |
| Robot 4 | `robot_4` | `/robot_4` |
| Robot 5 | `robot_5` | `/robot_5` |

Robot identification should be configured locally on each ESP32.

## 4. ROS 2 Topic Structure

### 4.1 Robot-Specific Topics

Each robot will have independent command and status topics.

| Topic | Direction | Purpose |
|---|---|---|
| `/robot_N/command` | Jetson → ESP32 | Send robot commands |
| `/robot_N/status` | ESP32 → Jetson | Report execution status |
| `/robot_N/heartbeat` | ESP32 → Jetson | Report connectivity |
| `/robot_N/sensor_data` | ESP32 → Jetson | Publish sensor information |

`N` represents robot IDs from 1 to 5.

### 4.2 Classroom-Level Topics

| Topic | Purpose |
|---|---|
| `/classroom/scenario` | Scenario information |
| `/classroom/start` | Coordinated start request |
| `/classroom/stop` | Stop active scenario |
| `/classroom/status` | Overall system status |

The exact ROS 2 message types and QoS profiles will be defined during interface implementation.

## 5. Robot Command Protocol

The Jetson sends high-level commands to the ESP32.

### 5.1 Supported Command Types

| Command | Description |
|---|---|
| `WAVE` | Move an arm in a waving motion |
| `LOOK_LEFT` | Rotate head towards the left |
| `LOOK_RIGHT` | Rotate head towards the right |
| `LOOK_CENTER` | Return head to the center |
| `HAPPY` | Display a happy facial expression |
| `SAD` | Display a sad facial expression |
| `CELEBRATE` | Execute a celebration animation |
| `PLAY_AUDIO` | Play a selected audio file |
| `STOP` | Stop the current action |

These are initial high-level command identifiers. The final command set may expand during development.

### 5.2 Proposed Command Message

```json
{
  "robot_id": "robot_1",
  "command_id": "cmd_001",
  "command": "WAVE",
  "parameters": {
    "arm": "right",
    "duration_ms": 2000
  },
  "execution_time_ms": 0
}
```

Field descriptions:

| Field | Description |
|---|---|
| `robot_id` | Target robot |
| `command_id` | Unique command identifier |
| `command` | Requested action |
| `parameters` | Command-specific parameters |
| `execution_time_ms` | Scheduled execution time; zero means execute as soon as accepted |

This is a logical message example. The actual ROS 2 implementation will use typed messages rather than transmitting arbitrary JSON strings.

## 6. Robot Status Protocol

Each ESP32 must report its current operating status.

### 6.1 Status Message

```json
{
  "robot_id": "robot_1",
  "status": "EXECUTING",
  "current_action": "WAVE",
  "battery_level": -1,
  "error_code": 0
}
```

### 6.2 Status Types

| Status | Meaning |
|---|---|
| `BOOTING` | Robot is starting |
| `IDLE` | Robot is ready |
| `READY` | Robot is prepared for a scheduled action |
| `EXECUTING` | Robot is performing an action |
| `COMPLETED` | Action completed |
| `ERROR` | An error occurred |
| `DISCONNECTED` | Communication lost, as detected by the central controller |
| `SAFE_STATE` | Robot entered its predefined safe state |

A battery reading of `-1` means battery monitoring is not implemented or available.

## 7. Command Acknowledgement

Every accepted command should receive an acknowledgement.

### 7.1 Acknowledgement Message

```json
{
  "robot_id": "robot_1",
  "command_id": "cmd_001",
  "acknowledgement": "ACCEPTED",
  "message": "Command accepted"
}
```

### 7.2 Acknowledgement Types

| Type | Meaning |
|---|---|
| `ACCEPTED` | Command accepted for execution |
| `REJECTED` | Command rejected |
| `COMPLETED` | Command finished |
| `FAILED` | Command execution failed |

A command acknowledgement does not mean that the physical action has completed. Completion must be reported separately.

## 8. Heartbeat Mechanism

Heartbeat messages monitor robot connectivity.

### 8.1 Proposed Heartbeat Configuration

- Initial heartbeat interval: 1 second.
- Initial timeout threshold: 3 seconds.
- Each ESP32 periodically publishes its heartbeat.
- The Jetson monitors the latest heartbeat from each robot.

These values are initial design parameters and must be tuned during testing.

### 8.2 Heartbeat Example

```json
{
  "robot_id": "robot_1",
  "sequence_number": 105,
  "uptime_ms": 120000
}
```

### 8.3 Communication Failure

If the Jetson does not receive a heartbeat within the configured timeout:

1. Mark the robot as disconnected.
2. Notify the robot manager.
3. Apply the active scenario's recovery policy.
4. Avoid scheduling new actions for that robot.
5. Restore normal operation after reconnection and readiness verification.

The ESP32 should independently monitor communication loss and enter its configured safe state when required.

## 9. Multi-Robot Synchronization Protocol

ROBOPLAY 5 must support coordinated actions across all five robots.

### 9.1 Synchronization Sequence

1. Scenario manager selects an activity.
2. Jetson sends preparation commands to all robots.
3. Each robot validates its hardware readiness.
4. Each robot publishes a READY acknowledgement.
5. Synchronization manager verifies readiness.
6. Jetson distributes a common future execution time.
7. Robots execute the scheduled actions locally.
8. Robots report completion status.

### 9.2 Example

For a synchronized greeting:

| Robot | Scheduled Action |
|---|---|
| Robot 1 | Raise right arm |
| Robot 2 | Display HAPPY |
| Robot 3 | Play greeting audio |
| Robot 4 | Raise left arm |
| Robot 5 | Display CELEBRATE |

All robots should use a common time reference to execute their assigned actions.

### 9.3 Synchronization Requirements

- Use a synchronized clock or agreed time reference.
- Do not rely on simultaneous packet arrival.
- Include a common execution timestamp.
- Confirm readiness before starting.
- Define a policy for late or unavailable robots.
- Support cancellation of scheduled actions.

The clock synchronization method and acceptable timing tolerance will be selected and validated during implementation.

## 10. Error Handling

The protocol should define error responses for:

| Error | Description |
|---|---|
| `E001` | Invalid command |
| `E002` | Invalid parameters |
| `E003` | Servo control failure |
| `E004` | Display initialization failure |
| `E005` | Audio playback failure |
| `E006` | Communication timeout |
| `E007` | Command execution failure |
| `E008` | Robot not ready |

The ESP32 should report errors to the Jetson through its status interface.

## 11. Safety and Stop Commands

A stop command must take priority over ordinary movement commands.

When a stop request is received:

- Stop or safely interrupt the current action.
- Prevent execution of pending movement commands.
- Move actuators to a predefined safe condition where appropriate.
- Report the updated status.

The implementation should also provide a local means of stopping unsafe movement. A software stop command alone should not be treated as a complete hardware emergency-stop solution.

## 12. Future Enhancements

The communication protocol may later support:

- Voice interaction events.
- AI-generated scenario instructions.
- Sensor data streaming.
- Gesture recognition events.
- Dynamic robot role assignment.
- Advanced synchronization.
- Battery and power monitoring.
- Additional robots and peripherals.

## 13. Implementation Status

This document defines the initial communication contract.

The following details remain subject to implementation and testing:

- Final ROS 2 message definitions.
- QoS profiles.
- UDP transport configuration.
- Clock synchronization method.
- Heartbeat and timeout tuning.
- Command execution timing.
- Error recovery policies.

**Project:** ROBOPLAY 5  
**Central Controller:** NVIDIA Jetson  
**Embedded Controllers:** ESP32-S3 × 5  
**Middleware:** ROS 2 and micro-ROS  
**Communication:** Initial design based on Wi-Fi and UDP