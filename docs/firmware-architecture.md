# ROBOPLAY 5 – Firmware Architecture

## 1. Introduction

### 1.1 Purpose

This document defines the firmware architecture for the five interactive robots in ROBOPLAY 5.

Each robot uses an ESP32-S3 microcontroller responsible for local hardware control, communication with the central ROS 2 system, and execution of robot actions.

### 1.2 Design Objectives

- Maintain a modular firmware architecture.
- Use a common firmware codebase for all five robots.
- Support robot-specific configuration.
- Integrate micro-ROS communication.
- Control motors, displays, LEDs and audio.
- Provide reliable command execution.
- Implement local safety mechanisms.
- Support future hardware and software extensions.

## 2. Firmware Architecture Overview

The firmware is divided into independent functional modules.

```text
             ESP32-S3
                 |
       +---------+----------+
       |                    |
       v                    v
  COMMUNICATION         APPLICATION
    MANAGER              MANAGER
       |                    |
       |             +------+------+
       |             |             |
       |             v             v
       |         COMMAND       STATUS
       |         HANDLER       MANAGER
       |
       v
  MICRO-ROS CLIENT
       |
       v
  HARDWARE CONTROL LAYER
       |
  +----+------+-------+-------+
  |           |       |       |
  v           v       v       v
SERVO       OLED     LED    AUDIO
CONTROL    MANAGER  MANAGER  MANAGER
  |
  v
INPUT MANAGER
  |
  v
SAFETY MANAGER
```

This is a logical architecture. The final task scheduling and module dependencies will be determined during implementation.

## 3. Firmware Directory Structure

Proposed structure:

```text
firmware/
└── roboplay_firmware/
    ├── src/
    │   ├── main.cpp
    │   ├── communication_manager.cpp
    │   ├── command_handler.cpp
    │   ├── servo_controller.cpp
    │   ├── display_manager.cpp
    │   ├── led_manager.cpp
    │   ├── audio_manager.cpp
    │   ├── input_manager.cpp
    │   ├── status_manager.cpp
    │   └── safety_manager.cpp
    │
    ├── include/
    │   ├── communication_manager.h
    │   ├── command_handler.h
    │   ├── servo_controller.h
    │   ├── display_manager.h
    │   ├── led_manager.h
    │   ├── audio_manager.h
    │   ├── input_manager.h
    │   ├── status_manager.h
    │   └── safety_manager.h
    │
    └── config/
        ├── robot_1/
        ├── robot_2/
        ├── robot_3/
        ├── robot_4/
        └── robot_5/
```

The actual build-system files and configuration-selection mechanism will be added during firmware implementation.

## 4. Firmware Modules

### 4.1 Main Application

**File:** `main.cpp`

Responsibilities:
- Initialize the ESP32-S3.
- Load robot configuration.
- Initialize hardware modules.
- Establish network connectivity.
- Start the micro-ROS client.
- Initialize safety mechanisms.
- Start application tasks.

### 4.2 Communication Manager

**Files:** `communication_manager.h`, `communication_manager.cpp`

Responsibilities:
- Establish Wi-Fi connectivity.
- Connect to the micro-ROS Agent.
- Subscribe to robot command interfaces.
- Publish robot status.
- Publish heartbeat information.
- Handle communication failures.
- Attempt reconnection.

### 4.3 Command Handler

**Files:** `command_handler.h`, `command_handler.cpp`

Responsibilities:
- Receive high-level commands.
- Validate command identifiers.
- Check command parameters.
- Reject unsupported commands.
- Pass valid commands to the appropriate module.
- Prevent unsafe or conflicting actions.

Initial supported commands:

| Command | Function |
|---|---|
| `WAVE` | Execute waving animation |
| `LOOK_LEFT` | Move head left |
| `LOOK_RIGHT` | Move head right |
| `LOOK_CENTER` | Centre the head |
| `HAPPY` | Display happy expression |
| `SAD` | Display sad expression |
| `CELEBRATE` | Execute celebration animation |
| `PLAY_AUDIO` | Play selected audio |
| `STOP` | Stop active actions |

### 4.4 Servo Controller

**Files:** `servo_controller.h`, `servo_controller.cpp`

Controls four servo motors:

| Servo | Function |
|---|---|
| Servo 1 | Head pan |
| Servo 2 | Head tilt |
| Servo 3 | Left arm |
| Servo 4 | Right arm |

Responsibilities:
- Servo initialization.
- Position control.
- Movement limits.
- Calibration.
- Smooth movement profiles.
- Action completion reporting.

Servo limits must be configured based on actual mechanical assembly and testing.

### 4.5 Display Manager

**Files:** `display_manager.h`, `display_manager.cpp`

Controls the OLED display.

Responsibilities:
- Initialize the display.
- Render facial expressions.
- Display animation frames.
- Display status information.
- Display error indications.

Initial expressions:

- Idle.
- Happy.
- Sad.
- Speaking.
- Surprised.
- Celebrating.
- Error.

### 4.6 LED Manager

**Files:** `led_manager.h`, `led_manager.cpp`

Controls WS2812B RGB LEDs.

Responsibilities:
- LED initialization.
- Colour control.
- Animation patterns.
- Status indication.
- Scenario-specific lighting effects.

### 4.7 Audio Manager

**Files:** `audio_manager.h`, `audio_manager.cpp`

Controls audio playback using the ESP32-S3 I2S interface, MAX98357A amplifier and speaker.

Responsibilities:
- I2S initialization.
- Audio playback.
- Volume control.
- Audio file selection.
- Playback completion reporting.
- Audio error handling.

Audio assets and supported formats will be finalized during implementation.

### 4.8 Input Manager

**Files:** `input_manager.h`, `input_manager.cpp`

Handles:
- Push buttons.
- Touch sensor.
- Input debouncing.
- Input event generation.
- User interaction reporting.

### 4.9 Status Manager

**Files:** `status_manager.h`, `status_manager.cpp`

Maintains robot operational information.

Proposed states:

- `BOOTING`
- `IDLE`
- `READY`
- `EXECUTING`
- `STOPPED`
- `ERROR`

Responsibilities:
- Track current robot state.
- Track current action.
- Report execution completion.
- Publish diagnostic information.

### 4.10 Safety Manager

**Files:** `safety_manager.h`, `safety_manager.cpp`

Responsibilities:
- Validate actuator movement limits.
- Handle emergency-stop requests.
- Detect critical subsystem failures.
- Prevent invalid commands.
- Define safe behaviour after communication loss.
- Coordinate controlled recovery.

Safety behaviour must be implemented locally and must not rely exclusively on the Jetson or Wi-Fi.

## 5. Communication Architecture

Each ESP32-S3 uses micro-ROS to communicate with the central ROS 2 system.

Proposed communication:

**Subscriptions:**
- `/<robot_id>/command`

**Publishers:**
- `/<robot_id>/status`
- `/<robot_id>/heartbeat`
- `/<robot_id>/sensor_data`

The final message types will follow the definitions in `roboplay_interfaces`.

## 6. Robot Configuration

A single firmware codebase should support all five robots.

Each build must select the correct configuration.

Example logical configuration:

```cpp
#define ROBOT_ID "robot_1"
#define ROBOT_NAMESPACE "/robot_1"

#define SERVO_COUNT 4
#define LED_COUNT 4

#define ENABLE_OLED true
#define ENABLE_AUDIO true
#define ENABLE_TOUCH true
```

Robot-specific settings may include:

- Robot identity.
- Namespace.
- GPIO assignments.
- Servo calibration.
- LED count.
- Display configuration.
- Network configuration.

Credentials must not be stored in the public repository.

## 7. Firmware Execution Model

The firmware should use a non-blocking execution model wherever practical.

Proposed tasks:

| Task | Responsibility |
|---|---|
| Communication task | micro-ROS communication |
| Command task | Command processing |
| Servo task | Movement execution |
| Display task | OLED updates |
| Audio task | Audio playback |
| Input task | Button and touch processing |
| Status task | Heartbeat and diagnostics |
| Safety task | Safety monitoring |

These are logical tasks, not a commitment to create one FreeRTOS task for every module. Task allocation and priorities will be selected after measuring ESP32-S3 memory and timing requirements.

## 8. Command Execution Workflow

1. ESP32-S3 receives a command.
2. Command Handler validates the request.
3. Safety Manager checks applicable restrictions.
4. The command is assigned to the appropriate hardware module.
5. The action is executed.
6. Status Manager updates the robot state.
7. Communication Manager publishes execution feedback.

## 9. Error Handling

| Error | Expected Behaviour |
|---|---|
| Wi-Fi disconnection | Enter communication recovery mode |
| micro-ROS Agent unavailable | Attempt reconnection |
| Invalid command | Reject and report error |
| Servo fault | Stop or restrict affected movement |
| OLED failure | Report display error if communication is available |
| Audio failure | Report audio error |
| Critical internal failure | Enter defined safe state |

## 10. Power and Hardware Considerations

- ESP32-S3 must receive regulated power.
- Servos must use a separately sized supply rail.
- Common grounding must be implemented appropriately.
- GPIO voltage limits must be respected.
- Peripheral power requirements must be verified.
- Servo peak current must be considered.
- Hardware faults must not cause uncontrolled actuator movement.

## 11. Firmware Testing

Testing should include:

### Unit Testing
- Command parsing.
- Servo movement limits.
- Display rendering.
- LED patterns.
- Audio selection.
- Input handling.
- State transitions.

### Integration Testing
- ESP32-S3 with all peripherals.
- Wi-Fi connectivity.
- micro-ROS communication.
- Command execution.
- Status publication.

### System Testing
- Complete robot operation.
- Scheduled action execution.
- Communication loss and recovery.
- Emergency-stop behaviour.
- Long-duration operation.

## 12. Firmware Development Order

1. Initialize ESP32-S3.
2. Validate basic GPIO and peripheral connections.
3. Implement servo control.
4. Implement OLED display.
5. Implement RGB LED control.
6. Implement audio playback.
7. Implement input handling.
8. Implement micro-ROS communication.
9. Integrate command handling.
10. Implement status reporting.
11. Implement safety mechanisms.
12. Test the complete robot.
13. Replicate the validated firmware across five robots.

## 13. Future Extensions

The firmware architecture should support:

- Additional sensors.
- Voice interaction.
- Gesture-based control.
- New animations.
- Advanced audio features.
- Robot personality configurations.
- Over-the-air firmware updates, subject to security and recovery validation.

---

**Project:** ROBOPLAY 5  
**Document:** Firmware Architecture  
**Status:** Initial firmware architecture – subject to hardware validation and implementation.