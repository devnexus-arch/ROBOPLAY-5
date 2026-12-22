# ROBOPLAY 5 – Hardware Design

## 1. Introduction

ROBOPLAY 5 consists of five interactive desktop robots. Each robot operates using an ESP32-S3 embedded controller and contains independently controlled electronic and mechanical components.

The hardware architecture is designed to support facial expressions, head and arm movements, audio output, visual feedback and user interaction.

The five robots will follow a common hardware design to simplify development, maintenance and replication.

## 2. Hardware Architecture

Each robot consists of the following subsystems:

1. Embedded Controller
2. Display System
3. Servo Motor System
4. Audio System
5. RGB Lighting System
6. User Interaction System
7. Power Distribution System

### 2.1 Individual Robot Architecture

```text
                ESP32-S3
                    |
       +------------+------------+
       |            |            |
     OLED         Servos        RGB LEDs
    Display       (4x)            |
       |            |             |
    Face          Head          Lighting
  Animation      and Arms
                    |
             Audio Amplifier
                    |
                 Speaker
                    |
           Touch Sensor / Buttons
```

## 3. Embedded Controller

**Selected controller:** ESP32-S3

Each robot will contain one ESP32-S3 development board.

Responsibilities:

- Execute embedded firmware.
- Communicate with the Jetson through micro-ROS.
- Control servo motors.
- Update OLED facial expressions.
- Control RGB LEDs.
- Manage audio playback.
- Read buttons and touch sensors.
- Monitor communication and robot status.

The exact ESP32-S3 development board model and pin allocation must be finalized before PCB design.

## 4. Display System

**Proposed component:** 1.3-inch OLED display.

Purpose:

- Display animated robot facial expressions.
- Show eyes and mouth animations.
- Display emotional states.
- Provide simple visual feedback.

Proposed expressions:

- Happy
- Sad
- Angry
- Surprised
- Neutral
- Sleeping

The display is expected to communicate with the ESP32-S3 through I2C or another interface supported by the selected display module.

The exact display controller and resolution must be verified before selecting the driver library.

## 5. Servo Motor System

Each robot is planned to use four SG90 servo motors.

### 5.1 Servo Allocation

| Servo | Function |
|---|---|
| Servo 1 | Head pan |
| Servo 2 | Head tilt |
| Servo 3 | Left arm movement |
| Servo 4 | Right arm movement |

### 5.2 Movement Capabilities

- Look left and right.
- Tilt head up and down.
- Raise left arm.
- Raise right arm.
- Perform waving gestures.
- Perform synchronized movements.

Servo movement limits must be configured according to the final mechanical assembly.

The design must avoid excessive load, mechanical obstruction and continuous operation beyond servo ratings.

## 6. Audio System

**Proposed components:**

- MAX98357A I2S audio amplifier.
- 4Ω, 3W speaker.

Purpose:

- Play recorded voice messages.
- Produce sound effects.
- Support educational storytelling.
- Provide audio feedback.

The ESP32-S3 will transmit audio data through I2S to the amplifier.

The final speaker and amplifier power requirements must be verified against the selected power supply.

## 7. RGB Lighting System

**Proposed component:** WS2812B addressable RGB LEDs.

Each robot will use approximately 2–4 RGB LEDs.

Purpose:

- Indicate robot operating states.
- Display different colours for emotional expressions.
- Provide synchronized lighting effects.
- Improve visual engagement.

The LED data connection must use an appropriate signal level and power arrangement.

## 8. User Interaction System

Each robot is planned to include:

| Component | Quantity | Purpose |
|---|---:|---|
| Push Buttons | 2 | Physical user input |
| TTP223 Touch Sensor | 1 | Touch interaction |

Possible interactions:

- Start an activity.
- Respond to a quiz.
- Trigger a greeting.
- Change robot expressions.
- Initiate an interactive scenario.

Button and touch inputs will be processed locally by the ESP32-S3.

## 9. Power Distribution Architecture

Power distribution is a critical part of the robot design.

The ESP32-S3, OLED, LEDs, amplifier and servos must receive suitable regulated power.

### 9.1 Proposed Power Architecture

```text
              5V DC INPUT
                   |
          +--------+--------+
          |                 |
      Logic Supply       Servo Supply
          |                 |
       ESP32-S3          Servo Rail
          |                 |
     +----+----+        +---+---+
     |    |    |        |   |   |
    OLED LEDs Audio   Head Arms
```

### 9.2 Power Requirements

- Do not power all four servos directly from the ESP32-S3.
- Use a separate suitably rated servo power rail.
- Maintain a common ground between the ESP32 and servo supply.
- Use suitable voltage regulation for each subsystem.
- Select supply current capacity based on the measured peak load.
- Add appropriate decoupling and protection components.
- Verify voltage stability during simultaneous servo and audio operation.

The final power supply rating will be calculated after component datasheets and current measurements are available.

## 10. Wiring and PCB Design

The electronics contributor will prepare:

- Complete circuit schematic.
- ESP32-S3 pin allocation.
- Servo connections.
- OLED interface connections.
- I2S audio connections.
- RGB LED connections.
- Button and touch sensor connections.
- Power distribution diagram.
- PCB design, if required.

All connections must be tested on a prototype before manufacturing a custom PCB.

## 11. Mechanical Integration

The electronics will be integrated into a common 3D-printed desktop robot enclosure.

Planned mechanical components:

- Robot head casing.
- OLED display mounting.
- Servo brackets.
- Neck assembly.
- Main body.
- Left and right arms.
- Base enclosure.
- Rear access cover.

Fusion 360 will be used for mechanical CAD design.

Mechanical design must consider:

- Servo mounting dimensions.
- Cable routing.
- Display visibility.
- Speaker openings.
- Heat dissipation.
- Access for maintenance.
- Stability during arm and head movement.

## 12. Preliminary Bill of Materials

### Per Robot

| Component | Quantity |
|---|---:|
| ESP32-S3 | 1 |
| OLED Display | 1 |
| SG90 Servo | 4 |
| RGB LED | 2–4 |
| MAX98357A | 1 |
| Speaker | 1 |
| Push Button | 2 |
| TTP223 Touch Sensor | 1 |

### Complete Five-Robot System

| Component | Quantity |
|---|---:|
| ESP32-S3 | 5 |
| OLED Display | 5 |
| SG90 Servo | 20 |
| RGB LED | 10–20 |
| MAX98357A | 5 |
| Speaker | 5 |
| Push Button | 10 |
| TTP223 Touch Sensor | 5 |

Additional requirements include power supplies, wiring, connectors, fasteners, prototype boards and 3D-printing materials.

## 13. Hardware Testing Plan

Each robot must undergo the following tests:

1. ESP32-S3 startup and stability.
2. OLED initialization and animation.
3. Individual servo movement.
4. Simultaneous servo movement.
5. RGB LED operation.
6. Audio playback.
7. Button and touch detection.
8. Power stability under peak load.
9. Wireless communication.
10. Integrated robot operation.

After one robot passes these tests, the design can be replicated for the remaining four robots.

## 14. Design Status

This document describes the proposed hardware design.

The following items remain subject to verification:

- Exact ESP32-S3 development board.
- OLED controller and resolution.
- Servo specifications and mechanical load.
- Power supply ratings.
- GPIO assignments.
- PCB design.
- Final enclosure dimensions.

**Project:** ROBOPLAY 5  
**Robot Count:** 5  
**Embedded Controller:** ESP32-S3  
**Mechanical Design:** Fusion 360  
**Manufacturing:** 3D Printing