# Transformations and Simulation

## 4.1 Understanding ROS 2 Transformations (TF2)

In robotics, a robot consists of multiple physical parts (e.g., chassis, wheels, sensors, arms). Each part exists in a specific 3D space. **TF2 (Transformation version 2)** is the ROS 2 package that lets the user keep track of multiple coordinate frames over time.

- TF2 maintains the relationship between coordinate frames in a **tree structure buffered in time**.  
- This allows users to transform points, vectors, and poses between any two coordinate frames at any desired point in time.

### 🔹 Core Concepts
- **Coordinate Frames**: Every component of a robot has its own local coordinate system (e.g., `base_link`, `lidar_link`).  
- **TF Tree**: Transformations are organized as a tree. Every frame has exactly one parent frame, preventing cycles.  
  - Common hierarchy: `map → odom → base_link → [sensor_links]`  

```mermaid
graph TD
    map[map]
    odom[odom]
    base[base_link]

    lidar[lidar_link]
    imu[imu_link]
    camera[camera_link]

    map --> odom
    odom --> base
    base --> lidar
    base --> imu
    base --> camera
```
**Figure 4.1:** Relationship between common ROS 2 coordinate frames. The `map` frame provides a global reference, `odom` represents locally accumulated odometry, and `base_link` represents the robot body frame. Sensor frames such as LiDAR, IMU, and cameras are attached to the robot through the TF tree. Understanding these frame relationships is fundamental for robot localization, navigation, and sensor integration.

- **Broadcasters**: Nodes that publish transform data to `/tf` and `/tf_static`.  
- **Listeners**: Nodes that subscribe to `/tf`, storing the history of transforms and providing an API to query transforms.  

> **Note:**  
> - **Static transform (`/tf_static`)** → for components that never move relative to each other (e.g., camera fixed to chassis).  
> - **Dynamic transform (`/tf`)** → for moving parts (e.g., spinning wheel, robot moving relative to map).  

### 🧭 ROS Coordinate Frame Conventions ([REP 103](https://www.ros.org/reps/rep-0103.html) and [REP 105](https://www.ros.org/reps/rep-0105.html))

ROS 2 adopts **SI units** and a **right‑handed coordinate system** for all frames.  
These conventions ensure consistency across TF trees, URDF models, and Gazebo simulations.

| Frame Type       | Axis Orientation                  | Typical Use             | Notes                          |
|------------------|-----------------------------------|-------------------------|--------------------------------|
| **Body‑fixed**   | **X → forward**, **Y → left**, **Z → up** | Mobile robots, manipulators | Standard ROS 2 convention for physical bodies |
| **Geographic (ENU)** | **X → east**, **Y → north**, **Z → up** | Mapping, localization   | Used for short‑range Cartesian coordinates |
| **Optical frames** | **Z → forward**, **X → right**, **Y → down** | Cameras, depth sensors | Marked with `_optical` suffix |
| **NED frames**   | **X → north**, **Y → east**, **Z → down** | Aerial, marine systems  | Marked with `_ned` suffix |

#### 🔄 Rotation Representation
- **Roll** → rotation about X  
- **Pitch** → rotation about Y  
- **Yaw** → rotation about Z  

Yaw increases **counter‑clockwise** when viewed from above; in ENU, zero yaw points **east**.

#### 📐 Units and Chirality
- All measurements use **SI units** (meters, kilograms, seconds, radians).  
- All coordinate systems are **right‑handed** — curl fingers from X to Y, thumb points along Z (up).  
- Hardware drivers must transform data before publishing to standard ROS messages.

---

## 4.2 Unified Robot Description Format (URDF)

Before a robot can be visualized in RViz, simulated in Gazebo, or controlled using ROS 2, the system must understand the robot's physical structure. ROS 2 uses the **Unified Robot Description Format (URDF)** to describe how a robot is built.

URDF is an XML-based format used to define:

- Robot bodies (links)
- Connections between bodies (joints)
- Visual appearance
- Collision geometry
- Physical properties such as mass and inertia

Think of URDF as the robot's digital blueprint.

---

### Why Do We Need URDF?

Imagine a mobile robot equipped with:

- A chassis
- Two drive wheels
- A caster wheel
- A LiDAR sensor

ROS 2 needs to know:

- Where each component is located
- How components are connected
- Which parts can move
- Which parts remain fixed

Without a robot description, ROS 2 cannot construct the TF tree required for visualisation, simulation, navigation, or manipulation.

The typical workflow is:

```text
Robot Design
      ↓
URDF / Xacro
      ↓
Robot State Publisher
      ↓
TF Tree
      ↓
RViz / Gazebo
      ↓
Navigation & Control
```

---

## 4.2.1 A Robot Is a Tree Structure

One of the most important concepts in robotics is that a robot is represented as a **tree structure**.

In a tree:

- There is exactly one root link.
- Every other link has exactly one parent.
- Connections are defined through joints.
- Circular relationships are not allowed.

Example:

```mermaid
graph TD
    base[base_link]

    lw[left_wheel]
    rw[right_wheel]
    caster[caster_wheel]
    lidar[laser_frame]

    base --> lw
    base --> rw
    base --> caster
    base --> lidar
```

In this robot:

- `base_link` is the root.
- All other links are children.
- Joints connect each child to its parent.

This structure is similar to the TF tree discussed in Section 4.1.

---

## 4.2.2 Links: The Building Blocks of a Robot

A **link** represents a rigid body.

Examples:

- Robot chassis
- Wheel
- Camera
- LiDAR
- Robotic arm segment

Each physical component is represented by a unique link.

Example:

```xml
<link name="base_link">
</link>
```

A robot may contain many links:

```text
base_link
left_wheel_link
right_wheel_link
camera_link
laser_frame
```

### Root Link

The highest-level link in the robot is called the **root link**.

Characteristics:

- Has no parent joint.
- Serves as the reference body.
- Usually represents the robot chassis.

For most mobile robots:

```text
base_link
```

acts as the root link.

---

## 4.2.3 Joints: Connecting Links Together

Links alone do not create a robot.

Links must be connected using **joints**.

A joint defines:

1. Parent link
2. Child link
3. Relative position
4. Relative orientation
5. Allowed motion

Example:

```text
base_link
    │
wheel_joint
    │
left_wheel_link
```

Example URDF:

```xml
<joint name="left_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="left_wheel_link"/>
</joint>
```

Notice that:

- `base_link` is the parent.
- `left_wheel_link` is the child.

The parent-child relationship creates the robot hierarchy.

---

## 4.2.4 Understanding Parent and Child Links

Consider a LiDAR mounted on top of a robot.

```text
base_link
    │
laser_joint
    │
laser_frame
```

The robot body supports the LiDAR.

Therefore:

```xml
<parent link="base_link"/>
<child link="laser_frame"/>
```

Reversing the relationship would imply that the robot body is attached to the LiDAR, which does not match the physical structure of the robot.

A useful rule is:

> The parent link is usually the component supporting the child link.

---

## 4.2.5 Common Joint Types

Different robot components require different types of joints.

### Fixed Joint

No movement is allowed.

```text
base_link
    │
fixed_joint
    │
laser_frame
```

Typical applications:

- LiDAR
- Camera
- IMU
- Robot chassis components

```xml
<joint name="laser_joint" type="fixed">
```

---

### Continuous Joint

Unlimited rotational movement.

```text
base_link
    │
continuous_joint
    │
wheel_link
```

Typical applications:

- Differential-drive wheels
- Omni wheels

```xml
<joint name="left_wheel_joint" type="continuous">
```

---

### Revolute Joint

Rotational movement with limits.

Examples:

- Robotic elbow
- Gripper hinge

```xml
<joint name="elbow_joint" type="revolute">
```

---

### Prismatic Joint

Linear motion.

Examples:

- Linear actuator
- Sliding platform

```xml
<joint name="slider_joint" type="prismatic">
```

---

## 4.2.6 Visual, Collision, and Inertial Models

A single link often contains three separate descriptions.

### Visual Model

Defines how the robot looks.

Used by:

- RViz
- Gazebo rendering

```xml
<visual>
    <geometry>
        <box size="0.4 0.3 0.1"/>
    </geometry>
</visual>
```

---

### Collision Model

Defines the geometry used for collision checking.

Used by:

- Physics engines
- Motion planning
- Collision detection

```xml
<collision>
    <geometry>
        <box size="0.4 0.3 0.1"/>
    </geometry>
</collision>
```

Collision geometry is often simplified to improve simulation performance.

---

### Inertial Model

Defines physical behaviour.

Includes:

- Mass
- Center of mass
- Moment of inertia

```xml
<inertial>
    <mass value="5.0"/>
</inertial>
```

Without inertia values, simulation physics may become unrealistic or unstable.

---

## 4.2.7 Key URDF Tags

| Tag | Description |
|------|------------|
| `<robot>` | Root element containing the entire robot |
| `<link>` | Defines a rigid body |
| `<joint>` | Connects two links |
| `<visual>` | Visual appearance |
| `<collision>` | Collision geometry |
| `<inertial>` | Physical properties |
| `<material>` | Colour and texture |

Example:

```xml
<robot name="my_robot">

    <link name="base_link"/>

    <link name="laser_frame"/>

    <joint name="laser_joint" type="fixed">
        <parent link="base_link"/>
        <child link="laser_frame"/>
    </joint>

</robot>
```

---

## 4.2.8 Relationship Between URDF and TF2

The URDF structure is used to generate the TF tree.

Robot State Publisher reads the URDF and publishes transforms for every link.

URDF structure:

```text
base_link
├── left_wheel_link
├── right_wheel_link
└── laser_frame
```

Corresponding TF tree:

```text
base_link
├── left_wheel_link
├── right_wheel_link
└── laser_frame
```

This allows ROS 2 to determine the position and orientation of every component relative to every other component.

---

## 4.2.9 Standard Mobile Robot Frames

Most ROS mobile robots follow a common frame hierarchy.

```text
map
 └── odom
      └── base_footprint
            └── base_link
                 ├── left_wheel_link
                 ├── right_wheel_link
                 └── laser_frame
```

### map

Global reference frame.

Used by:

- SLAM
- Localization
- Navigation

### odom

Local continuous frame generated from wheel odometry.

### base_footprint

Projection of the robot onto the ground.

### base_link

Main robot body.

### Sensor Frames

Examples:

- laser_frame
- camera_link
- imu_link

These frames move together with the robot.

---

## 4.2.10 Xacro (XML Macros)

As robot models become larger, URDF files become repetitive.

Xacro is an extension that allows:

- Variables
- Mathematical expressions
- Reusable macros
- Modular robot descriptions

Benefits:

- Less duplication
- Easier maintenance
- Better readability

Instead of writing wheel definitions multiple times, a wheel macro can be defined once and reused throughout the robot description.

🔹 Example
```xml
<xacro:macro name="wheel" params="prefix y_offset">
  <link name="${prefix}_wheel">
    <visual>
      <geometry>
        <cylinder radius="0.1" length="0.05"/>
      </geometry>
    </visual>
  </link>

  <joint name="${prefix}_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="${prefix}_wheel"/>
    <origin xyz="0.1 ${y_offset} -0.05" rpy="1.5708 0 0"/>
    <axis xyz="0 0 1"/>
  </joint>
</xacro:macro>

<!-- Reuse the macro for left and right wheels -->
<xacro:wheel prefix="left" y_offset="0.175"/>
<xacro:wheel prefix="right" y_offset="-0.175"/>
```

---

## 4.2.11 Common Student Mistakes

### Mistake 1: Multiple Root Links

Every robot must have exactly one root link.

❌ Invalid:

```text
base_link

laser_frame
```

✅ Valid:

```text
base_link
    │
laser_joint
    │
laser_frame
```

---

### Mistake 2: Reversed Parent-Child Relationship

Always connect links according to the physical structure of the robot.

---

### Mistake 3: Using Fixed Joints for Wheels

Drive wheels should normally use:

```text
continuous
```

instead of:

```text
fixed
```

---

### Mistake 4: Missing Inertia Values

Gazebo requires realistic mass and inertia information.

---

### Mistake 5: Disconnected Sensor Frames

Every sensor frame should ultimately connect back to the root link.

---

## Summary

URDF provides a standard method for describing a robot's physical structure in ROS 2.

Key concepts from this section 4.2:

- A robot is represented as a tree structure.
- Links represent rigid bodies.
- Joints connect links together.
- A robot must have exactly one root link.
- `base_link` is commonly used as the root of a mobile robot.
- URDF is converted into a TF tree by Robot State Publisher.
- Visual, collision, and inertial properties define how robots look and behave.
- Xacro simplifies the creation of large robot models.

Understanding the parent-child relationship between links and joints is the foundation for building robot models, visualizing TF trees, and creating realistic simulations in Gazebo.

---
# 4.3 Gazebo Harmonic

## Introduction

After creating a robot model using URDF or Xacro, the next step is to test and validate the robot in a simulation environment. ROS 2 commonly uses **Gazebo Harmonic** for robot simulation.

Gazebo Harmonic is a modern robotics simulator that provides realistic physics, sensor simulation, environmental modeling, and robot interaction. It enables developers to test robot behavior safely before deploying software to actual hardware.

Unlike RViz2, which is primarily used for visualisation, Gazebo performs physical simulation by calculating how robots move, collide, accelerate, and interact with their surroundings.

---

## 4.3.1 Why Use Simulation?

Developing algorithms directly on physical robots can be costly, time-consuming, and potentially unsafe. Simulation offers a practical alternative during the development phase.

### Advantages of Simulation

| Real Robot | Gazebo Simulation |
|------------|------------------|
| Expensive hardware | No hardware cost |
| Risk of damage | Safe testing |
| Limited access | Unlimited experiments |
| Requires battery power | Continuous operation |
| Hardware wear and tear | No physical degradation |

Simulation allows developers to:

- Test robot behaviour safely
- Validate robot designs
- Debug software efficiently
- Evaluate navigation algorithms
- Simulate sensor data
- Reduce deployment risks

---

## 4.3.2 What Can Gazebo Simulate?

Gazebo provides realistic simulation of multiple robotics components.

### Physics Simulation

Gazebo calculates:

- Gravity
- Friction
- Forces and torques
- Momentum
- Collision responses

Example:

```text
Robot Falls
      ↓
Gravity Applied
      ↓
Collision Detected
      ↓
Robot Stops
```

### Sensor Simulation

Gazebo can simulate:

- LiDAR
- Camera
- RGB-D Camera
- IMU
- GPS
- Contact Sensors

Example:

```text
Virtual LiDAR
       ↓
Laser Scan Data
       ↓
/scan Topic
```

### Robot Motion

Gazebo supports:

- Differential-drive robots
- Ackermann steering robots
- Omnidirectional robots
- Robotic manipulators
- Mobile manipulators

### Environment Modelling

Gazebo worlds may represent:

- Laboratories
- Offices
- Warehouses
- Factories
- Outdoor environments

---

## 4.3.3 Gazebo and ROS 2 Architecture

Gazebo and ROS 2 communicate through a bridge interface.

```text
ROS 2 Node
      ↓
ROS Topic
      ↓
ros_gz_bridge
      ↓
Gazebo Harmonic
      ↓
Robot Model
      ↓
Physics Engine
```

### ROS 2 Nodes

Examples include:

- Teleoperation nodes
- Navigation stack (Nav2)
- MoveIt 2
- User-developed Python nodes

### ros_gz_bridge

`ros_gz_bridge` transfers messages between ROS 2 and Gazebo.

Example:

```text
ROS 2 /cmd_vel
        ↓
ros_gz_bridge
        ↓
Gazebo Velocity Command
```

Similarly,

```text
Gazebo LiDAR Data
        ↓
ros_gz_bridge
        ↓
ROS 2 /scan
```

This enables ROS 2 applications to communicate with the simulator.

---

## 4.3.4 Relationship Between URDF and Gazebo

The robot model developed using URDF/Xacro is reused inside Gazebo.

Workflow:

```text
URDF / Xacro
        ↓
Robot State Publisher
        ↓
TF Tree
        ↓
Gazebo Robot Model
        ↓
Simulation
```

The same robot description can be used by:

- RViz2
- Gazebo
- Nav2
- MoveIt 2
- Robot State Publisher

This promotes consistency throughout the development process.

---

## 4.3.5 Spawning a Robot

Before a simulation starts, the robot must be spawned into the virtual world.

```text
URDF/Xacro
      ↓
robot_description
      ↓
Spawn Process
      ↓
Gazebo World
```

Once spawned, Gazebo creates:

- Robot links
- Robot joints
- Sensors
- Plugins
- Collision models

The robot is then ready for simulation.

---

## 4.3.6 Gazebo Plugins

A plugin extends the functionality of a robot within Gazebo.

Without plugins, a robot may appear visually but cannot interact with ROS 2.

### Common Plugins

| Plugin | Purpose |
|----------|----------|
| Diff Drive Plugin | Controls wheel motion |
| Joint State Publisher Plugin | Publishes joint states |
| Camera Plugin | Simulates camera data |
| LiDAR Plugin | Simulates laser scans |
| IMU Plugin | Simulates IMU data |

Plugins function similarly to software drivers in a physical robot.

---

## 4.3.7 Differential Drive Plugin

Most educational and service robots use differential drive locomotion.

The Differential Drive Plugin converts velocity commands into wheel motion.

```text
Keyboard
      ↓
/cmd_vel
      ↓
Diff Drive Plugin
      ↓
Wheel Rotation
      ↓
Robot Movement
```

The plugin calculates wheel velocities based on:

- Linear velocity
- Angular velocity
- Wheel separation
- Wheel radius

Examples of differential-drive robots:

- TurtleBot
- Service robots
- Warehouse robots
- Educational robots

---

## 4.3.8 Simulated Sensors

### LiDAR Simulation

```text
Environment
      ↓
Laser Ray Casting
      ↓
Distance Measurements
      ↓
/scan Topic
```

Applications:

- SLAM
- Localization
- Navigation
- Obstacle avoidance

### Camera Simulation

```text
Virtual Camera
      ↓
Image Generation
      ↓
Image Topic
```

Applications:

- Computer vision
- Object detection
- Visual navigation

### IMU Simulation

```text
Robot Motion
      ↓
Acceleration
      ↓
Angular Velocity
      ↓
IMU Data
```

Applications:

- Localization
- State estimation
- Sensor fusion

---

## 4.3.9 Understanding the Physics Engine

Gazebo uses a physics engine to simulate realistic robot behaviour.

The physics engine calculates:

- Gravity
- Friction
- Contact forces
- Momentum
- Inertia effects

Example:

```text
/cmd_vel
      ↓
Wheel Force
      ↓
Ground Friction
      ↓
Robot Motion
```

This means robot movement is physically simulated rather than merely animated.

To achieve realistic simulation, robot models should include:

- Collision geometry
- Mass
- Inertia values

---

## 4.3.10 Common Simulation Problems

### Robot Falls Through the Ground

Possible causes:

- Missing collision geometry
- Invalid collision model

### Robot Does Not Move

Possible causes:

- Missing Differential Drive Plugin
- No `/cmd_vel` messages
- Incorrect wheel joint names

### Robot Floats Unnaturally

Possible causes:

- Missing inertial properties
- Incorrect mass values

### Sensors Produce No Data

Possible causes:

- Missing sensor plugins
- Incorrect bridge configuration

### Missing TF Frames

Possible causes:

- Robot State Publisher not running
- Disconnected URDF structure

---

## 4.3.11 ros2_control

### What is ros2_control?

In robotics, high-level software applications such as teleoperation, autonomous navigation, and motion planning generate commands that describe how a robot should move. However, these commands cannot directly control motors, servos, or actuators.

ROS 2 provides **ros2_control**, a standard robot control framework that acts as an interface between software applications and robot hardware.

It provides a common architecture for controlling both:

- Simulated robots
- Physical robots

Conceptually, ros2_control acts as a bridge between robot software and robot actuators.

```text
ROS 2 Application
        ↓
Controller
        ↓
Hardware Interface
        ↓
Actuator
```

Without a control framework, software commands cannot be translated into actual robot movement.

---

### Why Do We Need ros2_control?

Consider a differential-drive robot being controlled using a keyboard.

```text
Keyboard
      ↓
teleop_twist_keyboard
      ↓
/cmd_vel
```

The `/cmd_vel` topic contains only a desired velocity command.

Example:

```yaml
linear:
  x: 0.5

angular:
  z: 0.0
```

This command simply means:

> Move forward at 0.5 m/s.

The command does not specify:

- Motor speed
- Wheel rotation rate
- Encoder feedback
- Wheel torque

A controller is required to convert the velocity command into individual wheel commands.

This is where ros2_control becomes important.

---

### Understanding the Robot Control Pipeline

A complete control pipeline typically consists of several layers.

```text
User Command
      ↓
ROS 2 Application
      ↓
Controller
      ↓
Hardware Interface
      ↓
Motors
      ↓
Robot Motion
```

Each layer performs a specific task:

| Layer | Responsibility |
|---------|--------------|
| ROS 2 Application | Generates desired robot behaviour |
| Controller | Converts commands into actuator commands |
| Hardware Interface | Communicates with hardware |
| Actuator | Produces physical movement |
| Robot | Executes motion |

---

### ros2_control for Mobile Robots

Consider a differential-drive robot.

The robot receives velocity commands through the `/cmd_vel` topic.

```text
Keyboard
      ↓
teleop_twist_keyboard
      ↓
/cmd_vel
      ↓
Diff Drive Controller
      ↓
Wheel Commands
      ↓
Robot Motion
```

The controller calculates:

- Left wheel velocity
- Right wheel velocity

using:

- Wheel radius
- Wheel separation
- Differential-drive kinematics

These wheel velocities are then applied to the robot.

---

### Example: Manual Teleoperation

In Chapter 4, students will control the robot using a keyboard.

The control flow is:

```text
Keyboard
      ↓
teleop_twist_keyboard
      ↓
/cmd_vel
      ↓
Diff Drive Controller
      ↓
Wheel Motors
      ↓
Robot Motion
```

Although the user only presses keys, multiple layers of control occur behind the scenes.

---

### Example: Autonomous Navigation

In Chapter 5, the Navigation2 (Nav2) framework will control the robot.

Instead of a human operator, Nav2 generates velocity commands.

```text
Nav2
  ↓
Path Planning
  ↓
/cmd_vel
  ↓
Diff Drive Controller
  ↓
Robot Motion
```

Notice that Nav2 still relies on the same controller.

The only difference is:

```text
Human Driver
```

becomes

```text
Autonomous Navigation System
```

---

### Example: Robot Manipulators

Robot arms require a different type of controller.

Example:

```text
MoveIt 2
      ↓
Motion Plan
      ↓
Joint Trajectory Controller
      ↓
Joint Motors
      ↓
Manipulator Motion
```

Instead of wheel velocities, the controller now manages:

- Joint positions
- Joint velocities
- Joint trajectories

for each robotic arm joint.

---

### Main Components of ros2_control

The ros2_control framework consists of several key components.

---

#### Hardware Interface

The hardware interface provides communication between ROS 2 and robot hardware.

Examples include:

- Wheel motors
- Servo motors
- Motor drivers
- Encoders
- Actuators

The hardware interface hides hardware-specific details from ROS 2 applications.

Conceptually:

```text
ROS 2
   ↓
Hardware Interface
   ↓
Robot Hardware
```

This abstraction allows the same software to be reused with different robots.

---

#### Controllers

Controllers are responsible for converting high-level commands into low-level actuator commands.

Common controllers include:

| Controller | Purpose |
|------------|-----------|
| Diff Drive Controller | Controls differential-drive robots |
| Joint State Broadcaster | Publishes joint information |
| Joint Trajectory Controller | Controls robotic arms |
| Gripper Controller | Controls grippers and end-effectors |

Controllers are robot-specific and depend on the robot configuration.

---

#### Controller Manager

The Controller Manager supervises all active controllers.

Responsibilities include:

- Loading controllers
- Activating controllers
- Deactivating controllers
- Monitoring controller status

Example:

```text
Controller Manager
      ├── Diff Drive Controller
      ├── Joint State Broadcaster
      └── Joint Trajectory Controller
```

The Controller Manager ensures that controllers operate correctly throughout the robot's lifecycle.

---

### ros2_control in Simulation

One major advantage of ros2_control is that it supports simulation and physical hardware using a similar architecture.

Simulation:

```text
ROS 2 Application
        ↓
Controller
        ↓
Gazebo Simulator
        ↓
Virtual Robot
```

Real Robot:

```text
ROS 2 Application
        ↓
Controller
        ↓
Hardware Interface
        ↓
Physical Robot
```

Because the architecture is similar, software developed in simulation can often be deployed to real robots with minimal changes.

---

### Relationship Between Gazebo and ros2_control

During simulation, Gazebo acts as virtual hardware.

The architecture becomes:

```text
ROS 2 Node
      ↓
Controller
      ↓
Gazebo Simulator
      ↓
Virtual Joint
      ↓
Robot Motion
```

This allows developers to test:

- Controllers
- Navigation algorithms
- Motion planning algorithms

before deploying to a physical robot.

---

### Example: Differential Drive Controller

Assume a robot has:

- Wheel radius = 0.05 m
- Wheel separation = 0.30 m

A command is sent:

```text
Linear Velocity = 0.5 m/s
Angular Velocity = 0.0 rad/s
```

through:

```text
/cmd_vel
```

The Differential Drive Controller computes:

```text
Left Wheel Velocity
Right Wheel Velocity
```

and applies these commands to the wheel joints.

The process is:

```text
/cmd_vel
      ↓
Diff Drive Controller
      ↓
left_wheel_joint
right_wheel_joint
      ↓
Robot Motion
```

---

### Example: Joint Trajectory Controller

For a robotic manipulator, MoveIt 2 may generate a command such as:

```text
Shoulder Joint = 45°
Elbow Joint = 90°
Wrist Joint = 30°
```

The controller converts these desired positions into motor commands.

Workflow:

```text
MoveIt 2
      ↓
Trajectory Planner
      ↓
Joint Trajectory Controller
      ↓
Joint Motors
      ↓
Manipulator Motion
```

Without a controller, the planned trajectory could never be executed.

---

### Why is ros2_control Important?

Most modern ROS 2 robots use ros2_control.

Examples include:

- TurtleBot
- Husky
- Clearpath robots
- Universal Robots (UR)
- Franka Emika Panda
- Mobile manipulators

Without ros2_control:

- Teleoperation cannot move the robot.
- Nav2 cannot perform autonomous navigation.
- MoveIt 2 cannot execute trajectories.
- Robot hardware cannot be controlled consistently.

Therefore, ros2_control serves as the critical bridge between robot software and robot hardware.

---

## 4.3.12 Simulation Development Workflow

A typical robotics development workflow is:

```text
Robot Design
      ↓
URDF/Xacro Development
      ↓
RViz Visualization
      ↓
Gazebo Simulation
      ↓
Plugin Configuration
      ↓
Motion Testing
      ↓
Sensor Validation
      ↓
Navigation and Manipulation
      ↓
Real Robot Deployment
```

---

## Summary

In this section 4.3, you learned that:

- Gazebo Harmonic is a robotics simulation platform.
- Gazebo simulates physics, sensors, and robot motion.
- URDF/Xacro models can be imported directly into Gazebo.
- Plugins provide robot functionality inside the simulator.
- The Differential Drive Plugin enables wheel-based motion.
- Simulated sensors generate realistic ROS 2 data.
- ros2_control provides a standard framework for robot controllers.
- Simulation reduces development risk before deployment to real hardware.
---
## 🤖 4.4 Example: Building a 2WD Differential Drive Robot Step‑by‑Step

In this complete example, we will set up the simulation environment, write the physical blueprint for a 2-Wheel Drive (2WD) robot equipped with a LiDAR sensor, and launch a multi-terminal simulation to manually drive it.

### Prerequisites: Install Required Packages

Ensure **Gazebo Harmonic** and ROS 2 integration tools are installed. Run the following commands:

```bash
# Simulator + ROS integration
sudo apt install ros-jazzy-ros-gz

# Communication bridge (ROS ↔ Gazebo)
sudo apt install ros-jazzy-ros-gz-bridge

# Xacro (compile robot XML macros)
sudo apt install ros-jazzy-xacro
```

## 📦 Part 1: Workspace and Package Setup

First, we need a ROS 2 package to organize our robot's files.

1.  **Create the Workspace and Package:**
      
    ```
    mkdir -p ~/ros2_ws/src
    cd ~/ros2_ws/src
    ros2 pkg create --build-type ament_python my_robot_description
    cd my_robot_description
    mkdir urdf
    ```
    

## 📐 Part 2: The Robot Blueprint (URDF/Xacro)

Create a file named `my_2wd_robot.urdf.xacro` inside the `urdf` folder and paste the code below.

**What makes this work?**

*   **Macros:** We use `<xacro:macro>` to calculate inertia and avoid writing the wheel code twice.
    
*   **Plugins:** The `<gazebo>` tags at the bottom load the `Sensors` engine for the LiDAR, the `DiffDrive` system for movement, and the `JointStatePublisher` to keep track of wheel rotations.

> [!NOTE]
> **XML Comments Must Be Removed**
>
> The XML code used in this example **must not contain any comments (`<!-- -->`)**. Before saving the file, remove all XML comments to avoid parsing or validation issues.
>
> Alternatively, you may copy the clean, comment-free XML code directly from the **ROS 2 Chapter 4 – Interactive Lecture Notes**:
>
> 🔗 https://sites.google.com/uthm.edu.my/ros2chapter4-interactivelectur/full-page-embed
>
Using the version provided in the Interactive Lecture Notes ensures that the XML file is correctly formatted and ready for use without additional modifications.  

```xml
<?xml version="1.0"?> <!-- XML declaration -->

<!-- Root robot definition and xacro namespace -->
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="my_2wd_robot">

  <!-- ===================================================== -->
  <!-- MACRO: BOX INERTIA                                    -->
  <!-- Reusable inertia calculator for box-shaped objects    -->
  <!-- ===================================================== -->
  <xacro:macro name="box_inertia" params="m w h d">

    <!-- Defines mass and inertia properties -->
    <inertial>

      <!-- Object mass (kg) -->
      <mass value="${m}"/>

      <!--
        Inertia matrix of a rectangular box

        m = mass
        w = width (x)
        h = height (y)
        d = depth (z)

        Standard rigid body inertia equations
      -->
      <inertia
        ixx="${(m/12) * (h*h + d*d)}"
        ixy="0.0"
        ixz="0.0"
        iyy="${(m/12) * (w*w + d*d)}"
        iyz="0.0"
        izz="${(m/12) * (w*w + h*h)}"/>
    </inertial>

  </xacro:macro>


  <!-- ===================================================== -->
  <!-- MACRO: CYLINDER INERTIA                               -->
  <!-- Reusable inertia calculator for cylindrical objects   -->
  <!-- ===================================================== -->
  <xacro:macro name="cylinder_inertia" params="m r h">

    <inertial>

      <!-- Mass of cylinder -->
      <mass value="${m}"/>

      <!--
        Inertia tensor for a solid cylinder

        m = mass
        r = radius
        h = height
      -->
      <inertia
        ixx="${(m/12) * (3*r*r + h*h)}"
        ixy="0"
        ixz="0"
        iyy="${(m/12) * (3*r*r + h*h)}"
        iyz="0"
        izz="${(m/2) * (r*r)}"/>

    </inertial>

  </xacro:macro>


  <!-- ===================================================== -->
  <!-- BASE FOOTPRINT FRAME                                  -->
  <!-- Ground-projected robot frame                          -->
  <!-- Common navigation reference frame                     -->
  <!-- ===================================================== -->
  <link name="base_footprint"/>


  <!-- ===================================================== -->
  <!-- ROBOT MAIN BODY                                       -->
  <!-- ===================================================== -->
  <link name="base_link">

    <!-- Visual appearance shown in RViz/Gazebo -->
    <visual>

      <!-- Chassis geometry -->
      <geometry>
        <box size="0.4 0.3 0.1"/>
      </geometry>

      <!-- Blue colour -->
      <material name="blue">
        <color rgba="0 0 1 1"/>
      </material>

    </visual>

    <!-- Collision model used for physics -->
    <collision>
      <geometry>
        <box size="0.4 0.3 0.1"/>
      </geometry>
    </collision>

    <!-- Add physical mass and inertia -->
    <xacro:box_inertia
      m="5.0"
      w="0.4"
      h="0.3"
      d="0.1"/>

  </link>


  <!-- ===================================================== -->
  <!-- FIXED JOINT: base_footprint → base_link               -->
  <!-- ===================================================== -->
  <joint name="base_joint" type="fixed">

    <!-- Parent frame -->
    <parent link="base_footprint"/>

    <!-- Child frame -->
    <child link="base_link"/>

    <!--
      Lift chassis 10 cm above ground
    -->
    <origin xyz="0 0 0.1" rpy="0 0 0"/>

  </joint>


  <!-- ===================================================== -->
  <!-- MACRO: WHEEL                                          -->
  <!-- Creates left or right wheel                           -->
  <!-- ===================================================== -->
  <xacro:macro name="wheel" params="prefix y_offset">

    <!-- Wheel link -->
    <link name="${prefix}_wheel">

      <!-- Visual representation -->
      <visual>

        <geometry>
          <cylinder radius="0.1" length="0.05"/>
        </geometry>

        <!-- Black wheel colour -->
        <material name="black">
          <color rgba="0 0 0 1"/>
        </material>

      </visual>

      <!-- Collision geometry -->
      <collision>
        <geometry>
          <cylinder radius="0.1" length="0.05"/>
        </geometry>
      </collision>

      <!-- Physical properties -->
      <xacro:cylinder_inertia
        m="1.0"
        r="0.1"
        h="0.05"/>

    </link>


    <!-- Wheel rotational joint -->
    <joint name="${prefix}_wheel_joint" type="continuous">

      <!-- Wheel attached to chassis -->
      <parent link="base_link"/>

      <!-- Wheel link -->
      <child link="${prefix}_wheel"/>

      <!--
        x = forward offset
        y = left/right offset
        z = wheel centre below chassis
      -->
      <origin
        xyz="0.1 ${y_offset} -0.05"
        rpy="1.5708 0 0"/>

      <!-- Rotation axis -->
      <axis xyz="0 0 1"/>

    </joint>

  </xacro:macro>


  <!-- Create left wheel -->
  <xacro:wheel
    prefix="left"
    y_offset="0.175"/>

  <!-- Create right wheel -->
  <xacro:wheel
    prefix="right"
    y_offset="-0.175"/>


  <!-- ===================================================== -->
  <!-- CASTER WHEEL                                          -->
  <!-- Passive support wheel                                 -->
  <!-- ===================================================== -->
  <link name="caster_wheel">

    <!-- Visual sphere -->
    <visual>
      <geometry>
        <sphere radius="0.05"/>
      </geometry>
    </visual>

    <!-- Collision sphere -->
    <collision>
      <geometry>
        <sphere radius="0.05"/>
      </geometry>
    </collision>

    <!-- Simplified inertia -->
    <inertial>

      <mass value="0.1"/>

      <inertia
        ixx="0.0001"
        ixy="0"
        ixz="0"
        iyy="0.0001"
        iyz="0"
        izz="0.0001"/>

    </inertial>

  </link>


  <!-- Fixed caster wheel -->
  <joint name="caster_joint" type="fixed">

    <parent link="base_link"/>
    <child link="caster_wheel"/>

    <!-- Positioned at rear of robot -->
    <origin xyz="-0.15 0 -0.05" rpy="0 0 0"/>

  </joint>


  <!-- ===================================================== -->
  <!-- LIDAR MOUNT FRAME                                     -->
  <!-- ===================================================== -->
  <link name="laser_frame">

    <!-- Visual -->
    <visual>

      <geometry>
        <cylinder radius="0.05" length="0.04"/>
      </geometry>

      <!-- Red colour -->
      <material name="red">
        <color rgba="1 0 0 1"/>
      </material>

    </visual>

    <!-- Collision -->
    <collision>
      <geometry>
        <cylinder radius="0.05" length="0.04"/>
      </geometry>
    </collision>

    <!-- Physical properties -->
    <xacro:cylinder_inertia
      m="0.1"
      r="0.05"
      h="0.04"/>

  </link>


  <!-- Attach lidar to robot -->
  <joint name="laser_joint" type="fixed">

    <parent link="base_link"/>
    <child link="laser_frame"/>

    <!-- Mounted at front-top -->
    <origin xyz="0.1 0 0.05" rpy="0 0 0"/>

  </joint>


  <!-- ===================================================== -->
  <!-- GAZEBO / GZ SIM PLUGINS                               -->
  <!-- ===================================================== -->
  <gazebo>

    <!-- Enable sensor simulation -->
    <plugin
      filename="gz-sim-sensors-system"
      name="gz::sim::systems::Sensors">

      <!-- Rendering engine -->
      <render_engine>ogre2</render_engine>

    </plugin>


    <!-- Differential drive controller -->
    <plugin
      filename="gz-sim-diff-drive-system"
      name="gz::sim::systems::DiffDrive">

      <!-- Left wheel joint -->
      <left_joint>left_wheel_joint</left_joint>

      <!-- Right wheel joint -->
      <right_joint>right_wheel_joint</right_joint>

      <!-- Distance between wheels -->
      <wheel_separation>0.35</wheel_separation>

      <!-- Wheel radius -->
      <wheel_radius>0.1</wheel_radius>

      <!-- Velocity command topic -->
      <topic>cmd_vel</topic>

      <!-- Odometry topic -->
      <odom_topic>odom</odom_topic>

      <!-- Odometry frame -->
      <frame_id>odom</frame_id>

      <!-- Robot base frame -->
      <child_frame_id>base_footprint</child_frame_id>

    </plugin>


    <!-- Publishes wheel joint states -->
    <plugin
      filename="gz-sim-joint-state-publisher-system"
      name="gz::sim::systems::JointStatePublisher">

      <topic>joint_states</topic>

      <joint_name>left_wheel_joint</joint_name>
      <joint_name>right_wheel_joint</joint_name>

    </plugin>

  </gazebo>


  <!-- ===================================================== -->
  <!-- GPU LIDAR SENSOR                                      -->
  <!-- ===================================================== -->
  <gazebo reference="laser_frame">

    <!-- Sensor attached to laser_frame -->
    <sensor name="gpu_lidar" type="gpu_lidar">

      <!-- Sensor pose relative to laser_frame -->
      <pose>0 0 0 0 0 0</pose>

      <!-- ROS/Gazebo topic -->
      <topic>scan</topic>

      <!-- Frequency (Hz) -->
      <update_rate>10</update_rate>

      <ray>

        <!-- Scanning configuration -->
        <scan>

          <horizontal>

            <!-- Number of beams -->
            <samples>640</samples>

            <!-- Angular resolution multiplier -->
            <resolution>1</resolution>

            <!-- Start angle (-180°) -->
            <min_angle>-3.14159</min_angle>

            <!-- End angle (+180°) -->
            <max_angle>3.14159</max_angle>

          </horizontal>

        </scan>

        <!-- Detection range settings -->
        <range>

          <!-- Minimum measurable distance -->
          <min>0.08</min>

          <!-- Maximum measurable distance -->
          <max>10.0</max>

          <!-- Distance resolution -->
          <resolution>0.01</resolution>

        </range>

      </ray>

      <!-- Always active -->
      <always_on>1</always_on>

      <!-- Display rays in Gazebo -->
      <visualize>true</visualize>

    </sensor>

  </gazebo>

</robot>
```

### Robot Description: my_2wd_robot

This robot description code defines a complete two‑wheel differential drive robot with physics, visuals, and sensors for **Gazebo Harmonic** and **ROS 2 integration**. Let’s walk through it step by step:

#### 1. Header and Robot Declaration
- Declares XML version.  
- Sets up the Xacro namespace.  
- Names the robot **my_2wd_robot**.

#### 2. Inertia Macros ⚙️
- **box_inertia**: calculates mass and inertia for rectangular parts.  
- **cylinder_inertia**: calculates mass and inertia for cylindrical parts.  
- Automates physics properties instead of manually entering values.


> Why Inertia Is Important
Inertia is the tendency of a body to resist changes in motion.  
For simulation, each link must include:
- **Mass** → how heavy the component is.  
- **Moment of inertia** → how the mass is distributed relative to rotation axes.  

Without inertia, Gazebo would treat links as massless shells, leading to unrealistic physics (e.g., wheels spinning without resistance or a chassis floating unnaturally).


> Box Inertia Formula
For rectangular components (like the chassis):

$I_{xx} = \frac{m}{12}(h^2 + d^2), \quad$
$I_{yy} = \frac{m}{12}(w^2 + d^2), \quad$
$I_{zz} = \frac{m}{12}(w^2 + h^2)$

- `m` = mass  
- `w` = width  
- `h` = height  
- `d` = depth  

> Cylinder Inertia Formula
For cylindrical components (like wheels or sensors):

$I_{xx} = I_{yy} = \frac{m}{12}(3r^2 + h^2), \quad$
$I_{zz} = \frac{m}{2}r^2$
- `m` = mass  
- `r` = radius  
- `h` = height/length  

> Worked Examples

* **Chassis (box inertia):**  
  Mass = 5.0 kg, Width = 0.4 m, Height = 0.3 m, Depth = 0.1 m  
  Results:  
  - $I_{xx} = 0.0417 \, \text{kg·m}^2$  
  - $I_{yy} = 0.0708 \, \text{kg·m}^2$  
  - $I_{zz} = 0.1042 \, \text{kg·m}^2$

* **Wheel (cylinder inertia):**  
  Mass = 1.0 kg, Radius = 0.1 m, Height = 0.05 m  
  Results:  
  - $I_{xx} = I_{yy} = 0.00271 \, \text{kg·m}^2$ 
  - $I_{zz} = 0.005 \, \text{kg·m}^2$

---

#### 3. Base Links
- **base_footprint**: ground reference frame.  
- **base_link**: main chassis, modeled as a blue box with collision geometry.  
- **base_joint**: fixed joint connecting the footprint to the chassis.

#### 4. Drive Wheels 🚗
- A `wheel` macro defines geometry, collision, inertia, and a continuous joint.  
- Instantiated twice for **left** and **right** wheels, positioned symmetrically.  
- Continuous joints allow rotation around the Z‑axis, enabling movement.

#### 5. Caster Wheel ⚪
- Small spherical wheel at the rear for stability.  
- Attached with a fixed joint to the chassis.  
- Provides balance but does not drive the robot.

#### 6. Laser Sensor 🔴
- Cylindrical link representing a LiDAR sensor.  
- Mounted on the chassis with a fixed joint.  
- Adds sensing capability for navigation and mapping.

#### 7. Gazebo Plugins 🧩
- **Sensors plugin**: enables rendering and sensor simulation.  
- **DiffDrive plugin**: connects wheel joints to `/cmd_vel`, publishes odometry to `/odom`.  
- **JointStatePublisher plugin**: publishes wheel joint states to `/joint_states`.

#### 8. LiDAR Sensor Configuration 🌐
- GPU‑accelerated LiDAR attached to `laser_frame`.  
- Publishes scans to `/scan`.  
- Configured with:
  - 640 samples across 360°  
  - Range: 0.08 m → 10 m  
  - Update rate: 10 Hz  
- Visualized in Gazebo for debugging and teaching.

#### ✅ Result
This URDF/Xacro file defines a robot with a chassis, two drive wheels, a caster wheel, and a LiDAR sensor.  
It includes physics properties, joints, and Gazebo plugins so the robot can be simulated in **Gazebo Harmonic** and controlled via **ROS 2**.

### TF Tree Diagram

```mermaid
    graph TD
    FOOTPRINT["base_footprint"]
    BASE["base_link"]
    LEFT["left_wheel"]
    RIGHT["right_wheel"]
    CASTER["caster_wheel"]
    LASER["laser_frame"]

    FOOTPRINT --> BASE
    BASE --> LEFT
    BASE --> RIGHT
    BASE --> CASTER
    BASE --> LASER
```
This diagram shows the hierarchy of frames:
- `base_footprint` is the ground‑level reference frame.  
- `base_link` is the chassis.  
- Wheels, caster, and laser sensor are all children of `base_link`.
- The DiffDrive plugin publishes odometry (`/odom`) as a topic, but it does not create an `odom` link in the URDF. Instead, it reports motion relative to `base_footprint`.

---

### Build the package

```
cd ~/ros2_ws
colcon build
source install/setup.bash
```
---

## 🚀 Part 3: Running the Simulation 

Open 5 separate terminals. **Always run `source ~/ros2_ws/install/setup.bash` in any new terminal** before running these commands.


| Terminal   | Purpose                     | Command                                                                 |
|------------|-----------------------------|-------------------------------------------------------------------------|
| Physics 🌍 | Open Gazebo                 | `gz sim empty.sdf` <br>*(Remember to click **Play ⏯️** in Gazebo!)*     |
| Blueprint 📜 | Publish the URDF           | `ros2 run robot_state_publisher robot_state_publisher --ros-args -p robot_description:="$(xacro ~/ros2_ws/src/my_robot_description/urdf/my_2wd_robot.urdf.xacro)"` |
| Bridge 🌉  | Connect ROS 2 to GZ         | `ros2 run ros_gz_bridge parameter_bridge /cmd_vel@geometry_msgs/msg/Twist@gz.msgs.Twist` |
| Spawner 👷 | Inject robot into world     | `ros2 run ros_gz_sim create -topic robot_description -name my_2wd_robot` |
| Teleop ⌨️ | Manual control              | `ros2 run teleop_twist_keyboard teleop_twist_keyboard`                  |

## 🎮 Part 4: Teleoperation Guide

Once Terminal 5 is running, you can drive the robot.

1.  **Focus the Window:** You must click on Terminal 5 so that it is the active window. The robot will not move if you type while looking at the Gazebo window!
    
2.  **Driving Controls:** Use the following keys to move:
    
    *   **`i`** : Move forward
        
    *   **`,`** (comma) : Move backward
        
    *   **`j`** : Turn left
        
    *   **`l`** : Turn right
        
    *   **`k`** : Stop completely
        
3.  **Speed Adjustment:**
    
    *   **`q` / `z`** : Increase/decrease max speeds by 10%
        
    *   **`w` / `x`** : Increase/decrease only linear speed by 10%
        
    *   **`e` / `c`** : Increase/decrease only angular speed by 10%

---

# 🌐 Interactive Learning Resource

To reinforce the concepts covered in this chapter, students are encouraged to explore the accompanying interactive lecture notes developed for this course.

The interactive notes provide:

✅ Visual explanations of TF2 concepts

✅ Interactive robot modelling examples

✅ URDF and Xacro demonstrations

✅ Gazebo simulation workflows

✅ ros2_control architecture illustrations

✅ Additional diagrams and learning resources

✅ Self-paced revision materials

These materials complement the GitHub Wiki notes and are intended to enhance understanding through visual and interactive learning.

🔗 **ROS 2 Chapter 4 – Interactive Lecture Notes**
https://sites.google.com/uthm.edu.my/ros2chapter4-interactivelectur/full-page-embed

> **Note:** Students are strongly encouraged to review the interactive notes after completing this chapter, particularly before attempting Lab Activity 4 and before progressing to Chapter 5 (Autonomous Navigation with Nav2).

---
