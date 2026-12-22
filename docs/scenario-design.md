# ROBOPLAY 5 – Scenario Design

## 1. Introduction

### 1.1 Purpose

This document defines the design and execution workflow for educational scenarios in ROBOPLAY 5.

ROBOPLAY 5 consists of five interactive desktop robots coordinated by a central NVIDIA Jetson running ROS 2.

Each scenario defines a sequence of actions that robots perform individually or collectively to deliver an interactive educational experience.

### 1.2 Objectives

- Provide interactive educational demonstrations.
- Coordinate multiple robots during scenario execution.
- Support synchronized movements, expressions and audio.
- Allow users to select and control scenarios through a dashboard.
- Support reusable and configurable scenario definitions.
- Handle errors and interruptions safely.

## 2. Scenario Architecture

The Scenario Manager is responsible for controlling scenario execution.

### Main Components

| Component | Responsibility |
|---|---|
| Dashboard | Scenario selection and user interaction |
| Scenario Manager | Loads and controls scenarios |
| Robot Manager | Tracks robot availability |
| Synchronization Manager | Coordinates scheduled actions |
| Robot Controller | Sends commands to individual robots |
| ESP32 Firmware | Executes local hardware actions |

### Execution Flow

```text
        USER / DASHBOARD
               |
               v
        SCENARIO MANAGER
               |
               v
         ROBOT MANAGER
               |
               v
     SYNCHRONIZATION MANAGER
               |
        +------+------+ 
        |      |      |
        v      v      v
     ROBOT 1 ROBOT 2 ROBOT 3
        |      |      |
        +------+------+ 
               |
          ROBOT 4 & 5
               |
               v
       EXECUTION STATUS
               |
               v
          DASHBOARD
```

## 3. Common Scenario Structure

Every scenario should contain:

- Scenario ID.
- Scenario name.
- Description.
- Participating robots.
- Required robot capabilities.
- Sequence of actions.
- Execution timing.
- Expected results.
- Failure-handling policy.

### Example Scenario Definition

The following is an illustrative YAML structure. The final schema will be defined during implementation.

```yaml
scenario:
  id: greeting
  name: Classroom Greeting
  description: All robots greet the audience.

  participants:
    - robot_1
    - robot_2
    - robot_3
    - robot_4
    - robot_5

  actions:
    - target: all
      command: HAPPY
      delay: 0

    - target: all
      command: WAVE
      delay: 1000

    - target: all
      command: PLAY_AUDIO
      delay: 2000

  completion:
    expected_state: IDLE
```

This format is a starting proposal, not a finalized executable scenario format.

## 4. Scenario 1 – Greeting

### Objective

Create an interactive greeting experience when students enter the classroom or start a demonstration.

### Robot Responsibilities

| Robot | Action |
|---|---|
| Robot 1 | Welcome the audience |
| Robot 2 | Display a happy expression |
| Robot 3 | Wave its arm |
| Robot 4 | Play a greeting sound |
| Robot 5 | Display a welcome animation |

### Execution Sequence

1. Scenario starts.
2. Participating robots report readiness.
3. Robots receive their scheduled actions.
4. Robots execute greeting animations.
5. Audio and visual effects are coordinated.
6. Robots report completion.

## 5. Scenario 2 – Storytelling

### Objective

Provide an interactive storytelling experience using robot expressions, movements and audio.

### Robot Responsibilities

- Robot 1: Main narrator.
- Robot 2: Character A.
- Robot 3: Character B.
- Robot 4: Character C.
- Robot 5: Supporting character.

### Execution Sequence

1. Load the selected story.
2. Assign character roles.
3. Start narration.
4. Trigger expressions and movements at appropriate story events.
5. Coordinate character interactions.
6. Display the ending animation.

## 6. Scenario 3 – Traffic Safety

### Objective

Teach basic road-safety rules through coordinated robot demonstrations.

### Robot Responsibilities

| Robot | Role |
|---|---|
| Robot 1 | Traffic police instructor |
| Robot 2 | Pedestrian |
| Robot 3 | Vehicle awareness |
| Robot 4 | Traffic signal demonstration |
| Robot 5 | Safety rule narrator |

### Educational Topics

- Traffic signals.
- Pedestrian crossings.
- Helmet awareness.
- Road signs.
- Safe road-crossing practices.

### Execution Sequence

1. Introduce traffic safety.
2. Explain traffic signals.
3. Demonstrate pedestrian crossing.
4. Explain helmet and road safety.
5. Ask students questions.
6. Display a summary.

## 7. Scenario 4 – Solar System

### Objective

Introduce students to the solar system using interactive robot explanations.

### Robot Responsibilities

| Robot | Topic |
|---|---|
| Robot 1 | Sun |
| Robot 2 | Mercury and Venus |
| Robot 3 | Earth and Mars |
| Robot 4 | Jupiter and Saturn |
| Robot 5 | Uranus, Neptune and conclusion |

### Execution Sequence

1. Introduce the solar system.
2. Assign each robot its topic.
3. Robots take turns explaining their assigned planets.
4. Display corresponding facial and lighting animations.
5. Present a short recap.

The robot roles are educational assignments, not a physical scale model of planetary positions.

## 8. Scenario 5 – Robot Orchestra

### Objective

Demonstrate coordinated audio, animation and movement across all five robots.

### Features

- Individual audio playback.
- Coordinated LED patterns.
- Head and arm animations.
- Synchronized action scheduling.
- Start and stop controls.

### Execution Sequence

1. Load the selected audio sequence.
2. Verify all participating robots are ready.
3. Schedule the performance start time.
4. Execute assigned animations and audio.
5. Monitor execution status.
6. Complete the performance.

Audio synchronization should be measured and validated separately from command synchronization.

## 9. Scenario 6 – Interactive Quiz

### Objective

Create an interactive educational quiz in which students answer questions and robots provide feedback.

### Robot Responsibilities

| Robot | Role |
|---|---|
| Robot 1 | Quiz host |
| Robot 2 | Question presenter |
| Robot 3 | Option presenter |
| Robot 4 | Correct-answer feedback |
| Robot 5 | Explanation and encouragement |

### Execution Sequence

1. Select a quiz topic.
2. Present a question.
3. Display or announce answer options.
4. Collect the student's response.
5. Evaluate the response.
6. Trigger the appropriate robot animation.
7. Explain the correct answer.
8. Continue to the next question.

## 10. Scenario Execution States

The Scenario Manager should use a state machine.

| State | Description |
|---|---|
| `IDLE` | No active scenario |
| `LOADING` | Loading scenario configuration |
| `PREPARING` | Checking participating robots |
| `READY` | Required robots are prepared |
| `RUNNING` | Scenario is executing |
| `PAUSED` | Execution is temporarily paused |
| `COMPLETED` | Scenario finished successfully |
| `FAILED` | Scenario execution failed |
| `STOPPED` | Scenario was stopped |

Transitions must be validated to prevent invalid state changes.

## 11. Synchronization Strategy

The system should use scheduled execution rather than relying on simultaneous command arrival.

Proposed workflow:

1. Scenario Manager sends action preparation requests.
2. Robots validate their assigned actions.
3. Robots acknowledge readiness.
4. Synchronization Manager selects a common future execution time.
5. The execution time is communicated to participating robots.
6. Robots execute actions according to their synchronized clocks.
7. Completion and failure status are reported.

If a required robot fails to prepare, the Scenario Manager must follow the scenario's defined recovery policy.

## 12. Failure Handling

| Failure | Expected Behaviour |
|---|---|
| Robot unavailable before start | Do not start a required all-robot scenario |
| Robot disconnects during execution | Report failure and apply recovery policy |
| Invalid command | Reject the command |
| Missed execution deadline | Report the missed action |
| Audio playback failure | Report the failure and continue or stop according to scenario policy |
| Emergency stop | Stop active actions and enter the defined safe state |

## 13. Scenario Configuration and Storage

Proposed directory structure:

```text
scenarios/
├── greeting/
│   └── scenario.yaml
├── storytelling/
│   └── scenario.yaml
├── traffic_safety/
│   └── scenario.yaml
├── solar_system/
│   └── scenario.yaml
├── robot_orchestra/
│   └── scenario.yaml
└── quiz/
    └── scenario.yaml
```

Each scenario may also contain supporting audio, animation references and educational content.

## 14. Future Scenario Extensions

Future versions may support:

- AI-generated storytelling.
- Voice-controlled scenarios.
- Gesture-based interaction.
- Adaptive quizzes.
- Multiple languages.
- Custom robot personalities.
- Teacher-created scenarios.
- Dynamic robot role assignment.

AI-generated actions must pass through scenario validation and command safety checks before execution.

## 15. Scenario Validation

Every scenario should be tested for:

- Correct robot assignments.
- Valid command sequences.
- Successful readiness checks.
- Correct execution order.
- Synchronization performance.
- Error recovery.
- Emergency-stop behaviour.
- Successful completion reporting.

---

**Project:** ROBOPLAY 5  
**Document:** Scenario Design  
**Status:** Initial scenario specification – execution details to be validated during implementation.