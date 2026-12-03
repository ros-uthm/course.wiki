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

1. Create and manage a dedicated ROS 2 navigation workspace.
2. Launch a simulated mobile robot platform.
3. Generate an occupancy grid map using SLAM Toolbox.
4. Perform localization using AMCL.
5. Execute autonomous navigation using Nav2.
6. Explain the functions of major Nav2 servers.

---

# Assessment Mapping

| Domain | Description | Marks | Weight |
|----------|----------|----------|----------|
| P4 | Perform autonomous navigation tasks | 10 | 5% |
| C4 | Answers to all questions | 4 | 2% |
| A3 | Documentation and professional practice | 4 | 2% |
| **Total** | | **18** | **9%** |

---

# Background

Autonomous navigation is a key capability of modern mobile robots. In this laboratory activity, students will explore the Navigation2 (Nav2) framework in ROS 2. Using a pre-configured mobile robot platform, students will generate maps using SLAM Toolbox, perform localisation using AMCL, and execute autonomous navigation tasks. Students will also investigate the architecture of Nav2 and identify the responsibilities of key navigation servers.

---

# Part A: Navigation Workspace Setup

## Step A1: Create a New Workspace

Create a dedicated overlay workspace for Lab Activity 5.

```bash
mkdir -p ~/lab5_ws/src
cd ~/lab5_ws/src
```

---

## Step A2: Download Required Packages

Download only the required packages using Git sparse checkout.

```bash
git clone --filter=blob:none --sparse \
https://github.com/mfauziuthm/Mastering-ROS-2-for-Robotics-Programming.git

cd Mastering-ROS-2-for-Robotics-Programming

git sparse-checkout init --cone

git sparse-checkout set \
Chapter08/rosbot_description \
Chapter08/rosbot_nav2_bringup
```

---

## Step A3: Copy the Packages into the Workspace

```bash
cp -r Chapter08/rosbot_description ~/lab5_ws/src/

cp -r Chapter08/rosbot_nav2_bringup ~/lab5_ws/src/
```

---

## Step A4: Remove the Temporary Repository

```bash
cd ~/lab5_ws/src

rm -rf Mastering-ROS-2-for-Robotics-Programming
```

---

## Step A5: Install Dependencies and Build

```bash
cd ~/lab5_ws

rosdep install --from-paths src \
  --ignore-src -r -y

colcon build --symlink-install
```

---

## Step A6: Source the Workspace

```bash
source /opt/ros/jazzy/setup.bash

source ~/lab5_ws/install/setup.bash
```

---

## Step A7: Verify the Packages

```bash
ros2 pkg list | grep rosbot
```

Expected output:

```text
rosbot_description
rosbot_nav2_bringup
```

---

### Task A1

Capture a screenshot showing the successful detection of both packages.

---

# Part B: Verifying Navigation Prerequisites

## Step B1: Launch the Robot Simulation

Open a new terminal and source the workspace.

```bash
source /opt/ros/jazzy/setup.bash
source ~/lab5_ws/install/setup.bash

ros2 launch rosbot_description gazebo.launch.py
```

---

## Step B2: Verify Available Topics

Open another terminal.

```bash
source /opt/ros/jazzy/setup.bash
source ~/lab5_ws/install/setup.bash

ros2 topic list
```

Verify the availability of topics such as:

```text
/scan
/cmd_vel
/tf
/tf_static
```

---

## Step B3: Verify the TF Tree

```bash
ros2 run tf2_tools view_frames
```

Open the generated `frames.pdf` file and inspect the TF tree.

Expected structure:

```text
odom
 └── base_link
      └── lidar
```

---

### Task B1

Insert a screenshot of the TF tree.

---

### Question B1

Why are TF transforms important for mobile robot navigation?

---

### Question B2

What information does the `/scan` topic provide to the navigation stack?

---

# Part C: Mapping with SLAM Toolbox

## Step C1: Launch SLAM Toolbox

Open a new terminal.

```bash
source /opt/ros/jazzy/setup.bash
source ~/lab5_ws/install/setup.bash

ros2 launch rosbot_nav2_bringup slam_nav2.launch.py
```

---

## Step C2: Teleoperate the Robot

Open another terminal.

```bash
source /opt/ros/jazzy/setup.bash
source ~/lab5_ws/install/setup.bash

ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

Drive the robot around the environment to build a map.

---

## Step C3: Observe the Generated Map

Monitor the following in RViz2:

- Laser scan
- Robot pose
- Occupancy grid map

Continue teleoperation until most of the environment has been explored.

---

### Task C1

Insert a screenshot showing:

- Robot model
- Laser scan
- Occupancy grid map

---

### Question C1

Why should the robot explore as much of the environment as possible during mapping?

---

# Part D: Saving the Map

## Step D1: Save the Generated Map

Open a new terminal.

```bash
source /opt/ros/jazzy/setup.bash
source ~/lab5_ws/install/setup.bash

ros2 run nav2_map_server map_saver_cli \
-f my_map
```

---

## Step D2: Verify Saved Files

```bash
ls
```

Expected files:

```text
my_map.pgm
my_map.yaml
```

---

### Task D1

Insert a screenshot showing the saved map files.

---

### Question D1

What information is stored in an occupancy grid map?

---

# Part E: Robot Localisation using AMCL

## Step E1: Launch Localisation

Open a new terminal.

```bash
source /opt/ros/jazzy/setup.bash
source ~/lab5_ws/install/setup.bash

ros2 launch rosbot_nav2_bringup localization.launch.py
```

---

## Step E2: Initialise Robot Pose

In RViz2:

1. Select **2D Pose Estimate**.
2. Click on the map.
3. Drag to indicate the robot's heading.

Observe the particle cloud converge around the robot location.

---

### Task E1

Insert a screenshot showing successful localization using AMCL.

---

### Question E1

What is the purpose of AMCL in the navigation stack?

---

### Question E2

Why is the initial robot pose required by AMCL?

---

# Part F: Autonomous Navigation with Nav2

## Step F1: Launch the Navigation Stack

Open a new terminal.

```bash
source /opt/ros/jazzy/setup.bash
source ~/lab5_ws/install/setup.bash

ros2 launch rosbot_nav2_bringup navigation.launch.py
```

---

## Step F2: Send a Navigation Goal

In RViz2:

1. Select **Nav2 Goal**.
2. Click on a desired destination.
3. Observe the robot navigate autonomously.

---

## Step F3: Observe Navigation Behaviour

Observe:

- Global path generation
- Local path adjustment
- Obstacle avoidance
- Goal completion

---

### Task F1

Insert a screenshot showing:

- Robot position
- Goal position
- Global path
- Local path

---

### Question F1

What is the difference between global planning and local planning?

---

### Question F2

How does the robot avoid obstacles while navigating?

---

# Part G: Understanding the Nav2 Architecture

Read the following Nav2 documentation pages:

- Navigation Servers
- Nav2 Architecture Overview

---

## Step G1: Identify Major Nav2 Components

Identify the functions of the following servers:

```text
planner_server
controller_server
behavior_server
bt_navigator
```

---

### Task G1

Complete the following table.

| Server | Function |
|----------|----------|
| planner_server | |
| controller_server | |
| behavior_server | |
| bt_navigator | |

---

### Question G1

Which server is responsible for generating velocity commands for the robot?

---

### Question G2

Which server is responsible for computing the global path from the robot to the goal?

---

# Assessment Rubric

## P4: Practical Skills (10 Marks)

| Criteria | Marks |
|----------|---------|
| Workspace setup verification | 1 |
| TF tree screenshot | 1 |
| SLAM mapping screenshot | 2 |
| Saved map screenshot | 1 |
| AMCL localisation screenshot | 2 |
| Autonomous navigation screenshot | 2 |
| Completed Nav2 server table | 1 |
| **Total** | **10** |

---

## C4: Analysis and Understanding (4 Marks)

Answers to all reflection questions.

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
2. P4: Practical Skills
3. C4: Analysis and Understanding.

## Naming Convention

```text
Lab5_<MatricNo>.pdf
```