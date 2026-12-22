# ROBOPLAY 5 – Interface Specification

## 1. Introduction

### 1.1 Purpose

This document defines the communication and hardware interfaces between the major components of ROBOPLAY 5.

The system consists of five ESP32-S3-controlled robots coordinated by a central NVIDIA Jetson running ROS 2.

### 1.2 Interface Architecture

The primary communication path is:

1. Dashboard communicates with the central application backend.
2. Backend communicates with the ROS 2 system.
3. ROS 2 communicates with the micro-ROS Agent.
4. micro-ROS Agent communicates with the five ESP32-S3 controllers.
5. Each ESP32-S3 controls its local hardware peripherals.

**Communication overview:**

```text
             WEB DASHBOARD
                  |
                  v
          APPLICATION BACKEND
                  |
                  v
          ROS 2 CONTROL SYSTEM
             NVIDIA JETSON
                  |
                  v
           micro-ROS Agent
                  |
           Wi-Fi / UDP
                  |
       +----------+----------+
       |          |          |
       v          v          v
    ESP32-S3   ESP32-S3   ESP32-S3
    Robot 1    Robot 2    Robot 3
       |          |          |
       +----------+----------+
                  |
             Robot 4 & 5
```

## 2. Central Controller Interface

The NVIDIA Jetson is responsible for:

- Running ROS 2 nodes.
- Managing robot identities and namespaces.
- Executing educational scenarios.
- Coordinating synchronized actions.
- Monitoring robot connectivity.
- Managing system-level safety and status.
- Providing interfaces to the dashboard.

### 2.1 ROS 2 Namespaces

Each robot shall have a unique namespace.

| Robot | Namespace |
|---|---|
| Robot 1 | `/robot_1` |
| Robot 2 | `/robot_2` |
| Robot 3 | `/robot_3` |
| Robot 4 | `/robot_4` |
| Robot 5 | `/robot_5` |

## 3. ROS 2 Topic Interfaces

The following topics are proposed for the initial implementation.

### 3.1 Robot-Specific Topics

| Topic | Direction | Purpose |
|---|---|---|
| `/robot_N/command` | Jetson → Robot | Send robot commands |
| `/robot_N/status` | Robot → Jetson | Report execution status |
| `/robot_N/heartbeat` | Robot → Jetson | Report connectivity |
| `/robot_N/sensor_data` | Robot → Jetson | Send sensor information |

`N` represents the robot number from 1 to 5.

### 3.2 Classroom Topics

| Topic | Direction | Purpose |
|---|---|---|
| `/classroom/scenario` | Controller → System | Select scenario |
| `/classroom/start` | Controller → System | Start scenario |
| `/classroom/stop` | Controller → System | Stop scenario |
| `/classroom/status` | System → Controller | Report overall status |

Exact message types and Quality of Service (QoS) settings will be finalized during ROS 2 implementation.

## 4. Command Interface

Robots will receive high-level commands rather than continuous low-level servo PWM values over the network.

### 4.1 Initial Command Set

| Command | Description |
|---|---|
| `WAVE` | Perform waving animation |
| `LOOK_LEFT` | Turn head left |
| `LOOK_RIGHT` | Turn head right |
| `LOOK_CENTER` | Return head to centre |
| `HAPPY` | Display happy expression |
| `SAD` | Display sad expression |
| `CELEBRATE` | Execute celebration animation |
| `PLAY_AUDIO` | Play selected audio |
| `STOP` | Stop current action |

The firmware shall validate commands before execution.

## 5. Command Message Structure

The following JSON is an illustrative logical message format, not a finalized ROS 2 message definition.

```json
{
  "robot_id": "robot_1",
  "command_id": "cmd_001",
  "command": "WAVE",
  "execution_time": 0,
  "parameters": {},
  "priority": 1
}
```

### Field Description

| Field | Purpose |
|---|---|
| `robot_id` | Target robot |
| `command_id` | Unique command identifier |
| `command` | Requested high-level action |
| `execution_time` | Scheduled execution time, if applicable |
| `parameters` | Optional command parameters |
| `priority` | Command priority |

The final implementation may use custom ROS 2 interfaces rather than JSON serialization.

## 6. Robot Status Interface

Each robot shall report its current operational status.

Proposed status fields:

- Robot identifier.
- Connection state.
- Current action.
- Execution state.
- Battery or power information, if measured.
- Error code.
- Firmware version.

Possible execution states:

- `BOOTING`
- `IDLE`
- `READY`
- `EXECUTING`
- `STOPPED`
- `ERROR`
- `DISCONNECTED`

## 7. micro-ROS Communication Interface

### 7.1 Communication Architecture

- ROS 2 runs on the NVIDIA Jetson.
- The micro-ROS Agent runs on the Jetson.
- ESP32-S3 controllers act as micro-ROS clients.
- Initial transport is planned over Wi-Fi using UDP.

### 7.2 Responsibilities

**Jetson:**
- Run the micro-ROS Agent.
- Manage ROS 2 communication.
- Send commands.
- Receive robot status.

**ESP32-S3:**
- Establish communication with the Agent.
- Subscribe to appropriate commands.
- Publish status and heartbeat information.
- Execute local actions.
- Handle communication failures.

Transport configuration and network reliability must be validated during prototyping.

## 8. Synchronization Interface

The system shall support scheduled execution across multiple robots.

Proposed sequence:

1. Scenario manager sends a preparation request.
2. Each participating robot prepares its action.
3. Each robot reports readiness.
4. Controller selects a common future execution time.
5. Robots execute their actions according to that schedule.
6. Robots report completion or failure.

Clock synchronization and execution timing must be validated experimentally.

Packet arrival time alone shall not be treated as the synchronization mechanism.

## 9. Hardware Interfaces

### 9.1 ESP32-S3 Peripheral Interfaces

| Peripheral | Proposed Interface |
|---|---|
| OLED display | I2C |
| Servo motors | PWM-compatible GPIO signals |
| WS2812B LEDs | Digital data output |
| MAX98357A amplifier | I2S |
| Push buttons | GPIO digital inputs |
| TTP223 touch sensor | GPIO digital input |

Exact GPIO assignments will be documented in a separate pin-mapping file after the selected ESP32-S3 board and peripheral modules are finalized.

### 9.2 Power Interface

- ESP32-S3 shall receive regulated power.
- Servos shall use a suitable separate power rail.
- Grounds shall be connected appropriately.
- Power supplies shall be sized for expected peak current.
- Voltage levels shall be checked for peripheral compatibility.

## 10. Dashboard Interface

The dashboard shall provide:

- Robot connection status.
- Robot selection.
- Individual robot commands.
- Group commands.
- Scenario selection.
- Scenario start and stop.
- Error and status monitoring.

The dashboard backend shall communicate with ROS 2 through a defined integration layer. A suitable interface such as a ROS 2 bridge or WebSocket-based service may be selected during implementation.

## 11. Error Handling

The system shall recognize and handle:

| Error | Expected Handling |
|---|---|
| Robot disconnected | Mark robot unavailable |
| Invalid command | Reject command and report error |
| Command timeout | Report execution failure |
| Servo error | Stop or restrict affected movement |
| Agent disconnected | Detect loss of communication |
| Scenario failure | Apply defined scenario recovery or stop policy |

## 12. Interface Validation

Each interface shall be validated independently.

Testing should include:

- ROS 2 topic communication.
- Message compatibility.
- micro-ROS connectivity.
- Command delivery.
- Status reporting.
- Hardware peripheral communication.
- Dashboard-to-ROS 2 communication.
- Multi-robot scheduled execution.

## 13. Future Extensions

The architecture should allow future integration of:

- Voice commands.
- AI-based interactions.
- Gesture recognition.
- Additional sensors.
- New educational scenarios.
- Additional robots.

---

**Project:** ROBOPLAY 5  
**Document:** Interface Specification  
**Status:** Initial interface proposal – subject to validation during implementation.