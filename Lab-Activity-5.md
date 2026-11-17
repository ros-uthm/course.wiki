# Autonomous Navigation using Nav2

## Course Information

| Item | Details |
|--------|--------|
| Course | BEE41603 Robot Operating System |
| Platform | Ubuntu 24.04 / ROS 2 Jazzy |
| Navigation Framework | Nav2 |
| Simulation Environment | Gazebo Harmonic |
| Visualization Tool | RViz2 |
| Duration | 3 Hours |

---

# Learning Outcomes

Upon completion of this laboratory activity, students should be able to:

1. Explain the architecture of the Navigation2 (Nav2) framework.
2. Generate a map using SLAM Toolbox.
3. Save and load occupancy grid maps.
4. Perform robot localization using AMCL.
5. Configure and launch the Nav2 stack.
6. Send navigation goals through RViz2.
7. Execute autonomous waypoint navigation.
8. Analyse navigation performance and identify common issues.

---

# Assessment Mapping

| Domain | Description | Marks | Weight |
|----------|----------|----------|----------|
| P4 | Perform autonomous navigation tasks | 10 | 5% |
| C4 | Analyse and explain navigation concepts | 4 | 2% |
| A3 | Documentation and professional practice | 4 | 2% |
| **Total** | | **18** | **9%** |

---

# Background

In Lab Activity 4, students controlled a differential-drive robot manually using keyboard teleoperation.

In this activity, the robot will navigate autonomously using Nav2.

The navigation workflow is illustrated below:

```text
LiDAR
   ↓
SLAM
   ↓
Map Generation
   ↓
Localization (AMCL)
   ↓
Nav2
   ↓
Path Planning
   ↓
Obstacle Avoidance
   ↓
Goal Reached
```

Navigation allows a robot to travel safely between locations without direct human control.

---

# Part A: Understanding the Navigation Stack

## Step A1: Launch the Simulation

Launch the robot and Gazebo environment.

```bash
ros2 launch <package_name> gazebo.launch.py
```

---

## Step A2: Observe Available Topics

List active ROS topics.

```bash
ros2 topic list
```

Identify the following topics:

```text
/cmd_vel
/scan
/tf
/odom
```

---

### Task A1

Complete the table.

| Topic | Purpose |
|---------|---------|
| /scan | |
| /odom | |
| /tf | |
| /cmd_vel | |

---

### Question A

Explain the role of LiDAR in autonomous navigation.

Answer:

---

# Part B: Mapping Using SLAM Toolbox

## Step B1: Launch SLAM Toolbox

```bash
ros2 launch <package_name> slam.launch.py
```

---

## Step B2: Teleoperate the Robot

Drive the robot around the environment.

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

---

## Step B3: Observe Map Creation

Open RViz2 and monitor the generated map.

---

### Task B1

Insert a screenshot showing:

- Robot
- LiDAR scan
- Generated map

---

### Question B

Why must the robot explore different areas during mapping?

Answer:

---

# Part C: Saving the Map

## Step C1: Save the Generated Map

```bash
ros2 run nav2_map_server map_saver_cli -f my_map
```

---

## Step C2: Verify Saved Files

Confirm that:

```text
my_map.pgm
my_map.yaml
```

have been created.

---

### Task C1

Insert a screenshot showing the saved map files.

---

### Question C

What information is stored inside an occupancy grid map?

Answer:

---

# Part D: Localization with AMCL

## Step D1: Launch Localization

```bash
ros2 launch <package_name> localization.launch.py
```

---

## Step D2: Set Initial Pose

Using RViz2:

```text
2D Pose Estimate
```

select the robot's approximate starting position.

---

## Step D3: Verify Localization

Observe:

```text
Particle Cloud
```

converging around the robot.

---

### Task D1

Insert a screenshot showing localization using AMCL.

---

### Question D

What is the purpose of AMCL?

Answer:

---

# Part E: Autonomous Goal Navigation

## Step E1: Launch Nav2

```bash
ros2 launch <package_name> navigation.launch.py
```

---

## Step E2: Send Navigation Goal

Using RViz2:

```text
Nav2 Goal
```

send a target destination.

Observe:

- Planned path
- Robot movement
- Obstacle avoidance

---

### Task E1

Insert a screenshot showing:

- Global path
- Local path
- Goal destination

---

### Question E

What is the difference between global planning and local planning?

Answer:

---

# Part F: Waypoint Navigation Challenge

## Step F1: Mission Assignment

Navigate through the following sequence:

```text
Start Position
      ↓
Waypoint A
      ↓
Waypoint B
      ↓
Waypoint C
      ↓
Home Position
```

---

## Step F2: Execute Mission

Use RViz2 to send navigation goals sequentially.

---

### Task F1

Record mission completion evidence.

| Waypoint | Successful (Yes / No) |
|-----------|-----------|
| A | |
| B | |
| C | |
| Home | |

---

### Task F2

Insert screenshots showing successful waypoint navigation.

---

### Question F

Why is localization important before sending navigation goals?

Answer:

---

# Navigation Architecture

Students should understand the following architecture:

```text
Map
  ↓
AMCL
  ↓
Nav2
  ↓
Path Planning
  ↓
cmd_vel
  ↓
Differential Drive Plugin
  ↓
Robot Motion
```

---

# Self-Directed Troubleshooting

If navigation does not function correctly, investigate:

### Robot Does Not Move

Possible causes:

- Nav2 not running
- Goal not sent
- Missing cmd_vel subscriber

### Robot Cannot Localize

Possible causes:

- Incorrect initial pose
- Poor map quality
- Missing TF frames

### Planner Fails

Possible causes:

- Goal inside obstacle
- Costmap errors
- Incomplete map

Students are encouraged to consult:

- ROS 2 Documentation
- Nav2 Documentation
- ROS Index
- GitHub Discussions
- AI-assisted learning tools

---

# Assessment Rubric

## P4: Practical Skills (10 Marks)

| Criteria | Marks |
|----------|---------|
| Launch simulation environment successfully | 1 |
| Generate map using SLAM Toolbox | 2 |
| Save occupancy grid map | 1 |
| Configure localization using AMCL | 2 |
| Launch Nav2 successfully | 1 |
| Send navigation goals using RViz2 | 1 |
| Complete waypoint mission | 2 |
| **Total** | **10** |

---

## C4: Analysis and Understanding (4 Marks)

Suggested oral questions:

1. What is the purpose of SLAM?
2. What is the difference between mapping and localization?
3. Why does Nav2 require a map?
4. What is AMCL?
5. Explain the purpose of a costmap.
6. How does Nav2 ultimately move the robot?
7. What is the difference between global and local planning?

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
2. Screenshot of generated map.
3. Screenshot of saved map files.
4. Screenshot of AMCL localization.
5. Screenshot of successful navigation goal.
6. Screenshot of waypoint mission.
7. Answers to all questions.
8. Reflection on navigation performance.

## Naming Convention

```text
Lab5_<MatricNo>.pdf
```