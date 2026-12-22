# ROBOPLAY 5 – Hardware Integration Guide

## 1. Introduction

### 1.1 Purpose

This document defines the hardware integration and assembly process for ROBOPLAY 5.

Each robot consists of an ESP32-S3 controller, servo motors, OLED display, RGB LEDs, audio components, user input devices and a 3D-printed mechanical structure.

The five robots communicate with a central NVIDIA Jetson running ROS 2.

### 1.2 Integration Objectives

- Integrate all electronic components into one robot.
- Establish reliable power distribution.
- Connect hardware peripherals to the ESP32-S3.
- Integrate mechanical and electronic assemblies.
- Validate individual robot operation.
- Prepare the design for replication across five robots.

## 2. System Hardware Architecture

Each robot contains the following subsystems:

1. Controller subsystem – ESP32-S3.
2. Motion subsystem – Four servo motors.
3. Display subsystem – OLED display.
4. Lighting subsystem – WS2812B RGB LEDs.
5. Audio subsystem – MAX98357A and speaker.
6. Input subsystem – Push buttons and touch sensor.
7. Power subsystem – Regulated power distribution.
8. Mechanical subsystem – 3D-printed enclosure and moving assemblies.

## 3. Hardware Bill of Materials

The following is the provisional component list for one robot.

| Component | Quantity | Function |
|---|---:|---|
| ESP32-S3 development board | 1 | Main controller |
| 1.3-inch OLED | 1 | Facial expressions |
| SG90 servo motor | 4 | Head and arm movement |
| WS2812B RGB LED | 2–4 | Visual effects |
| MAX98357A amplifier | 1 | Audio amplification |
| 4Ω 3W speaker | 1 | Sound output |
| Push buttons | 2 | User input |
| TTP223 touch sensor | 1 | Touch interaction |
| Power connectors | As required | Power distribution |
| PCB or prototype board | 1 | Electronic integration |
| Jumper wires and connectors | As required | Electrical connections |
| Screws and fasteners | As required | Mechanical assembly |
| 3D-printed enclosure | 1 set | Robot structure |

Exact component models and quantities must be verified before purchasing and manufacturing.

## 4. ESP32-S3 Controller Integration

The ESP32-S3 acts as the local controller for each robot.

Its responsibilities include:

- Processing commands received from ROS 2.
- Controlling servo motors.
- Updating OLED expressions.
- Controlling RGB lighting.
- Managing audio playback.
- Reading user inputs.
- Reporting operational status.

The selected ESP32-S3 development board must be checked for available GPIO pins, peripheral compatibility and power requirements.

## 5. Servo Motor Integration

Each robot uses four servo motors.

| Servo | Mechanical Function |
|---|---|
| Servo 1 | Head pan |
| Servo 2 | Head tilt |
| Servo 3 | Left arm |
| Servo 4 | Right arm |

### Integration Procedure

1. Mount the servos in their designated mechanical positions.
2. Connect the servo signal wires to suitable ESP32-S3 GPIO pins.
3. Connect servo power to a separate regulated supply.
4. Connect the supply ground to the ESP32-S3 ground.
5. Verify the mechanical movement range.
6. Calibrate centre and safe movement limits.
7. Test each servo independently.

### Important Power Consideration

Servos must not be powered directly from the ESP32-S3 GPIO or its onboard 3.3V rail.

The servo power supply must be sized using the selected servo's stall current and the expected simultaneous load.

Use appropriate wiring, connectors and supply protection. Avoid abrupt mechanical stops and prolonged stall conditions.

## 6. OLED Display Integration

The OLED display provides the robot's animated face.

### Proposed Interface

- Communication: I2C.
- Controller: To be confirmed from the selected module.
- Supply voltage: Must match the display module specification.

### Integration Procedure

1. Connect the display's power and ground.
2. Connect SDA and SCL to suitable ESP32-S3 GPIO pins.
3. Confirm the I2C address.
4. Run an I2C detection test.
5. Display a basic test pattern.
6. Verify facial animations.

The display resolution, controller and I2C address must be confirmed before finalizing the PCB.

## 7. RGB LED Integration

WS2812B LEDs provide visual status and animation effects.

### Proposed Interface

- Data: Digital GPIO output.
- Power: Suitable regulated LED supply.
- Ground: Common reference with the controller.

### Integration Procedure

1. Connect LED power and ground.
2. Connect the data input to a suitable GPIO.
3. Verify voltage compatibility at the data input.
4. Use an appropriate level shifter if required.
5. Test individual LED colours.
6. Test animation patterns.

A suitable data-line resistor and power-line capacitor should be considered according to the LED manufacturer's guidance and the final circuit design.

## 8. Audio System Integration

The audio subsystem consists of:

- ESP32-S3.
- MAX98357A I2S amplifier.
- Speaker.

### Proposed Interface

| Signal | Function |
|---|---|
| BCLK | I2S bit clock |
| LRC / WS | I2S word select |
| DIN | I2S audio data |
| VIN | Amplifier power |
| GND | Ground |

### Integration Procedure

1. Connect the amplifier power supply according to its specifications.
2. Connect ESP32-S3 I2S signals.
3. Connect the speaker to the amplifier output.
4. Verify speaker impedance compatibility.
5. Run an audio playback test.
6. Check for distortion, noise and overheating.

Do not connect the speaker directly to an ESP32-S3 GPIO.

## 9. Input Device Integration

### Push Buttons

Each robot is expected to have two push buttons.

Possible functions:
- User interaction.
- Scenario input.
- Local control or reset, depending on the final design.

Configure appropriate pull-up or pull-down behaviour and implement software debouncing.

### TTP223 Touch Sensor

The touch sensor provides touch-based interaction.

Integration procedure:

1. Connect power and ground.
2. Connect the digital output to a suitable GPIO.
3. Verify the output state.
4. Test touch detection.
5. Integrate touch events with the firmware Input Manager.

## 10. Power Distribution Architecture

The robot requires separate consideration for controller, servo, display, LED and audio power requirements.

### Proposed Power Architecture

```text
             MAIN DC INPUT
                   |
             POWER DISTRIBUTION
                   |
          +--------+---------+
          |                  |
          v                  v
     REGULATED LOGIC     SERVO SUPPLY
        SUPPLY                |
          |             +-----+-----+
          |             |     |     |
          v             v     v     v
       ESP32-S3       SERVO1 SERVO2 SERVO3
          |                         SERVO4
     +----+-----+
     |    |     |
     v    v     v
   OLED  LED  AUDIO
```

The actual power architecture must account for the selected components and their voltage requirements.

### Power Design Rules

- Calculate maximum expected current before selecting a power supply.
- Consider simultaneous servo movement.
- Avoid powering servos from the ESP32-S3 development board.
- Use suitable regulators for logic and peripherals.
- Ensure appropriate common grounding.
- Add suitable overcurrent and reverse-polarity protection.
- Verify supply voltage under load.
- Keep high-current servo wiring separate from sensitive signal wiring where practical.

A 5V, 4A supply may be considered as an initial estimate, but it must not be treated as a final specification until the actual load is calculated.

## 11. Mechanical Integration

The robot enclosure will be designed using Fusion 360.

### Proposed Mechanical Components

- Robot base.
- Main body.
- Head enclosure.
- Left and right arms.
- Servo mounting brackets.
- OLED mounting section.
- Speaker enclosure.
- Electronics mounting area.

### Assembly Considerations

- Provide sufficient internal space for wiring.
- Allow access to USB and programming connections.
- Provide ventilation where required.
- Ensure servos are securely mounted.
- Prevent cables from interfering with moving joints.
- Make electronic components accessible for maintenance.
- Avoid excessive mechanical loading on servo shafts.

The preliminary robot height of approximately 15–18 cm is a design target, not a finalized dimension.

## 12. PCB Integration

After validating the first prototype using development boards and suitable wiring, a custom PCB may be designed.

The PCB should consider:

- ESP32-S3 connections.
- Servo signal connectors.
- Regulated power inputs.
- OLED I2C interface.
- I2S audio interface.
- RGB LED connector.
- Button and touch inputs.
- Programming and debugging access.
- Power protection.

High-current servo paths must be designed appropriately and should not rely on narrow signal traces.

## 13. Wiring and Cable Management

- Use labelled connectors.
- Separate power and signal wiring where practical.
- Secure cables inside the enclosure.
- Provide strain relief.
- Avoid wires near moving servo mechanisms.
- Verify connector polarity before powering the system.
- Maintain a wiring diagram for every hardware revision.

## 14. Hardware Assembly Sequence

The first robot should be assembled and validated before replicating the design.

### Assembly Order

1. Verify all components.
2. Assemble the mechanical base.
3. Install the ESP32-S3 mounting arrangement.
4. Install the servo motors.
5. Assemble head and arm mechanisms.
6. Mount the OLED display.
7. Install the RGB LEDs.
8. Install the speaker and amplifier.
9. Install buttons and touch sensor.
10. Complete power and signal wiring.
11. Inspect all connections.
12. Flash initial firmware.
13. Perform individual component tests.
14. Perform complete robot integration tests.

## 15. Hardware Validation Checklist

### Controller
- [ ] ESP32-S3 boots correctly.
- [ ] Programming interface works.
- [ ] Power supply is stable.

### Motion
- [ ] Four servos are connected.
- [ ] Servo directions are correct.
- [ ] Mechanical limits are validated.
- [ ] No unwanted mechanical interference.

### Display and Lighting
- [ ] OLED initializes correctly.
- [ ] Facial expressions render.
- [ ] RGB LEDs operate correctly.

### Audio
- [ ] I2S communication works.
- [ ] Speaker produces clear output.
- [ ] No excessive distortion or heating.

### Input
- [ ] Both buttons are detected.
- [ ] Touch sensor operates correctly.

### System
- [ ] Wiring inspection completed.
- [ ] Power distribution tested under load.
- [ ] Firmware communicates with ROS 2.
- [ ] Emergency-stop behaviour validated.

## 16. Replication Across Five Robots

After the first robot passes hardware validation:

1. Freeze the validated hardware design.
2. Finalize the wiring diagram.
3. Record component models and revisions.
4. Finalize the BOM.
5. Replicate the mechanical assembly.
6. Configure unique robot identities.
7. Flash the appropriate firmware configuration.
8. Calibrate each robot individually.
9. Validate all five robots together.

Each robot must undergo individual testing even if all five use identical hardware.

## 17. Future Hardware Improvements

Potential future extensions include:

- Custom PCB.
- Improved servo mechanisms.
- Additional sensors.
- Battery-powered operation.
- Charging and power monitoring.
- Improved speaker enclosure.
- Modular electronics.
- Easier mechanical servicing.

---

**Project:** ROBOPLAY 5  
**Document:** Hardware Integration Guide  
**Status:** Initial integration plan – final electrical and mechanical specifications require prototype validation.