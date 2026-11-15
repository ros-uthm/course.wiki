# Robot Manipulation
# 6.1 Introduction

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Define robot manipulation.
2. Differentiate between mobility and manipulation.
3. Explain why navigation alone is insufficient for many robotic applications.
4. Identify common robot manipulation tasks.
5. Describe the role of manipulators in modern robotics.
6. Understand the relationship between Nav2 and MoveIt 2.

---

## Introduction

In Chapter 5, we learned how autonomous navigation enables robots to move safely and intelligently through an environment.

Using Navigation2 (Nav2), a robot can:

- Build maps
- Localize itself
- Plan paths
- Avoid obstacles
- Reach target destinations
- Execute waypoint missions

These capabilities allow a robot to move autonomously from one location to another.

However, an important question remains:

```text
What happens after the robot arrives?
```

Consider the following scenario:

```text
Robot
   ↓
Navigate to Object
   ↓
Arrives Successfully
```

Can the robot pick up the object?

```text
No
```

Can the robot move the object?

```text
No
```

Can the robot place the object somewhere else?

```text
No
```

The robot can navigate, but it cannot physically interact with the environment.

This limitation leads us to the field of **robot manipulation**.

---

## What is Robot Manipulation?

Robot manipulation refers to the ability of a robot to physically interact with objects in its environment.

Manipulation typically involves:

- Reaching
- Grasping
- Lifting
- Moving
- Placing

objects using a robotic arm or end-effector.

### Definition

> Robot manipulation is the process of controlling a robotic mechanism to physically interact with and alter the state or position of objects in the environment.

---

## Why is Manipulation Important?

Many real-world robotic tasks involve object interaction rather than simple movement.

Examples include:

### Warehouse Automation

```text
Navigate to Shelf
       ↓
Pick Product
       ↓
Transport Product
       ↓
Place Product
```

---

### Manufacturing

```text
Locate Component
        ↓
Pick Component
        ↓
Assemble Product
```

---

### Service Robotics

```text
Approach Object
        ↓
Pick Object
        ↓
Deliver Object
```

---

### Healthcare Robotics

```text
Navigate to Ward
        ↓
Deliver Medicine
```

Navigation alone cannot perform these tasks because physical interaction is required.

---

## Mobility versus Manipulation

A useful distinction in robotics is the difference between mobility and manipulation.

### Mobility

Mobility refers to the ability of a robot to move through an environment.

Examples:

- Driving
- Navigating
- Obstacle avoidance
- Path following

Question addressed:

```text
Where should the robot go?
```

---

### Manipulation

Manipulation refers to the ability of a robot to interact physically with objects.

Examples:

- Picking
- Placing
- Pushing
- Pulling
- Grasping

Question addressed:

```text
How can the robot interact
with the environment?
```

---

### Comparison

| Mobility | Manipulation |
|-----------|-------------|
| Navigation | Object Interaction |
| Movement | Handling Objects |
| Nav2 | MoveIt 2 |
| Mobile Robot | Robotic Arm |
| Path Planning | Motion Planning |

Both capabilities are essential in modern robotics systems.

---

## Robot Manipulation in Everyday Life

Many robots around us perform manipulation tasks.

### Industrial Robot Arm

```text
Pick Component
      ↓
Place Component
```

Used in:

- Manufacturing
- Assembly lines
- Packaging systems

---

### Warehouse Robot

```text
Pick Product
      ↓
Place Product
```

Used in:

- Logistics
- Order fulfilment
- Inventory handling

---

### Service Robot

```text
Pick Item
    ↓
Deliver Item
```

Used in:

- Hotels
- Offices
- Hospitals

---

### Agricultural Robot

```text
Detect Fruit
      ↓
Pick Fruit
```

Used in:

- Precision agriculture
- Harvesting systems

---

## Common Manipulation Tasks

Although robotic applications vary greatly, many manipulation systems perform similar tasks.

### Pick-and-Place

The most common manipulation task.

```text
Pick Object
      ↓
Move Object
      ↓
Place Object
```

---

### Sorting

```text
Identify Object
        ↓
Pick Object
        ↓
Place in Correct Bin
```

---

### Assembly

```text
Pick Part
     ↓
Position Part
     ↓
Assemble Product
```

---

### Tool Operation

```text
Move Tool
      ↓
Perform Task
```

Examples:

- Welding
- Drilling
- Painting

---

## Understanding Manipulators

The most common robotic manipulation system is a **robotic manipulator**.

A manipulator is a robotic arm designed to move an end-effector to a desired position and orientation.

A simple manipulator consists of:

```text
Base
  ↓
Links
  ↓
Joints
  ↓
End-Effector
```

---

## Example Manipulator Structure

```text
base_link
     ↓
shoulder_joint
     ↓
upper_arm_link
     ↓
elbow_joint
     ↓
forearm_link
     ↓
wrist_joint
     ↓
gripper
```

This structure should look familiar because it follows the same link-and-joint concepts introduced in Chapter 4.

---

## What is an End-Effector?

The end-effector is the device attached to the end of a robotic arm.

It performs the actual interaction with objects.

Examples include:

- Grippers
- Vacuum suction tools
- Welding tools
- Painting tools
- Cutting tools

---

### Example

```text
Manipulator
      ↓
Gripper
      ↓
Object
```

The gripper is responsible for grasping and releasing objects.

---

## From Navigation to Manipulation

The progression from Chapter 5 to Chapter 6 can be visualized as follows:

### Navigation

```text
Robot
   ↓
Navigate to Object
```

Mission complete?

```text
No
```

---

### Manipulation

```text
Robot
      ↓
Navigate to Object
      ↓
Pick Object
      ↓
Move Object
      ↓
Place Object
```

Mission complete?

```text
Yes
```

Manipulation extends the robot's capabilities beyond simple movement.

---

## Why Learn Manipulation?

A robot becomes significantly more useful when it can both move and manipulate.

Examples:

### Navigation Only

A robot can:

✅ Reach a shelf

✅ Reach a room

✅ Reach a workstation

But cannot:

❌ Pick items

❌ Open doors

❌ Transport objects

---

### Navigation + Manipulation

A robot can:

✅ Reach a shelf

✅ Pick an item

✅ Carry the item

✅ Deliver the item

✅ Place the item

This combination forms the basis of many intelligent robotic systems.

---

## Robot Manipulation in ROS 2

In ROS 2, robot manipulation is typically performed using:

```text
MoveIt 2
```

MoveIt 2 provides:

- Motion planning
- Inverse kinematics
- Collision checking
- Trajectory generation
- Gripper control

Conceptually:

```text
Target Pose
      ↓
MoveIt 2
      ↓
Motion Plan
      ↓
Trajectory
      ↓
Manipulator Motion
```

MoveIt 2 will be explored in detail throughout this chapter.

---

## Relationship Between Nav2 and MoveIt 2

Students often notice many similarities between Nav2 and MoveIt 2.

### Nav2

Solves:

```text
How does the robot
reach a destination?
```

---

### MoveIt 2

Solves:

```text
How does the robot arm
reach an object?
```

---

### Comparison

| Navigation (Nav2) | Manipulation (MoveIt 2) |
|-------------------|-------------------------|
| Mobile Robot | Robotic Arm |
| Path Planning | Motion Planning |
| Waypoints | Target Poses |
| Obstacle Avoidance | Collision Checking |
| Goal Location | End-Effector Goal |

Both frameworks perform planning but operate in different domains.

---

## Looking Ahead

The remaining sections of this chapter will build the foundations required for robot manipulation.

Students will learn:

```text
Manipulator Structure
          ↓
Degrees of Freedom
          ↓
Kinematics
          ↓
MoveIt 2
          ↓
Motion Planning
          ↓
Collision Checking
          ↓
Trajectory Execution
          ↓
Pick-and-Place Operations
```

By the end of the chapter, students will be able to control a robotic manipulator and perform basic object manipulation tasks.

---

## Key Takeaways

✅ Robot manipulation enables physical interaction with objects.

✅ Navigation alone is insufficient for many robotics applications.

✅ Manipulators consist of links, joints, and end-effectors.

✅ Manipulation tasks include picking, placing, sorting, and assembly.

✅ Modern robotic systems often combine navigation and manipulation.

✅ MoveIt 2 is the primary manipulation framework in ROS 2.

✅ Manipulation allows robots to perform meaningful tasks in the physical world.

---

## Reflection Questions

1. What is robot manipulation?
2. Why is navigation alone insufficient for many robotics applications?
3. What are some examples of robot manipulation tasks?
4. What is the difference between mobility and manipulation?
5. What is a manipulator?
6. What is an end-effector?
7. How does MoveIt 2 differ from Nav2?
8. Why do many modern robots combine navigation and manipulation capabilities?

---

# 6.2 Manipulator Fundamentals

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the basic structure of a robotic manipulator.
2. Identify the components of a manipulator system.
3. Differentiate between links and joints.
4. Describe kinematic chains and their importance.
5. Explain the role of end-effectors and grippers.
6. Identify common manipulator architectures used in industry and research.

---

## Introduction

A robotic manipulator is one of the most common robotic systems used in industry, research, healthcare, logistics, and service robotics.

Unlike mobile robots, whose primary purpose is to move through an environment, manipulators are designed to interact physically with objects.

Examples include:

- Picking products from shelves
- Assembling components
- Sorting packages
- Delivering objects
- Performing medical procedures

A manipulator achieves these tasks through coordinated movement of multiple joints and links.

---

## What is a Manipulator?

A manipulator is a mechanical structure consisting of interconnected links and joints that allow controlled motion of an end-effector.

### Definition

> A manipulator is a robotic mechanism constructed from links connected by joints, enabling an end-effector to be positioned and oriented within a workspace.

Most manipulators are attached to:

- A fixed base
- A mobile platform
- An industrial workstation

---

## General Structure of a Manipulator

A typical robotic manipulator consists of:

```text
Base
  ↓
Link
  ↓
Joint
  ↓
Link
  ↓
Joint
  ↓
Link
  ↓
End-Effector
```

Each component performs a specific role within the robotic system.

---

## Main Components of a Manipulator

The major components are:

```text
Base
Links
Joints
Actuators
End-Effector
Controller
```

Together, these components enable precise and coordinated movement.

---

## 6.2.1 Links

### What is a Link?

A link is a rigid body that connects one joint to another.

Links form the physical structure of a manipulator.

Examples:

- Upper arm
- Forearm
- Wrist section

---

### Human Arm Analogy

A robot manipulator is often compared to a human arm.

| Human Arm | Manipulator |
|------------|------------|
| Upper Arm | Link |
| Forearm | Link |
| Hand | End-Effector |

---

### Example

```text
Base
  │
Link 1
  │
Link 2
  │
Link 3
```

Links define the geometry and reach of the manipulator.

---

### Links in URDF

In ROS 2, links are represented using:

```xml
<link name="link_1"/>
```

This should be familiar from Chapter 4.

---

## Why Are Links Important?

Links determine:

- Robot size
- Workspace
- Reachability
- Mechanical structure

Longer links generally provide:

✅ Larger workspace

However:

❌ Reduced stiffness

❌ Increased weight

---

## 6.2.2 Joints

### What is a Joint?

A joint is a connection between two links that allows relative motion.

Joints provide mobility to a manipulator.

Without joints:

```text
Manipulator
   ↓
Cannot Move
```

---

### Joint Representation

```text
Link
  ↓
Joint
  ↓
Link
```

The joint determines how the connected links move.

---

## Types of Joints

### Fixed Joint

A fixed joint permits no movement.

```text
Link A
  ↓
Fixed Joint
  ↓
Link B
```

Applications:

- Sensor mounting
- Structural components

---

### Revolute Joint

A revolute joint allows rotational motion.

```text
Rotation
     ↺
```

Examples:

- Shoulder joint
- Elbow joint
- Wrist joint

---

### Prismatic Joint

A prismatic joint allows linear motion.

```text
←────────→
```

Examples:

- Linear actuators
- Sliding mechanisms

---

### Joint Examples

| Joint Type | Motion |
|------------|---------|
| Fixed | No motion |
| Revolute | Rotation |
| Prismatic | Linear translation |

---

### Joints in ROS 2

Example:

```xml
<joint name="shoulder_joint" type="revolute">
</joint>
```

Joint definitions were introduced earlier in Chapter 4.

---

## Why Are Joints Important?

Joints determine:

- Robot mobility
- Degrees of freedom
- Reachable workspace
- Motion capability

The number and arrangement of joints strongly influence robot performance.

---

## 6.2.3 Kinematic Chains

### What is a Kinematic Chain?

A kinematic chain is a series of links connected by joints.

The chain extends from the robot base to the end-effector.

---

### Example

```text
base_link
     │
shoulder_joint
     │
link_1
     │
elbow_joint
     │
link_2
     │
wrist_joint
     │
gripper
```

Movement of any joint affects all links located further along the chain.

---

## Serial Kinematic Chains

Most industrial robots use a serial kinematic chain.

Example:

```text
Base
  ↓
Joint 1
  ↓
Joint 2
  ↓
Joint 3
  ↓
Joint 4
  ↓
Gripper
```

Characteristics:

✅ Large workspace

✅ Flexible motion

✅ Common industrial design

---

## Open-Chain Structure

Most manipulators are considered:

```text
Open Kinematic Chains
```

because motion begins at the base and progresses toward the end-effector.

Example:

```text
Base
 ↓
Link
 ↓
Joint
 ↓
Link
 ↓
End-Effector
```

There are no loops in the structure.

---

## Why Are Kinematic Chains Important?

Kinematic chains determine:

- Robot motion
- Reachability
- Workspace
- End-effector position

Understanding kinematic chains is necessary before learning:

- Forward Kinematics
- Inverse Kinematics
- Motion Planning

---

## 6.2.4 End Effectors

### What is an End-Effector?

An end-effector is the device attached to the end of a robotic manipulator.

It is the part of the robot that directly interacts with the environment.

---

### End-Effector Location

```text
Manipulator
     ↓
Wrist
     ↓
End-Effector
```

The end-effector performs the robot's actual task.

---

### Examples of End-Effectors

#### Grippers

```text
Pick and Place
```

#### Vacuum Suction Cups

```text
Packaging Systems
```

#### Welding Torches

```text
Industrial Welding
```

#### Spray Guns

```text
Painting Robots
```

#### Surgical Tools

```text
Medical Robotics
```

---

### Why Are End-Effectors Important?

The same manipulator can perform different tasks simply by changing the end-effector.

Example:

```text
Manipulator
      ↓
Gripper
```

becomes

```text
Manipulator
      ↓
Welding Tool
```

This flexibility makes manipulators highly adaptable.

---

## 6.2.5 Grippers

### What is a Gripper?

A gripper is the most common end-effector used in industrial and service robotics.

It allows robots to:

- Hold objects
- Move objects
- Release objects

---

### Two-Finger Gripper

Most common design.

```text
Open
\      /

Close
|OBJECT|
```

Applications:

- Education
- Manufacturing
- Logistics

---

### Parallel Gripper

Both fingers move in parallel.

Advantages:

✅ Simple

✅ Reliable

✅ Easy control

---

### Vacuum Gripper

Uses suction to grasp objects.

Applications:

- Packaging
- Manufacturing
- Electronics Handling

---

### Adaptive Gripper

Adjusts automatically to different object shapes.

Applications:

- Service robots
- Research robots

---

## Choosing a Gripper

The choice depends on:

- Object size
- Object shape
- Object weight
- Application requirements

There is no universal gripper suitable for every task.

---

## 6.2.6 Manipulator Architectures

Manipulators are available in various mechanical configurations.

Different architectures provide different capabilities.

---

### Cartesian Robot

Motion occurs along:

```text
X
Y
Z
```

axes.

Example:

```text
Linear Rail
```

Applications:

- CNC machines
- 3D printers

---

### SCARA Robot

Characteristics:

✅ Fast

✅ Good repeatability

Applications:

- Electronics assembly
- Packaging

---

### Articulated Robot

Most common industrial manipulator.

Example:

```text
Base
 ↓
Shoulder
 ↓
Elbow
 ↓
Wrist
```

Applications:

- Manufacturing
- Logistics
- Research

---

### Collaborative Robot (Cobot)

Designed to work alongside humans.

Advantages:

✅ Safe operation

✅ Flexible deployment

Applications:

- Human-robot collaboration
- Small-scale manufacturing

---

## Manipulators in ROS 2

A manipulator is represented as a URDF model.

Example:

```text
base_link
     │
joint_1
     │
link_1
     │
joint_2
     │
link_2
     │
joint_3
     │
gripper
```

Notice that this structure follows exactly the same principles learned in:

```text
Chapter 4
TF2
URDF
Robot Modelling
```

The difference is that the robot now manipulates objects instead of navigating through an environment.

---

## Manipulator Example Used in This Course

For laboratory activities, we will use a:

```text
4-DOF Manipulator
```

consisting of:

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
gripper
```

This manipulator provides sufficient capability to learn:

- MoveIt 2
- Motion Planning
- Collision Checking
- Pick-and-Place Operations

without excessive complexity.

---

## Key Takeaways

✅ Manipulators are robotic systems designed for physical interaction with objects.

✅ A manipulator consists of links and joints.

✅ Links are rigid bodies that form the robot structure.

✅ Joints allow movement between links.

✅ A kinematic chain connects the base to the end-effector.

✅ End-effectors perform the robot's actual task.

✅ Grippers are the most common end-effectors.

✅ Different manipulator architectures are used for different applications.

✅ Manipulator structures can be represented using URDF and TF in ROS 2.

---

## Reflection Questions

1. What is a robotic manipulator?
2. What is the difference between a link and a joint?
3. Why are revolute joints commonly used in robot arms?
4. What is a kinematic chain?
5. What is an end-effector?
6. Why are grippers widely used in robotics?
7. What is the difference between a Cartesian robot and an articulated robot?
8. How does a manipulator structure relate to URDF models in ROS 2?

---

# 6.3 Degrees of Freedom (DOF)

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Define the concept of Degrees of Freedom (DOF).
2. Explain the relationship between DOF and robot mobility.
3. Determine the number of DOF in simple robotic systems.
4. Compare 2-DOF, 4-DOF, and 6-DOF manipulators.
5. Describe the workspace of a manipulator.
6. Explain the concept of robot redundancy.
7. Relate DOF to robot manipulation capabilities.

---

## Introduction

One of the most important concepts in robotics is the **Degree of Freedom (DOF)**.

The number of Degrees of Freedom determines:

- How a robot can move
- How flexible a robot is
- Which tasks the robot can perform
- How large the robot workspace is

Consider the following question:

```text
Can a robot reach every location
within its environment?
```

The answer depends largely on the robot's Degrees of Freedom.

For example, a simple robotic arm with only two joints can perform basic tasks, whereas an industrial robot with six or more joints can perform highly complex manipulation operations.

Understanding DOF is therefore essential before studying:

- Kinematics
- Motion Planning
- MoveIt 2
- Pick-and-Place Operations

---

## What is a Degree of Freedom?

A Degree of Freedom (DOF) is an independent motion that a robot can perform.

### Definition

> A Degree of Freedom is an independent parameter that defines the configuration or movement of a robotic system.

Simply stated:

```text
One Independent Motion
     =
One Degree of Freedom
```

---

## Human Arm Analogy

The concept of DOF can be understood using the human arm.

Examples:

```text
Shoulder Rotation
       ↓
1 DOF
```

```text
Elbow Rotation
       ↓
1 DOF
```

```text
Wrist Rotation
       ↓
1 DOF
```

Each independent movement contributes an additional Degree of Freedom.

---

## Examples of Degrees of Freedom

### Example 1: Sliding Motion

```text
←────────→
```

One linear movement:

```text
1 DOF
```

---

### Example 2: Rotational Motion

```text
↺
```

One rotational movement:

```text
1 DOF
```

---

### Example 3: Two Independent Rotations

```text
Joint 1
     ↺

Joint 2
     ↺
```

Total:

```text
2 DOF
```

---

## Degrees of Freedom in Robotics

In robotics, each movable joint generally contributes one Degree of Freedom.

### Example

```text
Base
 ↓
Joint 1
 ↓
Link
 ↓
Joint 2
 ↓
Link
```

The manipulator has:

```text
2 DOF
```

because there are two independently movable joints.

---

## Relationship Between Joints and DOF

For most educational manipulators:

```text
One Joint
    =
One DOF
```

Examples:

| Manipulator | Number of Joints | DOF |
|-------------|-----------------|-----|
| Simple Arm | 2 | 2 |
| Laboratory Arm | 4 | 4 |
| Industrial Arm | 6 | 6 |
| Collaborative Robot | 6 or 7 | 6 or 7 |

---

## Why is DOF Important?

The number of DOF affects:

### Reachability

```text
Can the robot reach the target?
```

---

### Flexibility

```text
Can the robot approach
the object from different angles?
```

---

### Dexterity

```text
Can the robot perform
complex movements?
```

---

### Workspace

```text
How large is the region
the robot can reach?
```

---

## 6.3.1 Two-DOF Manipulators

A 2-DOF manipulator contains two independently movable joints.

Example:

```text
Base
 ↓
Joint 1
 ↓
Link 1
 ↓
Joint 2
 ↓
Link 2
```

---

### Motion Capability

The arm can move in a plane.

```text
Top View

     *
   *   *
  *     *
   *   *
     *
```

The end-effector can reach points within a limited workspace.

---

### Advantages

✅ Simple design

✅ Easy control

✅ Low cost

✅ Suitable for education

---

### Limitations

❌ Limited reach

❌ Limited orientation control

❌ Cannot perform complex tasks

---

## Applications of 2-DOF Manipulators

Examples:

- Educational robots
- Drawing robots
- Sorting mechanisms
- Simple pick-and-place systems

---

## 6.3.2 Four-DOF Manipulators

The manipulator used in this course contains four Degrees of Freedom.

Example:

```text
base_link
    │
shoulder_joint
    │
upper_arm
    │
elbow_joint
    │
forearm
    │
wrist_joint
    │
wrist_link
    │
gripper_joint
    │
gripper
```

---

### Motion Capability

A 4-DOF manipulator can:

✅ Reach objects

✅ Adjust arm posture

✅ Position a gripper

✅ Perform basic pick-and-place tasks

---

### Educational Advantages

A 4-DOF arm provides:

- Sufficient complexity
- Manageable kinematics
- Practical manipulation capability

without overwhelming students.

For this reason, a 4-DOF manipulator is ideal for:

- MoveIt 2
- Motion Planning
- Pick-and-Place Operations

---

## Example Task

```text
Cube
 ↓
Pick
 ↓
Move
 ↓
Place
```

A 4-DOF manipulator can successfully perform this task.

---

## 6.3.3 Six-DOF Manipulators

Industrial robots commonly use six Degrees of Freedom.

Examples:

- Universal Robots UR5
- UR10
- ABB IRB Series
- KUKA KR Series
- Fanuc Industrial Robots

---

### Typical Structure

```text
Base Rotation
      ↓
Shoulder
      ↓
Elbow
      ↓
Wrist 1
      ↓
Wrist 2
      ↓
Wrist 3
```

---

### Why Six DOF?

To fully control an end-effector in three-dimensional space, the robot must control:

### Position

```text
X
Y
Z
```

Three DOF.

---

### Orientation

```text
Roll
Pitch
Yaw
```

Three additional DOF.

---

### Total

```text
3 + 3 = 6 DOF
```

Therefore:

```text
6 DOF
```

allows complete position and orientation control.

---

## Advantages of 6-DOF Manipulators

✅ High flexibility

✅ Large workspace

✅ Complex manipulation

✅ Industrial applications

✅ Full pose control

---

## Limitations

❌ More expensive

❌ More complex control

❌ More challenging kinematics

---

## Comparison of Manipulators

| Feature | 2 DOF | 4 DOF | 6 DOF |
|----------|--------|--------|--------|
| Complexity | Low | Medium | High |
| Reachability | Limited | Moderate | High |
| Orientation Control | Poor | Moderate | Excellent |
| Pick-and-Place | Basic | Good | Excellent |
| Industrial Use | Rare | Limited | Common |

---

## 6.3.4 Manipulator Workspace

### What is a Workspace?

The workspace is the region that can be reached by the end-effector.

### Definition

> The workspace of a manipulator is the set of all positions that its end-effector can reach.

---

## Workspace Example

Consider a simple 2-DOF arm.

```text
          *
       *     *
     *         *
      *       *
         *
```

The arm can only reach points inside this region.

Areas outside the workspace are unreachable.

---

## Factors Affecting Workspace

### Link Lengths

Longer links:

```text
Larger Workspace
```

---

### Joint Limits

Restricted joints:

```text
Smaller Workspace
```

---

### Number of DOF

More DOF generally provide:

```text
Greater Reachability
```

and

```text
Higher Flexibility
```

---

## Reachable vs Dexterous Workspace

### Reachable Workspace

The end-effector can reach a point.

---

### Dexterous Workspace

The end-effector can reach a point with multiple orientations.

Example:

```text
Reach Object
      ↓
Approach From Different Angles
```

This is important for manipulation tasks.

---

## 6.3.5 Redundant Manipulators

A robot is considered redundant when it possesses more DOF than required to complete a task.

---

### Example

A 6-DOF pose requires:

```text
X
Y
Z
Roll
Pitch
Yaw
```

Total:

```text
6 DOF
```

A robot with seven joints possesses:

```text
7 DOF
```

and is therefore redundant.

---

### Benefits of Redundancy

A redundant manipulator can:

✅ Avoid obstacles more easily

✅ Maintain comfortable postures

✅ Reach the same goal using multiple configurations

✅ Improve motion flexibility

---

### Example

Two different arm configurations may place the end-effector at the same location.

```text
Pose A
```

and

```text
Pose B
```

Both achieve the same result.

---

## Degrees of Freedom and MoveIt 2

MoveIt 2 uses the robot's Degrees of Freedom when computing motion plans.

Workflow:

```text
Target Pose
      ↓
MoveIt 2
      ↓
Inverse Kinematics
      ↓
Joint Angles
      ↓
Trajectory
```

The greater the number of DOF:

```text
More Possible Solutions
```

may exist.

---

## DOF and Pick-and-Place Operations

Consider a simple pick-and-place task.

```text
Pick Object
      ↓
Lift Object
      ↓
Move Object
      ↓
Place Object
```

A robot with insufficient DOF may:

❌ Fail to reach the object

❌ Fail to orient the gripper

❌ Encounter obstacles

A suitable number of DOF improves task success.

---

## Relationship with Upcoming Sections

Understanding DOF is necessary before studying:

```text
Forward Kinematics
```

and

```text
Inverse Kinematics
```

because both concepts describe how joint movements affect end-effector motion.

The next section introduces:

```text
6.4 Introduction to Kinematics
```

which explains the mathematical relationship between:

```text
Joint Angles
```

and

```text
End-Effector Pose
```

---

## Key Takeaways

✅ A Degree of Freedom is an independent motion of a robotic system.

✅ Each movable joint typically contributes one DOF.

✅ More DOF generally provide greater flexibility and reachability.

✅ A 2-DOF arm is suitable for basic tasks.

✅ A 4-DOF arm is suitable for educational manipulation and pick-and-place tasks.

✅ A 6-DOF manipulator provides full position and orientation control.

✅ Workspace refers to the region reachable by the end-effector.

✅ Redundant manipulators have more DOF than strictly required.

✅ DOF plays a central role in kinematics, motion planning, and manipulation.

---

## Reflection Questions

1. What is a Degree of Freedom (DOF)?
2. How does a joint contribute to the DOF of a robot?
3. Why is a 4-DOF manipulator suitable for educational robotics?
4. Why are industrial robots commonly designed with 6 DOF?
5. What is the difference between position control and orientation control?
6. What is a manipulator workspace?
7. How does increasing the number of DOF affect robot capability?
8. What is a redundant manipulator and why can redundancy be useful?

---

# 6.4 Introduction to Kinematics

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Define robot kinematics.
2. Explain the relationship between joint motion and end-effector motion.
3. Differentiate between forward and inverse kinematics.
4. Describe how joint positions determine the pose of a manipulator.
5. Understand the role of kinematics in motion planning.
6. Explain common kinematic challenges in robotic manipulation.

---

## Introduction

In the previous section, we learned that a manipulator consists of:

- Links
- Joints
- End-effectors
- Degrees of Freedom (DOF)

However, an important question remains:

```text
How does moving a joint affect
the position of the end-effector?
```

For example:

```text
Rotate Shoulder Joint
         ↓
End-Effector Moves
```

or

```text
Move Elbow Joint
        ↓
Gripper Position Changes
```

Understanding the relationship between joint motion and end-effector motion is the purpose of **robot kinematics**.

Kinematics is one of the fundamental concepts in robotics and forms the mathematical foundation for:

- Motion planning
- Manipulator control
- MoveIt 2
- Pick-and-place operations

---

## What is Kinematics?

Kinematics is the study of motion without considering the forces that cause the motion.

In robotics, kinematics focuses on:

- Joint positions
- Joint angles
- Link geometry
- End-effector motion

without analysing:

- Forces
- Torques
- Dynamics

### Definition

> Robot kinematics is the study of the relationship between joint motion and the resulting position and orientation of a robot's end-effector.

---

## Why is Kinematics Important?

Consider the following task:

```text
Move Gripper
to an Object
```

The robot must determine:

```text
Which joints
should move?
```

Likewise:

```text
Move Joint
       ↓
Where will the gripper go?
```

These questions are solved using kinematics.

Without kinematics:

```text
Manipulator Motion
Cannot Be Predicted
```

---

## Kinematics and Manipulators

Consider a simple manipulator.

```text
Base
  │
Joint 1
  │
Link 1
  │
Joint 2
  │
Link 2
  │
Gripper
```

Each joint affects the final position of the gripper.

Changing one joint may:

- Move the gripper
- Rotate the gripper
- Alter the workspace

As a result, all joints contribute to the final pose of the end-effector.

---

## Understanding the End-Effector Pose

The goal of manipulator motion is usually to control the **pose** of the end-effector.

A pose consists of:

### Position

```text
x
y
z
```

---

### Orientation

```text
Roll
Pitch
Yaw
```

---

### Complete Pose

```text
Position
    +
Orientation
```

Example:

```text
x = 0.35 m
y = 0.20 m
z = 0.15 m

Roll  = 0°
Pitch = 0°
Yaw   = 90°
```

The position and orientation together describe the exact configuration of the end-effector.

---

## Understanding Manipulator Motion

Manipulator motion begins with joint movement.

Example:

```text
Joint Rotation
       ↓
Link Movement
       ↓
End-Effector Movement
```

The mechanism can be visualised as:

```text
Joint Angles
      ↓
Manipulator Geometry
      ↓
End-Effector Pose
```

Kinematics describes this relationship mathematically.

---

# 6.4.1 Forward Kinematics

## What is Forward Kinematics?

Forward Kinematics (FK) determines the position and orientation of the end-effector when the joint values are known.

### Definition

> Forward Kinematics calculates the pose of the end-effector from known joint positions or joint angles.

---

## Concept

Known:

```text
Joint Angles
```

Determine:

```text
End-Effector Pose
```

Workflow:

```text
θ1
θ2
θ3
θ4
  ↓
Forward Kinematics
  ↓
(x,y,z)
```

---

## Example

Consider a 4-DOF manipulator.

```text
Joint 1 = 30°
Joint 2 = 45°
Joint 3 = 20°
Joint 4 = 10°
```

Forward kinematics determines:

```text
Gripper Position
```

and

```text
Gripper Orientation
```

resulting from these joint values.

---

## Why is Forward Kinematics Useful?

Forward kinematics allows us to:

✅ Visualize manipulator motion

✅ Verify robot configurations

✅ Determine gripper location

✅ Simulate robot behaviour

✅ Publish TF frames

---

## Forward Kinematics Workflow

```text
Joint Angles
       ↓
Manipulator Model
       ↓
Forward Kinematics
       ↓
End-Effector Pose
```

This calculation occurs continuously during operation.

---

## Relationship with TF2

Recall Chapter 4:

```text
TF Tree
```

For manipulators:

```text
base_link
     ↓
joint_1
     ↓
link_1
     ↓
joint_2
     ↓
gripper
```

Robot State Publisher uses forward kinematics to determine the position of each link and frame.

---

# 6.4.2 Inverse Kinematics

## What is Inverse Kinematics?

Inverse Kinematics (IK) performs the opposite operation.

The desired end-effector pose is known.

The required joint angles must be determined.

### Definition

> Inverse Kinematics calculates the joint values required to achieve a specified end-effector pose.

---

## Concept

Known:

```text
Target Pose
```

Determine:

```text
Joint Angles
```

Workflow:

```text
(x,y,z)
   ↓
Inverse Kinematics
   ↓
θ1 θ2 θ3 θ4
```

---

## Example

Suppose the desired gripper position is:

```text
x = 0.30 m
y = 0.40 m
z = 0.20 m
```

Inverse kinematics determines:

```text
Shoulder Angle
Elbow Angle
Wrist Angle
```

needed to place the gripper at that position.

---

## Why is Inverse Kinematics Important?

Most manipulation tasks specify:

```text
Target Location
```

rather than:

```text
Joint Angles
```

For example:

```text
Pick Cube
```

The robot knows:

```text
Cube Position
```

but not:

```text
Required Joint Angles
```

Inverse kinematics solves this problem.

---

## Inverse Kinematics Workflow

```text
Object Position
       ↓
Inverse Kinematics
       ↓
Joint Angles
       ↓
Robot Motion
```

This is one of the most frequently used calculations in robotic manipulation.

---

## Forward vs Inverse Kinematics

### Forward Kinematics

Known:

```text
Joint Angles
```

Find:

```text
End-Effector Pose
```

---

### Inverse Kinematics

Known:

```text
End-Effector Pose
```

Find:

```text
Joint Angles
```

---

### Comparison

| Forward Kinematics | Inverse Kinematics |
|--------------------|-------------------|
| Joint Angles Known | End-Effector Pose Known |
| Determine Pose | Determine Joint Angles |
| Usually Simple | Often Complex |
| One Solution | Multiple Solutions Possible |

---

# 6.4.3 Kinematic Challenges

Inverse kinematics is often more complicated than forward kinematics.

Several challenges may occur.

---

## Multiple Solutions

The same end-effector position may be reached using different joint configurations.

Example:

```text
Configuration A
```

and

```text
Configuration B
```

Both place the gripper at the same location.

---

### Example

```text
Elbow Up
```

or

```text
Elbow Down
```

Both solutions may be valid.

The motion planner must decide which solution is preferred.

---

## No Solution

Sometimes the desired target lies outside the robot workspace.

Example:

```text
Target Too Far Away
```

Result:

```text
No Valid Joint Angles
```

can be found.

---

## Joint Limits

Real robots cannot rotate indefinitely.

Example:

```text
Shoulder Joint
Range:
-90° to +90°
```

A mathematically valid solution may still be impossible physically.

---

## Singularities

A singularity occurs when the manipulator loses motion capability in one or more directions.

### Example

```text
Robot Arm Fully Extended
```

At this configuration:

```text
Small Movements
Become Difficult
```

or

```text
Control Behaviour Becomes Unstable
```

---

## Why Singularities Matter

Near singularities:

❌ Motion may become unpredictable

❌ Joint velocities may become very large

❌ Control accuracy may decrease

Modern motion planners attempt to avoid singular configurations whenever possible.

---

# 6.4.4 Kinematics in MoveIt 2

MoveIt 2 relies heavily on kinematic calculations.

Workflow:

```text
Target Pose
      ↓
Inverse Kinematics
      ↓
Joint Angles
      ↓
Motion Planning
      ↓
Trajectory
```

During execution:

```text
Joint States
      ↓
Forward Kinematics
      ↓
Current Robot Pose
```

Both FK and IK operate continuously within MoveIt 2.

---

## Example: Pick-and-Place Task

Consider a simple pick-and-place operation.

### Step 1

Object detected.

```text
Object Pose
```

Known.

---

### Step 2

Inverse kinematics computes:

```text
Joint Angles
```

required to reach the object.

---

### Step 3

MoveIt 2 plans a trajectory.

```text
Trajectory
```

generated.

---

### Step 4

Manipulator executes motion.

```text
Pick Object
```

---

### Step 5

Forward kinematics updates the current robot state throughout execution.

---

## Kinematics and Motion Planning

Motion planning depends on kinematics.

```text
Goal Pose
       ↓
Inverse Kinematics
       ↓
Joint Configuration
       ↓
Motion Planner
       ↓
Trajectory
```

Without kinematics:

```text
Motion Planning
Not Possible
```

For this reason, kinematics forms the foundation of robot manipulation.

---

## Relationship with Upcoming Sections

Now that we understand:

- Manipulators
- Degrees of Freedom
- Forward Kinematics
- Inverse Kinematics

we can begin studying:

```text
MoveIt 2
```

which uses these concepts to perform:

- Motion planning
- Collision checking
- Trajectory generation
- Pick-and-place operations

The next section introduces:

```text
6.5 Introduction to MoveIt 2
```

the primary manipulation framework in ROS 2.

---

## Key Takeaways

✅ Kinematics describes the relationship between joint motion and end-effector motion.

✅ Forward Kinematics calculates the pose of the end-effector from known joint values.

✅ Inverse Kinematics calculates the joint values needed to reach a target pose.

✅ End-effector pose consists of position and orientation.

✅ Inverse kinematics is generally more complex than forward kinematics.

✅ Manipulators may have multiple valid solutions for the same target pose.

✅ Singularities and joint limits are important practical constraints.

✅ MoveIt 2 relies on both forward and inverse kinematics for manipulation tasks.

---

## Reflection Questions

1. What is robot kinematics?
2. What information is required for Forward Kinematics?
3. What information is required for Inverse Kinematics?
4. Why is inverse kinematics generally more difficult than forward kinematics?
5. What is a robot pose?
6. What is meant by multiple inverse kinematic solutions?
7. What is a singularity?
8. Why are kinematics essential for MoveIt 2 and robot manipulation?

---

# 6.5 Introduction to MoveIt 2

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of MoveIt 2 in ROS 2.
2. Describe the architecture of MoveIt 2.
3. Understand how MoveIt 2 supports robot manipulation.
4. Explain the relationship between kinematics, planning, and trajectory execution.
5. Compare Nav2 and MoveIt 2.
6. Understand the role of MoveIt 2 in pick-and-place applications.

---

## Introduction

In the previous sections, we learned about:

- Manipulator fundamentals
- Degrees of Freedom (DOF)
- Forward Kinematics
- Inverse Kinematics

These concepts allow us to understand how robotic manipulators move.

However, an important question remains:

```text
How can we automatically move
a robotic arm to a desired target?
```

For example:

```text
Pick Object
```

or

```text
Move Gripper
to Target Position
```

Calculating joint angles manually for every movement is impractical.

Instead, ROS 2 provides a powerful manipulation framework known as:

```text
MoveIt 2
```

MoveIt 2 automates:

- Motion planning
- Inverse kinematics
- Collision checking
- Trajectory generation
- Manipulator control

making robot manipulation significantly easier.

---

## What is MoveIt 2?

MoveIt 2 is the official manipulation framework for ROS 2.

It provides a collection of software tools that enable:

- Motion planning
- Kinematic calculations
- Collision avoidance
- Trajectory execution
- Manipulation tasks

### Definition

> MoveIt 2 is a motion planning framework for ROS 2 that enables robotic manipulators to plan and execute safe, collision-free movements.

---

## Why Do We Need MoveIt 2?

Consider the following task:

```text
Move Gripper
to Object
```

To perform this task, the robot must determine:

```text
Which joints should move?
```

```text
How should the arm move?
```

```text
Will the arm collide
with an obstacle?
```

```text
How can the motion
be executed smoothly?
```

MoveIt 2 performs these calculations automatically.

Without MoveIt 2:

```text
User
 ↓
Manual Joint Calculation
 ↓
Manual Motion Planning
```

With MoveIt 2:

```text
Target Pose
     ↓
MoveIt 2
     ↓
Motion Plan
     ↓
Robot Motion
```

---

## What Can MoveIt 2 Do?

MoveIt 2 provides several important capabilities.

### Motion Planning

Generate collision-free paths.

```text
Start Pose
      ↓
Planner
      ↓
Goal Pose
```

---

### Inverse Kinematics

Determine joint angles required for a target pose.

```text
Target Pose
      ↓
Inverse Kinematics
      ↓
Joint Angles
```

---

### Forward Kinematics

Determine the end-effector pose from current joint states.

```text
Joint Angles
      ↓
Forward Kinematics
      ↓
Current Pose
```

---

### Collision Checking

Detect potential collisions.

```text
Robot Arm
      ↓
Obstacle
      ↓
Collision Detection
```

---

### Trajectory Generation

Generate smooth robot motion.

```text
Start Position
       ↓
Trajectory
       ↓
Goal Position
```

---

### Pick-and-Place

Perform object manipulation tasks.

```text
Pick Object
      ↓
Move Object
      ↓
Place Object
```

---

## Where Does MoveIt 2 Fit in ROS 2?

MoveIt 2 sits between:

```text
User Commands
```

and

```text
Manipulator Hardware
```

The architecture can be simplified as:

```text
User Goal
     ↓
MoveIt 2
     ↓
Motion Plan
     ↓
Controller
     ↓
Robot Arm
```

MoveIt 2 acts as the intelligence layer for manipulation.

---

## MoveIt 2 Architecture

The MoveIt 2 architecture consists of several major components.

```text
Target Pose
      ↓
Move Group
      ↓
Kinematics
      ↓
Planner
      ↓
Trajectory
      ↓
Controller
      ↓
Robot Motion
```

Each component performs a specific function.

---

## Move Group

### What is Move Group?

Move Group is the primary interface used by MoveIt 2.

It coordinates:

- Kinematics
- Planning
- Collision checking
- Execution

Workflow:

```text
User Request
      ↓
Move Group
      ↓
Motion Plan
```

Move Group can be viewed as the central coordinator of MoveIt 2.

---

## Kinematics Components

MoveIt 2 uses both:

### Forward Kinematics

```text
Joint Angles
      ↓
Pose
```

and

### Inverse Kinematics

```text
Pose
 ↓
Joint Angles
```

These calculations allow the manipulator to move accurately.

---

## Motion Planner

The motion planner determines how the robot should move.

Input:

```text
Current Pose
```

and

```text
Target Pose
```

Output:

```text
Safe Trajectory
```

---

### Motion Planning Workflow

```text
Current Pose
      ↓
Planner
      ↓
Goal Pose
      ↓
Trajectory
```

The generated trajectory avoids collisions and respects joint limits.

---

## Planning Scene

MoveIt 2 maintains a virtual representation of the environment called the Planning Scene.

The Planning Scene contains:

- Robot model
- Obstacles
- Collision objects
- Environment information

Example:

```text
Robot
  +
Obstacle
  +
Table
      ↓
Planning Scene
```

This information supports safe motion planning.

---

## Controllers

After planning, MoveIt 2 must execute the trajectory.

Execution is performed through ROS 2 controllers.

Workflow:

```text
MoveIt 2
     ↓
Trajectory
     ↓
Joint Trajectory Controller
     ↓
Manipulator Motion
```

Controllers were introduced previously in Chapter 4.

---

## MoveIt 2 and ros2_control

MoveIt 2 does not move joints directly.

Instead:

```text
MoveIt 2
     ↓
Trajectory
     ↓
ros2_control
     ↓
Joint Controller
     ↓
Robot Arm
```

This architecture is similar to:

```text
Nav2
 ↓
cmd_vel
 ↓
Diff Drive Controller
 ↓
Robot Motion
```

used for mobile robots.

---

## Understanding Motion Planning

Motion planning is one of the most important features of MoveIt 2.

Suppose the manipulator is at:

```text
Position A
```

and must move to:

```text
Position B
```

MoveIt 2 determines:

- Which joints move
- How fast they move
- Which route is safe

The result is a trajectory.

---

## What is a Trajectory?

A trajectory is a time-ordered sequence of robot states.

Example:

```text
Start Pose
     ↓
Intermediate Pose
     ↓
Intermediate Pose
     ↓
Goal Pose
```

Trajectory generation ensures smooth motion.

---

## Example: Reaching an Object

Suppose an object is located on a table.

### Step 1

Determine object pose.

```text
Object Position
```

Known.

---

### Step 2

Use inverse kinematics.

```text
Target Pose
      ↓
Joint Angles
```

computed.

---

### Step 3

Motion planner generates trajectory.

```text
Trajectory
```

created.

---

### Step 4

Collision checking performed.

```text
Safe?
```

If yes:

```text
Execute Motion
```

---

### Step 5

Robot reaches object.

---

## MoveIt 2 in RViz

MoveIt 2 integrates closely with RViz.

Students can:

- Visualize the manipulator
- Set target poses
- Generate plans
- Execute trajectories
- Add obstacles

Typical workflow:

```text
RViz
 ↓
Target Pose
 ↓
Plan
 ↓
Execute
```

---

## Nav2 vs MoveIt 2

Students often notice many similarities between MoveIt 2 and Nav2.

### Nav2

Purpose:

```text
Move Robot
Through Environment
```

Question:

```text
How do I reach the destination?
```

---

### MoveIt 2

Purpose:

```text
Move Robot Arm
to Target Pose
```

Question:

```text
How do I reach the object?
```

---

### Comparison

| Nav2 | MoveIt 2 |
|--------|--------|
| Navigation Framework | Manipulation Framework |
| Mobile Robot | Manipulator |
| Path Planning | Motion Planning |
| Goal Location | End-Effector Pose |
| Obstacle Avoidance | Collision Checking |
| Controller Server | Joint Trajectory Controller |

---

## Typical MoveIt 2 Workflow

A complete MoveIt 2 workflow can be summarized as:

```text
Target Pose
      ↓
Inverse Kinematics
      ↓
Motion Planning
      ↓
Collision Checking
      ↓
Trajectory Generation
      ↓
Controller Execution
      ↓
Manipulator Motion
```

This forms the basis of all robot manipulation tasks.

---

## Applications of MoveIt 2

MoveIt 2 is widely used in:

### Industrial Robotics

```text
Assembly
Welding
Packaging
```

---

### Warehouse Automation

```text
Pick Product
      ↓
Place Product
```

---

### Healthcare Robotics

```text
Assistive Manipulation
```

---

### Research Robotics

```text
Autonomous Manipulation
```

---

### Educational Robotics

```text
Robot Arm Training
```

MoveIt 2 provides a common framework across these applications.

---

## Relationship with Upcoming Sections

The remaining sections of this chapter explore the major components of MoveIt 2 in greater detail.

```text
MoveIt 2
     ↓
Planning Scene
     ↓
Motion Planning
     ↓
Collision Checking
     ↓
Trajectory Execution
     ↓
Pick-and-Place
```

Understanding MoveIt 2 architecture provides the foundation for all subsequent manipulation tasks.

---

## Key Takeaways

✅ MoveIt 2 is the official manipulation framework for ROS 2.

✅ MoveIt 2 provides motion planning, kinematics, collision checking, and trajectory execution.

✅ Move Group acts as the central coordinator of MoveIt 2.

✅ MoveIt 2 relies on forward and inverse kinematics.

✅ Motion planning generates safe trajectories.

✅ Planning Scenes represent the robot and its environment.

✅ ros2_control executes trajectories generated by MoveIt 2.

✅ MoveIt 2 plays a central role in robotic manipulation and pick-and-place applications.

---

## Reflection Questions

1. What is MoveIt 2?
2. Why is MoveIt 2 needed for robotic manipulation?
3. What is the role of Move Group?
4. How does MoveIt 2 use inverse kinematics?
5. What is a trajectory?
6. Why is collision checking important?
7. How does MoveIt 2 interact with ros2_control?
8. What similarities exist between Nav2 and MoveIt 2?

---

# 6.6 Planning Scene

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of a Planning Scene in MoveIt 2.
2. Describe the components contained within a Planning Scene.
3. Understand how MoveIt 2 represents the robot and its environment.
4. Explain the importance of collision objects.
5. Describe how robot state monitoring supports motion planning.
6. Understand the relationship between Planning Scenes and collision checking.

---

## Introduction

In the previous section, we introduced MoveIt 2 and learned how it performs:

- Kinematic calculations
- Motion planning
- Trajectory generation
- Manipulation tasks

However, before MoveIt 2 can safely plan robot motion, it must answer an important question:

```text
What exists in the robot's environment?
```

For example:

```text
Robot Arm
      ↓
Move to Object
```

How does the robot know whether:

- A table is nearby?
- An obstacle is blocking the path?
- Another part of the robot will be hit?

To answer these questions, MoveIt 2 maintains a virtual representation of the robot and its surroundings known as the **Planning Scene**.

---

## What is a Planning Scene?

A Planning Scene is a virtual model of the robot and its environment used by MoveIt 2 during motion planning.

It contains information about:

- The robot model
- Joint states
- Obstacles
- Collision objects
- Environment geometry

### Definition

> A Planning Scene is a virtual representation of the robot and its surroundings used for motion planning and collision checking.

---

## Why is a Planning Scene Necessary?

Consider the following situation.

```text
Robot Arm
      ↓
Move to Target Pose
```

Without environmental awareness:

```text
Robot Arm
      ↓
Table Collision
```

could occur.

MoveIt 2 therefore requires knowledge of:

```text
Robot
   +
Environment
   +
Obstacles
```

before planning motion.

This information is stored in the Planning Scene.

---

## Concept of a Planning Scene

A Planning Scene can be visualized as:

```text
Planning Scene

├── Robot Model
├── Joint States
├── Environment
├── Obstacles
├── Collision Objects
└── Allowed Collisions
```

Every motion planned by MoveIt 2 uses this information.

---

## Planning Scene Workflow

The Planning Scene continuously collects information.

```text
Robot Model
       +
Joint States
       +
Environment Objects
            ↓
      Planning Scene
            ↓
      Motion Planning
```

The planner uses the Planning Scene when generating trajectories.

---

# 6.6.1 Robot Model Representation

## Robot Description

The robot model originates from the URDF developed earlier.

Example:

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
gripper
```

MoveIt 2 loads this model as part of the Planning Scene.

---

## Why is the Robot Model Important?

The robot model provides:

- Link geometry
- Joint information
- Joint limits
- Collision geometry
- Kinematic structure

Without the robot model:

```text
No Motion Planning
```

is possible.

---

## Robot Geometry

MoveIt 2 uses robot geometry for collision detection.

Example:

```text
Link Shapes
      ↓
Collision Model
      ↓
Collision Checking
```

This geometry often comes from the robot's URDF files.

---

# 6.6.2 Environment Representation

## Understanding the Environment

A manipulator rarely operates in empty space.

Typical environments include:

- Tables
- Shelves
- Walls
- Containers
- Workstations

MoveIt 2 must be aware of these objects.

---

## Environment Model

The Planning Scene maintains a representation of the surrounding workspace.

Example:

```text
Robot Arm
      +
Table
      +
Object
      ↓
Planning Scene
```

This information helps prevent unsafe motion.

---

## Example Workspace

```text
Table
  │
Cube
  │
Robot Arm
```

The manipulator must plan around both the table and the cube.

---

## Why Environment Awareness Matters

Without environment representation:

```text
Robot
      ↓
Obstacle
      ↓
Collision
```

might occur.

With a Planning Scene:

```text
Robot
      ↓
Obstacle Detected
      ↓
Alternative Path
```

can be generated.

---

# 6.6.3 Collision Objects

## What is a Collision Object?

A collision object is any object that the robot should avoid during motion planning.

Examples include:

- Tables
- Boxes
- Shelves
- Workpieces
- Fixtures

---

## Collision Object Example

```text
Robot Arm
      ↓
Table
```

The table is represented in the Planning Scene as a collision object.

MoveIt 2 then avoids planning motions through the table.

---

## Adding Collision Objects

MoveIt 2 allows collision objects to be inserted into the Planning Scene.

Example:

```text
Add Object
      ↓
Planning Scene Updated
      ↓
Future Plans Avoid Object
```

The environment representation becomes more realistic.

---

## Example: Box Obstacle

```text
Robot Arm
      ↓
Motion Target

    □
  Box Obstacle
```

Without collision checking:

```text
Trajectory
     ↓
Collision
```

With collision checking:

```text
Trajectory
     ↓
Avoid Box
```

---

## Types of Collision Objects

### Static Objects

Do not move.

Examples:

- Walls
- Tables
- Shelves

---

### Dynamic Objects

May change position.

Examples:

- Moving containers
- Human workers
- Mobile robots

Advanced systems update these objects continuously.

---

# 6.6.4 Allowed Collision Matrix

## What is the Allowed Collision Matrix?

Not all collisions are undesirable.

Some robot links may naturally remain in contact.

MoveIt 2 uses an Allowed Collision Matrix (ACM) to define:

```text
Allowed
```

and

```text
Not Allowed
```

collisions.

---

## Example

```text
Adjacent Links
```

may be permitted to remain close together.

However:

```text
Gripper
      ↓
Table
```

is generally not permitted.

---

## Purpose of the ACM

The ACM reduces unnecessary collision checks and improves planning efficiency.

---

# 6.6.5 Robot State Monitoring

## What is Robot State Monitoring?

MoveIt 2 continuously monitors the current state of the robot.

This includes:

- Joint positions
- Joint velocities
- End-effector pose

---

## Why is State Monitoring Necessary?

The planner must know:

```text
Where is the robot now?
```

before determining:

```text
Where should it go?
```

---

## State Monitoring Workflow

```text
Joint States
      ↓
Robot State Monitor
      ↓
Current Robot Configuration
```

This information is continuously updated.

---

## Joint State Information

MoveIt 2 receives joint information from:

```text
joint_states
```

published by:

```text
Joint State Broadcaster
```

introduced earlier through `ros2_control`.

---

## Example

```text
Joint 1 = 30°
Joint 2 = 45°
Joint 3 = 10°
Joint 4 = 20°
```

MoveIt 2 uses these values to determine:

```text
Current Robot Pose
```

through Forward Kinematics.

---

# 6.6.6 Planning Scene and Motion Planning

The Planning Scene forms the foundation of motion planning.

Workflow:

```text
Current State
       +
Environment
       +
Target Pose
            ↓
      Planning Scene
            ↓
      Motion Planner
            ↓
       Trajectory
```

Every generated trajectory is validated against the Planning Scene.

---

## What Happens During Planning?

Suppose a target pose is received.

```text
Target Pose
```

MoveIt 2 then:

### Step 1

Checks robot state.

```text
Current Configuration
```

---

### Step 2

Checks environment.

```text
Collision Objects
```

---

### Step 3

Generates candidate paths.

```text
Possible Trajectories
```

---

### Step 4

Rejects collisions.

```text
Unsafe Plans Removed
```

---

### Step 5

Returns a valid trajectory.

```text
Collision-Free Motion
```

---

# 6.6.7 Planning Scene in RViz

MoveIt 2 visualizes the Planning Scene in RViz.

Students can observe:

- Robot model
- Obstacles
- Planning paths
- Target poses

Example:

```text
RViz
 ↓
Robot Model
 ↓
Obstacle
 ↓
Planned Trajectory
```

This makes the planning process easier to understand.

---

## Example: Pick-and-Place Scene

Consider a simple pick-and-place operation.

```text
Robot Arm
     ↓
Cube
     ↓
Table
```

The Planning Scene contains:

### Robot

```text
Manipulator
```

### Object

```text
Cube
```

### Environment

```text
Table
```

Motion planning uses all three elements.

---

## Relationship with Collision Checking

The Planning Scene provides the information required for:

```text
Collision Checking
```

Workflow:

```text
Planning Scene
      ↓
Collision Checker
      ↓
Safe Trajectory
```

Without a Planning Scene:

```text
No Reliable Collision Detection
```

would be possible.

---

## Planning Scene and Pick-and-Place Operations

A pick-and-place task requires awareness of:

- Robot geometry
- Object location
- Table surface
- Target location

Workflow:

```text
Robot
     +
Object
     +
Environment
          ↓
Planning Scene
          ↓
Motion Planning
          ↓
Pick-and-Place
```

This is why the Planning Scene is one of the most important components in MoveIt 2.

---

## Real-World Applications

### Manufacturing

```text
Robot
 +
Workbench
 +
Machinery
```

---

### Warehouse Picking

```text
Robot
 +
Shelf
 +
Product
```

---

### Service Robotics

```text
Robot
 +
Furniture
 +
People
```

---

### Collaborative Robots

```text
Robot
 +
Human Operator
```

All these applications rely on environment awareness through a Planning Scene.

---

## Relationship with Upcoming Sections

Now that we understand how MoveIt 2 represents:

- The robot
- The environment
- Collision objects

we can begin studying:

```text
Motion Planning
```

which uses the Planning Scene to generate safe trajectories.

The next section introduces:

```text
6.7 Motion Planning
```

where we learn how MoveIt 2 determines collision-free motion paths between robot configurations.

---

## Key Takeaways

✅ A Planning Scene is a virtual representation of the robot and its environment.

✅ The Planning Scene contains robot models, joint states, and collision objects.

✅ Environment representation is essential for safe motion planning.

✅ Collision objects help the planner avoid obstacles.

✅ Robot state monitoring continuously updates the robot configuration.

✅ Every MoveIt 2 trajectory is validated against the Planning Scene.

✅ The Planning Scene forms the foundation for collision checking and motion planning.

✅ Pick-and-place operations rely heavily on accurate Planning Scene information.

---

## Reflection Questions

1. What is a Planning Scene?
2. Why does MoveIt 2 require a Planning Scene?
3. What information is stored in a Planning Scene?
4. What is a collision object?
5. Why is robot state monitoring important?
6. How does the Planning Scene support motion planning?
7. What role does the Allowed Collision Matrix play?
8. Why is the Planning Scene essential for pick-and-place operations?

---

# 6.7 Motion Planning

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of motion planning in robotic manipulation.
2. Differentiate between motion planning and trajectory execution.
3. Describe how MoveIt 2 generates robot motions.
4. Explain the concepts of joint-space and Cartesian planning.
5. Understand the role of planning algorithms in MoveIt 2.
6. Describe the complete motion planning pipeline used in robot manipulators.

---

## Introduction

In the previous section, we learned that MoveIt 2 maintains a **Planning Scene** containing:

- The robot model
- Joint states
- Collision objects
- Environment information

Once the robot understands its environment, the next challenge is:

```text
How can the robot move
from its current position
to a target position?
```

Simply knowing the target is not enough.

The robot must determine:

- Which joints should move
- How those joints should move
- Whether collisions may occur
- How to reach the goal safely

These tasks are performed through **motion planning**.

---

## What is Motion Planning?

Motion planning is the process of generating a collision-free path that moves a robot from its current configuration to a desired goal configuration.

### Definition

> Motion planning is the process of determining a safe and feasible sequence of robot motions that moves a robot from its current state to a desired target state.

---

## Why is Motion Planning Important?

Consider the following scenario.

```text
Robot Arm
      ↓
Target Object
```

Without motion planning:

```text
Robot Moves Directly
       ↓
Obstacle Collision
```

may occur.

With motion planning:

```text
Robot
   ↓
Find Safe Path
   ↓
Reach Target
```

The robot can complete its task efficiently and safely.

---

## Motion Planning versus Navigation Planning

Students often notice similarities between MoveIt 2 and Nav2.

### Navigation

```text
Current Location
        ↓
Path Planner
        ↓
Destination
```

---

### Manipulation

```text
Current Arm Position
          ↓
Motion Planner
          ↓
Target Pose
```

Both systems perform planning, but in different spaces.

| Navigation | Manipulation |
|------------|-------------|
| Path Planning | Motion Planning |
| Mobile Robot | Robot Arm |
| Environment Map | Planning Scene |
| Route | Trajectory |
| Destination | Target Pose |

---

## Motion Planning Pipeline

The complete MoveIt 2 planning workflow is:

```text
Target Pose
      ↓
Inverse Kinematics
      ↓
Possible Joint Configuration
      ↓
Collision Checking
      ↓
Motion Planning
      ↓
Trajectory Generation
      ↓
Execution
```

This pipeline is repeated whenever a new target is assigned.

---

## Current State and Goal State

Motion planning requires two configurations.

### Current State

The robot's current configuration.

Example:

```text
Joint 1 = 10°
Joint 2 = 30°
Joint 3 = 15°
Joint 4 = 20°
```

---

### Goal State

Desired robot configuration.

Example:

```text
Joint 1 = 45°
Joint 2 = 60°
Joint 3 = 10°
Joint 4 = 30°
```

---

### Goal

```text
Move From
Current State

        To

Goal State
```

Motion planning determines how this movement should occur.

---

# 6.7.1 Joint-Space Planning

## What is Joint-Space Planning?

Joint-space planning calculates motion using robot joint values.

Instead of thinking about the gripper position, the planner focuses on:

```text
Joint Angles
```

---

## Concept

```text
Joint Configuration A
          ↓
Motion Planner
          ↓
Joint Configuration B
```

The planner generates a safe sequence of joint movements.

---

## Example

Starting configuration:

```text
Joint 1 = 10°
Joint 2 = 20°
```

Goal configuration:

```text
Joint 1 = 60°
Joint 2 = 45°
```

The planner computes intermediate configurations.

```text
10° → 20° → 35° → 50° → 60°
```

---

## Advantages of Joint-Space Planning

✅ Fast computation

✅ Efficient planning

✅ Suitable for most tasks

✅ Widely used in industry

---

## Limitations

❌ End-effector path may not be predictable

❌ Object manipulation may appear less intuitive

---

# 6.7.2 Cartesian Planning

## What is Cartesian Planning?

Cartesian planning focuses on the movement of the end-effector in Cartesian space.

Instead of planning using joint angles, planning occurs directly in:

```text
X
Y
Z
```

coordinates.

---

## Concept

```text
Start Pose
      ↓
Straight-Line Motion
      ↓
Goal Pose
```

The gripper follows a predictable path.

---

## Example

Suppose a robot wants to pick up an object.

```text
Approach Object
       ↓
Lower Gripper
       ↓
Grasp Object
```

A Cartesian path provides smooth, predictable motion.

---

## Advantages of Cartesian Planning

✅ Predictable end-effector motion

✅ Ideal for pick-and-place

✅ Easier task visualisation

✅ Useful for precision tasks

---

## Limitations

❌ Higher computational cost

❌ May be difficult near joint limits

❌ Not suitable for all motions

---

## Joint-Space vs Cartesian Planning

| Joint-Space Planning | Cartesian Planning |
|---------------------|-------------------|
| Plans using joint angles | Plans using end-effector position |
| Generally faster | Often more precise |
| Flexible motion | Predictable motion |
| Commonly used | Useful for manipulation tasks |

Both planning methods are important in MoveIt 2.

---

# 6.7.3 Trajectory Generation

## What is a Trajectory?

A trajectory is a sequence of robot states over time.

A trajectory specifies:

- Where the robot should move
- When the robot should move
- How fast the robot should move

---

## Example

```text
Start Pose
     ↓
Waypoint 1
     ↓
Waypoint 2
     ↓
Waypoint 3
     ↓
Goal Pose
```

The trajectory connects all intermediate positions.

---

## Why Not Jump Directly to the Goal?

Consider:

```text
Position A
     ↓
Position B
```

An instantaneous movement is impossible.

Instead:

```text
Position A
     ↓
Intermediate Steps
     ↓
Position B
```

are generated.

---

## Smooth Motion

Trajectory generation ensures:

✅ Smooth movement

✅ Stable operation

✅ Reduced mechanical stress

✅ Better accuracy

---

# 6.7.4 Motion Planning Algorithms

## What is a Planning Algorithm?

A planning algorithm is a mathematical method used to search for a valid path between two robot configurations.

---

## Planner Requirements

A good planner should:

✅ Find valid solutions

✅ Avoid collisions

✅ Respect joint limits

✅ Operate efficiently

✅ Generate smooth motions

---

## Open Motion Planning Library (OMPL)

MoveIt 2 commonly uses:

```text
OMPL
```

(Open Motion Planning Library)

OMPL provides several planning algorithms used by MoveIt 2.

---

## Rapidly-Exploring Random Tree (RRT)

One of the most popular planning algorithms.

Conceptually:

```text
Start
  ↓
Explore Random Paths
  ↓
Find Goal
```

---

### Advantages

✅ Fast

✅ Effective in complex spaces

✅ Widely used

---

## Probabilistic Roadmap (PRM)

PRM creates a network of possible paths.

```text
Create Roadmap
       ↓
Search Roadmap
       ↓
Find Solution
```

Applications:

- Repeated motion planning
- Structured environments

---

## Which Algorithm is Best?

There is no universal answer.

Selection depends on:

- Robot type
- Environment complexity
- Required accuracy
- Computational resources

MoveIt 2 allows users to choose different planning algorithms based on application requirements.

---

# 6.7.5 Motion Planning Example

Consider a pick-and-place task.

### Initial State

```text
Object Located on Table
```

---

### Step 1

User specifies target pose.

```text
Gripper Above Object
```

---

### Step 2

Inverse kinematics determines:

```text
Joint Configuration
```

---

### Step 3

Planning Scene checks:

```text
Table
Object
Robot
```

---

### Step 4

Motion planner generates:

```text
Collision-Free Path
```

---

### Step 5

Trajectory generated.

```text
Start
 ↓
Intermediate Positions
 ↓
Goal
```

---

### Step 6

Trajectory executed.

```text
Manipulator Motion
```

Object successfully reached.

---

# 6.7.6 Motion Planning in RViz

MoveIt 2 integrates closely with RViz.

Students can:

- Visualise robot motion
- Set target poses
- Plan trajectories
- Execute motions
- Observe collision checking

Workflow:

```text
RViz Goal
     ↓
Plan
     ↓
Visualise Path
     ↓
Execute
```

This allows students to understand the planning process interactively.

---

## Motion Planning Challenges

### Joint Limits

Every manipulator has physical limits.

Example:

```text
Shoulder Joint

-90° to +90°
```

Motion planners must respect these limits.

---

### Workspace Limitations

Target pose may be:

```text
Outside Workspace
```

Result:

```text
Planning Failure
```

---

### Obstacles

A valid path may not exist.

Example:

```text
Goal Behind Obstacle
```

Planner must search for alternatives.

---

### Singularities

Certain arm configurations may reduce motion capability.

Motion planners attempt to avoid these situations whenever possible.

---

## Applications of Motion Planning

Motion planning is used in:

### Manufacturing

```text
Welding
Assembly
Packaging
```

---

### Warehousing

```text
Pick Product
Move Product
Place Product
```

---

### Agriculture

```text
Fruit Harvesting
```

---

### Healthcare Robotics

```text
Precision Manipulation
```

---

### Research Robotics

```text
Autonomous Manipulation
```

Motion planning is a fundamental capability of modern robot manipulators.

---

## Relationship with Upcoming Sections

Motion planning determines:

```text
How the robot should move
```

However, motion plans must also be verified for safety.

The next section introduces:

```text
6.8 Collision Checking
```

which explains how MoveIt 2 prevents the robot from colliding with:

- Itself
- Obstacles
- Objects in the environment

during trajectory execution.

---

## Key Takeaways

✅ Motion planning determines how a manipulator moves from one state to another.

✅ MoveIt 2 uses motion planning to generate safe trajectories.

✅ Joint-space planning operates using robot joint values.

✅ Cartesian planning operates using end-effector positions.

✅ Trajectories define robot motion over time.

✅ OMPL provides planning algorithms used by MoveIt 2.

✅ Motion planners must consider obstacles, joint limits, and workspace constraints.

✅ Motion planning forms the foundation of robotic manipulation.

---

## Reflection Questions

1. What is motion planning?
2. Why is motion planning important for robotic manipulators?
3. What is the difference between joint-space planning and Cartesian planning?
4. What is a trajectory?
5. Why are intermediate points required in robot motion?
6. What is OMPL?
7. Why must motion planners consider joint limits?
8. How does motion planning support pick-and-place operations?

---

# 6.8 Collision Checking

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the importance of collision checking in robot manipulation.
2. Differentiate between self-collision and environment collision.
3. Describe how MoveIt 2 detects potential collisions.
4. Understand the relationship between collision checking and the Planning Scene.
5. Explain how collision checking improves robot safety.
6. Understand how MoveIt 2 generates collision-free trajectories.

---

## Introduction

In the previous section, we learned how MoveIt 2 generates motion plans that move a robot from its current configuration to a desired target configuration.

However, planning a path is not enough.

The robot must also ensure that it can reach the target safely.

Consider the following example:

```text
Robot Arm
      ↓
Target Object
```

A valid motion plan may exist, but:

```text
Robot Arm
      ↓
Hits Table
```

or

```text
Robot Arm
      ↓
Collides with Itself
```

during execution.

Such motions are unsafe and must be prevented.

To solve this problem, MoveIt 2 performs **collision checking** before executing a trajectory.

---

## What is Collision Checking?

Collision checking is the process of determining whether a planned robot motion will result in contact between the robot and an object.

### Definition

> Collision checking is the process of detecting potential collisions between a robot, its environment, and itself during motion planning and execution.

---

## Why is Collision Checking Important?

Robotic systems often operate in environments containing:

- Tables
- Machines
- Shelves
- Walls
- Products
- Humans

Without collision checking:

```text
Motion Planning
      ↓
Robot Collision
      ↓
Robot Damage
```

may occur.

Collision checking helps ensure:

✅ Safe operation

✅ Equipment protection

✅ Reliable motion planning

✅ Human safety

---

## Types of Robot Collisions

Manipulator collisions can generally be classified into:

```text
Self-Collision

and

Environment Collision
```

Both must be considered during motion planning.

---

# 6.8.1 Self-Collision

## What is Self-Collision?

A self-collision occurs when one part of a robot collides with another part of the same robot.

Example:

```text
Forearm
   ↓
Hits Upper Arm
```

or

```text
Gripper
   ↓
Hits Robot Base
```

---

## Self-Collision Example

Consider a manipulator attempting to reach behind itself.

```text
Robot Arm
    ↺
     ↺
      ↺
```

The motion may cause links to intersect.

```text
Link
 ↓
Link
```

Collision detected.

---

## Why Self-Collision Matters

Self-collision can lead to:

- Mechanical damage
- Motor overload
- Controller faults
- Failed manipulation tasks

MoveIt 2 therefore prevents self-colliding motions from being executed.

---

## Self-Collision Detection

MoveIt 2 continuously evaluates:

```text
Link Positions
       ↓
Collision Geometry
       ↓
Self-Collision Check
```

Unsafe configurations are rejected automatically.

---

## Example

Safe configuration:

```text
Robot Arm

\

 \
  \
```

Unsafe configuration:

```text
Robot Arm

 \__
    \
```

where links intersect one another.

---

# 6.8.2 Environment Collision

## What is an Environment Collision?

An environment collision occurs when the robot collides with an object in its surroundings.

Examples:

- Table
- Wall
- Workstation
- Shelf
- Container

---

## Example

```text
Robot Arm
      ↓
Table
```

If the arm passes through the table:

```text
Collision
```

occurs.

---

## Environment Awareness

MoveIt 2 obtains environmental information from the:

```text
Planning Scene
```

which contains:

- Robot model
- Collision objects
- Work environment

---

## Environment Collision Workflow

```text
Planning Scene
       ↓
Obstacle Information
       ↓
Collision Checker
       ↓
Safe Motion
```

Every planned path is tested before execution.

---

## Real-World Example

Suppose a robot is tasked with picking an object.

```text
Table
  │
Object
```

The robot must:

✅ Reach the object

❌ Avoid touching the table

Collision checking ensures the generated path respects these constraints.

---

# 6.8.3 Collision Geometry

## What is Collision Geometry?

Collision geometry is a simplified representation of a robot used for collision detection.

Unlike detailed visual models, collision models are designed for efficient computation.

---

## Visual Geometry vs Collision Geometry

### Visual Geometry

Used for:

```text
Display
Visualization
```

Often detailed.

---

### Collision Geometry

Used for:

```text
Collision Detection
```

Usually simplified.

---

### Example

Visual model:

```text
Complex CAD Model
```

Collision model:

```text
Box
Cylinder
Sphere
```

---

## Why Use Simplified Geometry?

Benefits:

✅ Faster computation

✅ Efficient planning

✅ Reduced processing requirements

✅ Real-time operation

---

# 6.8.4 Collision Checking During Motion Planning

Collision checking occurs continuously during planning.

The process is:

```text
Target Pose
      ↓
Motion Planner
      ↓
Candidate Trajectory
      ↓
Collision Check
      ↓
Safe Trajectory
```

Unsafe trajectories are rejected.

---

## Example Workflow

### Step 1

Target pose specified.

```text
Move Above Object
```

---

### Step 2

Planner generates possible path.

```text
Candidate Trajectory
```

---

### Step 3

Collision check performed.

```text
Collision?
```

---

### Step 4

If collision exists:

```text
Reject Trajectory
```

---

### Step 5

Generate new path.

```text
Collision-Free Path
```

---

### Step 6

Execute motion.

```text
Robot Moves Safely
```

---

# 6.8.5 Allowed Collision Matrix (ACM)

## What is the Allowed Collision Matrix?

Not all collisions need to be treated as errors.

Some robot links naturally remain close together.

MoveIt 2 uses an:

```text
Allowed Collision Matrix
```

to define acceptable contacts.

---

## Purpose

The ACM specifies:

```text
Allowed Collisions
```

and

```text
Forbidden Collisions
```

for specific robot links.

---

## Example

Acceptable:

```text
Adjacent Links
```

which are designed to remain near one another.

Not acceptable:

```text
Gripper
   ↓
Table
```

---

## Benefits

✅ Reduces unnecessary collision calculations

✅ Improves planning speed

✅ Prevents false collision reports

---

# 6.8.6 Collision Checking and Pick-and-Place Operations

Collision checking becomes particularly important during object manipulation.

Consider the following workflow.

```text
Approach Object
        ↓
Grasp Object
        ↓
Lift Object
        ↓
Move Object
        ↓
Place Object
```

Each stage requires collision-free motion.

---

## Approach Phase

The manipulator approaches the object.

Collision checking ensures:

```text
Avoid Table
Avoid Shelf
Avoid Fixtures
```

---

## Grasp Phase

The gripper moves close to the object.

Collision checking ensures:

```text
Correct Position
Without Collision
```

---

## Transport Phase

The robot carries the object.

Collision checking ensures:

```text
Object
     +
Manipulator
```

remain clear of obstacles.

---

## Placement Phase

The object must be deposited safely.

Collision checking prevents:

```text
Dropped Object
```

or

```text
Obstacle Contact
```

during placement.

---

# 6.8.7 Collision Checking in RViz

MoveIt 2 provides visual feedback within RViz.

Students can observe:

- Current robot configuration
- Planning Scene
- Obstacles
- Collision objects
- Planned trajectories

---

## Example

```text
Robot
  +
Table
  +
Target Pose
```

When planning:

```text
Valid Motion
```

appears feasible.

If a collision exists:

```text
Warning
```

is typically displayed and trajectory generation may fail.

---

# 6.8.8 Common Collision-Related Problems

## Planner Cannot Find a Solution

Possible causes:

- Goal pose blocked
- Workspace constraints
- Excessive obstacles

---

## Unexpected Collision Detected

Possible causes:

- Incorrect collision geometry
- Improper robot model
- Incorrect Planning Scene configuration

---

## Robot Passes Through Object

Possible causes:

- Missing collision object
- Missing collision geometry
- Incorrect Planning Scene update

---

## Frequent Planning Failures

Possible causes:

- Joint limits
- Workspace restrictions
- Unrealistic goal poses

---

## Troubleshooting Workflow

```text
Planning Scene
       ↓
Collision Objects
       ↓
Collision Geometry
       ↓
Goal Pose
       ↓
Planner Configuration
```

Always verify collision models before debugging planners.

---

# 6.8.9 Real-World Applications

Collision checking is essential in:

### Manufacturing

```text
Robot
 +
Machinery
```

Safe operation required.

---

### Warehousing

```text
Robot
 +
Shelves
 +
Products
```

Accurate picking required.

---

### Service Robotics

```text
Robot
 +
Furniture
 +
Humans
```

Human safety becomes a priority.

---

### Collaborative Robots (Cobots)

```text
Robot
 +
Human Worker
```

Collision prevention is critical.

---

## Relationship with Upcoming Sections

So far, we have studied:

```text
Manipulator Fundamentals
          ↓
Degrees of Freedom
          ↓
Kinematics
          ↓
MoveIt 2
          ↓
Planning Scene
          ↓
Motion Planning
          ↓
Collision Checking
```

The next step is:

```text
Trajectory Execution
```

Even a perfect trajectory is useless unless it can be executed by the robot.

The next section introduces:

```text
6.9 Trajectory Execution
```

which explains how MoveIt 2 communicates with `ros2_control` and robot controllers to perform real manipulator motion.

---

## Key Takeaways

✅ Collision checking ensures robot motions are safe.

✅ MoveIt 2 checks for both self-collisions and environment collisions.

✅ Collision geometry is used for efficient collision detection.

✅ The Planning Scene provides information about obstacles and the environment.

✅ Unsafe trajectories are rejected before execution.

✅ The Allowed Collision Matrix controls acceptable contacts.

✅ Collision checking is essential for reliable pick-and-place operations.

✅ Safe motion planning depends on accurate collision models and environment representation.

---

## Reflection Questions

1. What is collision checking?
2. Why is collision checking important in robot manipulation?
3. What is the difference between self-collision and environment collision?
4. Why does MoveIt 2 use simplified collision geometry?
5. What information does the Planning Scene provide for collision checking?
6. What is the purpose of the Allowed Collision Matrix?
7. How does collision checking support pick-and-place operations?
8. Why might a valid motion plan still fail if collision checking is ignored?

---

# 6.9 Trajectory Execution

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the difference between motion planning and trajectory execution.
2. Describe how MoveIt 2 executes robot trajectories.
3. Understand the role of ros2_control in manipulator control.
4. Explain the functions of the Joint State Broadcaster and Joint Trajectory Controller.
5. Describe the trajectory execution pipeline in ROS 2.
6. Understand how planned motions are translated into physical robot movement.

---

## Introduction

In the previous sections, we learned how MoveIt 2:

- Builds a Planning Scene
- Performs collision checking
- Generates motion plans
- Creates safe trajectories

However, generating a trajectory alone does not move the robot.

Consider the following example.

```text
Motion Plan Generated
```

Question:

```text
Has the robot moved?
```

Answer:

```text
No
```

A trajectory is simply a plan.

The robot only moves when that trajectory is executed by the robot controller.

This process is known as **trajectory execution**.

---

## What is Trajectory Execution?

Trajectory execution is the process of converting a planned trajectory into physical robot motion.

A motion planner produces:

```text
What to do
```

Trajectory execution performs:

```text
Actually doing it
```

### Definition

> Trajectory execution is the process of sending planned joint commands to robot controllers so that the manipulator performs the desired movement.

---

## Motion Planning vs Trajectory Execution

Students often confuse these two concepts.

### Motion Planning

Determines:

```text
How should the robot move?
```

Output:

```text
Trajectory
```

---

### Trajectory Execution

Determines:

```text
Move the Robot
```

Output:

```text
Joint Motion
```

---

### Comparison

| Motion Planning | Trajectory Execution |
|---------------|----------------------|
| Computes a path | Executes a path |
| Performs collision checking | Controls actuators |
| Runs within MoveIt 2 | Runs through controllers |
| Generates trajectory | Produces robot movement |
| Virtual calculation | Physical motion |

---

## What is a Trajectory?

A trajectory is a time-based sequence of robot configurations.

Example:

```text
Time 0s
Joint 1 = 10°

Time 1s
Joint 1 = 20°

Time 2s
Joint 1 = 35°

Time 3s
Joint 1 = 50°
```

These intermediate positions create smooth robot motion.

---

## Structure of a Trajectory

A trajectory typically contains:

- Joint positions
- Joint velocities
- Joint accelerations
- Timing information

Conceptually:

```text
Trajectory

Position
    +
Velocity
    +
Time
```

This information is required for accurate robot control.

---

## The Trajectory Execution Pipeline

The complete execution process is:

```text
Target Pose
      ↓
MoveIt 2
      ↓
Motion Planning
      ↓
Trajectory
      ↓
Controller
      ↓
Joint Motion
      ↓
Manipulator Movement
```

This pipeline transforms a user request into actual robot movement.

---

## Role of MoveIt 2

MoveIt 2 is responsible for:

✅ Kinematics

✅ Motion Planning

✅ Collision Checking

✅ Trajectory Generation

MoveIt 2 is **not** responsible for directly controlling motors.

Instead:

```text
MoveIt 2
      ↓
Trajectory
      ↓
Robot Controller
```

The controller executes the motion.

---

## Why Use Controllers?

Consider a trajectory:

```text
Joint 1
10° → 20° → 35° → 50°
```

The robot still needs a system capable of:

- Driving motors
- Monitoring feedback
- Maintaining trajectory accuracy
- Ensuring smooth movement

These responsibilities belong to robot controllers.

---

# 6.9.1 ros2_control for Manipulators

## What is ros2_control?

Recall from Chapter 4 that ROS 2 uses:

```text
ros2_control
```

as the standard robot control framework.

For manipulators, ros2_control serves as the bridge between:

```text
MoveIt 2
```

and

```text
Robot Hardware
```

---

## Manipulator Control Architecture

```text
MoveIt 2
     ↓
Trajectory
     ↓
ros2_control
     ↓
Controllers
     ↓
Joints
     ↓
Manipulator Motion
```

This architecture is used for both:

- Simulation
- Real robots

---

## Why is ros2_control Important?

Without ros2_control:

```text
MoveIt 2
```

could generate trajectories but would have no mechanism to execute them.

Therefore:

```text
Motion Planning
        +
ros2_control
        =
Manipulator Motion
```

---

# 6.9.2 Joint State Broadcaster

## What is a Joint State Broadcaster?

The Joint State Broadcaster publishes the current state of robot joints.

Examples:

```text
Joint Position

Joint Velocity

Joint Effort
```

This data allows MoveIt 2 to determine the robot's current configuration.

---

## Joint State Workflow

```text
Joint Sensors
       ↓
Joint State Broadcaster
       ↓
/joint_states
```

---

## Why is it Necessary?

MoveIt 2 must know:

```text
Current Robot State
```

before planning future motions.

Without accurate joint states:

```text
Motion Planning
Becomes Unreliable
```

---

## Example

Published information may include:

```text
Joint 1 = 35°
Joint 2 = 20°
Joint 3 = 10°
Joint 4 = 45°
```

MoveIt 2 uses this information to update the Planning Scene.

---

# 6.9.3 Joint Trajectory Controller

## What is a Joint Trajectory Controller?

The Joint Trajectory Controller receives trajectories and converts them into robot joint movements.

---

## Purpose

The controller is responsible for:

- Following trajectories
- Managing joint motion
- Synchronizing multiple joints
- Ensuring smooth movement

---

## Workflow

```text
Trajectory
      ↓
Joint Trajectory Controller
      ↓
Joint Commands
      ↓
Motor Actions
```

---

## Example

MoveIt 2 generates:

```text
Joint 1:
10° → 50°

Joint 2:
20° → 70°
```

The controller ensures both joints move correctly and arrive at the target simultaneously.

---

## Why Is Synchronization Important?

Consider:

```text
Joint 1 Arrives
```

before

```text
Joint 2 Arrives
```

The robot may enter undesirable configurations.

The Joint Trajectory Controller prevents this problem.

---

# 6.9.4 Controller Manager

## What is the Controller Manager?

The Controller Manager supervises all controllers running within ros2_control.

Responsibilities include:

- Loading controllers
- Activating controllers
- Monitoring controller status
- Managing controller lifecycle

---

## Example

```text
Controller Manager
      ├── Joint State Broadcaster
      └── Joint Trajectory Controller
```

The manager coordinates all robot control functions.

---

## Viewing Controllers

Controllers can be inspected using:

```bash
ros2 control list_controllers
```

Example output:

```text
joint_state_broadcaster
joint_trajectory_controller
```

---

# 6.9.5 Trajectory Execution in Simulation

Trajectory execution can occur inside Gazebo simulation.

Workflow:

```text
MoveIt 2
     ↓
Trajectory
     ↓
ros2_control
     ↓
Simulated Robot
```

Benefits include:

✅ Safe testing

✅ No hardware risk

✅ Repeatable experiments

✅ Faster debugging

---

## Simulation Example

```text
RViz Goal
      ↓
MoveIt 2 Plan
      ↓
Execute
      ↓
Gazebo Robot Moves
```

Students can visualize the complete execution pipeline before deploying to physical hardware.

---

# 6.9.6 Trajectory Execution on Real Robots

The same architecture used in simulation is also used on physical robots.

```text
MoveIt 2
     ↓
Trajectory
     ↓
ros2_control
     ↓
Robot Hardware
```

This consistency is one of the strengths of ROS 2.

---

## Example

Industrial manipulator:

```text
MoveIt 2
      ↓
Trajectory
      ↓
Joint Controllers
      ↓
Servo Motors
      ↓
Manipulator Motion
```

The planning software remains almost unchanged.

---

# 6.9.7 Execution Monitoring

During execution, the robot continuously reports its state.

```text
Joint States
      ↓
Feedback
      ↓
MoveIt 2
```

This enables:

- Progress monitoring
- Error detection
- State updates

---

## Why Monitor Execution?

Monitoring ensures:

```text
Planned Motion
```

matches

```text
Actual Motion
```

If differences occur, corrective actions may be taken.

---

# 6.9.8 Example: Pick-and-Place Execution

Consider the following task.

```text
Pick Cube
```

---

### Step 1

Target pose selected.

```text
Gripper Above Cube
```

---

### Step 2

MoveIt 2 computes:

```text
Trajectory
```

---

### Step 3

Trajectory sent to:

```text
Joint Trajectory Controller
```

---

### Step 4

Controller executes:

```text
Joint Motions
```

---

### Step 5

Gripper reaches object.

```text
Pick Successful
```

---

### Step 6

Second trajectory generated.

```text
Move Object
```

---

### Step 7

Object placed at destination.

```text
Place Successful
```

This demonstrates how planning and execution work together.

---

# 6.9.9 Common Trajectory Execution Problems

## Robot Does Not Move

Possible causes:

- Controller not running
- ros2_control not configured
- Trajectory execution failure

---

## MoveIt 2 Plans Successfully But Execution Fails

Possible causes:

```text
Missing Joint Trajectory Controller
```

or

```text
Controller Communication Failure
```

---

## Joint Motion Appears Incorrect

Possible causes:

- Incorrect joint limits
- Controller configuration errors
- URDF inconsistency

---

## Delayed Execution

Possible causes:

- Controller latency
- Communication issues
- Resource limitations

---

## Troubleshooting Workflow

```text
Trajectory Generated?
         ↓
Controller Active?
         ↓
Joint States Updating?
         ↓
Robot Moving?
```

This process helps isolate execution issues systematically.

---

## Relationship with Upcoming Sections

At this point, students understand:

```text
Manipulator Structure
          ↓
Kinematics
          ↓
MoveIt 2
          ↓
Planning Scene
          ↓
Motion Planning
          ↓
Collision Checking
          ↓
Trajectory Execution
```

The final section combines all these concepts into a complete robotic manipulation task:

```text
Pick-and-Place Operations
```

where a robot:

- Reaches an object
- Grasps the object
- Moves the object
- Places the object safely

---

## Key Takeaways

✅ A trajectory is a time-based sequence of robot motions.

✅ Motion planning and trajectory execution are separate processes.

✅ MoveIt 2 generates trajectories but does not directly move motors.

✅ ros2_control provides the execution framework for manipulators.

✅ The Joint State Broadcaster publishes robot state information.

✅ The Joint Trajectory Controller executes planned motions.

✅ The same execution pipeline can be used for simulation and physical robots.

✅ Trajectory execution transforms planned motions into real manipulator movement.

---

## Reflection Questions

1. What is trajectory execution?
2. What is the difference between motion planning and trajectory execution?
3. Why does MoveIt 2 require ros2_control?
4. What is the purpose of the Joint State Broadcaster?
5. What is the role of the Joint Trajectory Controller?
6. How does trajectory execution differ between simulation and real robots?
7. Why is execution monitoring important?
8. What components are required to transform a planned trajectory into actual robot motion?

---

# 6.10 Pick-and-Place Operations

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the concept of pick-and-place operations in robotics.
2. Describe the stages of a pick-and-place workflow.
3. Understand the role of MoveIt 2 in manipulation tasks.
4. Explain the importance of grasp planning.
5. Describe how motion planning and collision checking support object manipulation.
6. Recognize common industrial applications of pick-and-place systems.

---

## Introduction

One of the most common tasks performed by robotic manipulators is the **pick-and-place operation**.

In a pick-and-place task, a robot:

1. Locates an object.
2. Moves toward the object.
3. Grasps the object.
4. Transports the object.
5. Places the object at a new location.

Examples include:

- Warehouse order fulfilment
- Assembly line automation
- Product packaging
- Material handling
- Service robotics

Pick-and-place operations integrate many concepts studied throughout this chapter, including:

- Manipulator kinematics
- Motion planning
- Collision checking
- Trajectory execution
- Gripper control

---

## What is a Pick-and-Place Operation?

A pick-and-place operation is a robotic manipulation task in which an object is picked up from one location and placed at another location.

### Definition

> A pick-and-place operation is the process of grasping an object, transporting it, and releasing it at a target location using a robotic manipulator.

---

## Why Are Pick-and-Place Operations Important?

Many robotic applications involve moving objects from one location to another.

Examples:

### Manufacturing

```text
Parts Bin
    ↓
Robot
    ↓
Assembly Station
```

---

### Warehouse Automation

```text
Storage Shelf
      ↓
Robot
      ↓
Packaging Area
```

---

### Service Robotics

```text
Table
   ↓
Robot
   ↓
Delivery Point
```

---

### Agriculture

```text
Fruit
  ↓
Robot
  ↓
Collection Bin
```

Because of their versatility, pick-and-place operations are widely used throughout robotics.

---

## Components of a Pick-and-Place System

A pick-and-place system typically consists of:

```text
Manipulator
      +
Gripper
      +
MoveIt 2
      +
Object
      +
Workspace
```

Each component contributes to successful object manipulation.

---

## Typical Pick-and-Place Workflow

The complete workflow can be represented as:

```text
Detect Object
       ↓
Approach Object
       ↓
Open Gripper
       ↓
Move to Object
       ↓
Close Gripper
       ↓
Lift Object
       ↓
Move Object
       ↓
Place Object
       ↓
Open Gripper
```

---

# 6.10.1 Understanding the Pick Phase

The first stage is locating and grasping the object.

---

## Step 1: Identify the Object

The robot determines:

```text
Object Position
```

and

```text
Object Orientation
```

Example:

```text
Object Pose

x = 0.30 m
y = 0.15 m
z = 0.05 m
```

This information defines the target grasp location.

---

## Step 2: Plan an Approach

The manipulator should not move directly into the object.

Instead:

```text
Object
   ↓
Approach Pose
   ↓
Grasp Pose
```

is used.

---

## Why Use an Approach Pose?

Approach poses help:

✅ Avoid collisions

✅ Improve grasp reliability

✅ Simplify motion planning

✅ Reduce manipulation errors

---

## Step 3: Open the Gripper

Before grasping:

```text
Gripper
```

must open.

Example:

```text
Open Gripper
```

to prepare for object acquisition.

---

## Step 4: Move to the Grasp Pose

MoveIt 2 generates a trajectory:

```text
Current Pose
       ↓
Approach Pose
       ↓
Grasp Pose
```

Collision checking is performed throughout the motion.

---

## Step 5: Close the Gripper

Once positioned correctly:

```text
Close Gripper
```

The object is now attached to the manipulator.

---

# 6.10.2 Understanding the Place Phase

After picking the object, the robot must transport it safely.

---

## Step 1: Lift the Object

The robot first moves away from nearby surfaces.

```text
Object
    ↓
Lift Upward
```

This reduces collision risk.

---

## Step 2: Move to Target Location

MoveIt 2 plans a new trajectory.

```text
Pickup Position
         ↓
Transport Motion
         ↓
Placement Position
```

---

## Step 3: Lower the Object

The robot carefully moves the object toward the target surface.

```text
Placement Pose
```

is reached.

---

## Step 4: Release the Object

The gripper opens.

```text
Open Gripper
```

Object released successfully.

---

## Step 5: Retreat

The robot moves away safely.

```text
Place Object
       ↓
Move Away
```

to complete the operation.

---

# 6.10.3 Grasp Planning

## What is Grasp Planning?

Grasp planning determines how the robot should hold an object.

The planner must determine:

```text
Where to Grasp
```

and

```text
How to Grasp
```

the object.

---

## Why is Grasp Planning Important?

A poor grasp may result in:

❌ Object slipping

❌ Failed manipulation

❌ Object damage

❌ Task failure

---

## Grasp Components

A grasp usually consists of:

### Grasp Position

```text
Where to grasp
```

---

### Grasp Orientation

```text
How the gripper should be aligned
```

---

### Gripper Width

```text
How wide the gripper should open
```

---

### Approach Direction

```text
How the gripper reaches the object
```

---

## Example

```text
Object
   ▼

Grip Here
```

A good grasp provides a secure hold during transport.

---

# 6.10.4 Pre-Grasp and Post-Grasp Poses

Real manipulation tasks often use additional poses.

---

## Pre-Grasp Pose

Position slightly above the object.

```text
Pre-Grasp
     ↓
Object
```

Benefits:

✅ Safer approach

✅ Easier planning

✅ Reduced collision risk

---

## Grasp Pose

Actual contact position.

```text
Grasp Object
```

---

## Post-Grasp Pose

Pose immediately after lifting.

```text
Object Lifted
```

Benefits:

✅ Increased safety

✅ Better motion planning

✅ Reduced obstacle interference

---

# 6.10.5 Pick-and-Place with MoveIt 2

MoveIt 2 automates many aspects of manipulation.

Workflow:

```text
Object Pose
      ↓
Grasp Planning
      ↓
Motion Planning
      ↓
Collision Checking
      ↓
Trajectory Generation
      ↓
Execution
```

The same concepts studied throughout this chapter work together to accomplish manipulation tasks.

---

## Example Motion Planning Sequence

### Reach Object

```text
Current Pose
      ↓
Approach Pose
```

---

### Grasp Object

```text
Close Gripper
```

---

### Transport Object

```text
Move to Target
```

---

### Place Object

```text
Open Gripper
```

---

### Return Home

```text
Move to Home Pose
```

Mission completed.

---

# 6.10.6 Pick-and-Place in Simulation

Pick-and-place tasks are typically tested in simulation before deployment to real hardware.

Simulation benefits include:

✅ No hardware damage

✅ Safe testing environment

✅ Faster debugging

✅ Repeatable experiments

---

## Simulation Workflow

```text
Gazebo
   ↓
MoveIt 2
   ↓
Robot Arm
   ↓
Virtual Object
```

Students can verify manipulation strategies before using physical robots.

---

# 6.10.7 Common Pick-and-Place Problems

## Cannot Reach Object

Possible causes:

- Object outside workspace
- Incorrect target pose
- Joint limits

---

## Collision During Grasp

Possible causes:

- Incorrect approach pose
- Poor collision models
- Incomplete Planning Scene

---

## Object Slips During Transport

Possible causes:

- Weak grasp
- Incorrect gripper configuration
- Poor grasp planning

---

## Placement Failure

Possible causes:

- Incorrect target pose
- Environmental obstacles
- Trajectory planning limitations

---

## Troubleshooting Workflow

```text
Object Pose
      ↓
Grasp Plan
      ↓
Collision Check
      ↓
Trajectory
      ↓
Execution
```

Checking each step helps identify the source of the problem.

---

# 6.10.8 Industrial Applications

## Manufacturing

```text
Pick Component
       ↓
Place Component
```

Assembly tasks.

---

## Packaging

```text
Pick Product
       ↓
Pack Box
```

High-speed automation.

---

## Logistics

```text
Pick Package
       ↓
Place Package
```

Warehouse operations.

---

## Agriculture

```text
Pick Fruit
      ↓
Collection Bin
```

Automated harvesting.

---

## Healthcare

```text
Pick Medical Supply
         ↓
Deliver Supply
```

Hospital assistance systems.

---

# 6.10.9 Relationship with Previous Chapters

Throughout this course, students have progressively built a complete robotics workflow.

### Chapter 4

```text
Robot Modelling
```

Developed:

- TF2
- URDF
- Gazebo
- ros2_control

---

### Chapter 5

```text
Autonomous Navigation
```

Developed:

- SLAM
- Localization
- Nav2
- Path Planning

---

### Chapter 6

```text
Robot Manipulation
```

Developed:

- Kinematics
- MoveIt 2
- Motion Planning
- Collision Checking
- Pick-and-Place

A robot can now both:

```text
Move
```

and

```text
Manipulate Objects
```

---

## Chapter Summary

In this chapter, students learned the fundamental concepts of robot manipulation using MoveIt 2.

The chapter covered:

- Manipulator fundamentals
- Degrees of Freedom
- Kinematics
- MoveIt 2
- Planning Scenes
- Motion Planning
- Collision Checking
- Trajectory Execution
- Pick-and-Place Operations

Together, these concepts enable a robot to interact physically with its environment.

---

## Key Takeaways

✅ Pick-and-place is one of the most common robotic manipulation tasks.

✅ A pick-and-place operation consists of picking, transporting, and placing an object.

✅ Grasp planning determines how a robot should hold an object.

✅ MoveIt 2 automates motion planning and collision checking.

✅ Pre-grasp and post-grasp poses improve manipulation reliability.

✅ Successful manipulation requires accurate planning and execution.

✅ Pick-and-place applications are widely used in industry, logistics, healthcare, and agriculture.

✅ Pick-and-place operations integrate all major manipulation concepts introduced in this chapter.

---

## Reflection Questions

1. What is a pick-and-place operation?
2. Why is grasp planning important?
3. What is the purpose of a pre-grasp pose?
4. What information is needed to perform a pick operation?
5. Why is collision checking important during object transport?
6. What is the difference between a grasp pose and a post-grasp pose?
7. How does MoveIt 2 assist in pick-and-place automation?
8. Which concepts from earlier sections are required to perform a successful pick-and-place operation?




