# ROS 2 Communication Mechanisms Using Turtlesim

## Course Information

| Item | Details |
|--------|--------|
| Course | BEE41603 Robot Operating System |
| Lab Activity | 3 |
| Topic | ROS 2 Communication Mechanisms |
| Platform | Windows 11 + WSL2 + ROS 2 Jazzy |
| Simulation Tool | Turtlesim |
| Duration | 3 Hours |

---

# Learning Outcomes

Upon completion of this laboratory activity, students should be able to:

1. Launch and interact with ROS 2 nodes using turtlesim.
2. Demonstrate Publisher/Subscriber communication using Topics.
3. Perform request-response communication using Services.
4. Execute long-running tasks using Actions.
5. Configure node behavior using Parameters.
6. Create and execute Launch Files for automated node startup.
7. Analyze the suitability of different ROS 2 communication mechanisms for robotic applications.

---

# Assessment Mapping

| Domain | Description | Marks | Weight |
|----------|------------|---------|---------|
| P4 | Perform ROS 2 communication tasks | 10 | 5% |
| C4 | Analyze and explain ROS 2 communication mechanisms | 4 | 2% |
| A3 | Documentation, coding practice and submission professionalism | 4 | 2% |
| **Total** | **18** | **9%** |

---

# Part A: Exploring ROS 2 Nodes

## Step A0: Verify Turtlesim Installation

Check whether the turtlesim package is available:

```bash
ros2 pkg list | grep turtlesim
```

Expected output:

```text
turtlesim
```

If no output is displayed, install turtlesim using:

```bash
sudo apt update
sudo apt install ros-jazzy-turtlesim
```

After installation, verify again:

```bash
ros2 pkg list | grep turtlesim
```

Record the verification result below.

| Verification Command | Result |
|----------------------|---------|
| ros2 pkg list \| grep turtlesim | |

---

## Step A1: Launch Turtlesim

Open Terminal 1:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtlesim_node
```

A Turtlesim window should appear.

---

## Step A2: Launch Teleoperation

Open Terminal 2:

```bash
source /opt/ros/jazzy/setup.bash
ros2 run turtlesim turtle_teleop_key
```

Control the turtle using the keyboard arrow keys.

---

## Step A3: Display Running Nodes

Open Terminal 3:

```bash
ros2 node list
```

### Task A

Record the running nodes.

| Node |
|--------|
| |
| |

---

### Question A

What is the function of each node?

---

# Part B: Publisher and Subscriber (Topics)

Topics are used for continuous data streaming between nodes.

## Step B1: List Available Topics

```bash
ros2 topic list
```

### Task B1

Record two topics and describe their purpose.

| Topic | Purpose |
|---------|---------|
| /turtle1/cmd_vel | |
| /turtle1/pose | |

---

## Step B2: Monitor Turtle Position

```bash
ros2 topic echo /turtle1/pose
```

Move the turtle and observe the data.

### Task B2

Record three observations.

1. ______________________________________

2. ______________________________________

3. ______________________________________

---

## Step B3: Display Topic Information

```bash
ros2 topic info /turtle1/pose
```

### Question B3

How many publishers and subscribers are associated with this topic?

Answer:

______________________________________

---

## Step B4: Publish a Velocity Command

Open a new terminal and execute:

```bash
ros2 topic pub --once /turtle1/cmd_vel geometry_msgs/msg/Twist \
"{linear: {x: 2.0}, angular: {z: 1.0}}"
```

### Task B4

Explain the resulting turtle movement.

---

### Analysis Question B

Why are Topics suitable for robot sensor data and motion commands?

---

# Part C: Services

Services provide request-response communication.

## Step C1: List Available Services

```bash
ros2 service list
```

### Task C1

Record three services.

| Service |
|----------|
| |
| |
| |

---

## Step C2: Check Service Type

```bash
ros2 service type /clear
```

### Question C2

What is the service type?

Answer:

______________________________________

---

## Step C3: Clear the Drawing

Move the turtle to create a drawing path.

Execute:

```bash
ros2 service call /clear std_srvs/srv/Empty
```

### Observation

Describe what happened.

---

## Step C4: Spawn a Second Turtle

```bash
ros2 service call /spawn turtlesim/srv/Spawn \
"{x: 3.0, y: 3.0, theta: 0.0, name: 'turtle2'}"
```

### Task C4

Record the service response.

---

### Analysis Question C

Why is spawning a turtle implemented as a Service instead of a Topic?

---

# Part D: Actions

Actions are designed for long-duration tasks that provide feedback.

## Step D1: List Available Actions

```bash
ros2 action list
```

### Task D1

Record the available action.

Answer:

______________________________________

---

## Step D2: Inspect Action Information

```bash
ros2 action info /turtle1/rotate_absolute
```

### Question D2

What is the action type?

Answer:

______________________________________

---

## Step D3: Send an Action Goal

```bash
ros2 action send_goal \
/turtle1/rotate_absolute \
turtlesim/action/RotateAbsolute \
"{theta: 1.57}"
```

Observe the turtle.

---

## Step D4: Observe Action Feedback

```bash
ros2 action send_goal --feedback \
/turtle1/rotate_absolute \
turtlesim/action/RotateAbsolute \
"{theta: 3.14}"
```

### Task D4

Record the feedback messages.

---

### Analysis Question D

Why is an Action more suitable than a Service for turtle rotation?

---

# Part E: Parameters

Parameters store configuration values for ROS 2 nodes.

## Step E1: View Available Parameters

```bash
ros2 param list
```

---

## Step E2: Display Parameter Values

```bash
ros2 param get /turtlesim background_r
```

```bash
ros2 param get /turtlesim background_g
```

```bash
ros2 param get /turtlesim background_b
```

### Task E2

Record the parameter values.

| Parameter | Value |
|------------|--------|
| background_r | |
| background_g | |
| background_b | |

---

## Step E3: Change the Background Colour

```bash
ros2 param set /turtlesim background_r 255
```

```bash
ros2 param set /turtlesim background_g 255
```

```bash
ros2 param set /turtlesim background_b 0
```

Refresh the screen:

```bash
ros2 service call /clear std_srvs/srv/Empty
```

### Task E3

Describe the changes observed.

---

### Analysis Question E

What advantages do Parameters provide compared to modifying source code?

---

# Part F: Launch Files

Launch files automate the startup of multiple ROS 2 nodes.

## Step F1: Create a Workspace

```bash
mkdir -p ~/lab3_ws/src
cd ~/lab3_ws
```

---

## Step F2: Create a Package

```bash
cd ~/lab3_ws/src
ros2 pkg create lab3_launch
```

---

## Step F3: Create a Launch Directory

```bash
mkdir -p ~/lab3_ws/src/lab3_launch/launch
```

---

## Step F4: Create a Launch File

Create the following file:

```bash
nano ~/lab3_ws/src/lab3_launch/launch/turtlesim.launch.py
```

Insert the code below:

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():

    return LaunchDescription([

        # Launch turtlesim node
        Node(
            package='turtlesim',
            executable='turtlesim_node'
        ),

        # Launch keyboard teleoperation node
        Node(
            package='turtlesim',
            executable='turtle_teleop_key',
            output='screen'
        )
    ])
```

Save and exit.

---

## Step F5: Build the Workspace

```bash
cd ~/lab3_ws
colcon build
```

Source the workspace:

```bash
source install/setup.bash
```

---

## Step F6: Execute the Launch File

```bash
ros2 launch lab3_launch turtlesim.launch.py
```

### Task F6

Capture the successful launch output.

---

### Analysis Question F

What are the advantages of using Launch Files in larger robotic systems?

---

# Self-Directed Troubleshooting

Students are encouraged to troubleshoot issues independently using:

- ROS 2 Documentation
- ROS Index
- ROS Answers
- GitHub Discussions
- Microsoft Copilot
- ChatGPT
- Gemini
- Claude

When requesting assistance from the instructor, students should be prepared to explain:

1. The issue encountered.
2. The troubleshooting steps attempted.
3. Relevant terminal outputs or ROS CLI commands used.
4. The likely cause of the issue.

These discussions may contribute to the instructor's evaluation of the student's analytical skills under the C4 assessment.

---

# Assessment Rubric

## P4: Practical Skills (10 Marks)

| Criteria | Marks |
|-----------|---------|
| Successfully launch turtlesim and teleop nodes | 1 |
| Demonstrate Publisher/Subscriber concepts using Topics | 2 |
| Demonstrate Service calls successfully | 2 |
| Demonstrate Action execution and feedback | 2 |
| Modify and verify Parameters | 1 |
| Create and execute Launch File successfully | 2 |
| **Total** | **10** |

---

## C4: Analysis and Understanding (4 Marks)

Assessment is conducted through instructor observation and oral questioning during the laboratory session.

### Suggested Interview Questions

1. Why are Topics suitable for continuous communication?
2. Why is `/spawn` implemented as a Service?
3. Why is `rotate_absolute` implemented as an Action?
4. What advantages do Parameters provide?
5. Why are Launch Files important in robotic systems?
6. Explain the differences between Topics, Services and Actions.
7. Give one practical robotics application for each communication mechanism.

### Rubric

| Marks | Description |
|---------|-------------|
| 4 | Accurately explains concepts, demonstrates strong analytical understanding, and justifies design choices |
| 3 | Good explanation with minor misconceptions |
| 2 | Partial understanding with limited analysis |
| 1 | Limited understanding and unable to justify actions |

---

## A3: Documentation and Professional Practice (4 Marks)

| Criteria | Marks |
|-----------|---------|
| Code neatness and meaningful comments | 1 |
| Report organization and completeness | 2 |
| Submission before deadline | 1 |
| **Total** | **4** |

### A3 Rubric

#### Code Neatness and Comments

| Marks | Description |
|---------|-------------|
| 1 | Launch file is neatly formatted and contains meaningful comments |
| 0 | Poor formatting or no comments |

#### Report Organization and Completeness

| Marks | Description |
|---------|-------------|
| 2 | Complete report with all required screenshots, answers and proper formatting |
| 1 | Minor omissions or formatting issues |
| 0 | Incomplete report |

#### Submission Timeliness

| Marks | Description |
|---------|-------------|
| 1 | Submitted on or before deadline |
| 0 | Submitted after deadline |

---

# Submission Requirements

Submit a single PDF report containing:

1. Student information (Name, Matric Number, Section).
2. Screenshots of:
   - `ros2 node list`
   - `ros2 topic list`
   - Topic publishing and subscription activities
   - Service calls
   - Action execution
   - Parameter modification
   - Launch file execution
3. Answers to all Analysis Questions.
4. Launch file source code.

---

# Naming Convention

```text
Lab3_<MatricNo>.pdf
```