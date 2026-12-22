# ROBOPLAY 5 – Maintenance Guide

## 1. Introduction

This document defines the maintenance procedures for ROBOPLAY 5, a five-robot educational platform controlled by a central NVIDIA Jetson running ROS 2.

The purpose is to maintain system reliability, prevent hardware failures, preserve software stability and ensure safe operation.

## 2. Maintenance Categories

The project follows five maintenance categories:

1. Preventive maintenance – Regular inspection to prevent failures.
2. Corrective maintenance – Repairing identified problems.
3. Software maintenance – Updating firmware, ROS 2 packages and dashboard components.
4. Hardware maintenance – Inspecting and replacing electronic and mechanical components.
5. Performance maintenance – Monitoring synchronization, communication and resource usage.

## 3. Hardware Maintenance

### 3.1 ESP32-S3 Controller

- Inspect the development board for physical damage.
- Check USB and power connectors.
- Verify stable power input.
- Check for unexpected resets.
- Inspect wiring and solder joints.

### 3.2 Servo Motors

- Inspect servo mounting points.
- Check for unusual noise or vibration.
- Verify movement limits.
- Inspect mechanical linkages.
- Check for overheating.
- Replace damaged servos.

### 3.3 OLED Display

- Check display connectivity.
- Verify I2C communication.
- Inspect for display artifacts.
- Confirm facial animations render correctly.

### 3.4 RGB LEDs

- Inspect LED connections.
- Check for flickering.
- Verify correct colour output.
- Inspect power distribution.

### 3.5 Audio System

- Inspect speaker connections.
- Check amplifier power supply.
- Verify audio clarity.
- Check for distortion or unexpected noise.

### 3.6 Mechanical Structure

- Inspect 3D-printed parts for cracks.
- Check screws and mounting points.
- Inspect moving joints.
- Verify that cables do not obstruct movement.
- Replace damaged mechanical parts.

## 4. Software Maintenance

### 4.1 ROS 2

- Verify ROS 2 environment configuration.
- Check package dependencies.
- Review node startup logs.
- Monitor topic communication.
- Verify namespace consistency.
- Rebuild the workspace after relevant source changes.

### 4.2 micro-ROS

- Verify Agent availability.
- Check ESP32 client connectivity.
- Inspect communication errors.
- Validate transport configuration.
- Test reconnection behaviour.

### 4.3 ESP32 Firmware

- Maintain stable firmware releases.
- Document firmware changes.
- Test new builds on one robot first.
- Verify peripheral functionality after updates.
- Keep a known-good firmware version for recovery.

### 4.4 Dashboard

- Update dependencies carefully.
- Check frontend and backend logs.
- Verify API communication.
- Test robot monitoring and scenario controls.
- Maintain a backup of working configurations.

## 5. Robot Calibration

Calibration should be performed whenever a servo, mechanical assembly or relevant configuration is changed.

### 5.1 Servo Calibration

- Identify the mechanical centre position.
- Configure safe movement limits.
- Test movement in both directions.
- Verify that the servo does not force the mechanical structure.
- Record the final calibration values.

### 5.2 Head Calibration

- Verify head-centre position.
- Test left and right movement.
- Test upward and downward movement.
- Check for mechanical interference.

### 5.3 Arm Calibration

- Verify resting positions.
- Test waving movements.
- Check mechanical clearance.
- Confirm movement limits.

### 5.4 Display and Audio Calibration

- Verify OLED orientation and display layout.
- Check brightness and animation timing.
- Test speaker output.
- Adjust audio levels to avoid distortion.

## 6. Multi-Robot Maintenance

The five robots should be checked individually and as a complete system.

Maintenance checks include:

- Unique robot identity verification.
- Namespace verification.
- Wi-Fi connectivity.
- Heartbeat reception.
- Status reporting.
- Command execution.
- Scheduled action execution.
- Reconnection after temporary network loss.

## 7. Backup and Recovery

Maintain backups of:

- ROS 2 source code.
- ESP32 firmware source code.
- Stable firmware binaries.
- Robot configuration files.
- Hardware schematics.
- PCB design files.
- Fusion 360 CAD files and exports.
- Dashboard source code.
- Scenario definitions.

GitHub should be used for version-controlled source files. Keep separate backups of important binary files and hardware design assets.

Never store credentials or private network passwords in the public repository.

## 8. Maintenance Schedule

| Frequency | Maintenance Activity |
|---|---|
| Before every demonstration | Check power, connections, emergency stop and robot readiness |
| Weekly | Inspect servos, wiring, displays and communication |
| Monthly | Review firmware, software dependencies and backups |
| After hardware changes | Perform calibration and component tests |
| After software updates | Run regression and integration tests |
| Before major demonstrations | Run complete five-robot system validation |

The schedule may be adjusted based on actual usage and observed wear.

## 9. Maintenance Records

Every maintenance activity should record:

- Robot ID.
- Maintenance date.
- Component or subsystem.
- Problem identified.
- Action performed.
- Parts replaced.
- Firmware or software version.
- Test result.
- Person responsible.

## 10. Safety During Maintenance

- Disconnect power before modifying wiring.
- Never connect or disconnect servo power carelessly under load.
- Check supply polarity before reconnecting components.
- Keep moving mechanisms clear of fingers and cables.
- Do not operate damaged electrical components.
- Verify safe actuator behaviour before returning a robot to service.

## 11. Return-to-Service Checklist

- [ ] Physical inspection completed.
- [ ] Wiring and power checked.
- [ ] Firmware verified.
- [ ] Servo calibration completed if required.
- [ ] OLED and audio tested.
- [ ] Communication verified.
- [ ] Emergency-stop behaviour tested.
- [ ] Basic robot operation verified.
- [ ] Maintenance record updated.

---

**Project:** ROBOPLAY 5  
**Document:** Maintenance Guide  
**Status:** Initial maintenance procedures – refine based on prototype operating experience.