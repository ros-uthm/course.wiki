# 5.1 Introduction to Autonomous Navigation

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Define autonomous navigation.
2. Explain the difference between teleoperated and autonomous robots.
3. Identify the major components required for robot navigation.
4. Describe the navigation workflow in ROS 2.
5. Recognise real-world applications of autonomous mobile robots.

---

## What is Autonomous Navigation?

Autonomous navigation refers to the ability of a robot to move from one location to another without continuous human control.

To navigate autonomously, a robot must be able to:

- Perceive its environment
- Determine its current position
- Plan a path to its destination
- Avoid obstacles
- Control its motion safely

Unlike manually controlled robots, autonomous robots make decisions based on sensor data and navigation algorithms.

### Definition

> Autonomous navigation is the capability of a robot to determine its position, plan a path, and safely move towards a goal without continuous human intervention.

---

## Why is Autonomous Navigation Important?

Autonomous navigation enables robots to operate efficiently in dynamic environments where continuous human supervision is impractical.

Applications include:

- Warehouse automation
- Autonomous delivery robots
- Hospital service robots
- Agricultural robots
- Industrial logistics systems
- Inspection robots
- Mobile manipulators

The ability to navigate autonomously forms the foundation of modern service robotics.

---

## From Teleoperation to Autonomy

In Chapter 4, students learned how to control a robot using a keyboard.

### Teleoperated Robot

```text
Human Operator
       ↓
Keyboard
       ↓
teleop_twist_keyboard
       ↓
/cmd_vel
       ↓
Robot Motion
```

The robot can only move when commanded by a human.

---

### Autonomous Robot

```text
Navigation Stack
        ↓
Path Planning
        ↓
/cmd_vel
        ↓
Robot Motion
```

The robot generates its own motion commands and no longer depends on continuous human control.

---

## Characteristics of an Autonomous Robot

An autonomous mobile robot typically possesses the following capabilities:

### Environmental Awareness

The robot can perceive its surroundings using sensors such as:

- LiDAR
- Camera
- Depth camera
- IMU
- Wheel encoders

### Self-Localization

The robot estimates its own position within the environment.

For example:

```text
Current Position:
(x = 2.1 m, y = 3.5 m)

Orientation:
90°
```

### Path Planning

The robot determines the best route to a target location.

```text
Current Position
        ↓
Path Planning
        ↓
Goal Position
```

### Obstacle Avoidance

The robot detects static and dynamic obstacles and adjusts its movement accordingly.

Examples:

- Walls
- Furniture
- Equipment
- People

### Motion Control

The robot converts planned movement into wheel commands.

```text
Planned Path
      ↓
Velocity Commands
      ↓
Robot Motion
```

---

## Fundamental Components of Autonomous Navigation

Every autonomous navigation system consists of four major components.

```text
Perception
     ↓
Localization
     ↓
Planning
     ↓
Control
```

---

### Perception

Perception allows the robot to observe its environment.

Common sensors include:

| Sensor | Function |
|----------|----------|
| LiDAR | Distance measurement |
| Camera | Visual information |
| IMU | Orientation and acceleration |
| Encoder | Wheel motion measurement |

Perception provides the information required for navigation.

---

### Localization

Localization answers the question:

> "Where am I?"

The robot combines information from:

- Maps
- LiDAR
- Odometry
- IMU

to estimate its current position.

Example:

```text
map
  ↓
AMCL
  ↓
Current Pose
```

---

### Path Planning

Path planning answers the question:

> "How do I get there?"

The planner determines a safe path between:

- Current position
- Goal position

Example:

```text
Current Position
        ↓
Global Planner
        ↓
Path
        ↓
Goal
```

---

### Motion Control

Motion control converts the planned path into robot movement.

```text
Path
  ↓
Controller
  ↓
cmd_vel
  ↓
Robot Motion
```

This ultimately drives the wheels of the robot.

---

## Autonomous Navigation Workflow

A typical navigation workflow is shown below.

```text
Sensors
   ↓
Perception
   ↓
Localization
   ↓
Path Planning
   ↓
Motion Control
   ↓
Robot Movement
```

This process continuously repeats while the robot is operating.

---

## Example Navigation Scenario

Consider a delivery robot operating inside a university building.

### Mission

Move from:

```text
Robotics Laboratory
         ↓
Faculty Office
```

The robot must:

1. Identify its current location.
2. Determine the destination.
3. Plan a safe route.
4. Avoid obstacles.
5. Reach the destination.

The navigation pipeline becomes:

```text
Map
   ↓
Localization
   ↓
Goal Position
   ↓
Path Planning
   ↓
Obstacle Avoidance
   ↓
Robot Motion
```

---

## Navigation Challenges

Autonomous navigation is not always straightforward.

Robots must handle:

### Unknown Environments

The robot may encounter areas that have never been visited before.

### Dynamic Obstacles

Examples include:

- People
- Moving vehicles
- Other robots

### Sensor Noise

Sensors do not provide perfect measurements.

Examples:

- LiDAR reflections
- Wheel slippage
- IMU drift

### Position Errors

Small localization errors may accumulate over time.

The navigation system must continuously correct these errors.

---

## Autonomous Navigation in ROS 2

ROS 2 provides a complete navigation framework called **Navigation2 (Nav2)**.

Nav2 is responsible for:

- Localization
- Path planning
- Obstacle avoidance
- Recovery behaviours
- Goal execution

The architecture can be simplified as:

```text
Map
 ↓
Localization
 ↓
Nav2
 ↓
Path Planning
 ↓
Controller
 ↓
/cmd_vel
 ↓
Robot Motion
```

Students will explore Nav2 in detail throughout this chapter.

---

## Real-World Applications

### Warehouse Robot

```text
Pickup Station
       ↓
Storage Area
       ↓
Delivery Station
```

### Hospital Service Robot

```text
Pharmacy
      ↓
Patient Ward
      ↓
Nurse Station
```

### Agricultural Robot

```text
Crop Monitoring
        ↓
Path Following
        ↓
Data Collection
```

### Mobile Manipulator

```text
Navigate
     ↓
Approach Object
     ↓
Manipulate Object
     ↓
Transport Object
```

This final example is particularly important as it forms the basis of the Robocon 2027 mobile manipulator project discussed later in the course.

---

## Key Takeaways

✅ Autonomous navigation enables robots to move without continuous human control.

✅ Every navigation system requires perception, localization, planning, and control.

✅ Sensors provide information about the environment.

✅ Localization determines the robot's current position.

✅ Path planning determines how to reach a destination safely.

✅ Motion control converts plans into wheel commands.

✅ ROS 2 uses the Navigation2 (Nav2) framework to implement autonomous navigation.

✅ Autonomous navigation is a foundation for service robots, warehouse robots, and mobile manipulators.

---

## Reflection Questions

1. What is the difference between teleoperation and autonomous navigation?
2. Why does a robot need localization before it can navigate?
3. What role do sensors play in autonomous navigation?
4. Which navigation component determines the route between two locations?
5. Why is obstacle avoidance important in real-world robotic applications?

---

# 5.2 Navigation Fundamentals

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the fundamental concepts of robot navigation.
2. Identify the major components of a navigation system.
3. Describe the relationship between perception, localization, planning, and control.
4. Explain how autonomous robots move safely within an environment.
5. Understand the navigation pipeline used by ROS 2 Navigation2 (Nav2).

---

## Introduction

Navigation is one of the most important capabilities of an autonomous mobile robot.

In everyday life, humans navigate naturally by:

- Observing the environment
- Determining their current location
- Selecting a route
- Avoiding obstacles
- Moving toward a destination

Autonomous robots perform a similar process using sensors, algorithms, and control systems.

Consider the following task:

```text
Current Position
        ↓
Navigate to Goal
```

To achieve this, the robot must answer three important questions:

```text
Where am I?
Where should I go?
How do I get there?
```

These questions form the basis of robot navigation.

---

## What is Robot Navigation?

Robot navigation refers to the ability of a robot to move safely and efficiently from one location to another.

A navigation system must continuously:

1. Observe the environment.
2. Estimate the robot's position.
3. Plan a route to the destination.
4. Avoid obstacles.
5. Control robot movement.

Navigation therefore combines sensing, decision-making, and motion control.

---

## Core Components of Navigation

A complete navigation system typically consists of four major components:

```text
Perception
     ↓
Localization
     ↓
Planning
     ↓
Control
```

These components operate continuously while the robot is moving.

---

## Perception

### What is Perception?

Perception allows a robot to gather information about its surroundings.

The robot uses sensors to answer questions such as:

- What objects are nearby?
- Where are obstacles located?
- Is the path clear?

Without perception, a robot cannot understand its environment.

---

### Common Navigation Sensors

| Sensor | Purpose |
|----------|----------|
| LiDAR | Distance measurement |
| Camera | Visual information |
| Depth Camera | 3D perception |
| IMU | Orientation and acceleration |
| Wheel Encoder | Wheel motion measurement |

---

### Example: LiDAR Perception

```text
Environment
      ↓
LiDAR Scan
      ↓
Obstacle Detection
```

Applications include:

- Mapping
- Localization
- Obstacle avoidance

---

### Example: Odometry

Encoders measure wheel rotation.

```text
Wheel Rotation
      ↓
Distance Travelled
      ↓
Robot Position Estimate
```

Odometry provides an estimate of robot movement but may accumulate errors over time.

---

## Localization

### What is Localization?

Localization enables a robot to estimate its current position within an environment.

A localized robot knows:

```text
Position (x, y)

Orientation (θ)
```

without direct human assistance.

---

### The Localization Problem

A navigation system must answer:

> "Where am I?"

This information is critical because path planning depends on an accurate estimate of robot position.

---

### Localization Inputs

Localization typically combines:

```text
Map
 +
LiDAR
 +
Odometry
 +
IMU
      ↓
Localization Algorithm
      ↓
Robot Pose
```

---

### Pose Representation

A robot pose consists of:

```text
Position:
(x, y)

Orientation:
θ
```

Example:

```text
x = 2.4 m

y = 1.8 m

θ = 90°
```

This information describes the robot's location within the map.

---

## Path Planning

### What is Path Planning?

Path planning determines how the robot will travel from its current location to a desired goal.

The planner answers:

> "How do I get there?"

---

### Path Planning Process

```text
Current Position
        ↓
Planner
        ↓
Goal Position
        ↓
Safe Path
```

The path should:

- Avoid obstacles
- Be efficient
- Reach the destination safely

---

### Example

```text
Start
   ↓
Waypoint
   ↓
Destination
```

The planner calculates an appropriate route between these locations.

---

## Global Planning

Global planning generates a path across the entire map.

The planner considers:

- Current position
- Goal position
- Static obstacles

Workflow:

```text
Map
  ↓
Global Planner
  ↓
Global Path
```

---

### Characteristics of Global Planning

Global planning:

✅ Uses the entire map

✅ Produces long-range paths

✅ Focuses on destination reaching

✅ Operates at a higher level

Example:

```text
Office
   ↓
Corridor
   ↓
Laboratory
```

---

## Local Planning

### What is Local Planning?

Local planning is responsible for following the global path while reacting to nearby obstacles.

The local planner answers:

> "How do I move safely right now?"

---

### Local Planning Process

```text
Global Path
     +
Sensor Data
       ↓
Local Planner
       ↓
Velocity Commands
```

---

### Characteristics of Local Planning

Local planning:

✅ Uses real-time sensor data

✅ Performs obstacle avoidance

✅ Generates velocity commands

✅ Continuously updates robot motion

---

## Control

### What is Motion Control?

Control converts navigation decisions into robot movement.

The controller generates:

```text
Linear Velocity
Angular Velocity
```

which are published to:

```text
/cmd_vel
```

---

### Control Workflow

```text
Local Planner
      ↓
Controller
      ↓
/cmd_vel
      ↓
Robot Motion
```

This step directly drives the robot's wheels.

---

## Complete Navigation Pipeline

All navigation components work together as a complete system.

```text
Sensors
   ↓
Perception
   ↓
Localization
   ↓
Planning
   ↓
Control
   ↓
Robot Motion
```

This loop runs continuously while the robot is navigating.

---

## Navigation Example

Consider a robot operating inside a warehouse.

### Mission

Move from:

```text
Storage Area
       ↓
Packing Station
```

---

### Step 1: Perception

The robot uses LiDAR to detect:

- Shelves
- Boxes
- Walls

```text
LiDAR
    ↓
Environment Data
```

---

### Step 2: Localization

The robot estimates its current location.

```text
Map
 +
LiDAR
 +
Odometry
      ↓
Current Pose
```

---

### Step 3: Planning

The planner creates a route.

```text
Current Position
       ↓
Planner
       ↓
Goal
```

---

### Step 4: Control

The controller generates wheel commands.

```text
Path
  ↓
Controller
  ↓
/cmd_vel
```

---

### Step 5: Movement

The robot moves toward the destination.

```text
Wheel Velocities
       ↓
Robot Motion
```

---

## Navigation Hierarchy

The relationship between navigation components can be visualised as follows:

```text
Mission Goal
      ↓
Path Planning
      ↓
Local Planning
      ↓
Controller
      ↓
Robot Motion
```

Higher levels decide **where to go**, while lower levels determine **how to move**.

---

## Relationship with ROS 2 Navigation2 (Nav2)

ROS 2 Navigation2 implements all navigation components discussed in this section.

```text
Sensors
   ↓
Localization
   ↓
Nav2
   ↓
Global Planner
   ↓
Local Planner
   ↓
Controller
   ↓
/cmd_vel
   ↓
Robot Motion
```

The upcoming sections will study each component individually.

---

## Key Takeaways

✅ Navigation enables robots to move autonomously within an environment.

✅ Every navigation system contains four major components:
- Perception
- Localization
- Planning
- Control

✅ Perception provides information about the environment.

✅ Localization estimates the robot's position.

✅ Planning determines the route to the goal.

✅ Control converts plans into motion commands.

✅ Global planning determines the overall route.

✅ Local planning performs obstacle avoidance and path tracking.

✅ ROS 2 Navigation2 integrates all these functions into a complete autonomous navigation framework.

---

## Reflection Questions

1. What are the four major components of a navigation system?
2. Why is localization required before path planning?
3. What is the difference between global planning and local planning?
4. Which component generates velocity commands for the robot?
5. How does perception contribute to autonomous navigation?
6. Why is obstacle avoidance considered a local planning task?

---

# 5.3 Robot Sensors for Navigation

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the role of sensors in mobile robot navigation.
2. Identify the major sensors used in autonomous mobile robots.
3. Differentiate between LiDAR, cameras, IMUs, and wheel encoders.
4. Describe the ROS 2 topics associated with common navigation sensors.
5. Understand how sensor data is used by SLAM, localization, and Nav2.

---

## Introduction

Sensors allow robots to perceive and understand their environment.

Humans rely on:

- Eyes for vision
- Ears for hearing
- Inner ears for balance

Similarly, robots rely on sensors to obtain information about:

- Their surroundings
- Their position
- Their movement
- Nearby obstacles

Without sensors, autonomous navigation is impossible because the robot has no awareness of either itself or its environment.

---

## Why Are Sensors Important?

Consider a delivery robot moving inside a university building.

The robot must:

- Detect walls
- Identify obstacles
- Determine its location
- Estimate its movement
- Avoid collisions

To accomplish these tasks, the robot continuously collects data from multiple sensors.

```text
Environment
      ↓
Sensors
      ↓
Navigation Algorithms
      ↓
Robot Decisions
```

This process occurs continuously while the robot is operating.

---

## Navigation Sensor Categories

Navigation sensors can be grouped into two major categories.

### Environmental Sensors

These sensors provide information about the surroundings.

Examples:

- LiDAR
- Cameras
- Depth cameras

Applications:

- Mapping
- Localization
- Obstacle detection
- Object recognition

---

### Internal Sensors

These sensors provide information about the robot itself.

Examples:

- Wheel encoders
- IMU
- Motor feedback sensors

Applications:

- Odometry
- Motion estimation
- State estimation

---

## Multi-Sensor Navigation

Modern robots rarely rely on a single sensor.

Instead, multiple sensors are combined.

```text
LiDAR
    +
Encoder
    +
IMU
      ↓
Localization
      ↓
Navigation
```

This process is known as **sensor fusion**.

Using multiple sensors improves navigation accuracy and reliability.

---

# 5.3.1 LiDAR

## What is LiDAR?

LiDAR stands for:

```text
Light Detection And Ranging
```

A LiDAR sensor measures distances using laser beams.

The sensor continuously emits laser pulses and measures the time required for the reflected light to return.

```text
Laser Beam
      ↓
Hits Object
      ↓
Returns to Sensor
      ↓
Distance Calculated
```

---

## LiDAR in Mobile Robotics

LiDAR is one of the most widely used sensors for autonomous navigation.

Applications include:

- SLAM
- Localization
- Costmap generation
- Obstacle detection
- Path planning

---

## LiDAR Scan Representation

A typical LiDAR scan produces hundreds or thousands of range measurements.

```text
            Wall

   \    |    |    /
    \   |    |   /
     \  |    |  /
      \ |    | /
       Robot
```

The resulting data forms a 360° view of the environment.

---

## ROS 2 Topic

LiDAR data is typically published on:

```text
/scan
```

Message type:

```text
sensor_msgs/msg/LaserScan
```

Inspect data:

```bash
ros2 topic echo /scan
```

---

## Advantages of LiDAR

✅ Accurate distance measurements

✅ Reliable obstacle detection

✅ Works well for SLAM

✅ Independent of ambient lighting

---

## Limitations of LiDAR

❌ Cannot identify object types

❌ Higher cost compared to cameras

❌ Can be affected by reflective surfaces

---

# 5.3.2 Wheel Encoders

## What is a Wheel Encoder?

A wheel encoder measures wheel rotation.

As the wheel rotates, pulses are generated.

```text
Wheel Rotation
      ↓
Encoder Pulses
      ↓
Distance Calculation
```

This information is used to estimate robot movement.

---

## Encoder Applications

Wheel encoders provide:

- Distance travelled
- Robot velocity
- Robot heading estimation

They form the basis of odometry calculations.

---

## Odometry

Odometry estimates the robot position by integrating wheel motion.

```text
Encoder Data
      ↓
Odometry
      ↓
Estimated Robot Pose
```

---

## ROS 2 Topics

Common topics:

```text
/odom
```

Message type:

```text
nav_msgs/msg/Odometry
```

---

## Advantages of Encoders

✅ Low cost

✅ High update rate

✅ Simple implementation

✅ Essential for mobile robots

---

## Limitations of Encoders

❌ Wheel slippage causes errors

❌ Small errors accumulate over time

❌ Accuracy decreases over long distances

---

# 5.3.3 Inertial Measurement Unit (IMU)

## What is an IMU?

An IMU (Inertial Measurement Unit) measures:

- Linear acceleration
- Angular velocity
- Orientation

It helps the robot estimate its motion and heading.

---

## IMU Sensors

A typical IMU contains:

```text
Accelerometer
     +
Gyroscope
     +
Magnetometer
```

---

## IMU Applications

Common applications include:

- Localization
- Sensor fusion
- Motion estimation
- Orientation tracking

---

## ROS 2 Topic

IMU data is typically published on:

```text
/imu
```

Message type:

```text
sensor_msgs/msg/Imu
```

Inspect data:

```bash
ros2 topic echo /imu
```

---

## Advantages of IMU

✅ High update frequency

✅ Useful for orientation estimation

✅ Detects rapid movement

✅ Supports sensor fusion

---

## Limitations of IMU

❌ Sensor drift

❌ Accumulated integration errors

❌ Requires calibration

---

# 5.3.4 Cameras

## What is a Camera?

A camera captures images of the environment.

Unlike LiDAR, cameras provide rich visual information.

```text
Environment
      ↓
Camera Image
      ↓
Computer Vision
```

---

## Camera Applications

Cameras are commonly used for:

- Object detection
- Object tracking
- Visual navigation
- Human recognition
- Traffic sign recognition

---

## ROS 2 Topics

Typical topics include:

```text
/image_raw
```

Message type:

```text
sensor_msgs/msg/Image
```

---

## Advantages of Cameras

✅ Rich visual information

✅ Object recognition

✅ Lower cost

✅ Human-readable output

---

## Limitations of Cameras

❌ Sensitive to lighting conditions

❌ Higher computational requirements

❌ Distance estimation is more difficult

---

# 5.3.5 Depth Cameras

## What is a Depth Camera?

A depth camera measures the distance of objects in addition to capturing images.

Popular examples include:

- Intel RealSense
- Azure Kinect
- Orbbec cameras

---

## Depth Camera Output

```text
RGB Image
      +
Depth Information
```

Result:

```text
3D Perception
```

---

## Applications

Depth cameras are widely used in:

- Mobile robots
- Manipulators
- Obstacle avoidance
- Object detection
- Human-robot interaction

---

# 5.3.6 Sensor Fusion

## Why Sensor Fusion?

No single sensor is perfect.

Each sensor has strengths and weaknesses.

Example:

| Sensor | Strength | Weakness |
|----------|----------|----------|
| LiDAR | Accurate distances | No object recognition |
| Camera | Rich visual information | Affected by lighting |
| Encoder | Precise short-term motion | Accumulates drift |
| IMU | Fast orientation updates | Sensor drift |

Combining multiple sensors improves performance.

---

## Sensor Fusion Workflow

```text
LiDAR
    +
Odometry
    +
IMU
      ↓
Sensor Fusion
      ↓
Improved Localization
```

---

## Example: Navigation System

A typical ROS 2 navigation system may use:

```text
LiDAR
      ↓
Obstacle Detection

Encoder
      ↓
Odometry

IMU
      ↓
Orientation

All Data
      ↓
Localization
      ↓
Nav2
```

This combination provides robust navigation performance.

---

# 5.3.7 Sensors and the Navigation Stack

The sensors discussed in this section are used throughout the navigation pipeline.

```text
LiDAR
      ↓
SLAM

LiDAR + Odometry + IMU
              ↓
Localization

Localization
      ↓
Nav2

Nav2
      ↓
Path Planning

Path Planning
      ↓
Robot Motion
```

Understanding sensor roles is essential before learning mapping and localization in the next sections.

---

## Sensor Comparison Summary

| Sensor | Purpose | Typical ROS Topic |
|----------|----------|----------|
| LiDAR | Mapping and obstacle detection | `/scan` |
| Encoder | Odometry estimation | `/odom` |
| IMU | Orientation estimation | `/imu` |
| Camera | Visual perception | `/image_raw` |
| Depth Camera | 3D perception | `/camera/depth/image_raw` |

---

## Key Takeaways

✅ Sensors provide the information required for autonomous navigation.

✅ LiDAR is commonly used for mapping, localization, and obstacle detection.

✅ Wheel encoders provide odometry information.

✅ IMUs provide orientation and motion measurements.

✅ Cameras provide visual information about the environment.

✅ Depth cameras provide three-dimensional perception.

✅ Sensor fusion combines multiple sensors to improve navigation accuracy.

✅ Nav2 relies heavily on sensor data for safe and reliable operation.

---

## Reflection Questions

1. Why is LiDAR widely used in autonomous mobile robots?
2. What information does odometry provide?
3. Why do wheel encoders accumulate error over time?
4. What information can an IMU measure?
5. What are the advantages of cameras compared to LiDAR?
6. Why is sensor fusion important in autonomous navigation?
7. Which sensors would you choose for a mobile manipulator participating in Robocon 2027, and why?

---

# 5.4 Mapping with SLAM Toolbox

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the concept of Simultaneous Localization and Mapping (SLAM).
2. Describe the purpose of mapping in autonomous navigation.
3. Understand how SLAM Toolbox generates maps.
4. Interpret occupancy grid maps.
5. Save and reuse maps for localization and navigation.
6. Explain the relationship between SLAM, localization, and Nav2.

---

## Introduction

Before a robot can navigate autonomously, it must understand its environment.

Consider a robot entering an unfamiliar building for the first time.

The robot does not initially know:

- Where walls are located
- Where obstacles exist
- Which paths are accessible
- The dimensions of the environment

To operate effectively, the robot must first create a map.

This process is known as **Simultaneous Localization and Mapping (SLAM)**.

---

## What is SLAM?

SLAM stands for:

```text
Simultaneous
Localization
And
Mapping
```

SLAM is the process of:

1. Building a map of an unknown environment.
2. Estimating the robot's position within that map.

Both tasks occur simultaneously.

---

## Why is SLAM Necessary?

Imagine asking a robot:

```text
Navigate to Room B
```

If the robot has no map, it does not know:

- Where Room B is located
- Which corridors connect to Room B
- Which obstacles block the path

The robot must first create a map before it can navigate autonomously.

---

## The SLAM Problem

SLAM attempts to solve two questions at the same time:

### Question 1

```text
Where am I?
```

This is known as **localization**.

---

### Question 2

```text
What does the environment look like?
```

This is known as **mapping**.

---

### Combined SLAM Problem

```text
Unknown Environment
         +
Unknown Position
         ↓
SLAM
         ↓
Map
         +
Estimated Robot Pose
```

Solving both problems simultaneously makes SLAM one of the most important challenges in mobile robotics.

---

## Mapping Workflow

A typical mapping workflow is shown below.

```text
LiDAR
   +
Odometry
      ↓
SLAM Toolbox
      ↓
Occupancy Grid Map
```

As the robot moves:

1. LiDAR scans the environment.
2. Odometry estimates robot motion.
3. SLAM Toolbox combines the information.
4. A map is generated incrementally.

---

## How SLAM Works

As the robot moves, it continuously scans its surroundings.

```text
Robot Movement
       ↓
LiDAR Scan
       ↓
Feature Detection
       ↓
Map Update
```

Each new scan contributes additional information to the map.

Over time, the robot constructs a complete representation of the environment.

---

## SLAM Toolbox

### What is SLAM Toolbox?

SLAM Toolbox is a ROS 2 package commonly used for:

- 2D SLAM
- Online mapping
- Localization
- Map serialisation

It is widely used because it integrates well with:

- ROS 2 Jazzy
- Nav2
- Gazebo Harmonic

---

## SLAM Toolbox Architecture

```text
LiDAR
   +
Odometry
      ↓
SLAM Toolbox
      ↓
Map
      +
Robot Pose
```

SLAM Toolbox continuously updates both:

- The map
- The robot's estimated position

---

## Creating a Map

The robot must explore the environment while mapping.

Example:

```text
Start
  ↓
Forward
  ↓
Turn
  ↓
Explore
  ↓
Return
```

As exploration continues, more of the map becomes known.

---

### Good Mapping Practices

For accurate maps:

✅ Drive slowly

✅ Explore all accessible areas

✅ Avoid rapid rotations

✅ Minimise wheel slippage

✅ Ensure LiDAR data is functioning correctly

---

### Poor Mapping Practices

Avoid:

❌ Extremely fast motion

❌ Repeatedly scanning only one area

❌ Large odometry errors

❌ Unstable LiDAR data

Poor mapping can lead to inaccurate navigation later.

---

## Occupancy Grid Maps

SLAM Toolbox generates a map known as an **Occupancy Grid Map**.

The environment is divided into small cells.

Each cell stores information about occupancy.

---

## Understanding Occupancy Grid Maps

### Free Space

```text
White
```

The robot can move through this area safely.

---

### Occupied Space

```text
Black
```

The area contains an obstacle.

Examples:

- Walls
- Furniture
- Equipment

---

### Unknown Space

```text
Gray
```

The area has not yet been explored.

---

### Example

```text
██████████████
█            █
█            █
█   Robot    █
█            █
██████████████
```

The dark boundary represents obstacles such as walls.

---

## Relationship Between Mapping and Navigation

The generated map becomes a critical input for autonomous navigation.

Workflow:

```text
SLAM
 ↓
Map
 ↓
Localization
 ↓
Nav2
 ↓
Autonomous Navigation
```

Without a map, Nav2 cannot plan routes effectively.

---

## Saving a Map

After mapping is complete, the map must be saved for future use.

Example command:

```bash
ros2 run nav2_map_server map_saver_cli -f my_map
```

This generates:

```text
my_map.yaml
my_map.pgm
```

---

## Understanding Map Files

### PGM File

```text
my_map.pgm
```

Contains the map image.

Stores:

- Obstacles
- Free space
- Unknown areas

---

### YAML File

```text
my_map.yaml
```

Contains metadata about the map.

Example:

```yaml
image: my_map.pgm
resolution: 0.05
origin: [-5.0, -5.0, 0.0]
```

Information includes:

- Map resolution
- Map origin
- Occupancy thresholds

---

## Example Mapping Session

Consider a laboratory environment.

### Initial State

```text
Unknown Environment
```

---

### Robot Exploration

```text
Teleoperation
       ↓
LiDAR Scans
       ↓
SLAM Processing
```

---

### Map Generation

```text
Environment
       ↓
Occupancy Grid
```

---

### Save Map

```text
my_lab_map.yaml
my_lab_map.pgm
```

These files can now be reused for localization and navigation.

---

## Mapping Challenges

### Incomplete Exploration

If the robot only explores a small portion of the environment:

```text
Large areas remain unknown
```

Result:

- Poor navigation performance
- Incomplete maps

---

### Wheel Slippage

Wheel slippage affects odometry.

Consequences:

- Distorted maps
- Position estimation errors

---

### Sensor Noise

Noisy LiDAR data may produce:

- False obstacles
- Irregular walls
- Mapping errors

---

### Dynamic Objects

Objects that move during mapping may introduce errors.

Examples:

- People
- Chairs
- Mobile robots

For best results, mapping should be performed in a relatively static environment.

---

## Mapping vs Localization

Students often confuse these concepts.

### Mapping

The robot creates a map.

```text
Unknown Map
     ↓
SLAM
     ↓
Known Map
```

---

### Localization

The robot uses an existing map to estimate its position.

```text
Known Map
     ↓
Localization
     ↓
Current Pose
```

---

### Comparison

| Feature | Mapping | Localization |
|----------|----------|----------|
| Goal | Create map | Determine position |
| Requires map? | No | Yes |
| Uses SLAM? | Yes | No |
| Uses AMCL? | No | Yes |
| Chapter Section | 5.4 | 5.5 |

---

## Role of SLAM in the Navigation Pipeline

The complete navigation workflow can be summarised as:

```text
LiDAR
   ↓
SLAM Toolbox
   ↓
Map
   ↓
AMCL Localization
   ↓
Nav2
   ↓
Path Planning
   ↓
Robot Motion
```

SLAM is therefore the first step in autonomous navigation.

---

## Industrial Applications of SLAM

### Warehouse Robots

```text
Map Warehouse
       ↓
Navigate Between Storage Racks
```

---

### Delivery Robots

```text
Map Building
       ↓
Deliver Items Between Rooms
```

---

### Inspection Robots

```text
Map Facility
       ↓
Perform Autonomous Inspection
```

---

### Mobile Manipulators

```text
Map Environment
       ↓
Navigate to Object
       ↓
Manipulate Object
```

This workflow will later support the mobile manipulator project introduced in subsequent chapters.

---

## Key Takeaways

✅ SLAM stands for Simultaneous Localization and Mapping.

✅ SLAM enables robots to build maps while estimating their position.

✅ SLAM Toolbox is a popular ROS 2 package for 2D mapping.

✅ Occupancy grid maps represent free, occupied, and unknown space.

✅ LiDAR and odometry are commonly used for SLAM.

✅ Maps can be saved as `.pgm` and `.yaml` files.

✅ Mapping is performed before autonomous navigation.

✅ The resulting map is later used for localization and path planning.

---

## Reflection Questions

1. What does SLAM stand for?
2. Why must a robot create a map before autonomous navigation?
3. What information is required by SLAM Toolbox?
4. What is an occupancy grid map?
5. What do the white, black, and gray regions represent in a map?
6. What is the difference between mapping and localization?
7. Why is LiDAR commonly used for SLAM?
8. How will the map created in this section be used by Nav2?

---

# 5.5 Localization using AMCL

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the concept of robot localization.
2. Describe the role of localization in autonomous navigation.
3. Understand how AMCL estimates robot position.
4. Explain the relationship between maps, sensor data, and robot pose estimation.
5. Interpret particle filter localisation.
6. Understand how AMCL works with Nav2.

---

## Introduction

In the previous section, the robot created a map of its environment using SLAM Toolbox.

Once the map has been created, the robot must answer an important question:

```text
Where am I?
```

Knowing the environment alone is not sufficient for navigation.

The robot must also know:

- Its current position
- Its orientation
- Its location relative to the map

This process is known as **localization**.

---

## What is Localization?

Localization is the process of estimating a robot's position and orientation within a known environment.

A localized robot knows:

```text
Position (x, y)

Orientation (θ)
```

inside a previously generated map.

### Definition

> Localization is the process of determining a robot's pose within a known map.

Without localization, the robot cannot determine:

- Where it is
- Where it should go
- Whether it is following the correct path

---

## Why is Localization Necessary?

Consider a robot operating inside a laboratory.

The robot has a map but has just been switched on.

Although the map exists, the robot initially has no knowledge of its current location.

```text
Known Map

Unknown Position
```

This creates a problem.

If the robot does not know where it is located, it cannot plan a path to a destination.

Localization solves this problem by continuously estimating the robot's pose.

---

## Mapping vs Localization

Students often confuse mapping and localization.

### Mapping

The robot creates a map.

```text
Unknown Environment
      ↓
SLAM
      ↓
Map Created
```

### Localization

The robot uses an existing map.

```text
Known Map
     +
Sensor Data
      ↓
Localization
      ↓
Robot Pose
```

---

### Comparison

| Mapping | Localization |
|----------|----------|
| Creates a map | Uses an existing map |
| Environment initially unknown | Environment already known |
| Performed using SLAM | Performed using AMCL |
| Outputs a map | Outputs robot pose |

---

## What is AMCL?

AMCL stands for:

```text
Adaptive
Monte Carlo
Localization
```

AMCL is the standard localization method used by Navigation2 (Nav2).

AMCL estimates the robot's position by combining:

- A known map
- LiDAR measurements
- Odometry information

The result is a continuously updated estimate of the robot's pose.

---

## AMCL Workflow

The localization process can be summarised as:

```text
Map
 +
LiDAR
 +
Odometry
      ↓
AMCL
      ↓
Robot Pose
```

AMCL continuously compares real-world sensor data with the stored map to determine the most likely robot position.

---

## Inputs Required by AMCL

### Occupancy Grid Map

The map created using SLAM Toolbox provides environmental information.

```text
Known Environment
      ↓
Map
```

This map serves as the reference for localization.

---

### LiDAR Scan Data

LiDAR detects surrounding obstacles.

```text
Walls
Doors
Furniture
Equipment
```

Sensor information is typically obtained from:

```text
/scan
```

AMCL compares the LiDAR scan with the map.

---

### Odometry Data

Wheel encoders estimate robot movement.

```text
Wheel Rotation
      ↓
Odometry
      ↓
Estimated Motion
```

Odometry provides short-term position estimates.

---

## What is Robot Pose?

A robot pose consists of:

```text
Position:
(x, y)

Orientation:
θ
```

Example:

```text
x = 2.5 m

y = 1.8 m

θ = 90°
```

This information indicates:

- Location on the map
- Heading direction

Pose information is continuously updated during navigation.

---

## Understanding Particle Filters

AMCL uses a technique known as a **Particle Filter**.

Instead of assuming one position, AMCL considers many possible positions simultaneously.

Each possible pose is represented by a particle.

---

### Initial State

At startup, AMCL may not know where the robot is located.

```text
Map

* * * * * *
 * * * * *
* * * * * *
```

Particles are distributed across many possible locations.

---

### Sensor Comparison

AMCL compares:

```text
Expected Sensor Data
```

with

```text
Actual Sensor Data
```

Particles that better match the environment receive higher confidence.

Particles that do not match are gradually removed.

---

### Estimation Process

```text
Many Particles
       ↓
Sensor Comparison
       ↓
Good Particles Kept
       ↓
Poor Particles Removed
       ↓
Robot Pose Estimate
```

Over time, particles converge around the robot's true position.

---

## Visualising Particle Filters

In RViz, AMCL displays a cloud of particles around the robot.

Example:

```text
****************
*******R********
****************
```

Where:

```text
R = Robot
* = Particles
```

A well-localized robot typically shows a concentrated particle cloud.

---

## Initial Pose Estimation

Before localization begins, the user usually provides an approximate starting position.

In RViz:

```text
2D Pose Estimate
```

is used to set the initial robot pose.

Workflow:

```text
User Estimate
      ↓
Initial Pose
      ↓
AMCL Refinement
      ↓
Accurate Localization
```

Providing a reasonable estimate helps AMCL converge more quickly.

---

## Why Does AMCL Need a Map?

AMCL localizes the robot by comparing sensor readings to the map.

Example:

```text
Map Wall

LiDAR Detects Wall
```

If the detected wall appears at the expected location, confidence increases.

Without a map:

```text
No Reference
        ↓
No Localization
```

For this reason, localization requires a previously generated map.

---

## TF Frames Used in Localization

Several TF frames are important during localization.

```text
map
 ↓
odom
 ↓
base_link
```

### map Frame

Represents the global reference frame.

Generated by:

```text
Map
```

---

### odom Frame

Represents odometry-based motion.

Generated from:

```text
Wheel Encoders
```

---

### base_link Frame

Represents the robot body.

All sensors and actuators are attached to this frame.

---

## Relationship Between map and odom

A common question is:

> Why do we need both `map` and `odom`?

### odom Frame

Odometry is smooth but may drift over time.

```text
Encoder Error
      ↓
Position Drift
```

---

### map Frame

Localization corrects these errors.

```text
Map
     ↓
Localization
     ↓
Corrected Position
```

The map frame acts as the global reference.

---

## Localization Workflow

The complete localization process is:

```text
Map
 +
LiDAR
 +
Odometry
      ↓
AMCL
      ↓
Pose Estimate
      ↓
TF Updates
```

This cycle runs continuously while the robot is operating.

---

## Example Localization Scenario

Consider a robot inside an office environment.

### Step 1

A map already exists.

```text
office_map.yaml
```

---

### Step 2

The robot starts.

Initial position is unknown.

---

### Step 3

LiDAR begins scanning.

```text
Walls
Doors
Furniture
```

are detected.

---

### Step 4

AMCL compares sensor readings with the map.

---

### Step 5

The best matching location is determined.

```text
Current Position Found
```

---

### Step 6

Localization continuously updates as the robot moves.

---

## Localization and Navigation

Nav2 depends heavily on localization.

Workflow:

```text
Map
  ↓
AMCL
  ↓
Current Pose
  ↓
Nav2
  ↓
Path Planning
  ↓
Robot Motion
```

Without localization:

```text
No Current Position
      ↓
No Path Planning
      ↓
No Navigation
```

Therefore, localization is one of the most critical components of autonomous navigation.

---

## Common Localization Problems

### Incorrect Initial Pose

Symptoms:

- Robot appears in wrong location
- Navigation goals fail

Solution:

- Reset the initial pose

---

### Poor Map Quality

Symptoms:

- Unstable localization
- Particle cloud spreads widely

Solution:

- Generate a higher-quality map

---

### Missing TF Frames

Symptoms:

- AMCL fails to initialise
- Navigation errors

Solution:

- Verify TF tree

```bash
ros2 run tf2_tools view_frames
```

---

### Sensor Data Problems

Symptoms:

- Robot jumps unexpectedly
- Localization unstable

Possible causes:

- Incorrect LiDAR configuration
- Faulty odometry
- Sensor noise

---

## Localization in Real-World Applications

### Warehouse Robot

```text
Map Warehouse
       ↓
Localize Robot
       ↓
Navigate Between Shelves
```

---

### Hospital Delivery Robot

```text
Map Building
      ↓
Localize Robot
      ↓
Deliver Medication
```

---

### Mobile Manipulator

```text
Map Environment
       ↓
Localize Mobile Base
       ↓
Navigate to Object
       ↓
Manipulate Object
```

The manipulation task can only begin after the robot successfully localizes itself.

---

## Relationship Between SLAM and AMCL

The complete workflow developed so far is:

```text
LiDAR
   ↓
SLAM Toolbox
   ↓
Map

Map
 +
LiDAR
 +
Odometry
      ↓
AMCL
      ↓
Robot Pose
```

SLAM creates the map.

AMCL uses the map.

---

## Key Takeaways

✅ Localization determines the robot's position within a known map.

✅ AMCL stands for Adaptive Monte Carlo Localization.

✅ AMCL uses a particle filter to estimate robot pose.

✅ Localization requires:
- A map
- LiDAR data
- Odometry data

✅ The robot pose consists of position and orientation.

✅ AMCL continuously updates the robot pose while it moves.

✅ Nav2 relies on localization for autonomous navigation.

✅ Accurate localization is essential for reliable path planning and obstacle avoidance.

---

## Reflection Questions

1. What is localization?
2. What does AMCL stand for?
3. What inputs are required by AMCL?
4. What is a particle filter?
5. Why does AMCL require a map?
6. What is the difference between the `map` and `odom` frames?
7. Why is localization necessary before autonomous navigation?
8. How does AMCL support Nav2?

---

# 5.6 Introduction to Navigation2 (Nav2)

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of Navigation2 (Nav2) in ROS 2.
2. Describe the major components of the Nav2 framework.
3. Understand how Nav2 integrates mapping, localization, planning, and control.
4. Explain the flow of information within the navigation stack.
5. Identify the role of Nav2 in autonomous mobile robots.

---

## Introduction

In the previous sections, we learned how robots:

- Build maps using SLAM Toolbox
- Determine their location using AMCL
- Obtain information from sensors such as LiDAR and IMU

However, knowing the map and robot position alone is not sufficient.

The robot must also be able to:

- Accept a destination
- Generate a path
- Avoid obstacles
- Navigate safely
- Recover from failures

These capabilities are provided by the **Navigation2 (Nav2)** framework.

---

## What is Nav2?

Navigation2 (Nav2) is the official autonomous navigation framework for ROS 2.

Nav2 enables robots to autonomously:

- Navigate to goals
- Follow paths
- Avoid obstacles
- Recover from navigation failures
- Perform waypoint navigation

Nav2 is designed for:

- Differential-drive robots
- Ackermann steering robots
- Omnidirectional robots
- Service robots
- Warehouse robots
- Mobile manipulators

---

## Why Do We Need Nav2?

Consider the following scenario:

```text
Robot Position:
(2.0, 3.0)

Goal Position:
(8.0, 6.0)
```

The robot must determine:

```text
How do I get there?
```

Many decisions must be made:

- Which corridor should be used?
- How can obstacles be avoided?
- What happens if the path becomes blocked?
- How should the robot reach the destination safely?

Nav2 solves these problems automatically.

---

## Navigation Stack Overview

The complete navigation pipeline can be represented as:

```text
Map
 ↓
Localization
 ↓
Nav2
 ↓
Path Planning
 ↓
Motion Control
 ↓
Robot Motion
```

Nav2 sits at the centre of the navigation process.

---

## What Does Nav2 Provide?

Nav2 combines multiple navigation functions into a single framework.

### Localization Support

Uses:

```text
AMCL
```

to estimate robot position.

---

### Path Planning

Generates a route from:

```text
Current Position
        ↓
Goal Position
```

---

### Obstacle Avoidance

Detects obstacles and adjusts robot motion accordingly.

---

### Recovery Behaviours

Handles situations such as:

- Being stuck
- Navigation failure
- Path blockage

---

### Goal Execution

Ensures the robot reaches the requested destination.

---

## Nav2 Architecture

A simplified Nav2 architecture is shown below.

```text
Map
 ↓
AMCL
 ↓
Planner Server
 ↓
Controller Server
 ↓
Behavior Tree
 ↓
cmd_vel
 ↓
Robot
```

Each component has a specific responsibility.

---

## The Planner Server

### Purpose

The Planner Server determines:

```text
Where should the robot go?
```

It generates a path from:

```text
Current Position
        ↓
Goal Position
```

---

### Output

The planner produces:

```text
Global Path
```

Example:

```text
Start
 ↓
Corridor
 ↓
Doorway
 ↓
Goal
```

This path guides the robot toward its destination.

---

## The Controller Server

### Purpose

The Controller Server determines:

```text
How should the robot move?
```

It follows the path generated by the planner.

---

### Output

The controller generates:

```text
/cmd_vel
```

commands.

These commands are ultimately sent to:

```text
Diff Drive Controller
```

which drives the wheels.

---

## The Behavior Tree Navigator

### Purpose

The Behavior Tree Navigator coordinates navigation tasks.

It acts as the decision-making system of Nav2.

---

### Example Workflow

```text
Navigate to Goal
       ↓
Path Found?
       ↓
Yes
       ↓
Follow Path
```

If a problem occurs:

```text
Obstacle Detected
        ↓
Recovery Action
        ↓
Continue Navigation
```

The Behavior Tree manages these decisions automatically.

---

## The Costmaps

A costmap represents information about the environment.

Nav2 typically uses:

```text
Global Costmap
```

and

```text
Local Costmap
```

---

### Global Costmap

Provides information for:

```text
Long-Distance Path Planning
```

Uses:

- Map data
- Static obstacles

---

### Local Costmap

Provides information for:

```text
Obstacle Avoidance
```

Uses:

- Current sensor data
- Nearby obstacles

---

### Costmap Concept

```text
Obstacle
      ↓
Inflation Zone
      ↓
Safe Navigation Area
```

The robot attempts to avoid high-cost regions.

---

## Information Flow in Nav2

The complete navigation workflow is:

```text
LiDAR
   ↓
Localization (AMCL)
   ↓
Current Pose
   ↓
Planner Server
   ↓
Global Path
   ↓
Controller Server
   ↓
cmd_vel
   ↓
Robot Motion
```

The process repeats continuously while the robot is moving.

---

## Sending Navigation Goals

A destination can be specified using RViz.

Tools:

```text
Nav2 Goal
```

or

```text
2D Goal Pose
```

---

### Goal Workflow

```text
User Goal
     ↓
Nav2
     ↓
Path Planning
     ↓
Path Following
     ↓
Goal Reached
```

The user only provides the destination.

Nav2 handles the remaining navigation tasks automatically.

---

## Example Navigation Mission

Consider a service robot inside a faculty building.

### Mission

```text
Robotics Lab
      ↓
Admin Office
```

---

### Step 1

User selects destination.

```text
Goal Pose
```

---

### Step 2

Nav2 plans a route.

```text
Map
 ↓
Global Planner
 ↓
Path
```

---

### Step 3

Controller follows the path.

```text
Path
 ↓
cmd_vel
 ↓
Robot Motion
```

---

### Step 4

Robot reaches destination.

```text
Goal Reached
```

---

## Relationship Between Nav2 and ros2_control

Students often ask:

> How does Nav2 actually move the robot?

The answer is through the control framework discussed in Chapter 4.

```text
Nav2
 ↓
Controller Server
 ↓
cmd_vel
 ↓
Diff Drive Controller
 ↓
Wheel Joints
 ↓
Robot Motion
```

Nav2 never drives motors directly.

Instead, it generates velocity commands that are executed by controllers.

---

## Navigation Data Flow

The complete ROS 2 navigation architecture can be summarised as:

```text
LiDAR
   ↓
SLAM / Map
   ↓
AMCL
   ↓
Nav2
   ↓
Planner Server
   ↓
Controller Server
   ↓
cmd_vel
   ↓
ros2_control
   ↓
Robot Motion
```

This is one of the most important diagrams in Chapter 5.

---

## Real-World Applications of Nav2

### Warehouse Robot

```text
Storage Area
       ↓
Packing Station
```

---

### Delivery Robot

```text
Laboratory
       ↓
Office
```

---

### Hospital Robot

```text
Pharmacy
       ↓
Patient Ward
```

---

### Mobile Manipulator

```text
Navigate to Object
         ↓
Position Robot
         ↓
MoveIt 2 Manipulation
```

This becomes important later when mobile manipulation is introduced.

---

## Advantages of Nav2

✅ Modular architecture

✅ Supports autonomous navigation

✅ Obstacle avoidance capability

✅ Recovery behaviours

✅ Flexible configuration

✅ Integration with Gazebo

✅ Integration with ros2_control

✅ Suitable for real robots and simulation

---

## Limitations of Nav2

⚠️ Requires an accurate map

⚠️ Requires reliable localization

⚠️ Sensitive to poor sensor data

⚠️ Requires parameter tuning

⚠️ Performance depends on robot configuration

---

## Relationship with Upcoming Sections

The remaining sections of this chapter will explore the main Nav2 components in greater detail.

```text
5.7 Costmaps
        ↓
5.8 Global Planning
        ↓
5.9 Local Planning
        ↓
5.10 Behavior Trees
        ↓
5.11 Waypoint Navigation
```

These components collectively enable autonomous navigation.

---

## Key Takeaways

✅ Nav2 is the official ROS 2 autonomous navigation framework.

✅ Nav2 enables robots to navigate without continuous human control.

✅ Nav2 integrates localization, path planning, obstacle avoidance, and control.

✅ The Planner Server generates global paths.

✅ The Controller Server generates velocity commands.

✅ Behavior Trees coordinate navigation tasks and recovery behaviours.

✅ Nav2 relies on costmaps to represent the environment.

✅ Nav2 uses ros2_control to execute robot motion.

✅ Nav2 forms the foundation of autonomous mobile robot applications.

---

## Reflection Questions

1. What is Navigation2 (Nav2)?
2. Why is Nav2 required for autonomous navigation?
3. What is the role of the Planner Server?
4. What is the role of the Controller Server?
5. What does the Behavior Tree Navigator do?
6. How does Nav2 interact with ros2_control?
7. Why are costmaps required for navigation?
8. How does Nav2 support future mobile manipulator applications?

---

# 5.7 Understanding Costmaps

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of costmaps in autonomous navigation.
2. Differentiate between global and local costmaps.
3. Describe how obstacles are represented within a costmap.
4. Understand the role of costmaps in path planning and obstacle avoidance.
5. Explain the function of common costmap layers.
6. Understand how costmaps support Nav2 decision-making.

---

## Introduction

In the previous section, we learned that Navigation2 (Nav2) consists of:

- Localization
- Path Planning
- Control
- Behavior Trees

However, before Nav2 can generate a safe path, it must understand the robot's surroundings.

Although the occupancy grid map created by SLAM provides information about the environment, it is not sufficient for safe navigation.

The navigation system must also consider:

- Obstacle proximity
- Robot dimensions
- Safety margins
- Dynamic obstacles

To accomplish this, Nav2 uses **costmaps**.

---

## What is a Costmap?

A costmap is a grid-based representation of the environment where each cell is assigned a cost value representing the difficulty or risk of travelling through that area.

Instead of simply representing:

```text
Free Space
Obstacle
Unknown Space
```

a costmap also represents:

```text
Safe Areas
Risk Areas
Obstacle Boundaries
Occupied Areas
```

This allows Nav2 to make safer navigation decisions.

---

## Why Do We Need Costmaps?

Consider a robot navigating through a corridor.

```text
|            |
|            |
|   Robot    |
|            |
|            |
```

Although the robot can theoretically travel very close to walls, doing so increases the risk of collision.

A costmap allows Nav2 to prefer safer routes that provide adequate clearance from obstacles.

---

## Costmap Concept

The navigation system assigns costs to different regions.

```text
Obstacle
    ↓
High Cost

Near Obstacle
      ↓
Medium Cost

Open Space
      ↓
Low Cost
```

During planning, Nav2 attempts to minimise travel through high-cost areas.

---

## Costmap Representation

Each cell within the costmap contains a numerical value.

```text
Low Cost
    0

Medium Cost
   100

High Cost
   255
```

Higher values indicate greater risk.

Conceptually:

```text
Safe Area
████████████

Moderate Risk
▓▓▓▓▓▓▓▓▓▓▓▓

Obstacle
████████████
```

The planner attempts to avoid expensive areas whenever possible.

---

## How Costmaps Support Navigation

Costmaps are used by both:

```text
Global Planner
```

and

```text
Local Planner
```

Workflow:

```text
Map
  ↓
Costmap
  ↓
Planner
  ↓
Path
```

The planner uses the costmap to determine which routes are safe and efficient.

---

# 5.7.1 Global Costmap

## What is a Global Costmap?

The global costmap represents the overall navigation environment.

It is generated using:

```text
Map
 +
Static Obstacles
```

The global planner uses this information to generate long-distance routes.

---

## Purpose of the Global Costmap

The global costmap answers:

> "What is the best route to reach the destination?"

---

### Global Planning Example

```text
Start
  ↓
Corridor
  ↓
Intersection
  ↓
Goal
```

The global planner calculates the overall route before movement begins.

---

### Characteristics of the Global Costmap

✅ Covers the entire map

✅ Used for route generation

✅ Contains static obstacles

✅ Updates less frequently

---

## Global Costmap Workflow

```text
Occupancy Grid Map
         ↓
Global Costmap
         ↓
Global Planner
         ↓
Global Path
```

---

# 5.7.2 Local Costmap

## What is a Local Costmap?

The local costmap represents the environment immediately surrounding the robot.

Unlike the global costmap, it is updated continuously using sensor data.

---

## Purpose of the Local Costmap

The local costmap answers:

> "What obstacles are near me right now?"

This enables obstacle avoidance.

---

### Local Planning Example

```text
Global Path
      ↓

Person Appears
      ↓

Local Planner
      ↓

Avoid Obstacle
```

Even if the global path remains unchanged, the robot can react to nearby obstacles.

---

### Characteristics of the Local Costmap

✅ Smaller area

✅ Updated continuously

✅ Uses live sensor data

✅ Supports obstacle avoidance

✅ Used by the controller

---

## Local Costmap Workflow

```text
LiDAR
   ↓
Local Costmap
   ↓
Local Planner
   ↓
cmd_vel
```

The local planner generates commands that safely guide the robot.

---

# 5.7.3 Global vs Local Costmaps

Both costmaps are important, but they serve different purposes.

| Feature | Global Costmap | Local Costmap |
|----------|----------|----------|
| Coverage | Entire map | Area around robot |
| Purpose | Route planning | Obstacle avoidance |
| Input | Static map | Real-time sensors |
| Update Rate | Low | High |
| Used By | Global Planner | Local Planner |

---

## Analogy

Consider navigation using a smartphone.

### Global Costmap

```text
Google Maps Route
```

Provides the complete journey.

---

### Local Costmap

```text
Current Road Conditions
```

Shows nearby traffic, obstacles, and hazards.

Both are necessary for a successful journey.

---

# 5.7.4 Costmap Layers

Nav2 builds costmaps using multiple layers.

```text
Costmap
    ├── Static Layer
    ├── Obstacle Layer
    └── Inflation Layer
```

Each layer contributes specific information.

---

## Static Layer

The static layer uses the occupancy grid map created during mapping.

Provides:

- Walls
- Permanent obstacles
- Environmental structure

Workflow:

```text
Map
 ↓
Static Layer
```

This information remains relatively constant.

---

## Obstacle Layer

The obstacle layer uses sensor data.

Sources include:

- LiDAR
- Depth camera
- RGB-D camera

Workflow:

```text
Sensor Data
      ↓
Obstacle Layer
```

It represents dynamic obstacles that are observed during operation.

Examples:

- People
- Moving objects
- Other robots

---

## Inflation Layer

The inflation layer creates a safety buffer around obstacles.

Example:

```text
Obstacle
    ↓
Safety Margin
```

Without inflation:

```text
Path may pass too close to walls.
```

With inflation:

```text
Path provides a safer clearance.
```

---

## Inflation Example

Imagine a wall.

```text
XXXXXXXXX
```

Inflation produces:

```text
#########
XXXXXXXXX
#########
```

Where:

```text
X = Obstacle
# = High-Cost Region
```

The navigation system prefers routes away from inflated regions.

---

# 5.7.5 Robot Footprint

## What is a Robot Footprint?

The robot footprint represents the space occupied by the robot.

Example:

```text
Top View

+---------+
| Robot   |
+---------+
```

The footprint is used when calculating collision risk.

---

## Why is the Footprint Important?

Consider a robot navigating through a narrow corridor.

```text
Robot Width
        ↓
Must Fit Through Corridor
```

Without an accurate footprint:

- Collisions may occur
- Navigation becomes unreliable

---

## Footprint and Inflation

The footprint works together with the inflation layer.

```text
Robot Size
       +
Inflation Radius
       ↓
Safe Navigation
```

This helps prevent accidental collisions.

---

# 5.7.6 Obstacle Avoidance

Costmaps play a critical role in obstacle avoidance.

### Without a Costmap

```text
Goal
 ↓
Straight Path
 ↓
Obstacle Collision
```

---

### With a Costmap

```text
Goal
 ↓
Obstacle Detected
 ↓
Alternative Route
 ↓
Safe Navigation
```

Obstacles become high-cost regions that planners naturally avoid.

---

# 5.7.7 Costmaps in Nav2

The complete Nav2 workflow can now be extended.

```text
LiDAR
   ↓
Localization
   ↓
Global Costmap
   ↓
Global Planner
   ↓
Global Path
   ↓
Local Costmap
   ↓
Controller
   ↓
cmd_vel
   ↓
Robot Motion
```

Costmaps provide the environmental information required by both planners.

---

# 5.7.8 Practical Example

Consider a robot navigating inside a laboratory.

### Environment

```text
Tables
Chairs
Walls
Students
```

---

### Global Costmap

Provides:

```text
Laboratory Layout
```

---

### Local Costmap

Provides:

```text
Nearby Students
Nearby Chairs
Temporary Obstacles
```

---

### Navigation Result

```text
Global Route
      +
Obstacle Avoidance
      ↓
Safe Navigation
```

The robot reaches its destination while avoiding collisions.

---

## Common Costmap Problems

### Missing Obstacles

Possible causes:

- LiDAR not publishing
- Incorrect sensor configuration
- Costmap layer disabled

---

### Robot Too Close to Obstacles

Possible causes:

- Inflation radius too small
- Incorrect robot footprint

---

### Navigation Path Looks Strange

Possible causes:

- Poor map quality
- Resolution mismatch
- Incorrect cost values

---

### Robot Refuses to Move

Possible causes:

- Goal inside obstacle
- Excessive inflation radius
- Costmap configuration errors

---

## Relationship to Upcoming Sections

The next sections build upon costmaps.

```text
Costmaps
     ↓
Global Planning
     ↓
Local Planning
     ↓
Behavior Trees
     ↓
Waypoint Navigation
```

Understanding costmaps is essential because both planners depend on them.

---

## Key Takeaways

✅ A costmap is a navigation-oriented representation of the environment.

✅ Costmaps assign costs to different regions of the map.

✅ Global costmaps support long-range route planning.

✅ Local costmaps support obstacle avoidance.

✅ Costmap layers combine static maps and live sensor data.

✅ Inflation layers create safety margins around obstacles.

✅ Robot footprints help planners avoid collisions.

✅ Costmaps are essential for safe navigation in Nav2.

---

## Reflection Questions

1. What is a costmap?
2. Why do planners require costmaps?
3. What is the difference between a global costmap and a local costmap?
4. What is the purpose of the inflation layer?
5. Why is the robot footprint important?
6. Which costmap is responsible for obstacle avoidance?
7. How does LiDAR contribute to the local costmap?
8. What might happen if the inflation radius is configured too small?

---

# 5.8 Global Path Planning

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of global path planning in mobile robots.
2. Describe how a robot determines a route from its current position to a goal.
3. Understand the role of the Global Planner in Nav2.
4. Differentiate between global planning and local planning.
5. Explain how costmaps influence path generation.
6. Interpret global paths generated in RViz.

---

## Introduction

After a robot knows:

- Its environment (map)
- Its current location (localization)

the next question becomes:

```text
How do I get to my destination?
```

Finding a suitable route from the robot's current position to a desired goal is the responsibility of **Global Path Planning**.

Global planning is a fundamental capability of autonomous mobile robots and forms one of the core functions of Navigation2 (Nav2).

---

## What is Global Path Planning?

Global path planning is the process of generating a complete route from the robot's current location to a specified destination.

The planner considers:

- Robot position
- Goal location
- Static obstacles
- Global costmap

to determine a safe path.

### Definition

> Global path planning is the process of calculating an optimal route between a start location and a goal location using information about the entire environment.

---

## Why is Global Path Planning Necessary?

Consider the following office environment.

```text
  Start
    |
    |
+-----------+
|           |
| Obstacle  |
|           |
+-----------+
       |
       |
      Goal
```

A straight-line path would collide with the obstacle.

The robot must determine a safer route.

```text
Start
  |
  |____
       |
       |
       |
      Goal
```

The planner calculates this route automatically.

---

## The Navigation Question

Global planning answers:

```text
Where should I go?
```

It does not determine:

```text
How should I move right now?
```

That responsibility belongs to the local planner, discussed in the next section.

---

## Global Planning Workflow

The global planning process can be summarised as:

```text
Map
 +
Current Position
 +
Goal Position
         ↓
Global Planner
         ↓
Global Path
```

The resulting path is then passed to the local planner for execution.

---

## Inputs to the Global Planner

### Current Robot Pose

Provided by:

```text
AMCL Localization
```

Example:

```text
x = 2.5 m
y = 1.8 m
θ = 45°
```

This indicates the robot's current position.

---

### Goal Position

Specified by the user.

Typically through RViz:

```text
Nav2 Goal
```

Example:

```text
Goal:
x = 8.0 m
y = 5.0 m
```

---

### Global Costmap

The global planner uses the global costmap to identify:

- Walls
- Obstacles
- Restricted areas
- Safe regions

This prevents the planner from generating unsafe paths.

---

## Outputs of the Global Planner

The planner generates:

```text
Global Path
```

A global path consists of a series of poses connecting:

```text
Start
   ↓
Waypoint
   ↓
Waypoint
   ↓
Goal
```

The path represents the route the robot should follow.

---

## Understanding a Global Path

Consider a warehouse robot.

```text
Storage Area
        ↓
Packing Station
```

The generated path may resemble:

```text
Start
  ↓
Corridor
  ↓
Intersection
  ↓
Goal
```

The robot does not simply move directly toward the goal.

Instead, it follows a safe navigable route.

---

## Global Planning in Nav2

In Nav2, global planning is managed by the:

```text
Planner Server
```

The Planner Server:

- Receives a goal
- Accesses the global costmap
- Computes a path
- Sends the path to the controller

Architecture:

```text
Goal
  ↓
Planner Server
  ↓
Global Path
  ↓
Controller Server
```

---

## Planner Server Architecture

The planner server operates within the Nav2 framework.

```text
Map
 ↓
Global Costmap
 ↓
Planner Server
 ↓
Global Path
```

The resulting path is continuously monitored and updated when necessary.

---

## Characteristics of Global Planning

Global planning:

✅ Uses the entire map

✅ Considers static obstacles

✅ Generates long-distance routes

✅ Runs before movement begins

✅ May recalculate when conditions change

---

## Characteristics of Global Paths

A good global path should:

✅ Reach the destination

✅ Avoid known obstacles

✅ Minimise travel distance

✅ Maintain safe clearance

✅ Be computationally efficient

---

## How Costmaps Influence Planning

Recall that costmaps assign costs to different regions.

```text
Low Cost
     ↓
Preferred

High Cost
     ↓
Avoided
```

The planner attempts to minimise:

```text
Distance
      +
Navigation Cost
```

This often produces safer routes rather than the shortest possible routes.

---

## Example: Path Around an Obstacle

### Environment

```text
##############
#            #
#  Obstacle  #
#            #
##############
```

### Goal

```text
Start → Goal
```

### Planner Output

```text
Start
   \
    \
     \
      Goal
```

The planner generates a route around the obstacle instead of through it.

---

## Planning Algorithms

Various planning algorithms may be used.

Examples:

- Dijkstra
- A*
- Hybrid A*
- Smac Planner

The most common planner used in Nav2 is:

```text
A*
```

because it is:

- Efficient
- Reliable
- Widely adopted

---

## Understanding the A* Algorithm

A* searches for an optimal route between:

```text
Start
  ↓
Goal
```

while considering:

- Distance travelled
- Estimated distance remaining
- Navigation cost

Conceptually:

```text
Current Position
        ↓
Evaluate Alternatives
        ↓
Best Route Selected
```

---

## Example Planning Mission

Consider a university delivery robot.

### Task

Travel from:

```text
Robotics Laboratory
```

to

```text
Faculty Office
```

---

### Step 1

Determine robot position.

```text
AMCL
```

---

### Step 2

Select destination.

```text
RViz Goal
```

---

### Step 3

Generate path.

```text
Planner Server
      ↓
Global Path
```

---

### Step 4

Pass path to controller.

```text
Controller Server
```

---

### Step 5

Begin navigation.

```text
Robot Movement
```

---

## Visualising the Global Path in RViz

When Nav2 is running, the planned path appears in RViz.

Students will typically observe:

```text
Robot Position
      ↓
Path
      ↓
Goal
```

Displayed as a coloured line connecting the robot to the target.

The displayed path helps users verify that planning is functioning correctly.

---

## Replanning

Navigation environments may change over time.

Examples:

- New obstacles
- Blocked corridors
- Updated maps

When this occurs, Nav2 may generate a new path.

Workflow:

```text
Original Path
       ↓
Environment Changes
       ↓
Replanning
       ↓
Updated Path
```

This helps maintain safe navigation.

---

## Global Planning vs Local Planning

Students often confuse these concepts.

### Global Planning

Answers:

> Where should I go?

Example:

```text
Start
   ↓
Goal
```

Generates:

```text
Complete Route
```

---

### Local Planning

Answers:

> How should I move right now?

Generates:

```text
Velocity Commands
```

and performs obstacle avoidance.

---

### Comparison

| Global Planning | Local Planning |
|-----------------|---------------|
| Uses global map | Uses local sensor data |
| Generates complete route | Follows route |
| Long-range decision making | Short-range control |
| Planner Server | Controller Server |
| Goal-oriented | Motion-oriented |

---

## Common Global Planning Problems

### Cannot Find Path

Possible causes:

- Goal inside obstacle
- Incomplete map
- Isolated regions

---

### Planning Through Obstacles

Possible causes:

- Incorrect costmap configuration
- Poor obstacle representation

---

### Path Appears Inefficient

Possible causes:

- High inflation values
- Planner configuration
- Costmap resolution

---

### Frequent Replanning

Possible causes:

- Dynamic obstacles
- Localization instability
- Changing environments

---

## Global Planning in Real Applications

### Warehouse Robot

```text
Storage Area
       ↓
Packing Station
```

Global planning identifies the best route through the warehouse.

---

### Hospital Delivery Robot

```text
Pharmacy
      ↓
Patient Ward
```

Global planning selects the appropriate corridor network.

---

### Mobile Manipulator

```text
Robot Location
       ↓
Object Location
```

Global planning brings the robot to the object before manipulation begins.

---

## Relationship with the Next Section

Global planning determines:

```text
Where to go
```

The next section focuses on:

```text
How to follow the path
```

using:

```text
Local Planning
```

and

```text
Obstacle Avoidance
```

---

## Key Takeaways

✅ Global path planning generates a route from the robot's current position to a desired goal.

✅ The Planner Server is responsible for global planning in Nav2.

✅ Global planning uses:
- Localization
- Maps
- Global costmaps

✅ The result is a global path that guides robot navigation.

✅ Costmaps influence route selection.

✅ Replanning allows robots to adapt to environmental changes.

✅ Global planning focuses on route generation, while local planning focuses on path execution.

---

## Reflection Questions

1. What is global path planning?
2. What information is required by the Planner Server?
3. What is the output of a global planner?
4. How do costmaps influence path selection?
5. What is the purpose of replanning?
6. Why is global planning not sufficient on its own?
7. What is the difference between global planning and local planning?
8. How would global planning support a mobile manipulator in a Robocon object transport task?

---

# 5.9 Local Path Planning and Obstacle Avoidance

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of local path planning.
2. Differentiate between global and local planning.
3. Describe how a robot follows a global path.
4. Explain how local planners generate velocity commands.
5. Understand obstacle avoidance in Nav2.
6. Explain how local costmaps support real-time navigation.
7. Interpret the role of the Controller Server in Nav2.

---

## Introduction

In the previous section, we learned how the Global Planner generates a complete route from the robot's current position to a destination.

However, generating a path alone is not sufficient.

Consider the following situation:

```text
Map Created
     ↓
Path Generated
     ↓
Person Walks Into Corridor
```

The original path may no longer be safe.

The robot must now decide:

```text
How should I move right now?
```

This responsibility belongs to **Local Path Planning**.

---

## What is Local Path Planning?

Local path planning is the process of generating safe robot motion commands while following a global path.

Unlike global planning, local planning focuses on:

- Immediate surroundings
- Real-time sensor data
- Dynamic obstacles
- Robot motion control

### Definition

> Local path planning determines how a robot should move at the current moment while safely following a global path.

---

## Why Do We Need Local Planning?

Imagine a robot receives the following global path:

```text
Start
  ↓
Corridor
  ↓
Goal
```

While travelling:

```text
Person Appears
```

The robot must:

- Detect the person
- Slow down or stop
- Re-plan locally
- Continue safely

Without local planning, collisions would occur frequently.

---

## Global Planning vs Local Planning

Students often confuse these two concepts.

### Global Planning

Answers:

```text
Where should I go?
```

Produces:

```text
Global Path
```

Uses:

```text
Map
+
Global Costmap
```

---

### Local Planning

Answers:

```text
How should I move?
```

Produces:

```text
Velocity Commands
```

Uses:

```text
Sensors
+
Local Costmap
```

---

### Comparison

| Feature | Global Planning | Local Planning |
|----------|----------|----------|
| Goal | Route generation | Path execution |
| Scope | Entire map | Local environment |
| Input | Map & Goal | Sensors & Costmap |
| Output | Global path | Velocity commands |
| Nav2 Component | Planner Server | Controller Server |

---

## Local Planning Workflow

The local planning process can be summarized as:

```text
Global Path
      +
Sensor Data
      ↓
Local Planner
      ↓
Velocity Commands
      ↓
Robot Motion
```

The robot continuously evaluates its environment while moving.

---

## The Controller Server

In Nav2, local planning is managed by the:

```text
Controller Server
```

The Controller Server receives:

- Global path
- Current robot pose
- Sensor information

and generates:

```text
/cmd_vel
```

commands.

---

## Controller Server Architecture

```text
Global Path
      +
Current Pose
      +
Local Costmap
           ↓
Controller Server
           ↓
Velocity Commands
           ↓
Robot Motion
```

This process occurs continuously while navigation is active.

---

## Following a Path

A global path consists of many intermediate points.

Example:

```text
Start
  ↓
Waypoint 1
  ↓
Waypoint 2
  ↓
Waypoint 3
  ↓
Goal
```

The local planner ensures that the robot follows these points smoothly and safely.

---

## Understanding Local Costmaps

The local planner relies heavily on the local costmap.

The local costmap contains:

- Nearby obstacles
- Safety margins
- Sensor observations

Example:

```text
LiDAR
  ↓
Obstacle Detection
  ↓
Local Costmap
  ↓
Controller Server
```

Unlike the global map, the local costmap changes continuously.

---

## Dynamic Obstacles

One of the primary responsibilities of local planning is handling dynamic obstacles.

Dynamic obstacles include:

- Humans
- Robots
- Moving furniture
- Trolleys
- Vehicles

Example:

```text
Robot Path
     ↓
Person Appears
     ↓
Obstacle Detected
     ↓
Avoidance Behaviour
```

The robot must react immediately.

---

## Obstacle Avoidance

### Without Obstacle Avoidance

```text
Robot
   ↓
Obstacle
   ↓
Collision
```

---

### With Obstacle Avoidance

```text
Robot
   ↓
Obstacle Detected
   ↓
Path Adjusted
   ↓
Safe Navigation
```

Obstacle avoidance is one of the most important features of Nav2.

---

## Obstacle Avoidance Workflow

```text
LiDAR
  ↓
Obstacle Detection
  ↓
Local Costmap
  ↓
Local Planner
  ↓
Safe Velocity Commands
```

The process runs continuously throughout navigation.

---

## Velocity Commands

Local planners generate messages on:

```text
/cmd_vel
```

Message type:

```text
geometry_msgs/msg/Twist
```

Example:

```yaml
linear:
  x: 0.4

angular:
  z: 0.2
```

These values determine:

- Forward speed
- Turning rate

---

## Relationship with ros2_control

Recall from Chapter 4:

```text
cmd_vel
      ↓
Diff Drive Controller
      ↓
Wheel Velocities
      ↓
Robot Motion
```

The local planner generates commands, but ros2_control is responsible for executing them.

The complete workflow becomes:

```text
Local Planner
      ↓
cmd_vel
      ↓
Diff Drive Controller
      ↓
Wheel Joints
      ↓
Robot Motion
```

---

## Local Path Adjustment

The robot may need to make small corrections while following a path.

Example:

```text
Global Path
     ↓
Robot Drifts Slightly
     ↓
Controller Correction
     ↓
Robot Returns to Path
```

This process improves navigation accuracy.

---

## Example Navigation Scenario

Consider a delivery robot inside a faculty building.

### Mission

```text
Laboratory
     ↓
Admin Office
```

---

### Step 1

Global planner generates a path.

```text
Laboratory
     ↓
Corridor
     ↓
Office
```

---

### Step 2

A student enters the corridor.

```text
Dynamic Obstacle
```

---

### Step 3

LiDAR detects the obstacle.

```text
Obstacle Layer Updated
```

---

### Step 4

Controller Server adjusts robot motion.

```text
Avoid Obstacle
```

---

### Step 5

Robot continues navigation.

```text
Goal Reached
```

This demonstrates the importance of local planning.

---

## Common Local Planning Algorithms

Different controllers may be used in Nav2.

Examples include:

### DWB Controller

```text
Dynamic Window Approach
```

Characteristics:

- Fast
- Widely used
- Suitable for differential-drive robots

---

### Regulated Pure Pursuit

Characteristics:

- Smooth path following
- Good for service robots
- Popular in Nav2

---

### MPPI Controller

```text
Model Predictive Path Integral
```

Characteristics:

- Advanced optimization
- Improved obstacle avoidance
- Better performance in complex environments

---

## Recovery Behaviours

Sometimes local planning fails.

Examples:

- Robot trapped
- Impossible path
- Severe localization errors

Nav2 can perform recovery actions such as:

```text
Stop
Rotate
Back Up
Clear Costmaps
Retry Navigation
```

This improves robustness.

---

## Local Planning Challenges

### Narrow Corridors

The robot must maintain sufficient clearance.

---

### Dynamic Environments

People and moving objects introduce uncertainty.

---

### Sensor Noise

Incorrect sensor readings may cause unnecessary avoidance behaviour.

---

### Localization Errors

An inaccurate pose estimate can affect path following.

---

## Global Planning and Local Planning Together

A useful way to think about navigation is:

### Global Planner

```text
Plans the Journey
```

### Local Planner

```text
Drives the Vehicle
```

Together:

```text
Goal
 ↓
Global Planner
 ↓
Global Path
 ↓
Local Planner
 ↓
cmd_vel
 ↓
Robot Motion
```

Both are required for successful navigation.

---

## Real-World Applications

### Warehouse Robots

```text
Storage Rack
      ↓
Packing Station
```

Robots avoid workers and moving carts.

---

### Hospital Service Robots

```text
Pharmacy
      ↓
Patient Room
```

Robots navigate crowded corridors safely.

---

### Mobile Manipulators

```text
Navigate to Object
        ↓
Position Robot
        ↓
Manipulate Object
```

Accurate local planning is critical before manipulation begins.

---

## Relationship with Upcoming Sections

The next section introduces:

```text
Behavior Trees
```

Behavior Trees coordinate:

- Planning
- Control
- Recovery behaviours
- Navigation tasks

forming the decision-making layer of Nav2.

---

## Key Takeaways

✅ Local planning determines how a robot moves while following a path.

✅ Local planners use sensor data and local costmaps.

✅ The Controller Server is responsible for local planning in Nav2.

✅ Local planning generates `/cmd_vel` velocity commands.

✅ Obstacle avoidance is a primary responsibility of local planning.

✅ Dynamic obstacles require continuous path adjustment.

✅ Local planning works together with ros2_control to move the robot.

✅ Global planning determines the route, while local planning executes it safely.

---

## Reflection Questions

1. What is local path planning?
2. How does local planning differ from global planning?
3. What is the role of the Controller Server?
4. Why is obstacle avoidance considered a local planning task?
5. How does the local costmap support navigation?
6. What information is used to generate `/cmd_vel` commands?
7. How does local planning interact with ros2_control?
8. Why are dynamic obstacles challenging for autonomous navigation?

---

# 5.10 Behavior Trees in Nav2

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of Behavior Trees (BTs) in Nav2.
2. Understand how Behavior Trees coordinate navigation tasks.
3. Differentiate between Behavior Trees, flowcharts, and state machines.
4. Identify the major Behavior Tree node types.
5. Interpret a simple Nav2 Behavior Tree.
6. Explain how recovery behaviours improve navigation robustness.
7. Understand the role of Behavior Trees in autonomous mobile robots.

---

## Introduction

So far, we have learned how Nav2 performs:

- Localization
- Global path planning
- Local path planning
- Obstacle avoidance

However, navigating to a goal is rarely a simple process.

Consider the following scenario:

```text
Navigate to Goal
       ↓
Path Blocked
       ↓
Recover
       ↓
Continue Navigation
```

The robot needs a mechanism to coordinate multiple navigation behaviours and make decisions during execution.

This responsibility belongs to the **Behavior Tree (BT)** framework within Navigation2 (Nav2).

---

## What is a Behavior Tree?

A Behavior Tree (BT) is a hierarchical decision-making structure used to coordinate robot behaviours.

Behavior Trees allow robots to:

- Make decisions
- Execute tasks
- Handle failures
- Perform recovery actions
- Organize complex behaviours

### Definition

> A Behavior Tree is a graphical and hierarchical representation of robot actions and decisions that determines how a robot behaves while achieving a task.

---

## Why Do We Need Behavior Trees?

Imagine a robot receiving the command:

```text
Navigate to Goal
```

The robot must answer several questions:

```text
Can I determine my position?
Can I generate a path?
Can I move safely?
Is there an obstacle?
Do I need recovery behaviour?
```

A Behavior Tree coordinates all these decisions automatically.

Without a Behavior Tree:

```text
Navigation Components
           ↓
Operate Independently
```

With a Behavior Tree:

```text
Navigation Components
           ↓
Coordinated Decision Making
```

---

## Behavior Trees in Everyday Life

Humans naturally use decision trees.

Example:

```text
Leave Home
     ↓
Is It Raining?
     ↓
Yes → Take Umbrella
No  → Continue Walking
```

Similarly, robots use Behavior Trees to make decisions during navigation.

---

## Behavior Tree Architecture

A simple navigation Behavior Tree may look like:

```text
Navigate To Goal
       │
       ├── Compute Path
       │
       ├── Follow Path
       │
       └── Recovery Behaviour
```

Each node performs a specific function.

---

## Why Nav2 Uses Behavior Trees

Traditional navigation systems often use state machines.

Behavior Trees provide several advantages:

✅ Modular

✅ Easy to expand

✅ Easy to debug

✅ Reusable behaviours

✅ Fault tolerant

Because of these advantages, Behavior Trees are widely used in modern robotics systems.

---

## Behavior Tree Node Types

Behavior Trees consist of different node categories.

### Control Nodes

Control nodes determine execution flow.

Examples:

- Sequence
- Fallback
- Parallel

---

### Action Nodes

Action nodes perform tasks.

Examples:

```text
Compute Path
Follow Path
Clear Costmap
Back Up
```

---

### Condition Nodes

Condition nodes evaluate situations.

Examples:

```text
Goal Reached?
Path Valid?
Robot Stuck?
```

---

### Recovery Nodes

Recovery nodes perform corrective actions.

Examples:

```text
Rotate
Back Up
Clear Costmap
```

---

## Sequence Nodes

A Sequence node executes child nodes in order.

Example:

```text
Sequence

1. Localize
2. Plan Path
3. Follow Path
```

Execution:

```text
Success
   ↓
Continue

Failure
   ↓
Stop
```

All tasks must succeed for the sequence to succeed.

---

### Example Sequence

```text
Localization
      ↓
Path Planning
      ↓
Path Following
      ↓
Goal Reached
```

This represents a typical navigation process.

---

## Fallback Nodes

Fallback nodes provide alternatives when failures occur.

Example:

```text
Follow Path
      ↓

Success?
```

If successful:

```text
Continue Navigation
```

If unsuccessful:

```text
Execute Recovery Action
```

---

### Example Fallback Tree

```text
Follow Path
      ↓

Fails
      ↓

Clear Costmap
      ↓

Retry Navigation
```

Fallback nodes improve system reliability.

---

## Action Nodes

Action nodes perform actual work.

Examples within Nav2 include:

### Compute Path

```text
Current Pose
       ↓
Goal Pose
       ↓
Global Path
```

---

### Follow Path

```text
Global Path
       ↓
Velocity Commands
       ↓
Robot Motion
```

---

### Back Up

```text
Robot Stuck
      ↓
Move Backwards
```

---

### Spin

```text
Robot Rotates
```

Often used during recovery procedures.

---

## Condition Nodes

Condition nodes evaluate the system state.

Examples:

### Goal Reached?

```text
Current Pose
       ↓
Compare With Goal
```

Result:

```text
True
or
False
```

---

### Is Path Valid?

```text
Check Global Path
```

Determine whether the path remains usable.

---

### Is Localization Stable?

```text
Localization Check
```

Verify that AMCL is functioning correctly.

---

## Recovery Behaviours

Recovery behaviours are one of the most powerful features of Nav2.

They allow the robot to respond intelligently when navigation fails.

---

### Example Problem

```text
Robot Encounters Obstacle
```

Result:

```text
Path Following Failure
```

---

### Recovery Process

```text
Navigate
      ↓
Failure
      ↓
Recovery
      ↓
Retry
```

The robot attempts to resolve the issue automatically.

---

## Common Nav2 Recovery Behaviours

### Clear Costmap

Removes outdated obstacle information.

```text
Clear Costmap
      ↓
Retry Navigation
```

---

### Spin

Rotates the robot to obtain additional sensor data.

```text
Rotate
      ↓
Observe Environment
```

---

### Back Up

Moves the robot away from a problematic location.

```text
Move Backward
      ↓
Retry Navigation
```

---

### Wait

Pauses execution temporarily.

Useful when obstacles are expected to move.

Example:

```text
Person Crossing Corridor
       ↓
Wait
       ↓
Proceed
```

---

## Example Nav2 Behavior Tree

A simplified Nav2 Behavior Tree is shown below.

```text
Navigate To Goal
│
├── Compute Path
│
├── Follow Path
│
└── Recovery
     ├── Clear Costmap
     ├── Spin
     └── Retry
```

This structure enables autonomous and robust navigation.

---

## Navigation Workflow with Behavior Trees

The complete decision-making process becomes:

```text
Goal Received
      ↓
Compute Path
      ↓
Follow Path
      ↓
Obstacle Detected?
      ↓
Recovery
      ↓
Replan
      ↓
Continue Navigation
      ↓
Goal Reached
```

The Behavior Tree coordinates each step.

---

## Behavior Trees and Nav2 Architecture

Behavior Trees operate above the planner and controller.

```text
Behavior Tree
       ↓
Planner Server
       ↓
Controller Server
       ↓
Robot Motion
```

The planner and controller perform navigation tasks, while the Behavior Tree decides:

```text
What should happen next?
```

---

## Example Navigation Scenario

Consider a university delivery robot.

### Mission

```text
Robotics Laboratory
         ↓
Faculty Office
```

---

### Step 1

Goal is received.

```text
Goal Pose
```

---

### Step 2

Behavior Tree starts navigation.

```text
Compute Path
```

---

### Step 3

Robot follows path.

```text
Follow Path
```

---

### Step 4

Obstacle appears.

```text
Navigation Failure
```

---

### Step 5

Recovery behaviour executes.

```text
Clear Costmap
```

or

```text
Spin
```

---

### Step 6

Navigation resumes.

```text
Continue Toward Goal
```

---

### Step 7

Goal reached.

```text
Navigation Success
```

---

## Behavior Trees in Real-World Applications

### Warehouse Robot

```text
Navigate to Shelf
      ↓
Avoid Forklift
      ↓
Continue Mission
```

---

### Hospital Delivery Robot

```text
Navigate to Ward
      ↓
Corridor Blocked
      ↓
Recovery
      ↓
Continue Delivery
```

---

### Mobile Manipulator

```text
Navigate to Object
       ↓
Goal Reached?
       ↓
Start Manipulation
```

Behavior Trees are commonly used to coordinate high-level mobile manipulation tasks.

---

## Advantages of Behavior Trees

✅ Modular design

✅ Reusable behaviors

✅ Easy maintenance

✅ Easy visualization

✅ Robust error handling

✅ Scalable for large robotic systems

✅ Suitable for autonomous missions

---

## Behavior Trees and Future Chapters

Behavior Trees become even more important when robotic systems become more complex.

Example:

```text
Navigate
     ↓
Detect Object
     ↓
Pick Object
     ↓
Transport Object
     ↓
Place Object
```

This workflow is similar to the Robocon 2027 autonomous mobile manipulator project.

---

## Key Takeaways

✅ Behavior Trees coordinate decision-making in Nav2.

✅ They determine what actions the robot should perform.

✅ Control nodes manage execution flow.

✅ Action nodes perform tasks.

✅ Condition nodes evaluate system status.

✅ Recovery behaviors improve navigation robustness.

✅ Nav2 relies on Behavior Trees to organize navigation activities.

✅ Behavior Trees provide a scalable solution for autonomous robotics applications.

---

## Reflection Questions

1. What is a Behavior Tree?
2. Why does Nav2 use Behavior Trees?
3. What is the difference between an Action node and a Condition node?
4. What is the purpose of a Sequence node?
5. What is the purpose of a Fallback node?
6. Why are recovery behaviors important?
7. Give three examples of Nav2 recovery behaviors.
8. How could a Behavior Tree be used in a mobile manipulator performing object transport?

---

# 5.11 Waypoint Navigation

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the concept of waypoint navigation.
2. Describe how waypoint navigation differs from single-goal navigation.
3. Understand how Nav2 executes multi-goal missions.
4. Explain the role of waypoints in autonomous mobile robots.
5. Design simple waypoint-based navigation missions.
6. Understand how waypoint navigation supports logistics and service robotics applications.

---

## Introduction

In previous sections, we learned how Nav2 allows a robot to navigate from its current position to a specific goal.

Example:

```text
Start
  ↓
Goal
```

However, many real-world robotic applications require the robot to visit multiple locations instead of a single destination.

Examples include:

- Warehouse logistics
- Hospital delivery robots
- Security patrol robots
- Inspection robots
- Mobile manipulators

These applications use **Waypoint Navigation**.

---

## What is Waypoint Navigation?

Waypoint navigation is a navigation strategy where a robot travels through a sequence of predefined locations called waypoints.

Instead of receiving only one destination, the robot receives multiple destinations that must be visited in order.

### Definition

> Waypoint navigation is the process of autonomously moving a robot through a sequence of predefined positions within an environment.

---

## What is a Waypoint?

A waypoint is a target location that the robot must reach during a mission.

A waypoint typically consists of:

```text
Position (x, y)

Orientation (θ)
```

Example:

```text
Waypoint A

x = 2.0 m
y = 3.0 m
θ = 90°
```

The robot navigates to this position before proceeding to the next waypoint.

---

## Single Goal vs Waypoint Navigation

### Single Goal Navigation

```text
Robot
  ↓
Goal
```

The mission ends once the goal is reached.

---

### Waypoint Navigation

```text
Robot
  ↓
Waypoint A
  ↓
Waypoint B
  ↓
Waypoint C
  ↓
Goal
```

The robot completes several intermediate tasks before finishing the mission.

---

## Why Use Waypoint Navigation?

Many robotic applications require robots to visit multiple locations during operation.

Examples:

### Delivery Robot

```text
Loading Station
        ↓
Room A
        ↓
Room B
        ↓
Room C
        ↓
Return Station
```

---

### Warehouse Robot

```text
Storage Area
       ↓
Shelf A
       ↓
Shelf B
       ↓
Packing Station
```

---

### Security Robot

```text
Checkpoint A
       ↓
Checkpoint B
       ↓
Checkpoint C
       ↓
Checkpoint D
```

The robot follows a predefined patrol route.

---

## Waypoint Navigation Workflow

The waypoint navigation process can be summarised as:

```text
Waypoint List
      ↓
Nav2
      ↓
Navigate to Waypoint A
      ↓
Navigate to Waypoint B
      ↓
Navigate to Waypoint C
      ↓
Mission Complete
```

Each waypoint becomes an individual navigation goal.

---

## How Nav2 Handles Waypoints

Nav2 includes a component known as the:

```text
Waypoint Follower
```

The Waypoint Follower automatically sends navigation goals one at a time.

Workflow:

```text
Waypoint List
      ↓
Waypoint Follower
      ↓
Nav2 Goal
      ↓
Robot Navigation
```

When one waypoint is reached, the next waypoint is automatically activated.

---

## Waypoint Follower Architecture

```text
Waypoint List
      ↓
Waypoint Follower
      ↓
Planner Server
      ↓
Controller Server
      ↓
Robot Motion
```

The waypoint follower coordinates the mission while Nav2 performs the actual navigation.

---

## Example Waypoint Mission

Consider a robot operating inside a laboratory.

### Mission

```text
Start Position
      ↓
Workstation A
      ↓
Workstation B
      ↓
Workstation C
      ↓
Home Position
```

---

### Execution Process

#### Step 1

Navigate to:

```text
Workstation A
```

---

#### Step 2

Waypoint reached.

```text
Continue
```

---

#### Step 3

Navigate to:

```text
Workstation B
```

---

#### Step 4

Waypoint reached.

```text
Continue
```

---

#### Step 5

Navigate to:

```text
Workstation C
```

---

#### Step 6

Return to:

```text
Home Position
```

Mission completed.

---

## RViz and Waypoint Missions

Waypoint missions can be visualised in RViz.

Example:

```text
Home
  ↓
A
  ↓
B
  ↓
C
  ↓
Home
```

Students can observe:

- Current robot pose
- Active waypoint
- Planned path
- Remaining waypoints

This helps verify mission execution.

---

## Waypoint Navigation and Nav2

During execution, each waypoint follows the normal Nav2 workflow.

```text
Waypoint
     ↓
Planner Server
     ↓
Global Path
     ↓
Controller Server
     ↓
cmd_vel
     ↓
Robot Motion
```

The process repeats until all waypoints have been completed.

---

## Waypoint Navigation and Behavior Trees

Behavior Trees coordinate waypoint execution.

Example:

```text
Navigate to Waypoint A
         ↓
Reached?
         ↓
Yes
         ↓
Navigate to Waypoint B
         ↓
Reached?
         ↓
Yes
         ↓
Mission Success
```

This allows waypoint missions to be executed autonomously.

---

## Obstacle Avoidance During Waypoint Navigation

Nav2 continues monitoring obstacles while travelling between waypoints.

Example:

```text
Waypoint A
      ↓
Obstacle Appears
      ↓
Local Planner
      ↓
Obstacle Avoidance
      ↓
Continue Navigation
```

Waypoint navigation therefore benefits from all previously discussed Nav2 capabilities.

---

## Waypoint Navigation Example in a Warehouse

### Task

Transport items between storage locations.

Route:

```text
Loading Area
        ↓
Shelf A
        ↓
Shelf B
        ↓
Shelf C
        ↓
Packing Station
```

The robot automatically visits each location in sequence.

---

## Waypoint Navigation Example in a Hospital

### Task

Deliver medication to multiple wards.

Route:

```text
Pharmacy
      ↓
Ward A
      ↓
Ward B
      ↓
Ward C
      ↓
Pharmacy
```

The robot can perform the mission without human intervention.

---

## Waypoint Navigation Example for Robocon 2027

Consider a mobile robot transporting objects.

Mission:

```text
Start Zone
      ↓
Pick-Up Zone
      ↓
Checkpoint
      ↓
Delivery Zone
      ↓
Home Position
```

The robot must:

1. Navigate to the object.
2. Collect the object.
3. Transport the object.
4. Deliver the object.
5. Return home.

This type of mission forms the foundation of autonomous mobile manipulation.

---

## Waypoint Navigation for Mobile Manipulators

Future mobile manipulators often combine:

```text
Waypoint Navigation
      +
Manipulation
```

Example:

```text
Waypoint A
      ↓
Pick Object
      ↓
Waypoint B
      ↓
Place Object
```

Navigation positions the robot while manipulation performs the task.

---

## Advantages of Waypoint Navigation

✅ Automates multi-location missions

✅ Supports logistics applications

✅ Reduces human intervention

✅ Integrates with Nav2

✅ Supports patrol and inspection tasks

✅ Suitable for warehouse and service robots

✅ Forms the basis for mobile manipulation systems

---

## Limitations of Waypoint Navigation

⚠️ Depends on accurate localization

⚠️ Requires a reliable map

⚠️ Dynamic environments may affect mission completion

⚠️ Waypoints must be carefully planned

⚠️ Navigation failures at one waypoint can affect subsequent tasks

---

## Common Waypoint Navigation Problems

### Robot Cannot Reach a Waypoint

Possible causes:

- Obstacle blocking the route
- Localization errors
- Invalid goal position

---

### Waypoint Located Inside an Obstacle

Possible causes:

- Incorrect waypoint coordinates
- Changes in the environment

---

### Mission Stops Unexpectedly

Possible causes:

- Goal tolerance settings
- Planner failure
- Recovery behaviour failure

---

### Robot Deviates from Route

Possible causes:

- Poor localization
- Odometry drift
- Dynamic obstacles

---

## Relationship to Future Chapters

At this point, students can:

✅ Build a robot

✅ Simulate a robot

✅ Generate maps

✅ Perform localization

✅ Execute autonomous navigation

✅ Follow waypoint missions

However, the robot still cannot interact with objects.

The next chapter introduces:

```text
MoveIt 2
```

which enables:

- Robotic arm control
- Motion planning
- Collision-aware manipulation
- Pick-and-place tasks

The learning progression becomes:

```text
Chapter 4
Build the Robot

       ↓

Chapter 5
Robot Navigates

       ↓

Chapter 6
Robot Manipulates

       ↓

Chapter 7
Mobile Manipulator Integration

       ↓

Chapter 8
Robocon 2027
Autonomous Object Transport Robot
```

---

## Key Takeaways

✅ Waypoint navigation allows a robot to visit multiple destinations sequentially.

✅ A waypoint is a predefined target pose.

✅ Nav2 uses the Waypoint Follower to manage multi-goal missions.

✅ Each waypoint is executed using the standard Nav2 navigation pipeline.

✅ Waypoint navigation supports logistics, delivery, inspection, and patrol applications.

✅ Behavior Trees coordinate waypoint execution.

✅ Waypoint navigation is an important foundation for autonomous mobile manipulators.

---

## Reflection Questions

1. What is waypoint navigation?
2. What is a waypoint?
3. How does waypoint navigation differ from single-goal navigation?
4. What is the role of the Waypoint Follower in Nav2?
5. How does Nav2 navigate between consecutive waypoints?
6. Why is waypoint navigation useful for warehouse robots?
7. How could waypoint navigation be used in a Robocon object transport mission?
8. How does waypoint navigation support future mobile manipulator applications?

---

# 5.12 Complete Navigation Workflow

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the complete autonomous navigation workflow.
2. Describe how individual navigation components work together.
3. Understand the data flow from sensors to robot motion.
4. Explain the relationships between SLAM, localization, Nav2, and robot controllers.
5. Identify the role of each component in the navigation stack.
6. Troubleshoot navigation systems systematically.

---

## Introduction

In the previous sections, we studied the major components of autonomous navigation:

- Robot Sensors
- SLAM Toolbox
- AMCL Localization
- Nav2
- Costmaps
- Global Planning
- Local Planning
- Behavior Trees
- Waypoint Navigation

Each component performs a specific function.

However, autonomous navigation only becomes possible when all these components work together as an integrated system.

This section combines everything learned so far into a complete navigation workflow.

---

## The Big Picture

A mobile robot must continuously answer three important questions:

```text
Where am I?
```

```text
Where should I go?
```

```text
How do I get there safely?
```

To answer these questions, multiple subsystems operate simultaneously.

---

## Complete Navigation Architecture

The complete autonomous navigation system can be represented as:

```text
LiDAR + IMU + Encoders
            ↓
      Sensor Data
            ↓
    Localization (AMCL)
            ↓
      Current Pose
            ↓
     Navigation Goal
            ↓
       Planner Server
            ↓
        Global Path
            ↓
     Controller Server
            ↓
         /cmd_vel
            ↓
      ros2_control
            ↓
      Wheel Motors
            ↓
      Robot Motion
```

This loop continuously repeats while the robot is moving.

---

## Navigation Workflow Overview

The navigation workflow consists of six major stages:

```text
1. Environment Perception
2. Localization
3. Goal Assignment
4. Path Planning
5. Motion Control
6. Robot Movement
```

---

# Stage 1: Environment Perception

## Purpose

Allow the robot to observe its surroundings.

### Sensors

Typical navigation sensors include:

- LiDAR
- Wheel Encoders
- IMU
- Camera

---

### Sensor Workflow

```text
Environment
      ↓
Sensors
      ↓
Sensor Data
```

Examples:

```text
Walls
Doors
Furniture
People
```

These observations are required for localization and obstacle avoidance.

---

## Example ROS Topics

| Sensor | ROS Topic |
|----------|----------|
| LiDAR | `/scan` |
| Odometry | `/odom` |
| IMU | `/imu` |
| Camera | `/image_raw` |

These topics continuously provide information about the robot and its surroundings.

---

# Stage 2: Localization

## Purpose

Determine the current robot position.

Localization answers:

```text
Where am I?
```

---

## Inputs

AMCL uses:

```text
Map
 +
LiDAR
 +
Odometry
```

---

## Workflow

```text
Map
 +
Sensor Data
      ↓
AMCL
      ↓
Robot Pose
```

---

## Output

Example:

```text
x = 4.2 m

y = 1.8 m

θ = 90°
```

The robot now knows its location.

---

# Stage 3: Goal Assignment

## Purpose

Specify the desired destination.

Goals may be assigned by:

- A user
- A mission planner
- A waypoint follower
- Another robot

---

## Example Goal

```text
Current Position
      ↓
Goal Position
```

Example:

```text
Current:
(2.0, 1.0)

Goal:
(8.0, 6.0)
```

---

## RViz Goal Tool

In RViz:

```text
Nav2 Goal
```

or

```text
2D Goal Pose
```

can be used to assign navigation goals.

---

# Stage 4: Global Path Planning

## Purpose

Determine a route to the destination.

The planner answers:

```text
How should I reach the goal?
```

---

## Inputs

Global planning uses:

```text
Current Pose
        +
Goal
        +
Global Costmap
```

---

## Workflow

```text
Current Pose
       +
Goal
       ↓
Planner Server
       ↓
Global Path
```

---

## Example Global Path

```text
Start
  ↓
Corridor
  ↓
Intersection
  ↓
Goal
```

The generated path avoids static obstacles and unsafe regions.

---

# Stage 5: Local Planning and Control

## Purpose

Convert the global path into robot motion.

Local planning answers:

```text
How should I move right now?
```

---

## Inputs

```text
Global Path
      +
Local Costmap
      +
Current Pose
```

---

## Workflow

```text
Controller Server
       ↓
Velocity Commands
```

---

## Output

The controller generates:

```text
/cmd_vel
```

messages.

Example:

```yaml
linear:
  x: 0.4

angular:
  z: 0.1
```

These commands determine the robot's movement.

---

# Stage 6: Robot Motion

## Purpose

Convert velocity commands into physical movement.

---

## Workflow

```text
/cmd_vel
      ↓
Diff Drive Controller
      ↓
Wheel Velocities
      ↓
Wheel Rotation
      ↓
Robot Motion
```

Wheel movement causes the robot to travel along the planned path.

---

## Relationship with ros2_control

Recall from Chapter 4:

```text
Nav2
 ↓
cmd_vel
 ↓
ros2_control
 ↓
Wheel Motors
 ↓
Robot Movement
```

ros2_control acts as the bridge between navigation software and robot hardware.

---

# Dynamic Obstacle Handling

Autonomous navigation must account for changing environments.

Consider:

```text
Global Path Exists
```

Then:

```text
Person Walks Into Corridor
```

The robot must react immediately.

---

## Obstacle Avoidance Workflow

```text
LiDAR
 ↓
Obstacle Detection
 ↓
Local Costmap
 ↓
Controller Server
 ↓
Path Adjustment
 ↓
Continue Navigation
```

The robot avoids the obstacle while continuing toward the goal.

---

# Recovery Behaviours

Sometimes navigation fails.

Examples:

- Path blocked
- Localization failure
- Robot trapped

Nav2 uses recovery behaviours.

---

## Recovery Workflow

```text
Navigation Failure
        ↓
Behavior Tree
        ↓
Recovery Action
        ↓
Retry Navigation
```

Examples include:

- Spin
- Back up
- Wait
- Clear costmaps

---

# Navigation Mission Example

Consider a robot delivering documents inside a faculty building.

## Start

```text
Robotics Laboratory
```

---

## Goal

```text
Admin Office
```

---

## Complete Workflow

```text
LiDAR + Odometry
         ↓
Localization
         ↓
Current Pose
         ↓
User Goal
         ↓
Planner Server
         ↓
Global Path
         ↓
Controller Server
         ↓
cmd_vel
         ↓
Diff Drive Controller
         ↓
Robot Movement
         ↓
Goal Reached
```

---

# Navigation and Waypoint Missions

For waypoint navigation, the process repeats multiple times.

Example:

```text
Home
 ↓
Waypoint A
 ↓
Waypoint B
 ↓
Waypoint C
 ↓
Home
```

For each waypoint:

```text
Localization
     ↓
Path Planning
     ↓
Motion Control
     ↓
Navigation
```

The same navigation workflow is reused repeatedly.

---

# Complete Nav2 System Architecture

The complete ROS 2 autonomous navigation architecture can be summarized as:

```text
                 LiDAR
                    │
                 Odometry
                    │
                   IMU
                    │
                    ▼
            Localization (AMCL)
                    │
                    ▼
             Current Robot Pose
                    │
                    ▼
              Behavior Tree
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
 Planner Server        Recovery Behaviors
        │
        ▼
   Global Path
        │
        ▼
 Controller Server
        │
        ▼
      /cmd_vel
        │
        ▼
   ros2_control
        │
        ▼
 Differential Drive
        │
        ▼
   Robot Motion
```

This diagram represents one of the most important concepts in autonomous navigation.

---

# Troubleshooting Navigation Systems

When troubleshooting Nav2, it is useful to analyse the workflow systematically.

---

## Robot Cannot Move

Check:

```text
cmd_vel
```

and

```text
ros2_control
```

---

## Robot Cannot Localize

Check:

```text
Map
LiDAR
AMCL
```

---

## Planner Cannot Find Path

Check:

```text
Goal Position
Global Costmap
Map Quality
```

---

## Robot Crashes Into Obstacles

Check:

```text
Local Costmap
LiDAR
Controller Server
```

---

## Navigation Debugging Strategy

Always start from the beginning of the pipeline.

```text
Sensors
 ↓
Localization
 ↓
Nav2
 ↓
Controller
 ↓
Robot Motion
```

This helps identify where failures occur.

---

# Relationship with the Next Chapter

At this stage, students can:

✅ Model a robot

✅ Simulate a robot

✅ Generate maps

✅ Localize a robot

✅ Navigate autonomously

✅ Execute waypoint missions

However, the robot can only move through the environment.

It cannot yet:

- Manipulate objects
- Pick up items
- Place objects
- Interact physically with the world

The next chapter introduces:

```text
MoveIt 2
```

which adds:

- Robot arms
- Motion planning
- Grippers
- Pick-and-place operations

The learning progression becomes:

```text
Chapter 4
Build the Robot

       ↓

Chapter 5
Robot Navigates

       ↓

Chapter 6
Robot Manipulates

       ↓

Chapter 7
Mobile Manipulator

       ↓

Chapter 8
Robocon 2027
Autonomous Object Transport Robot
```

---

## Key Takeaways

✅ Autonomous navigation is a combination of multiple cooperating subsystems.

✅ Sensors provide environmental information.

✅ AMCL determines the robot's pose.

✅ The Planner Server generates global paths.

✅ The Controller Server follows paths and avoids obstacles.

✅ ros2_control converts velocity commands into wheel motion.

✅ Behavior Trees coordinate decision-making and recovery behaviours.

✅ The entire system operates as a continuous feedback loop.

✅ Understanding the complete workflow is essential before learning robot manipulation with MoveIt 2.

---

## Reflection Questions

1. What are the six major stages of the navigation workflow?
2. Which component determines the robot's current position?
3. Which component generates the global path?
4. Which component generates `/cmd_vel` commands?
5. What role does ros2_control play in navigation?
6. How do Behavior Trees support navigation?
7. Why is obstacle avoidance considered a continuous process?
8. How would this workflow support a mobile manipulator in an autonomous object transport mission?

---

# 5.13 Common Navigation Problems and Troubleshooting

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Identify common navigation problems in ROS 2 and Nav2.
2. Diagnose issues related to mapping, localization, and path planning.
3. Troubleshoot navigation failures systematically.
4. Use ROS 2 tools to inspect navigation components.
5. Understand the relationship between symptoms and underlying causes.
6. Develop a structured approach to debugging autonomous robots.

---

## Introduction

Autonomous navigation systems are composed of many interconnected components, including:

- Sensors
- Localization
- Costmaps
- Planners
- Controllers
- TF frames
- Robot controllers

When navigation fails, the problem is often caused by one component affecting the rest of the navigation pipeline.

Successful robotics engineers do not simply restart the system and hope the problem disappears.

Instead, they investigate the problem systematically.

A good troubleshooting strategy begins by identifying:

```text
What is the symptom?
        ↓
What component is responsible?
        ↓
How can it be verified?
```

---

## Navigation Troubleshooting Workflow

A recommended troubleshooting workflow is:

```text
Robot Cannot Navigate
         ↓
Check Sensors
         ↓
Check TF Tree
         ↓
Check Localization
         ↓
Check Costmaps
         ↓
Check Planner
         ↓
Check Controller
         ↓
Check Robot Motion
```

This approach helps identify the root cause efficiently.

---

# Problem 1: Robot Cannot Move

## Symptoms

The robot:

- Remains stationary
- Receives navigation goals
- Appears localized correctly
- Generates no visible movement

---

## Possible Causes

### No Velocity Commands

Verify:

```bash
ros2 topic echo /cmd_vel
```

If no messages appear:

```text
Controller Server
or
Nav2
```

may not be functioning correctly.

---

### Controller Not Running

Verify active controllers:

```bash
ros2 control list_controllers
```

Common issue:

```text
Diff Drive Controller inactive
```

---

### Incorrect Wheel Joint Configuration

Check:

- Wheel joint names
- URDF configuration
- Controller parameters

---

## Troubleshooting Workflow

```text
Goal Sent?
    ↓
Path Generated?
    ↓
cmd_vel Published?
    ↓
Controller Active?
    ↓
Robot Moves?
```

---

# Problem 2: Robot Cannot Localize

## Symptoms

The robot:

- Appears in the wrong location
- Jumps around the map
- Fails to navigate
- Shows unstable particle clouds

---

## Possible Causes

### Missing Map

Verify:

```bash
ros2 topic echo /map
```

A valid map should be available.

---

### AMCL Not Running

Check:

```bash
ros2 node list
```

Expected:

```text
amcl
```

---

### Incorrect Initial Pose

The user may have specified an incorrect:

```text
2D Pose Estimate
```

inside RViz.

---

### Poor LiDAR Data

Check:

```bash
ros2 topic echo /scan
```

and verify:

- Data is available
- Sensor readings appear reasonable

---

## Troubleshooting Workflow

```text
Map Available?
      ↓
AMCL Running?
      ↓
Laser Scan Available?
      ↓
Initial Pose Correct?
      ↓
Localization Stable?
```

---

# Problem 3: Robot Continuously Rotates

## Symptoms

The robot:

- Spins repeatedly
- Cannot reach a goal
- Appears confused about orientation

---

## Possible Causes

### Incorrect Odometry

Verify:

```bash
ros2 topic echo /odom
```

Check whether orientation values change correctly.

---

### IMU Misconfiguration

Incorrect IMU orientation may confuse localization algorithms.

---

### Incorrect TF Frames

Check the TF tree:

```bash
ros2 run tf2_tools view_frames
```

Look for:

```text
map
 ↓
odom
 ↓
base_link
```

Missing relationships often cause rotation issues.

---

## Troubleshooting Workflow

```text
Check TF
    ↓
Check Odometry
    ↓
Check IMU
    ↓
Check AMCL
```

---

# Problem 4: Planner Cannot Find a Path

## Symptoms

The robot:

- Accepts a goal
- Does not move
- Reports planning failures

RViz may display:

```text
Failed to create plan
```

---

## Possible Causes

### Goal Inside Obstacle

Example:

```text
Goal
  ↓
Wall
```

No valid route exists.

---

### Incomplete Map

Large unknown areas may prevent planning.

---

### Costmap Errors

Incorrect global costmap configuration can block route generation.

---

### Disconnected Regions

The planner cannot generate a route if:

```text
Robot Region
      ≠
Goal Region
```

---

## Troubleshooting Workflow

```text
Goal Valid?
      ↓
Map Complete?
      ↓
Costmap Healthy?
      ↓
Planner Running?
```

---

# Problem 5: Robot Crashes Into Obstacles

## Symptoms

The robot:

- Touches walls
- Collides with objects
- Fails to avoid dynamic obstacles

---

## Possible Causes

### Local Costmap Not Updating

Verify:

```text
Local Costmap
```

updates continuously.

---

### LiDAR Failure

Check:

```bash
ros2 topic echo /scan
```

---

### Incorrect Inflation Radius

If the inflation radius is too small:

```text
Robot Plans Too Close
to Obstacles
```

---

### Incorrect Robot Footprint

If the footprint is smaller than the actual robot:

```text
Collision Risk Increases
```

---

## Troubleshooting Workflow

```text
Laser Scan Available?
         ↓
Local Costmap Updating?
         ↓
Inflation Correct?
         ↓
Footprint Correct?
```

---

# Problem 6: Robot Fails to Reach Goal

## Symptoms

The robot:

- Approaches the goal
- Stops nearby
- Repeatedly adjusts position
- Never reports success

---

## Possible Causes

### Goal Tolerance Too Small

The robot may require excessive precision.

Example:

```text
Tolerance:
0.001 m
```

This is often unrealistic.

---

### Localization Instability

Pose estimates fluctuate continuously.

---

### Controller Oscillation

The controller repeatedly changes direction.

---

## Troubleshooting Workflow

```text
Goal Tolerance
      ↓
Localization
      ↓
Controller Performance
```

---

# Problem 7: TF Tree Errors

## Symptoms

RViz displays:

```text
No transform available
```

or

```text
Transform timeout
```

---

## Importance of TF

Navigation depends heavily on:

```text
map
 ↓
odom
 ↓
base_link
```

Missing TF frames cause:

- Localization failures
- Planning failures
- Visualization errors

---

## Verifying TF

Generate the TF tree:

```bash
ros2 run tf2_tools view_frames
```

Expected structure:

```text
map
 └── odom
      └── base_link
```

---

## Common TF Issues

### Disconnected Frames

```text
laser_frame
```

not connected to:

```text
base_link
```

---

### Missing Robot State Publisher

Verify:

```bash
ros2 node list
```

Expected:

```text
robot_state_publisher
```

---

# Problem 8: Navigation Works in RViz but Not in Gazebo

## Symptoms

The robot appears correct in RViz but:

- Does not move in Gazebo
- Ignores commands
- Moves incorrectly

---

## Possible Causes

### Missing ros2_control

Controllers not loaded.

---

### Incorrect Gazebo Plugin

Missing:

```text
Diff Drive Plugin
```

or

```text
ros2_control plugin
```

---

### Physics Simulation Problems

Examples:

- Incorrect mass
- Invalid inertia
- Incorrect collision models

---

## Troubleshooting Workflow

```text
Gazebo Running?
       ↓
Controllers Active?
       ↓
Physics Stable?
       ↓
Robot Moves?
```

---

# Essential ROS 2 Debugging Commands

## View Active Nodes

```bash
ros2 node list
```

---

## View Topics

```bash
ros2 topic list
```

---

## Inspect Topic Data

```bash
ros2 topic echo /scan
```

```bash
ros2 topic echo /odom
```

```bash
ros2 topic echo /cmd_vel
```

---

## Check TF Tree

```bash
ros2 run tf2_tools view_frames
```

---

## Inspect Active Controllers

```bash
ros2 control list_controllers
```

---

## Visualise Navigation

Use RViz to inspect:

- Map
- TF
- Costmaps
- Laser scans
- Global path
- Local path

---

# Systematic Troubleshooting Example

Suppose a robot refuses to move after a navigation goal is sent.

### Step 1

Check localization.

```text
Is the robot localized?
```

---

### Step 2

Check planner.

```text
Is a path generated?
```

---

### Step 3

Check controller.

```text
Is /cmd_vel being published?
```

---

### Step 4

Check robot controller.

```text
Is the diff drive controller active?
```

---

### Step 5

Check simulation.

```text
Is Gazebo responding?
```

By following this sequence, the issue can usually be isolated quickly.

---

# Troubleshooting Hierarchy

When debugging navigation systems, always follow this hierarchy:

```text
Sensors
   ↓
TF
   ↓
Localization
   ↓
Costmaps
   ↓
Planner
   ↓
Controller
   ↓
Robot Motion
```

Do not start at the end of the pipeline.

Always verify the earlier components first.

---

## Key Takeaways

✅ Most navigation failures originate from a small number of common causes.

✅ Localization problems often originate from maps, TF, or sensor data.

✅ Planning problems often originate from maps, goals, or costmaps.

✅ Obstacle avoidance depends on accurate local costmaps and sensor data.

✅ TF frame consistency is essential for successful navigation.

✅ ROS 2 provides tools for inspecting all navigation components.

✅ A systematic troubleshooting approach greatly reduces debugging time.

✅ Successful robotics engineers diagnose problems based on evidence rather than trial and error.

---

## Reflection Questions

1. What is the first component you should check when a robot fails to navigate?
2. Why are TF frames important for autonomous navigation?
3. How can you verify whether localization is working correctly?
4. What causes a planner to fail in generating a path?
5. Why might a robot collide with obstacles even though Nav2 is running?
6. What ROS 2 command can be used to inspect velocity commands?
7. How would you diagnose a robot that continuously rotates in place?
8. Why is a systematic troubleshooting workflow important when developing autonomous robots?

---

# 5.14 Navigation for Real-World Applications

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Identify real-world applications of autonomous navigation.
2. Explain how Nav2 is used in industry and research.
3. Relate navigation concepts to practical robotic systems.
4. Understand the integration of navigation with perception and manipulation.
5. Recognize the role of autonomous navigation in mobile manipulators.
6. Appreciate the importance of navigation in future robotic applications.

---

## Introduction

Autonomous navigation is one of the most important technologies in modern robotics.

The concepts covered in this chapter are not merely academic exercises. They form the foundation of robots used in:

- Manufacturing
- Warehousing
- Healthcare
- Agriculture
- Logistics
- Hospitality
- Security
- Research

By combining:

- Sensors
- Localization
- Path planning
- Obstacle avoidance
- Motion control

robots can navigate independently within complex environments.

---

## Why Is Autonomous Navigation Important?

Many repetitive tasks involve moving between locations.

Examples include:

- Delivering materials
- Transporting products
- Inspecting equipment
- Monitoring facilities
- Assisting workers

Traditionally, these tasks require human operators.

Autonomous navigation enables robots to perform these tasks:

✅ Safely

✅ Efficiently

✅ Repeatedly

✅ With minimal human intervention

---

## Generic Autonomous Navigation Workflow

Most navigation systems follow a similar process.

```text
Map
 ↓
Localization
 ↓
Navigation Goal
 ↓
Path Planning
 ↓
Obstacle Avoidance
 ↓
Robot Motion
 ↓
Goal Reached
```

Although environments differ, the underlying navigation principles remain the same.

---

# 5.14.1 Warehouse Mobile Robots

## Overview

One of the most successful applications of autonomous navigation is warehouse automation.

Examples include:

- Inventory transport robots
- Storage retrieval systems
- Automated Guided Vehicles (AGVs)
- Autonomous Mobile Robots (AMRs)

---

## Typical Warehouse Workflow

```text
Storage Area
      ↓
Pickup Location
      ↓
Transport Route
      ↓
Packing Station
      ↓
Delivery Point
```

---

## Navigation Requirements

Warehouse robots require:

- Accurate localization
- Reliable obstacle avoidance
- Efficient route planning
- Continuous operation

---

## Example Architecture

```text
LiDAR
   ↓
Localization
   ↓
Nav2
   ↓
Waypoint Navigation
   ↓
Product Delivery
```

---

## Benefits

✅ Increased efficiency

✅ Reduced labour requirements

✅ Improved productivity

✅ Lower operating costs

---

# 5.14.2 Hospital Service Robots

## Overview

Hospitals increasingly use autonomous mobile robots to transport:

- Medication
- Laboratory samples
- Medical equipment
- Patient supplies

These robots reduce the workload of healthcare personnel.

---

## Example Mission

```text
Pharmacy
     ↓
Lift Lobby
     ↓
Patient Ward
     ↓
Nurse Station
     ↓
Return to Pharmacy
```

---

## Navigation Challenges

Hospitals are highly dynamic environments.

Robots must safely interact with:

- Doctors
- Nurses
- Patients
- Visitors

---

## Navigation Requirements

The robot must:

```text
Detect People
       ↓
Avoid Obstacles
       ↓
Continue Navigation
```

while maintaining safety at all times.

---

# 5.14.3 Autonomous Delivery Robots

## Overview

Delivery robots are increasingly used on:

- University campuses
- Residential areas
- Business parks
- Commercial complexes

They transport items autonomously between locations.

---

## Example Mission

```text
Restaurant
     ↓
Pickup Order
     ↓
Navigate
     ↓
Customer Location
     ↓
Delivery Complete
```

---

## System Components

Typical delivery robots use:

- LiDAR
- Cameras
- GPS
- Nav2
- Remote monitoring systems

---

## Key Requirement

Reliable autonomous navigation is essential for successful delivery operations.

---

# 5.14.4 Security and Patrol Robots

## Overview

Security robots conduct routine inspections and patrols without human intervention.

Common applications:

- Campus security
- Warehouse monitoring
- Building surveillance
- Perimeter inspection

---

## Patrol Route Example

```text
Checkpoint A
      ↓
Checkpoint B
      ↓
Checkpoint C
      ↓
Checkpoint D
      ↓
Checkpoint A
```

The robot repeatedly follows the same route.

---

## Navigation Features Used

- Waypoint navigation
- Obstacle avoidance
- Recovery behaviours
- Autonomous path execution

---

## Advantages

✅ 24-hour operation

✅ Consistent patrol schedules

✅ Reduced manpower

---

# 5.14.5 Agricultural Robots

## Overview

Modern agriculture increasingly employs autonomous robots for:

- Crop monitoring
- Precision spraying
- Harvesting assistance
- Field inspection

---

## Example Mission

```text
Field Entrance
      ↓
Crop Row 1
      ↓
Crop Row 2
      ↓
Crop Row 3
      ↓
Return Station
```

---

## Navigation Challenges

Agricultural environments present unique difficulties:

- Uneven terrain
- GPS inaccuracies
- Dynamic environmental conditions

---

## Required Technologies

```text
Navigation
     +
Localization
     +
Sensor Fusion
```

---

# 5.14.6 Industrial Inspection Robots

## Overview

Inspection robots monitor industrial facilities such as:

- Factories
- Refineries
- Power plants
- Water treatment facilities

---

## Example Workflow

```text
Inspection Point A
         ↓
Inspection Point B
         ↓
Inspection Point C
         ↓
Control Station
```

---

## Typical Tasks

The robot may perform:

- Visual inspection
- Thermal monitoring
- Gas detection
- Equipment status checks

---

## Benefits

✅ Improved worker safety

✅ Increased inspection frequency

✅ Lower operational costs

---

# 5.14.7 Research and Educational Robots

## Overview

Universities and research laboratories frequently use mobile robots to develop:

- New navigation algorithms
- Multi-robot systems
- Human-robot interaction
- Mobile manipulation technologies

---

## Examples

Educational platforms:

- TurtleBot
- Leo Rover
- Husky
- Nova Carter

These platforms allow students to experiment with autonomous navigation using Nav2.

---

# 5.14.8 Mobile Manipulators

## What is a Mobile Manipulator?

A mobile manipulator combines:

```text
Mobile Robot
      +
Robotic Arm
```

into a single robotic system.

---

## Architecture

```text
Mobile Base
      ↓
Navigation
      ↓
Positioning

Robotic Arm
      ↓
Manipulation
      ↓
Object Handling
```

The mobile base navigates while the arm interacts with objects.

---

## Example System

```text
Map
 ↓
Localization
 ↓
Navigate to Object
 ↓
Stop at Goal
 ↓
MoveIt 2
 ↓
Pick Object
 ↓
Navigate to Delivery Point
 ↓
Place Object
```

This combination enables task-oriented robotic behaviour.

---

# 5.14.9 Robocon 2027 Autonomous Mobile Manipulator

## Motivation

The final capstone project for this course focuses on developing an:

```text
Autonomous Mobile Manipulator
```

capable of transporting objects during a Robocon-style challenge.

---

## Mission Overview

```text
Start Zone
      ↓
Pickup Zone
      ↓
Object Collection
      ↓
Transport Route
      ↓
Delivery Zone
      ↓
Object Placement
      ↓
Return Home
```

---

## Required Technologies

Students will integrate:

```text
Chapter 4
Robot Modelling
      +
Simulation
```

```text
Chapter 5
Autonomous Navigation
```

```text
Chapter 6
MoveIt 2 Manipulation
```

to create a complete autonomous robotic system.

---

## System Architecture

```text
LiDAR
   ↓
Localization
   ↓
Nav2
   ↓
Waypoint Navigation
   ↓
Target Position

MoveIt 2
      ↓
Pick Object
      ↓
Transport Object
      ↓
Place Object
```

This represents a realistic autonomous robotics workflow.

---

# 5.14.10 Future Trends in Autonomous Navigation

The future of autonomous navigation is closely connected with:

- Artificial Intelligence (AI)
- Machine Learning
- Computer Vision
- Mobile Manipulation
- Swarm Robotics
- Human-Robot Collaboration

Future autonomous robots are expected to:

✅ Navigate complex environments

✅ Collaborate with humans

✅ Manipulate objects autonomously

✅ Adapt to changing conditions

✅ Perform increasingly sophisticated tasks

---

## Navigation as a Foundation Technology

Many advanced robotic applications depend on reliable navigation.

Examples include:

```text
Autonomous Delivery
```

```text
Warehouse Automation
```

```text
Service Robotics
```

```text
Mobile Manipulation
```

Without navigation, these systems cannot operate autonomously.

---

## Relationship to the Next Chapter

By this stage, students can:

✅ Build a robot model

✅ Simulate robot behaviour

✅ Create maps

✅ Localize a robot

✅ Plan navigation paths

✅ Execute waypoint missions

However, the robot still cannot physically interact with objects.

The next chapter introduces:

```text
MoveIt 2
```

which enables:

- Robotic arm control
- Motion planning
- Collision-aware manipulation
- Pick-and-place operations

The learning progression becomes:

```text
Chapter 4
Build the Robot

       ↓

Chapter 5
Robot Navigates

       ↓

Chapter 6
Robot Manipulates

       ↓

Chapter 7
Mobile Manipulator Integration

       ↓

Chapter 8
Robocon 2027 Capstone Project
```

---

## Key Takeaways

✅ Autonomous navigation has numerous real-world applications.

✅ Warehouse robots rely heavily on waypoint navigation and localization.

✅ Hospital and delivery robots require reliable obstacle avoidance.

✅ Patrol robots use repeated waypoint missions.

✅ Agricultural and inspection robots operate in challenging environments.

✅ Mobile manipulators combine navigation with object manipulation.

✅ Navigation serves as the foundation for many modern robotic systems.

✅ The Robocon 2027 capstone project integrates navigation and manipulation into a complete autonomous robotic solution.

---

## Reflection Questions

1. Why is autonomous navigation important in modern robotics?
2. How do warehouse robots use waypoint navigation?
3. What challenges do hospital service robots face?
4. Why is obstacle avoidance important for delivery robots?
5. How do inspection robots benefit from autonomous navigation?
6. What is a mobile manipulator?
7. How does navigation support object transport missions?

---

# 5.15 From Navigation to Manipulation

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the limitations of autonomous navigation systems.
2. Understand why navigation alone is insufficient for many robotics applications.
3. Describe the relationship between mobility and manipulation.
4. Recognize the need for robotic manipulators in modern robotic systems.
5. Appreciate how navigation and manipulation complement each other.
6. Understand the motivation for learning MoveIt 2 in the next chapter.

---

## Introduction

Throughout this chapter, we have learned how a robot can:

- Build maps
- Localize itself
- Plan paths
- Avoid obstacles
- Navigate autonomously
- Follow waypoint missions

These capabilities allow a robot to move intelligently within an environment.

At this stage, the robot can answer:

```text
Where am I?
```

```text
Where should I go?
```

```text
How do I get there safely?
```

However, an important question remains:

```text
What can the robot do after it arrives?
```

For many real-world applications, reaching a destination is only part of the task.

---

## What Navigation Can Do

Navigation enables a robot to move autonomously within an environment.

Examples include:

### Delivery Mission

```text
Start
  ↓
Destination
```

### Inspection Mission

```text
Checkpoint A
      ↓
Checkpoint B
      ↓
Checkpoint C
```

### Patrol Mission

```text
Area A
   ↓
Area B
   ↓
Area C
```

In all these examples, navigation focuses on mobility.

---

## What Navigation Cannot Do

Consider a warehouse robot.

### Mission

```text
Navigate to Shelf
```

The robot successfully reaches the shelf.

```text
Start
   ↓
Shelf
```

Question:

```text
Can the robot pick up the item?
```

Answer:

```text
No
```

Navigation allows the robot to reach the object, but it cannot physically interact with it.

---

### Another Example

Consider a hospital service robot.

Mission:

```text
Navigate to Patient Room
```

After arriving:

```text
Can the robot hand over medication?
```

Again:

```text
No
```

The robot requires an additional capability to interact with the environment.

---

## The Need for Manipulation

Many robotic tasks require more than mobility.

Examples include:

- Picking objects
- Carrying items
- Sorting products
- Loading materials
- Operating equipment
- Moving containers

These tasks involve:

```text
Physical Interaction
```

with the environment.

This capability is known as:

```text
Manipulation
```

---

## Navigation vs Manipulation

Navigation and manipulation solve different robotics problems.

### Navigation

Answers:

```text
Where should the robot go?
```

Focuses on:

- Localization
- Path planning
- Obstacle avoidance
- Mobility

---

### Manipulation

Answers:

```text
How can the robot interact with objects?
```

Focuses on:

- Robotic arms
- Grippers
- Motion planning
- Object handling

---

## Understanding the Relationship

A useful way to think about robotics is:

```text
Navigation
      ↓
Reach the Object
```

followed by:

```text
Manipulation
       ↓
Interact with the Object
```

Both capabilities are often required to complete a mission.

---

## Example: Warehouse Automation

### Navigation Task

```text
Storage Shelf
      ↓
Navigate to Shelf
```

The robot successfully reaches the shelf.

---

### Manipulation Task

```text
Object on Shelf
       ↓
Pick Object
```

The robot must now:

- Position its arm
- Grasp the object
- Lift the object

This requires manipulation.

---

### Complete Workflow

```text
Locate Shelf
      ↓
Navigate to Shelf
      ↓
Pick Object
      ↓
Transport Object
      ↓
Place Object
```

Navigation and manipulation work together.

---

## Example: Service Robot

Consider a service robot operating in a hotel.

### Navigation

```text
Navigate to Guest Room
```

---

### Manipulation

```text
Deliver Package
```

Complete task:

```text
Move to Room
     ↓
Deliver Package
```

Again, both capabilities are required.

---

## Example: Mobile Robot vs Mobile Manipulator

### Mobile Robot

A mobile robot can:

✅ Navigate

✅ Patrol

✅ Deliver itself to a destination

Examples:

- TurtleBot
- AGV
- Delivery robot

However:

❌ Cannot grasp objects

❌ Cannot move items

❌ Cannot interact physically with the environment

---

### Mobile Manipulator

A mobile manipulator combines:

```text
Mobile Base
      +
Robot Arm
```

This allows the robot to:

✅ Navigate

✅ Pick objects

✅ Carry objects

✅ Place objects

✅ Perform complex tasks

---

## Why Manipulation Matters

Many modern robotic applications require robots to:

```text
Move
    +
Interact
```

Examples:

### Warehouses

```text
Navigate
     ↓
Pick Product
     ↓
Transport Product
```

### Hospitals

```text
Navigate
     ↓
Deliver Medication
```

### Manufacturing

```text
Navigate
     ↓
Load Material
```

### Service Robotics

```text
Navigate
     ↓
Interact with Environment
```

---

## Looking Ahead to Chapter 6

In this chapter, students learned how robots:

```text
Perceive
     ↓
Localize
     ↓
Plan
     ↓
Navigate
```

The next chapter introduces a new challenge:

```text
How can robots interact with objects?
```

To answer this question, students will learn:

- Manipulator fundamentals
- Robot arms
- End-effectors
- Motion planning
- Collision checking
- Pick-and-place operations

using:

```text
MoveIt 2
```

the ROS 2 manipulation framework.

---

## Course Progression

The overall learning journey of this course can be summarized as:

```text
Chapter 4
Robot Modelling & Simulation

           ↓

Chapter 5
Autonomous Navigation

           ↓

Chapter 6
Robot Manipulation with MoveIt 2

           ↓

Chapter 7
Mobile Manipulator Systems

           ↓

Chapter 8
Robocon 2027 Capstone Project
Autonomous Mobile Manipulator
```

---

## Preparing for the Future

By completing Chapters 4 and 5, students can already develop robots capable of:

✅ Mapping

✅ Localization

✅ Path Planning

✅ Obstacle Avoidance

✅ Autonomous Navigation

✅ Waypoint Missions

The next step is to extend these capabilities with manipulation.

Once navigation and manipulation are combined, robots become capable of performing meaningful physical tasks in the real world.

---

## Chapter Summary

In Chapter 5, students learned how autonomous robots navigate within an environment using the Navigation2 (Nav2) framework.

The chapter covered:

- Robot sensors
- SLAM Toolbox
- Localization with AMCL
- Nav2 architecture
- Costmaps
- Global planning
- Local planning
- Behavior Trees
- Waypoint navigation
- Real-world navigation applications

Together, these concepts form the foundation of autonomous mobile robotics.

---

## Key Takeaways

✅ Autonomous navigation allows a robot to move without continuous human control.

✅ Navigation solves the problem of mobility.

✅ Navigation alone cannot manipulate objects.

✅ Many real-world applications require both navigation and manipulation.

✅ Mobile manipulators combine a mobile robot and a robotic arm.

✅ MoveIt 2 provides manipulation capabilities in ROS 2.

✅ Chapter 6 will introduce robot manipulation and motion planning using MoveIt 2.

---

## Reflection Questions

1. What can an autonomous navigation system do?
2. What are the limitations of navigation-only robots?
3. Why is manipulation required in warehouse automation?
4. What is the difference between navigation and manipulation?
5. Why are mobile manipulators important in modern robotics?
6. What capabilities must be added to a mobile robot before it can transport objects?
7. How does navigation support manipulation tasks?

