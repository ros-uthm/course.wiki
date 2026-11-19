# TF2, URDF and Gazebo Simulation

## Course Information

| Item | Details |
|--------|--------|
| Course | BEE41603 Robot Operating System |
| Platform | Ubuntu 24.04 / ROS 2 Jazzy |
| Simulation Tool | RViz2 and Gazebo Harmonic |
| Duration | 3 Hours |

---

# Learning Outcomes

Upon completion of this laboratory activity, students should be able to:

1. Explain the relationship between TF2, URDF and robot simulation.
2. Visualize and analyze the TF tree of a mobile robot.
3. Inspect robot links and joints in a URDF/Xacro model.
4. Spawn a differential-drive robot in Gazebo Harmonic.
5. Configure and verify differential-drive motion using `/cmd_vel`.
6. Teleoperate a robot using keyboard commands.
7. Develop a ROS 2 Python node to control robot movement.
8. Generate a square trajectory using published velocity commands.

---

# Assessment Mapping

| Domain | Description | Marks | Weight |
|----------|----------|----------|----------|
| P4 | Perform robot modelling and simulation tasks | 10 | 5% |
| C4 | Analyze and explain TF2, URDF and robot motion concepts | 4 | 2% |
| A3 | Documentation, coding practice and submission professionalism | 4 | 2% |
| **Total** |  | **18** | **9%** |

---

# Background

In robotics, a robot must first be described before it can be visualized, simulated, or controlled.

The robot description is typically created using:

- URDF (Unified Robot Description Format)
- Xacro (XML Macros)

The robot model is then used by:

- Robot State Publisher
- TF2
- RViz2
- Gazebo Harmonic

The workflow is shown below:

```text
URDF/Xacro
      ↓
Robot State Publisher
      ↓
TF Tree
      ↓
RViz2
      ↓
Gazebo Harmonic
      ↓
Robot Control
```

> [!NOTE]
> **IMPORTANT:** This activity requires you to use the robot model provided in the **[fusion-urdf-ros2](https://github.com/ros-uthm/fusion-urdf-ros2)** repository as the foundation for all subsequent exercises. Ensure that you have successfully completed the model generation and export process before proceeding. Throughout this activity, you will extend this robot model by integrating ROS 2 capabilities and learning to control the robot both manually and via Python-based ROS 2 programs.

---

# Part A: Robot Description Inspection

## Step A1: Open the Robot Workspace

Navigate to your robot workspace:

```bash
cd ~/ros2_ws
source install/setup.bash
```

---

## Step A2: Locate Robot Description Files

Identify the following files:

```text
robot.urdf.xacro
display.launch.py
gazebo.launch.py
```

### Task A1

Record the robot package name.

| Item | Answer |
|--------|--------|
| Robot Package Name | |

---

## Step A3: Identify Links and Joints

Open the URDF/Xacro file.

Identify:

- Root link
- Wheel links
- Sensor links
- Wheel joints
- Sensor joints

### Task A2

Complete the table below.

| Component | Link / Joint Name |
|------------|------------|
| Root Link | |
| Left Wheel Link | |
| Right Wheel Link | |
| LiDAR Link | |
| Left Wheel Joint | |
| Right Wheel Joint | |

---

### Question A

Why must every robot contain exactly one root link?

Answer:

---

# Part B: Visualizing TF Frames

## Step B1: Launch Robot State Publisher

```bash
ros2 launch <package_name> display.launch.py
```

---

## Step B2: Launch RViz2

Verify that the robot model appears correctly.

---

## Step B3: Display TF Tree

Open a new terminal:

```bash
ros2 run tf2_tools view_frames
```

Generate the TF tree.

### Task B1

Insert a screenshot of the generated TF tree.

---

### Task B2

Identify three TF frames.

| Frame Name | Purpose |
|-----------|----------|
| | |
| | |
| | |

---

### Question B

Explain the relationship between URDF and TF2.

Answer:

---

# Part C: Gazebo Simulation

## Step C1: Launch Gazebo Harmonic

```bash
ros2 launch <package_name> gazebo.launch.py
```

---

## Step C2: Spawn the Robot

Verify that the robot appears correctly inside Gazebo.

---

### Task C1

Insert a screenshot showing:

- Gazebo World
- Spawned Robot

---

### Question C

Can a robot be simulated without collision geometry?

Explain your answer.

Answer:

---

# Part D: Teleoperation using Keyboard

## Step D1: Launch Teleoperation

Open a new terminal:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

---

## Step D2: Drive the Robot

Perform the following actions:

- Move forward
- Move backward
- Rotate left
- Rotate right

---

## Step D3: Inspect Velocity Commands

Open another terminal:

```bash
ros2 topic echo /cmd_vel
```

Observe the generated Twist messages.

---

### Task D1

Record three observations.

1.
2.
3.

---

### Question D

Why is the `/cmd_vel` topic important in mobile robots?

Answer:

---

# Part E: ROS 2 Programming for Robot Motion

## Step E1: Create a Package

```bash
cd ~/ros2_ws/src
ros2 pkg create lab4_control --build-type ament_python
```

---

## Step E2: Create a Python Node

Create a ROS 2 Python node that:

1. Publishes Twist messages.
2. Moves the robot forward.
3. Stops after several seconds.

---

### Task E1

Insert the source code.

---

### Task E2

Insert a screenshot showing successful execution.

---

### Question E

What is the difference between keyboard teleoperation and programmatic control?

Answer:

---

# Part F: Square Movement Challenge

## Step F1: Modify Your Program

Extend the program to:

```text
Move Forward
      ↓
Turn 90°
      ↓
Move Forward
      ↓
Turn 90°
      ↓
Move Forward
      ↓
Turn 90°
      ↓
Move Forward
      ↓
Turn 90°
```

The robot should approximately complete a square trajectory.

---

### Task F1

Insert a screenshot showing the completed square path.

---

### Task F2

Describe any challenges encountered and how they were addressed.

Answer:

---

### Analysis Question F

Why is the square trajectory not perfectly accurate when using only time-based motion commands?

Answer:

---

# Self-Directed Troubleshooting

Students are encouraged to troubleshoot issues independently using:

- ROS 2 Documentation
- Gazebo Documentation
- ROS Index
- GitHub Discussions
- Microsoft Copilot
- ChatGPT
- Gemini
- Claude

When requesting assistance from the instructor, students should be prepared to explain:

- The issue encountered.
- Troubleshooting steps attempted.
- Relevant ROS commands executed.
- Terminal outputs observed.
- Likely source of the problem.

These discussions may contribute to the instructor's evaluation of analytical skills under the C4 assessment.

---

# Assessment Rubric

## P4: Practical Skills (10 Marks)

| Criteria | Marks |
|----------|---------|
| Identify robot links, joints and root link correctly | 1 |
| Generate and analyze TF tree | 2 |
| Visualize robot successfully in RViz2 | 1 |
| Spawn robot successfully in Gazebo Harmonic | 2 |
| Demonstrate keyboard teleoperation | 2 |
| Program robot motion using ROS 2 Python node | 1 |
| Demonstrate square trajectory successfully | 1 |
| **Total** | **10** |

---

## C4: Analysis and Understanding (4 Marks)

Assessment is conducted through instructor observation and oral questioning during the laboratory session.

### Suggested Interview Questions

1. What is the purpose of TF2?
2. Why does a robot require a URDF model?
3. Explain parent-child relationships in URDF.
4. Why are continuous joints used for wheels?
5. Explain the purpose of `/cmd_vel`.
6. Why can a robot appear in Gazebo but still not move?
7. Why is square motion inaccurate without feedback control?

### Rubric

| Marks | Description |
|----------|----------|
| 4 | Accurately explains concepts, demonstrates strong analytical understanding, and justifies design choices |
| 3 | Good explanation with minor misconceptions |
| 2 | Partial understanding with limited analysis |
| 1 | Limited understanding and unable to justify actions |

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

1. Student information (Name, Matric Number, Section).
2. Screenshot of the generated TF tree.
3. Screenshot of RViz visualization.
4. Screenshot of Gazebo simulation.
5. Screenshot of teleoperation activity.
6. Screenshot of `/cmd_vel` observations.
7. Python source code for robot control.
8. Screenshot of square trajectory execution.
9. Answers to all questions in Parts A-F.

## Naming Convention

```text
Lab4_<MatricNo>.pdf
```