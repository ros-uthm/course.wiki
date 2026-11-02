# ROS 2 Services, Parameters, Actions and Launch Files: Robot Mission Control System
---

# 1. Overview

This laboratory activity extends the ROS 2 Topic communication system developed in **Lab Activity 2** into a complete robot command-and-control framework using **Services**, **Parameters**, **Actions**, and **Launch Files**.

Students will develop a simple Robot Mission Control System capable of:

- Sending mission requests using ROS 2 Services.
- Configuring robot behaviour using ROS 2 Parameters.
- Executing long-duration tasks through ROS 2 Actions.
- Managing multiple ROS nodes using ROS 2 Launch Files.

The activity is intentionally designed to be completed within **1.5–2 hours**, leaving additional time for troubleshooting, discussion, report preparation, and instructor consultation.

---

# 2. Assessment Overview

| Domain | Taxonomy Level | Assessment Focus | Marks | Weightage |
|----------|----------|----------|----------|----------|
| Psychomotor | P4 (Mechanism) | Implementation and demonstration of ROS 2 Services, Parameters, Actions and Launch Files | 10 | 5% |
| Cognitive | C4 (Analysis) | Analysis of communication and execution mechanisms in ROS 2 | 4 | 2% |
| Affective | A3 (Valuing) | Professional report writing, source code submission and ethics | 4 | 2% |
| **Total** |  |  | **18** | **9%** |

---

# 3. Learning Outcomes

Upon completion of this laboratory activity, students should be able to:

1. Implement ROS 2 service servers and clients.
2. Configure and modify ROS 2 parameters during runtime.
3. Execute and monitor ROS 2 actions.
4. Create and use launch files to start multiple ROS nodes.
5. Analyse appropriate use cases for Topics, Services and Actions.

---

# 4. System Architecture

The Robot Mission Control System consists of:

```text
                    ┌──────────────────────────┐
                    │    mission_controller    │
                    │      (Action Server)     │
                    └───────────┬──────────────┘
                                │
                    /execute_mission (Action)
                                │
                                ▼

┌───────────────────┐       ┌───────────────────┐
│ robot_operator    │──────▶│ mission_controller│
│  (Service Client) │       │  (Service Server) │
└───────────────────┘       └───────────────────┘
                                   ▲
                                   │
                        Parameter: max_speed
                                   │
                                   ▼

                      Launch File Starts:
                      • mission_service_server
                      • mission_parameter_node
```

---

# 5. Part A: Psychomotor Domain [P4]
## Practical Implementation and Demonstration (10 Marks)

Students are required to build, execute and demonstrate a complete ROS 2 Robot Mission Control System.

---

## Task 1: Create a Workspace and Package

Create a new ROS 2 workspace:

```bash
mkdir -p ~/lab3_ws/src
cd ~/lab3_ws/src
```

Create a Python package:

```bash
ros2 pkg create robot_mission_control \
--build-type ament_python \
--dependencies rclpy std_srvs example_interfaces launch_ros
```

---

## Task 2: Service Server Implementation

Create:

```text
mission_service_server.py
```

Requirements:

- Create a node named:

```text
mission_service_server
```

- Create a service:

```text
/start_mission
```

- Use:

```text
std_srvs/srv/SetBool
```

### Service Behaviour

When:

```text
data = True
```

Display:

```text
Mission Started
```

Return:

```text
success = True
message = "Mission execution approved"
```

When:

```text
data = False
```

Display:

```text
Mission Cancelled
```

Return:

```text
success = True
message = "Mission aborted"
```

---

## Task 3: Service Client Implementation

Create:

```text
mission_service_client.py
```

Requirements:

- Wait for:

```text
/start_mission
```

- Send request:

```text
True
```

- Print returned message from the server.

---

## Task 4: Parameter Configuration Node

Create:

```text
mission_parameter_node.py
```

Requirements:

Declare parameter:

```python
self.declare_parameter('max_speed', 0.5)
```

Create a timer that runs every:

```text
2 seconds
```

Display:

```text
Current speed limit: <value> m/s
```

Modify the parameter during runtime using:

```bash
ros2 param set
```

Example:

```bash
ros2 param set /mission_parameter_node max_speed 1.0
```

Observe the updated output.

---

## Task 5: Action Demonstration

To keep the activity achievable within the allocated duration, students will utilise an existing ROS 2 Action Server provided by Turtlesim.

Start turtlesim:

```bash
ros2 run turtlesim turtlesim_node
```

List available actions:

```bash
ros2 action list
```

Send an action goal:

```bash
ros2 action send_goal \
/turtle1/rotate_absolute \
turtlesim/action/RotateAbsolute \
"{theta: 3.14}"
```

Execute another goal while displaying feedback:

```bash
ros2 action send_goal \
/turtle1/rotate_absolute \
turtlesim/action/RotateAbsolute \
"{theta: 6.28}" \
--feedback
```

Observe:

- Goal submission
- Action feedback
- Final result

---

## Task 6: Launch File Implementation

Create directory:

```text
launch/
```

Create file:

```text
mission_bringup.launch.py
```

The launch file must start:

- mission_service_server
- mission_parameter_node

using a single command:

```bash
ros2 launch robot_mission_control mission_bringup.launch.py
```

---

## Task 7: Build and Execute

Update:

```text
setup.py
```

Register:

- mission_service_server
- mission_service_client
- mission_parameter_node

Build workspace:

```bash
cd ~/lab3_ws

colcon build \
--packages-select robot_mission_control
```

Source workspace:

```bash
source install/setup.bash
```

Launch the system:

```bash
ros2 launch robot_mission_control mission_bringup.launch.py
```

---

## Task 8: Verification and Evidence Collection

Capture screenshots showing:

### Services

```bash
ros2 service list
```

### Parameters

```bash
ros2 param list
```

### Actions

```bash
ros2 action list
```

### Nodes

```bash
ros2 node list
```

### ROS Graph

```bash
ros2 run rqt_graph rqt_graph
```

Required screenshots:

1. Service server running
2. Successful service response
3. Parameter value before modification
4. Parameter value after modification
5. Action execution with feedback
6. Launch file starting multiple nodes
7. rqt_graph visualisation

---

# 6. Psychomotor Assessment Rubric (10 Marks)

| Evaluation Criterion | Poor | Developing | Competent | Excellent | Marks |
|------------|------------|------------|------------|------------|------------|
| Workspace Setup & Build Configuration | Fails to create workspace/package | Workspace created but build fails | Builds with minor issues | Correct dependencies, successful build and sourcing | 3 |
| Service & Parameter Implementation | Not functional | Partially functional | Service OR parameter works correctly | Service server/client and parameter tuning fully functional | 2 |
| Action & Launch File Execution | Unable to execute | Requires assistance | Minor issues present | Action workflow and launch file fully functional | 3 |
| CLI Verification & Diagnostics | Unable to verify system | Limited verification | Most commands used correctly | Independently demonstrates all required ROS 2 CLI tools | 2 |
| **Total** | | | | | **10** |

---

# 7. Part B: Cognitive Domain [C4]
## Analysis Questions (4 Marks)

### Question 1 (2 Marks)

A developer wants to use a Topic instead of a Service to start a robot mission.

#### Answer the following:

1. Explain why a Service is more suitable than a Topic when acknowledgement from the receiver is required. (1 Mark)

2. Explain one disadvantage of using a continuously published Topic for a one-time command such as:

```text
Start Mission
```

(1 Mark)

---

### Question 2 (2 Marks)

A ROS 2 node contains:

```python
self.declare_parameter('max_speed', 0.5)
```

and is launched alongside multiple nodes through a launch file.

#### Answer the following:

1. Explain how ROS 2 parameters allow behaviour changes without modifying source code. (1 Mark)

2. Differentiate between a Service and an Action for a robot navigation task lasting several minutes. Explain why an Action is more suitable. (1 Mark)

---

# 8. Cognitive Assessment Rubric (4 Marks)

| Question | Unsatisfactory (0) | Partially Competent (1) | Fully Analytical & Accurate (2) | Marks |
|-----------|-----------|-----------|-----------|-----------|
| Question 1 | Incorrect explanation | Basic distinction provided | Clear explanation of request-response acknowledgement | 2 |
| Question 2 | Incorrect explanation | Partial understanding | Accurate explanation of parameter tuning and action execution | 2 |
| **Total** | | | | **4** |

---

# 9. Part C: Affective Domain [A3]
## Professional Practice and Documentation (4 Marks)

### Criterion 1: Report Quality and Source Code Submission (2 Marks)

The report shall include:

- mission_service_server.py
- mission_service_client.py
- mission_parameter_node.py
- mission_bringup.launch.py
- setup.py

All code must be inserted as formatted text and not screenshots.

---

### Criterion 2: Submission Timeliness and Ethics (2 Marks)

Students shall:

- Submit before the specified deadline.
- Produce original work.
- Acknowledge external references where appropriate.
- Maintain professional technical report formatting.

---

# 10. Affective Assessment Rubric (4 Marks)

| Dimension | Poor (0) | Capable (1) | Exemplary (2) | Marks |
|------------|------------|------------|------------|------------|
| Report Quality & Complete Code Submission | Missing or incomplete | Acceptable but inconsistent | Complete, organised and professionally formatted | 2 |
| Punctuality & Professional Ethics | Late or copied work | Submitted on time | On time, original and professionally prepared | 2 |
| **Total** | | | | **4** |

---

# 11. Report Submission Checklist

## Practical Evidence

- [ ] Service server screenshot
- [ ] Successful service client response
- [ ] Parameter value before modification
- [ ] Parameter value after modification
- [ ] Action feedback execution
- [ ] Launch file execution
- [ ] rqt_graph screenshot

## Cognitive Questions

- [ ] Question 1 completed
- [ ] Question 2 completed

## Source Code

- [ ] mission_service_server.py
- [ ] mission_service_client.py
- [ ] mission_parameter_node.py
- [ ] mission_bringup.launch.py
- [ ] setup.py

---