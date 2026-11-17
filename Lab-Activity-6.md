# Robot Manipulation Using MoveIt 2

## Course Information

| Item | Details |
|--------|--------|
| Course | BEE41603 Robot Operating System |
| Platform | Ubuntu 24.04 / ROS 2 Jazzy |
| Manipulation Framework | MoveIt 2 |
| Simulation Environment | Gazebo Harmonic |
| Visualization Tool | RViz2 |
| Duration | 3 Hours |

---

# Learning Outcomes

Upon completion of this laboratory activity, students should be able to:

1. Explain the architecture of MoveIt 2.
2. Identify the kinematic chain of a robotic manipulator.
3. Visualize robot states and planning scenes in RViz2.
4. Perform joint-space motion planning.
5. Perform pose-goal motion planning.
6. Execute collision-aware trajectory planning.
7. Operate a robotic gripper.
8. Perform a basic pick-and-place task.

---

# Assessment Mapping

| Domain | Description | Marks | Weight |
|----------|----------|----------|----------|
| P4 | Perform manipulator modelling and planning tasks | 10 | 5% |
| C4 | Analyse and explain manipulation concepts | 4 | 2% |
| A3 | Documentation and professional practice | 4 | 2% |
| **Total** | | **18** | **9%** |

---

# Background

Manipulators are robots designed to position and orient an end-effector within a workspace.

Unlike mobile robots that move through an environment, manipulators move through a sequence of joints and links.

A manipulator consists of:

- Base
- Links
- Joints
- End-effector
- Gripper

MoveIt 2 provides a motion-planning framework that enables robots to:

- Plan trajectories
- Avoid collisions
- Control joints
- Execute pick-and-place operations

The workflow is illustrated below:

```text
URDF/Xacro
      ↓
MoveIt Configuration
      ↓
Robot Model
      ↓
Motion Planning
      ↓
Trajectory Generation
      ↓
Trajectory Execution
```

---

# Robot Description

This activity uses a simulated 4-DOF robotic manipulator.

```text
base_link
    │
shoulder_joint
    │
upper_arm_link
    │
elbow_joint
    │
forearm_link
    │
wrist_joint
    │
wrist_link
    │
gripper_joint
    │
gripper_link
```

---

# Part A: Exploring the Manipulator Structure

## Step A1: Launch the Robot Model

Launch the MoveIt package:

```bash
ros2 launch robot_arm_moveit_config demo.launch.py
```

---

## Step A2: Observe the Robot Model

In RViz2:

- Identify all links.
- Identify all joints.
- Observe the TF tree.
- Locate the end-effector.

---

### Task A1

Complete the table below.

| Component | Name |
|------------|------------|
| Base Link | |
| Shoulder Joint | |
| Elbow Joint | |
| Wrist Joint | |
| End Effector | |

---

### Question A

What is a kinematic chain?

Answer:

---

# Part B: Understanding Forward Kinematics

## Step B1: Move Individual Joints

Using the Motion Planning panel:

- Move Shoulder Joint
- Move Elbow Joint
- Move Wrist Joint

Observe changes in end-effector position.

---

### Task B1

Insert screenshots showing:

- Shoulder motion
- Elbow motion
- Wrist motion

---

### Question B

How does changing a single joint affect the position of the end-effector?

Answer:

---

# Part C: Joint-Space Motion Planning

## Step C1: Create a New Joint Goal

Set the robot to:

- Home Position

Create a second joint configuration.

---

## Step C2: Plan the Motion

Select:

```text
Plan
```

Observe:

- Planned trajectory
- Joint interpolation

---

## Step C3: Execute the Motion

Select:

```text
Execute
```

---

### Task C1

Insert screenshots showing successful planning and execution.

---

### Question C

Why does MoveIt generate a trajectory rather than directly moving the robot to the target configuration?

Answer:

---

# Part D: Pose Goal Planning

## Step D1: Enable Interactive Marker

Display the end-effector marker.

---

## Step D2: Specify a Target Pose

Move the marker to a desired position.

---

## Step D3: Generate a Plan

Select:

```text
Plan
```

Observe the generated trajectory.

---

## Step D4: Execute the Motion

Verify successful execution.

---

### Task D1

Insert screenshots showing:

- Initial pose
- Target pose
- Planned trajectory

---

### Question D

What is the difference between a joint-space goal and a pose goal?

Answer:

---

# Part E: Collision-Aware Planning

## Step E1: Add an Obstacle

Using the Planning Scene:

Add a box obstacle near the manipulator.

---

## Step E2: Plan Motion Around the Obstacle

Attempt to reach a target pose.

Observe:

- Trajectory modification
- Obstacle avoidance

---

### Task E1

Insert screenshots showing:

- Obstacle placement
- Collision-free trajectory

---

### Question E

Why is collision checking important for robotic manipulators?

Answer:

---

# Part F: Gripper Operation

## Step F1: Open the Gripper

Move the gripper to:

```text
Open Position
```

---

## Step F2: Close the Gripper

Move the gripper to:

```text
Closed Position
```

Verify grasping motion.

---

### Task F1

Insert screenshots showing:

- Open gripper
- Closed gripper

---

### Question F

What is the function of an end-effector?

Answer:

---

# Part G: Pick-and-Place Challenge

## Scenario

A cube is placed on a workstation.

The objective is to:

```text
Home Position
      ↓
Approach Object
      ↓
Open Gripper
      ↓
Move Above Object
      ↓
Close Gripper
      ↓
Lift Object
      ↓
Move to Target Location
      ↓
Open Gripper
      ↓
Return Home
```

---

## Step G1: Define the Pick Position

Move the end-effector near the object.

---

## Step G2: Simulate Grasping

Close the gripper.

---

## Step G3: Transport the Object

Move the object to a second location.

---

## Step G4: Release the Object

Open the gripper.

---

### Task G1

Insert screenshots demonstrating:

- Pick position
- Transport phase
- Place position

---

### Task G2

Describe challenges encountered during planning.

Answer:

---

### Analysis Question G

Why is the pick-and-place task more complex than a simple joint movement?

Answer:

---

# MoveIt 2 Architecture

Students should understand the following workflow:

```text
Robot Model
      ↓
MoveIt 2
      ↓
Motion Planner
      ↓
Trajectory Generator
      ↓
Controller
      ↓
Manipulator Motion
```

---

# Self-Directed Troubleshooting

## Planner Fails

Possible causes:

- Goal outside workspace
- Invalid planning parameters
- Joint limit violations

## Collision Detected

Possible causes:

- Obstacle blocking path
- Incorrect target pose

## Robot Does Not Move

Possible causes:

- Controller unavailable
- Failed trajectory execution

## Incorrect End-Effector Position

Possible causes:

- Incorrect joint state
- TF configuration error

Students are encouraged to investigate issues using:

- ROS 2 Documentation
- MoveIt Documentation
- ROS Index
- GitHub Discussions
- AI-assisted learning tools

---

# Assessment Rubric

## P4: Practical Skills (10 Marks)

| Criteria | Marks |
|----------|---------|
| Launch MoveIt environment successfully | 1 |
| Identify manipulator links and joints | 1 |
| Demonstrate forward kinematic behaviour | 1 |
| Execute joint-space motion planning | 2 |
| Execute pose-based planning | 2 |
| Demonstrate collision-aware planning | 1 |
| Operate gripper successfully | 1 |
| Complete pick-and-place challenge | 1 |
| **Total** | **10** |

---

# C4: Analysis and Understanding (4 Marks)

Assessment is conducted through instructor observation and oral questioning.

### Suggested Questions

1. What is a kinematic chain?
2. What is an end-effector?
3. Explain forward kinematics.
4. Explain inverse kinematics.
5. What is a planning scene?
6. Why does MoveIt require collision checking?
7. What is the difference between joint-space planning and pose planning?
8. Why is pick-and-place more complex than simple trajectory execution?

### Rubric

| Marks | Description |
|----------|----------|
| 4 | Excellent conceptual understanding and justification |
| 3 | Good understanding with minor misconceptions |
| 2 | Basic understanding |
| 1 | Minimal understanding |

---

## A3: Documentation and Professional Practice (4 Marks)

> **Important Submission Policy:** Students must submit their report **before the deadline**. Late submissions will automatically receive **0 marks** for the entire A3 assessment component.

| Criteria | Marks |
| :--- | :---: |
| Code neatness and meaningful comments | 1 |
| Report organisation | 1 |
| Report completeness | 2 |
| **Total** | **4** |

---

# Submission Requirements

Submit a single PDF report containing:

1. Student information.
2. Manipulator structure analysis.
3. Screenshots for Parts A–G.
4. Pick-and-place demonstration.
5. Answers to all questions.
6. Reflection on MoveIt 2 planning performance.

## Naming Convention

```text
Lab6_<MatricNo>.pdf
```