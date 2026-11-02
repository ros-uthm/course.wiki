# ROS 2 Services, Actions, Parameters and Launch Files

## Learning Outcomes

At the end of this laboratory activity, students should be able to:

1. Differentiate between ROS 2 Topics, Services, Actions, and Parameters.
2. Execute ROS 2 Services for request-response communication.
3. Execute ROS 2 Actions and analyze action feedback.
4. Configure and modify ROS 2 Parameters.
5. Create and execute ROS 2 Launch Files.
6. Integrate multiple ROS 2 nodes using launch-based workflows.

---

## Introduction

ROS 2 provides several mechanisms for communication and system configuration beyond the Publisher-Subscriber model.

In this laboratory, students will explore:

- **Services** for synchronous request-response communication.
- **Actions** for long-running tasks requiring continuous feedback.
- **Parameters** for configuring node behavior during runtime.
- **Launch Files** for starting and managing multiple ROS 2 nodes simultaneously.

These concepts are essential for developing modular, configurable, and scalable robotic systems.

---

## Pre-Laboratory Tasks

Before attending the laboratory session, you must know the answers to the following questions.

### Task 1

Explain the differences between:

- Topic
- Service
- Action

Provide one ROS application example for each.

---

### Task 2

Study the following command:

```bash
ros2 param --help
```

List and explain three parameter-related commands.

---

### Task 3

Study the following command:

```bash
ros2 launch --help
```

Briefly explain:

1. What is a launch file?
2. Why is a launch file useful in robotic applications?

---

# Part A: ROS 2 Services

## Objective

To understand the implementation and usage of ROS 2 Services.

### Step 1

Launch the turtlesim node.

```bash
ros2 run turtlesim turtlesim_node
```

### Step 2

Open a new terminal and display available services.

```bash
ros2 service list
```

### Step 3

Display the service type of `/spawn`.

```bash
ros2 service type /spawn
```

### Step 4

Spawn a second turtle.

```bash
ros2 service call /spawn turtlesim/srv/Spawn "{x: 5.0, y: 5.0, theta: 0.0, name: 'robot2'}"
```

### Step 5

Clear the simulator screen.

```bash
ros2 service call /clear std_srvs/srv/Empty
```

### Evidence Required

- Screenshot showing service list.
- Screenshot showing service type.
- Screenshot showing successful turtle spawning.

---

# Part B: ROS 2 Actions

## Objective

To understand how ROS 2 Actions provide long-duration task execution with feedback.

### Step 1

Display available actions.

```bash
ros2 action list
```

### Step 2

Display action information.

```bash
ros2 action info /turtle1/rotate_absolute
```

### Step 3

Execute a rotation action.

```bash
ros2 action send_goal \
/turtle1/rotate_absolute \
turtlesim/action/RotateAbsolute \
"{theta: 3.14}"
```

### Step 4

Execute the action with feedback enabled.

```bash
ros2 action send_goal \
--feedback \
/turtle1/rotate_absolute \
turtlesim/action/RotateAbsolute \
"{theta: 1.57}"
```

### Evidence Required

- Screenshot showing action list.
- Screenshot showing action information.
- Screenshot showing action feedback.
- Screenshot showing turtle rotation.

---

# Part C: ROS 2 Parameters

## Objective

To understand configuration of ROS 2 nodes using Parameters.

### Step 1

List all available parameters.

```bash
ros2 param list
```

### Step 2

Display the current background colour value.

```bash
ros2 param get /turtlesim background_r
```

### Step 3

Modify the background colour.

```bash
ros2 param set /turtlesim background_r 255
```

```bash
ros2 param set /turtlesim background_g 200
```

```bash
ros2 param set /turtlesim background_b 0
```

### Step 4

Refresh the simulator.

```bash
ros2 service call /clear std_srvs/srv/Empty
```

### Step 5

Verify updated parameter values.

```bash
ros2 param get /turtlesim background_r
```

```bash
ros2 param get /turtlesim background_g
```

```bash
ros2 param get /turtlesim background_b
```

### Evidence Required

- Screenshot showing parameter list.
- Screenshot showing parameter modification.
- Screenshot showing updated turtlesim background colour.

---

# Part D: ROS 2 Launch Files

## Objective

To create and execute a ROS 2 Launch File.

### Step 1

Create a new package.

```bash
cd ~/ros2_ws/src

ros2 pkg create lab3_launch \
--build-type ament_python
```

### Step 2

Create a launch directory.

```bash
mkdir ~/ros2_ws/src/lab3_launch/launch
```

### Step 3

Create a file named:

```text
multi_node.launch.py
```

inside the `launch` folder.

### Step 4

Insert the following code.

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():

    return LaunchDescription([

        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='turtlesim'
        ),

        Node(
            package='turtlesim',
            executable='turtle_teleop_key',
            name='teleop'
        )

    ])
```

### Step 5

Build the workspace.

```bash
cd ~/ros2_ws

colcon build

source install/setup.bash
```

### Step 6

Execute the launch file.

```bash
ros2 launch lab3_launch multi_node.launch.py
```

### Evidence Required

- Screenshot of `multi_node.launch.py`.
- Screenshot showing successful launch execution.
- Screenshot showing multiple nodes running simultaneously.

---

## Demonstration

Students must demonstrate the completed activities to the instructor during the laboratory session.

| Item | Demonstration Requirement |
|--------|--------|
| Services | Execute a ROS 2 service and explain its purpose |
| Actions | Execute an action and display action feedback |
| Parameters | Modify and verify parameter values |
| Launch Files | Launch multiple nodes using a launch file |

---

## Submission

Submit **ONE PDF document** containing the following sections in the Author.

### Section A: Laboratory Evidence

Include screenshots showing:

1. Service list.
2. Service type.
3. Successful turtle spawning.
4. Action list.
5. Action feedback.
6. Parameter list.
7. Parameter modification.
8. Modified turtlesim background.
9. Launch file source code.
10. Successful launch execution.

### Section B: Source Code

Include the source code for:

```text
multi_node.launch.py
```

### Section C: Post-Laboratory Questions

Answer all Post-Laboratory Questions provided in this activity.

### File Naming Convention

```text
Lab3_MatricNo.pdf
```

**Example**

```text
Lab3_AE240001.pdf
```

---

## Post-Laboratory Questions

1. Compare Topics, Services and Actions in terms of communication model, response behaviour and suitable use cases. Provide one example application for each.

2. A warehouse robot consists of sensor nodes, navigation nodes, obstacle avoidance nodes, and battery monitoring nodes. Explain how Topics, Services, Actions, Parameters and Launch Files work together in this system.

---

# Assessment Rubric

## P4 – Perform ROS 2 Services, Actions, Parameters and Launch File Development (10 Marks, 5%)

| Criteria | Excellent | Good | Satisfactory | Weak | Marks |
|-----------|-----------|-----------|-----------|-----------|-----------|
| Service Implementation | Successfully discovers, analyses and executes all required services with complete evidence | Minor errors but services execute successfully | Partial completion | Unable to execute services correctly | 3 |
| Action Implementation | Successfully executes actions and interprets feedback correctly | Minor errors during execution | Partial completion | Unable to execute actions | 3 |
| Parameter Configuration | Correctly modifies and verifies parameters | Minor mistakes in configuration | Partial completion | Unable to modify parameters correctly | 2 |
| Launch File Development | Launch file created and executed successfully | Functional with minor issues | Partially functional | Not functional | 2 |

**Subtotal: 10 Marks (5%)**

---

## C4 – Analyse ROS 2 Communication and Execution Mechanisms (4 Marks, 2%)

| Criteria | Excellent | Good | Satisfactory | Weak | Marks |
|-----------|-----------|-----------|-----------|-----------|-----------|
| Analysis of Topics, Services and Actions | Clearly compares communication mechanisms, use cases, advantages and limitations with appropriate examples | Good comparison with minor inaccuracies | Basic comparison with limited analysis | Minimal or incorrect comparison | 2 |
| Analysis of ROS 2 System Integration | Clearly explains how Services, Actions, Parameters and Launch Files work together in a robotic application with appropriate justification | Good explanation with minor omissions | Basic explanation with limited justification | Minimal or incorrect explanation | 2 |

**Subtotal: 4 Marks (2%)**

---

## A3 – Professional Practice and Laboratory Engagement (4 Marks, 2%)

| Criteria | Excellent | Good | Satisfactory | Weak | Marks |
|-----------|-----------|-----------|-----------|-----------|-----------|
| Participation and Demonstration | Actively participates and demonstrates all tasks confidently | Demonstrates tasks with minor guidance | Requires significant guidance | Unable to demonstrate tasks | 2 |
| Documentation Quality | Complete, organised and professional submission with all required evidence | Minor omissions | Basic submission | Incomplete submission | 2 |

**Subtotal: 4 Marks (2%)**

---
