# ROBOPLAY 5 – Deployment Guide

## 1. Introduction

This document describes the planned deployment procedure for ROBOPLAY 5.

The system consists of:
- One central NVIDIA Jetson controller.
- Five ESP32-S3 robot controllers.
- ROS 2 and micro-ROS communication.
- Gazebo simulation environment.
- Web-based monitoring and control dashboard.

This guide describes the target deployment workflow. Exact installation commands and versions must be adjusted to the selected Jetson model, Ubuntu release and ROS 2 distribution.

## 2. System Requirements

### 2.1 Central Controller

| Component | Requirement |
|---|---|
| Hardware | NVIDIA Jetson |
| Operating System | Compatible Ubuntu-based Jetson environment |
| Robotics Middleware | ROS 2 |
| Communication | micro-ROS Agent |
| Network | Wi-Fi or supported network connection |
| Simulation | Gazebo with compatible ROS integration |
| Backend | Python |
| Dashboard | React |

### 2.2 Robot Controller

Each robot requires:
- ESP32-S3 development board.
- Compatible ESP32 firmware toolchain.
- micro-ROS client libraries.
- Wi-Fi connectivity.
- OLED, servos, LEDs and audio peripherals.

## 3. Central Controller Deployment

### Step 1: Prepare the Jetson

1. Install and configure the supported Jetson operating system.
2. Configure networking.
3. Update the operating system.
4. Install development dependencies.
5. Verify hardware and network connectivity.

### Step 2: Install ROS 2

Install a ROS 2 distribution compatible with the Jetson operating system.

Verify the installation:

```bash
ros2 --version
ros2 doctor
```

The exact ROS 2 installation and environment setup commands depend on the selected distribution.

### Step 3: Prepare the ROS 2 Workspace

Navigate to the project workspace:

```bash
cd ~/ROBOPLAY-5/ros2_ws
```

Build the workspace:

```bash
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

### Step 4: Start the micro-ROS Agent

Start the Agent using the selected transport configuration.

For a UDP-based deployment, the command structure will be:

```bash
ros2 run micro_ros_agent micro_ros_agent udp4 --port <PORT>
```

Replace `<PORT>` with the configured UDP port.

Verify that the Agent starts successfully before connecting robot controllers.

## 4. ESP32-S3 Firmware Deployment

### Step 1: Prepare the Development Environment

Install the selected ESP32 development environment and configure:
- ESP32-S3 board support.
- Firmware dependencies.
- micro-ROS client support.
- Peripheral libraries.

### Step 2: Configure Each Robot

Each robot must have:
- A unique robot identifier.
- A unique namespace.
- Wi-Fi credentials.
- Agent network address and port.
- Hardware pin configuration.

Example logical configuration:

```text
ROBOT_ID=robot_1
ROBOT_NAMESPACE=/robot_1
TRANSPORT=UDP
```

Use separate configuration files for robots 1 through 5.

Do not commit Wi-Fi passwords or other private credentials to GitHub.

### Step 3: Flash Firmware

1. Connect the ESP32-S3 to the development computer.
2. Select the correct board and serial port.
3. Compile the firmware.
4. Flash the firmware.
5. Open the serial monitor.
6. Verify initialization and network connectivity.

Repeat for all five robots.

## 5. Robot Connection Verification

After starting the Agent and powering on the robots, verify connectivity.

List active ROS 2 nodes:

```bash
ros2 node list
```

List topics:

```bash
ros2 topic list
```

Inspect a robot status topic:

```bash
ros2 topic echo /robot_1/status
```

Repeat the verification for all connected robots.

## 6. Dashboard Deployment

### Frontend

Navigate to the dashboard frontend directory:

```bash
cd ~/ROBOPLAY-5/dashboard/frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

### Backend

Navigate to the backend directory:

```bash
cd ~/ROBOPLAY-5/dashboard/backend
```

Install the Python dependencies specified by the project's dependency file and start the backend using its configured entry point.

The final startup commands will be documented after the backend framework and API structure are implemented.

## 7. Simulation Deployment

Before deploying to physical robots:

1. Build the ROS 2 workspace.
2. Validate the robot description.
3. Launch the Gazebo environment.
4. Verify robot joints and movement.
5. Test command execution.
6. Validate scenario behaviour.

Simulation should be used to catch integration problems before physical deployment.

## 8. Full System Startup Sequence

The planned startup sequence is:

1. Power on the Jetson.
2. Connect the Jetson to the robot network.
3. Start ROS 2 services.
4. Start the micro-ROS Agent.
5. Power on the five robots.
6. Verify robot connectivity and readiness.
7. Start the dashboard backend.
8. Start the dashboard frontend.
9. Verify robot status.
10. Run a basic test scenario.

## 9. Shutdown Procedure

1. Stop the running educational scenario.
2. Send the appropriate stop command.
3. Verify that robots have stopped safely.
4. Shut down the dashboard services.
5. Stop the micro-ROS Agent.
6. Power down the robots.
7. Shut down the Jetson.

## 10. Deployment Troubleshooting

| Problem | Initial Check |
|---|---|
| ROS 2 command not found | Check ROS 2 installation and environment sourcing |
| Agent does not start | Check Agent installation and transport configuration |
| ESP32 cannot connect | Check Wi-Fi, IP address and UDP port |
| Robot topics missing | Check micro-ROS client connection and namespace configuration |
| Dashboard unavailable | Check frontend and backend startup |
| Servo does not move | Check power supply, wiring and firmware configuration |
| Robot status is delayed | Inspect network performance and ROS 2 communication |

## 11. Deployment Validation Checklist

- [ ] Jetson operating system is operational.
- [ ] ROS 2 environment is configured.
- [ ] ROS 2 workspace builds successfully.
- [ ] micro-ROS Agent starts successfully.
- [ ] Robot 1 connects successfully.
- [ ] Robot 2 connects successfully.
- [ ] Robot 3 connects successfully.
- [ ] Robot 4 connects successfully.
- [ ] Robot 5 connects successfully.
- [ ] Required topics and nodes are available.
- [ ] Dashboard frontend starts.
- [ ] Dashboard backend starts.
- [ ] Basic scenario executes successfully.
- [ ] Shutdown and recovery procedures are validated.

---

**Project:** ROBOPLAY 5  
**Document:** Deployment Guide  
**Status:** Initial deployment procedure – update with verified commands during implementation.