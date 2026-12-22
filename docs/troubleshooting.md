# ROBOPLAY 5 – Troubleshooting Guide

## 1. Introduction

This document provides troubleshooting procedures for the ROBOPLAY 5 multi-robot educational platform.

It covers common issues related to:

- ROS 2
- micro-ROS
- ESP32-S3 firmware
- Wi-Fi communication
- Servo motors
- OLED displays
- Audio systems
- Power distribution
- Multi-robot synchronization
- Dashboard integration

This document will be updated as development and testing progress.

---

## 2. ROS 2 Troubleshooting

### 2.1 ROS 2 Command Not Found

**Possible causes:**
- ROS 2 is not installed.
- ROS 2 environment has not been sourced.
- Incorrect ROS 2 distribution.

**Suggested checks:**

```bash
echo $ROS_DISTRO
```

Source the installed distribution:

```bash
source /opt/ros/$ROS_DISTRO/setup.bash
```

Verify:

```bash
ros2 --help
```

### 2.2 ROS 2 Nodes Not Communicating

**Possible causes:**
- Nodes are not running.
- Topic names do not match.
- Different ROS domain IDs.
- Incorrect QoS settings.
- Network configuration problems.

**Diagnostic commands:**

```bash
ros2 node list
ros2 topic list
ros2 topic info /robot_1/command
ros2 topic echo /robot_1/status
```

Check the ROS domain ID:

```bash
echo $ROS_DOMAIN_ID
```

All devices intended to communicate must use compatible ROS 2 domain settings.

### 2.3 ROS 2 Package Not Found

**Possible causes:**
- Package has not been built.
- Workspace has not been sourced.
- Incorrect package name.

**Suggested solution:**

```bash
cd ~/roboplay-5/ros2_ws

colcon build

source install/setup.bash

ros2 pkg list
```

---

## 3. micro-ROS Troubleshooting

### 3.1 ESP32 Cannot Connect to micro-ROS Agent

**Possible causes:**
- Agent is not running.
- Incorrect Jetson IP address.
- Incorrect UDP port.
- Wi-Fi connection failure.
- Firewall restrictions.

**Diagnostic checks:**

On Jetson:

```bash
ip addr
```

Start the micro-ROS Agent using the transport and port configured for the project.

For example, when using UDP:

```bash
ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888
```

Verify the configured address, port and transport on the ESP32.

### 3.2 ESP32 Connects but Topics Are Missing

**Possible causes:**
- Firmware initialization failure.
- Incorrect ROS 2 topic configuration.
- micro-ROS client setup issue.
- Message type mismatch.

**Suggested checks:**

```bash
ros2 node list
ros2 topic list
ros2 topic info /robot_1/status
```

Verify the firmware and Agent logs.

---

## 4. ESP32-S3 Firmware Troubleshooting

### 4.1 ESP32 Not Detected by Computer

**Possible causes:**
- USB cable supports charging only.
- Missing USB driver.
- Incorrect USB port.
- Board configuration problem.

**Suggested checks:**

- Try a known data-capable USB cable.
- Check the operating system's device manager.
- Verify the selected serial port.
- Check the ESP32-S3 board configuration.

### 4.2 Firmware Upload Failure

**Possible causes:**
- Incorrect board selection.
- Incorrect serial port.
- Boot mode issue.
- Another application using the serial port.

**Suggested checks:**

- Verify the board model.
- Select the correct serial port.
- Close other serial-monitor applications.
- Enter download mode if required by the board.
- Check USB connectivity.

---

## 5. Servo Motor Troubleshooting

### 5.1 Servo Not Moving

**Possible causes:**
- Incorrect wiring.
- Insufficient power.
- Incorrect PWM configuration.
- Mechanical obstruction.
- Damaged servo.

**Suggested checks:**

- Verify servo signal, VCC and GND connections.
- Verify the servo supply voltage.
- Test one servo independently.
- Check PWM frequency and pulse-width configuration.
- Check for mechanical obstruction.

### 5.2 ESP32 Resets When Servos Move

**Possible causes:**
- Servo current exceeds the power supply capacity.
- Voltage drops during movement.
- Poor grounding.
- Inadequate power distribution.

**Suggested solution:**

- Use a separate regulated servo supply.
- Connect the ESP32 and servo supply grounds.
- Verify peak current requirements.
- Add suitable bulk capacitance near the servo supply.
- Test simultaneous servo operation.

Never power all four servos directly from the ESP32 board.

---

## 6. OLED Display Troubleshooting

### 6.1 OLED Not Displaying Anything

**Possible causes:**
- Incorrect I2C wiring.
- Incorrect I2C address.
- Unsupported display controller.
- Incorrect display initialization.

**Suggested checks:**

- Verify SDA and SCL connections.
- Verify supply voltage.
- Run an I2C scanner.
- Check the display controller and library compatibility.
- Verify display resolution and initialization settings.

### 6.2 OLED Flickering or Unexpected Output

**Possible causes:**
- Power instability.
- Incorrect display refresh logic.
- Memory or buffer problems.
- I2C communication errors.

Check power stability and test the display independently before integrating other peripherals.

---

## 7. Audio System Troubleshooting

### 7.1 No Audio Output

**Possible causes:**
- Incorrect I2S pin configuration.
- Amplifier wiring problem.
- Incorrect audio format.
- Speaker connection failure.
- Insufficient power.

**Suggested checks:**

- Verify I2S clock, word-select and data connections.
- Verify amplifier power and ground.
- Check audio sample rate and format.
- Test the speaker independently.
- Verify speaker impedance and amplifier compatibility.

### 7.2 Audio Distortion

**Possible causes:**
- Supply voltage instability.
- Incorrect gain.
- Audio clipping.
- Poor grounding.
- Incorrect audio format.

Test at a lower output level and verify the power supply under load.

---

## 8. RGB LED Troubleshooting

### 8.1 RGB LEDs Not Lighting Up

**Possible causes:**
- Incorrect data connection.
- Incorrect LED type.
- Incorrect LED library configuration.
- Insufficient power.
- Incorrect signal voltage.

**Suggested checks:**

- Verify the LED power supply.
- Verify data input and ground.
- Confirm the LED chipset.
- Verify the configured GPIO.
- Check signal-level compatibility.

### 8.2 Incorrect LED Colours

Check the LED colour order configuration and verify the selected LED library settings.

---

## 9. Wi-Fi and Network Troubleshooting

### 9.1 ESP32 Cannot Connect to Wi-Fi

**Possible causes:**
- Incorrect SSID or password.
- Weak signal.
- Router configuration.
- Unsupported Wi-Fi settings.
- Incorrect IP configuration.

**Suggested checks:**

- Verify network credentials.
- Check signal strength.
- Confirm the router is operating correctly.
- Verify that the ESP32 and Jetson are on a compatible network.
- Check IP address assignment.

### 9.2 Intermittent Communication

**Possible causes:**
- Network congestion.
- Weak signal.
- Router limitations.
- Power instability.
- Packet loss.

**Suggested checks:**

- Monitor heartbeat messages.
- Check signal strength.
- Test one robot at a time.
- Monitor Agent logs.
- Test all five robots together.

---

## 10. Multi-Robot Synchronization Troubleshooting

### 10.1 Robots Start at Different Times

**Possible causes:**
- Unsynchronized clocks.
- Network latency.
- Commands sent without readiness checks.
- Incorrect scheduled execution logic.

**Suggested solution:**

- Confirm readiness from all required robots.
- Use a common time reference.
- Schedule execution for a future timestamp.
- Measure execution-time differences.
- Avoid relying on packet arrival time.

### 10.2 One Robot Does Not Respond

**Possible causes:**
- ESP32 disconnected.
- micro-ROS Agent communication failure.
- Robot not ready.
- Firmware error.

**Suggested solution:**

- Check heartbeat status.
- Verify the robot namespace.
- Check firmware logs.
- Confirm the robot is connected.
- Apply the configured scenario recovery policy.

### 10.3 Synchronization Failure During a Scenario

The scenario manager should follow a predefined policy:

- Abort the scenario.
- Pause and retry.
- Continue with available robots.
- Safely stop the entire activity.

The selected policy should depend on the educational scenario.

---

## 11. Dashboard Troubleshooting

### 11.1 Dashboard Cannot Connect to Backend

**Possible causes:**
- Backend service is not running.
- Incorrect API URL.
- Port mismatch.
- Network or CORS configuration issue.

Check backend logs and verify the frontend API configuration.

### 11.2 Dashboard Shows Incorrect Robot Status

**Possible causes:**
- ROS 2 status subscription failure.
- Backend data-processing issue.
- Stale status information.
- Incorrect robot identification.

Verify ROS 2 topic data before debugging the frontend.

---

## 12. General Diagnostic Checklist

Before reporting a technical issue, collect:

- Operating system and version.
- ROS 2 distribution.
- ESP32-S3 board model.
- Firmware version.
- Robot identifier.
- Relevant ROS 2 topic names.
- micro-ROS Agent logs.
- Error messages.
- Steps to reproduce the problem.

For hardware issues, also include:

- Wiring diagram.
- Power supply rating.
- Measured voltage.
- Component model.
- Photographs of the setup, where useful.

---

## 13. Issue Reporting Format

Use this template when creating GitHub Issues.

**Title:** Short description of the problem.

**Component:** ROS 2 / ESP32 / Electronics / CAD / Simulation / Dashboard.

**Robot ID:** robot_1 to robot_5, or system-wide.

**Expected Behaviour:** What should happen?

**Actual Behaviour:** What happened?

**Steps to Reproduce:**
1. Step one.
2. Step two.
3. Step three.

**Error Logs:** Include relevant terminal output.

**Environment:** OS, ROS 2 distribution, board model and software versions.

**Attachments:** Screenshots, logs, wiring diagrams or videos.

---

## 14. Document Maintenance

This document is a living troubleshooting reference.

Whenever a problem is resolved:

1. Record the observed problem.
2. Identify the root cause.
3. Document the verified solution.
4. Include relevant commands or configuration changes.
5. Update this document through a GitHub Pull Request.

**Project:** ROBOPLAY 5  
**Purpose:** Shared technical troubleshooting reference  
**Maintained by:** All project contributors