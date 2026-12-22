# ROBOPLAY 5 – Risk Management

## 1. Introduction

This document identifies technical, operational, mechanical and project-management risks associated with developing ROBOPLAY 5.

The objective is to identify potential failures early, reduce their impact and establish mitigation strategies.

## 2. Risk Assessment Method

Each risk is evaluated using:

- **Probability:** Likelihood of the risk occurring.
- **Impact:** Severity of the consequences.
- **Risk Level:** Overall priority for mitigation.

| Rating | Description |
|---|---|
| Low | Minor impact |
| Medium | Manageable impact |
| High | Significant impact |
| Critical | Could prevent successful system operation |

## 3. Technical Risks

| ID | Risk | Probability | Impact | Mitigation |
|---|---|---|---|---|
| R01 | Wi-Fi communication instability | Medium | High | Test network coverage, reconnection and communication timeouts |
| R02 | micro-ROS Agent disconnection | Medium | High | Implement reconnection and safe-state handling |
| R03 | ROS 2 integration errors | Medium | High | Test nodes independently before integration |
| R04 | Synchronization inaccuracies | High | High | Use clock synchronization and scheduled execution |
| R05 | Jetson performance limitations | Medium | Medium | Monitor CPU and memory usage and optimize workloads |
| R06 | Firmware crashes | Medium | High | Implement watchdogs, error handling and independent testing |
| R07 | Dashboard communication failures | Medium | Medium | Validate backend and ROS 2 interfaces independently |

## 4. Hardware Risks

| ID | Risk | Probability | Impact | Mitigation |
|---|---|---|---|---|
| R08 | Servo power instability | Medium | High | Use a separate regulated servo supply |
| R09 | ESP32 overheating | Low | High | Monitor temperature and avoid excessive power loads |
| R10 | Servo mechanical failure | Medium | Medium | Test under expected loads and provide movement limits |
| R11 | Loose wiring or connectors | Medium | High | Use secure connectors and proper cable management |
| R12 | OLED or peripheral failure | Low | Medium | Maintain spare components and modular connections |
| R13 | 3D-printed part breakage | Medium | Medium | Validate dimensions, material and mechanical strength |

## 5. Synchronization Risks

Coordinating five independent robots introduces additional complexity.

Potential problems:

- Different network delays.
- Clock drift between controllers.
- Missing commands.
- Robot disconnection during execution.
- Different actuator response times.

Mitigation:

- Synchronize robot clocks.
- Use readiness acknowledgements.
- Schedule actions using a common future execution time.
- Monitor robot status continuously.
- Define behaviour for missed execution deadlines.
- Provide an emergency-stop mechanism.

## 6. Software and Integration Risks

- Incompatible firmware and ROS 2 interfaces.
- Incorrect message definitions.
- Dependency and package version conflicts.
- Incomplete testing before merging.
- Configuration differences between robots.

Mitigation:

- Maintain documented communication interfaces.
- Use version-controlled configurations.
- Test changes on one robot before deploying to all five.
- Follow the Git branching and Pull Request workflow.
- Maintain a known-good software version.

## 7. Project Management Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Delayed component procurement | Development delays | Identify alternatives and order critical components early |
| Unclear task ownership | Integration delays | Maintain clear contributor responsibilities |
| Incomplete documentation | Knowledge gaps | Update documentation with implementation |
| Limited testing time | Unresolved defects | Test incrementally throughout development |
| Hardware delivery delays | Prototype delays | Develop simulation and software in parallel |

## 8. Backup and Recovery Plan

| Failure | Recovery Strategy |
|---|---|
| One robot disconnects | Isolate the robot and allow the remaining system to enter a defined safe response |
| Jetson failure | Restart the central controller and verify robot safe states before resuming |
| Firmware corruption | Restore the last stable firmware build |
| Configuration error | Restore the last validated configuration |
| Mechanical damage | Replace or repair the affected component |
| Power failure | Inspect power rails and restart using a controlled recovery procedure |

## 9. Risk Monitoring

The team should review risks:

- During weekly development meetings.
- Before hardware integration.
- Before multi-robot testing.
- Before public demonstrations.
- Whenever a major design or component changes.

Each identified issue should be tracked with an owner, status and mitigation plan.

## 10. Risk Management Principles

1. Identify risks before implementation.
2. Prioritize critical system dependencies.
3. Test hardware and software independently.
4. Avoid deploying untested changes across all robots.
5. Maintain backups of stable firmware and configurations.
6. Document failures and corrective actions.
7. Validate safety mechanisms before demonstrations.

---

**Project:** ROBOPLAY 5  
**Objective:** Build a reliable, maintainable and safe five-robot educational platform.