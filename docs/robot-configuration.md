# ROBOPLAY 5 – Robot Configuration

## 1. Introduction

This document defines the configuration structure for the five interactive robots in ROBOPLAY 5.

Each robot uses an ESP32-S3 microcontroller and communicates with the central NVIDIA Jetson controller through ROS 2 and micro-ROS.

The objective is to maintain consistent hardware and firmware while allowing each robot to be independently identified and configured.

## 2. Robot Identification

Every robot must have a unique identity.

| Robot | Robot ID | ROS 2 Namespace |
|---|---|---|
| Robot 1 | `robot_1` | `/robot_1` |
| Robot 2 | `robot_2` | `/robot_2` |
| Robot 3 | `robot_3` | `/robot_3` |
| Robot 4 | `robot_4` | `/robot_4` |
| Robot 5 | `robot_5` | `/robot_5` |

Robot identity must remain unique throughout the system.

## 3. Common Hardware Configuration

All five robots are expected to use the same basic hardware architecture.

| Component | Configuration | Purpose |
|---|---|---|
| Microcontroller | ESP32-S3 | Local control |
| Display | 1.3-inch OLED (provisional) | Facial expressions |
| Servo motors | 4 × SG90 (provisional) | Head and arm movement |
| RGB LEDs | 2–4 × WS2812B | Lighting effects |
| Audio amplifier | MAX98357A | Audio output |
| Speaker | 4Ω, 3W (provisional) | Sound playback |
| Buttons | 2 | User input |
| Touch sensor | TTP223 | Touch interaction |

The exact board, display controller, GPIO assignments and electrical ratings must be validated before finalizing firmware configuration.

## 4. Firmware Configuration Structure

The firmware should use a common codebase with separate configuration files for each robot.

Proposed structure:

```text
firmware/
└── roboplay_firmware/
    ├── src/
    ├── include/
    └── config/
        ├── robot_1/
        │   └── robot_config.h
        ├── robot_2/
        │   └── robot_config.h
        ├── robot_3/
        │   └── robot_config.h
        ├── robot_4/
        │   └── robot_config.h
        └── robot_5/
            └── robot_config.h
```

This structure is a proposed organization. The actual firmware build system must select the correct configuration during compilation.

## 5. Robot-Specific Configuration

Each robot configuration should contain:

- Robot ID.
- ROS 2 namespace.
- Network configuration reference.
- Hardware pin assignments.
- Servo calibration values.
- Display configuration.
- Audio configuration.
- Firmware version information.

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

This is an illustrative configuration. Actual pin definitions and library-specific settings will be added after hardware validation.

## 6. Network Configuration

Each robot must connect to the designated robot network.

Required configuration:

| Parameter | Description |
|---|---|
| Wi-Fi SSID | Robot network name |
| Wi-Fi Password | Network authentication |
| Agent IP Address | Jetson network address |
| Agent UDP Port | Configured micro-ROS Agent port |
| Robot ID | Unique robot identity |

Credentials must be stored outside public source control.

Recommended practices:

- Use a dedicated configuration mechanism for secrets.
- Avoid hardcoding passwords in source files.
- Keep the Jetson's network address consistent where possible.
- Verify network connectivity before starting scenarios.

## 7. ROS 2 Topic Configuration

Each robot shall use its own namespace.

Example for Robot 1:

```text
/robot_1/command
/robot_1/status
/robot_1/heartbeat
/robot_1/sensor_data
```

Example for Robot 2:

```text
/robot_2/command
/robot_2/status
/robot_2/heartbeat
/robot_2/sensor_data
```

The same naming pattern applies to Robots 3, 4 and 5.

## 8. Servo Configuration

Each robot is provisionally designed with four servo motors.

| Servo ID | Function |
|---|---|
| Servo 1 | Head pan |
| Servo 2 | Head tilt |
| Servo 3 | Left arm |
| Servo 4 | Right arm |

Each servo requires:

- GPIO assignment.
- Centre position.
- Minimum safe position.
- Maximum safe position.
- Movement speed or timing configuration.

Calibration values must be measured on the assembled robot. Do not assume that all five mechanical assemblies will have identical safe limits.

## 9. Display Configuration

Each robot uses an OLED display for facial expressions.

Initial display requirements:

- Boot animation.
- Idle face.
- Happy expression.
- Sad expression.
- Speaking animation.
- Celebration animation.
- Error indication.

Display resolution, controller model and I2C address must be confirmed from the selected display module.

## 10. Audio Configuration

The audio subsystem consists of:

- ESP32-S3 I2S interface.
- MAX98357A amplifier.
- Speaker.

Each robot should support:

- Startup sound.
- Greeting audio.
- Scenario-specific audio.
- Sound effects.

Audio volume and playback timing should be configurable.

## 11. LED Configuration

WS2812B LEDs will provide visual feedback.

Proposed effects:

| Effect | Purpose |
|---|---|
| Blue | Idle |
| Green | Ready |
| Yellow | Executing |
| Red | Error or warning |
| Rainbow | Celebration |

The colour scheme is provisional and may change during UI and behaviour design.

## 12. Robot Startup Sequence

Each robot should follow this startup process:

1. Initialize the ESP32-S3.
2. Load robot-specific configuration.
3. Initialize hardware peripherals.
4. Establish Wi-Fi connectivity.
5. Connect to the micro-ROS Agent.
6. Register ROS 2 communication interfaces.
7. Publish initial status.
8. Begin heartbeat transmission.
9. Enter the ready state after successful initialization.

If initialization fails, the robot should report an error where communication is available and keep actuators in a defined safe state.

## 13. Configuration Validation

Before deployment, verify:

- Unique robot identity.
- Correct namespace.
- Correct network settings.
- Correct Agent address and port.
- Correct hardware pin mapping.
- Valid servo calibration.
- OLED operation.
- Audio playback.
- LED operation.
- Heartbeat and status publication.

## 14. Future Configuration Extensions

The configuration system may later support:

- Different robot personalities.
- Robot-specific voice profiles.
- Different animation sets.
- Additional sensors.
- Per-robot calibration profiles.
- Hardware revision tracking.
- Remote configuration updates.

---

**Project:** ROBOPLAY 5  
**Document:** Robot Configuration  
**Status:** Initial configuration specification – exact hardware settings to be finalized after prototype validation.