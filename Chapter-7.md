# Embedded Robotics with micro-ROS

# 7.1 Introduction

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Define embedded systems and embedded robotics.
2. Explain the role of embedded systems in robotic platforms.
3. Differentiate between microcontrollers and general-purpose computers.
4. Identify common microcontrollers used in robotics.
5. Explain why embedded systems are essential for real robot operation.
6. Describe how embedded systems interact with sensors and actuators.

---

## Introduction

In previous chapters, students learned how to develop robotic applications using ROS 2.

Examples include:

- Robot modeling
- Robot simulation
- Autonomous navigation
- Robot manipulation

However, these applications were largely executed on computers running ROS 2.

A practical question now arises:

```text
How does ROS 2 communicate
with real robot hardware?
```

For example:

```text
How are motors controlled?

How are sensors read?

How is battery information obtained?

How does a robot move in the real world?
```

The answer lies in **embedded systems**.

Embedded systems provide the connection between software and physical hardware, allowing robotic applications to interact with the real world.

---

## What is an Embedded System?

An embedded system is a computer system designed to perform a specific function within a larger device.

Unlike a general-purpose computer, an embedded system is usually dedicated to a particular task.

### Definition

> An embedded system is a specialized computing system designed to perform dedicated functions within a larger mechanical or electrical system.

---

## Examples of Embedded Systems

Embedded systems are found in many devices.

Examples include:

### Home Appliances

- Washing machines
- Microwave ovens
- Air conditioners

---

### Automobiles

- Engine control units (ECUs)
- Anti-lock braking systems (ABS)
- Power steering controllers

---

### Consumer Electronics

- Smartwatches
- Drones
- Cameras

---

### Robots

- Motor controllers
- Sensor interfaces
- Navigation controllers
- Manipulator controllers

---

## What is Embedded Robotics?

Embedded robotics refers to the use of embedded systems to control and manage robotic hardware.

An embedded controller is responsible for:

- Reading sensors
- Controlling actuators
- Processing low-level data
- Communicating with higher-level systems

### Definition

> Embedded robotics is the use of embedded computing systems to control sensors, actuators, and robotic hardware.

---

## Why Are Embedded Systems Important in Robotics?

Consider a mobile robot.

The robot contains:

```text
Motors
Encoders
IMU
Battery
Sensors
```

A ROS 2 computer cannot directly control every hardware component.

An intermediate controller is required.

```text
ROS 2 Computer
        ↓
Embedded Controller
        ↓
Robot Hardware
```

The embedded controller performs hardware-specific operations and communicates with the ROS 2 system.

---

## Embedded Systems in a Mobile Robot

A modern mobile robot typically contains multiple layers.

```text
ROS 2 Application
         ↓
Navigation
         ↓
Embedded Controller
         ↓
Motor Driver
         ↓
Motors
```

The embedded controller acts as the interface between high-level software and low-level hardware.

---

## Characteristics of Embedded Systems

Unlike desktop computers, embedded systems are designed for specific tasks.

Typical characteristics include:

✅ Small size

✅ Low power consumption

✅ Real-time operation

✅ Dedicated functionality

✅ Hardware-level control

---

## Examples in Robotics

### Motor Control

```text
Velocity Command
        ↓
Embedded Controller
        ↓
Motor Driver
        ↓
Wheel Motion
```

---

### Sensor Acquisition

```text
Sensor
   ↓
Embedded Controller
   ↓
ROS 2 Topic
```

---

### Battery Monitoring

```text
Battery
    ↓
Embedded Controller
    ↓
Diagnostic Information
```

---

## Microcontroller vs Computer

Robotic systems usually contain both:

```text
Computer

and

Microcontroller
```

Each serves a different purpose.

---

### Computer

Examples:

- Laptop
- Desktop PC
- Jetson Orin
- Raspberry Pi

Responsibilities:

- Navigation
- Mapping
- Localization
- Motion planning
- AI applications

---

### Microcontroller

Examples:

- ESP32
- STM32
- Arduino

Responsibilities:

- Reading sensors
- Motor control
- Encoder processing
- Servo control

---

## Comparison

| Feature | Microcontroller | Computer |
|----------|----------|----------|
| Processing Power | Low | High |
| Memory | Limited | Large |
| Operating System | Usually None or RTOS | Linux / Windows |
| Power Consumption | Low | Higher |
| Hardware Access | Direct | Indirect |
| Intended Tasks | Real-Time Control | High-Level Processing |

---

## Why Not Use Only a Computer?

Students often ask:

> Why can't we connect motors directly to a laptop?

While technically possible in some situations, it is generally impractical.

Problems include:

- Limited hardware interfaces
- Timing constraints
- Real-time requirements
- Electrical compatibility

Robots benefit from dedicated embedded controllers.

---

## Why Not Use Only a Microcontroller?

Similarly, microcontrollers have limitations.

Examples:

```text
SLAM
```

```text
Nav2
```

```text
MoveIt 2
```

require significant computational resources.

These applications are better suited for:

```text
ROS 2 Computer
```

Therefore, modern robots use both systems together.

---

## Typical Robotics Architecture

A common architecture is:

```text
ROS 2 Computer
        ↓
Wi-Fi / Serial
        ↓
Embedded Controller
        ↓
Sensors and Actuators
```

The computer performs high-level processing.

The embedded controller manages hardware operations.

---

## Examples of Microcontrollers Used in Robotics

### ESP32

Features:

✅ Dual-core processor

✅ Wi-Fi connectivity

✅ Bluetooth support

✅ Low cost

✅ Wide community support

---

### STM32

Features:

✅ Industrial-grade performance

✅ Real-time capability

✅ Extensive peripheral support

---

### Arduino

Features:

✅ Beginner-friendly

✅ Large ecosystem

✅ Educational applications

---

## Why ESP32?

This course uses the ESP32 as the primary embedded platform because it provides:

- Wireless communication
- Sufficient processing power
- Affordable hardware
- Good ROS 2 compatibility through micro-ROS

Example architecture:

```text
ROS 2 Laptop
        ↓
Wi-Fi
        ↓
ESP32
        ↓
Robot Hardware
```

---

## Embedded Systems and ROS 2

Modern robotic systems often combine:

### High-Level Computing

```text
ROS 2
Nav2
MoveIt 2
```

with

### Low-Level Control

```text
ESP32
Sensors
Motors
Encoders
```

This creates a complete robotic system.

---

## Example: Differential Drive Robot

Consider a differential-drive robot.

### High-Level Layer

```text
Nav2
```

generates:

```text
cmd_vel
```

---

### Embedded Layer

```text
ESP32
```

converts:

```text
cmd_vel
```

into:

```text
Left Wheel Speed

Right Wheel Speed
```

---

### Hardware Layer

```text
Motor Driver
```

controls:

```text
Wheel Motors
```

resulting in robot movement.

---

## From Embedded Systems to micro-ROS

Although embedded systems are widely used in robotics, traditional microcontrollers cannot run full ROS 2 distributions.

This creates a challenge:

```text
ROS 2
      ↓
Computer

Microcontroller
      ↓
Hardware
```

How can these two systems communicate seamlessly?

The solution is:

```text
micro-ROS
```

which extends ROS 2 functionality to microcontrollers.

---

## Looking Ahead

The next section introduces:

```text
micro-ROS
```

and explains how:

```text
ESP32
```

can become a native participant within a ROS 2 ecosystem.

Students will learn how:

```text
ROS 2 Computer
        ↓
micro-ROS Agent
        ↓
ESP32
        ↓
Robot Hardware
```

work together to create complete robotic systems.

---

## Key Takeaways

✅ Embedded systems provide the bridge between software and robot hardware.

✅ Embedded controllers manage sensors, actuators, and low-level hardware functions.

✅ Microcontrollers and computers serve different roles in robotics.

✅ Computers perform high-level processing such as Nav2 and MoveIt 2.

✅ Microcontrollers perform real-time hardware control.

✅ ESP32 is a popular embedded platform for robotics.

✅ Modern robots typically combine both computers and embedded systems.

✅ Embedded robotics forms the foundation for hardware integration using micro-ROS.

---

## Reflection Questions

1. What is an embedded system?
2. What is embedded robotics?
3. Why are embedded systems important in robotic platforms?
4. What is the difference between a microcontroller and a computer?
5. Why is ESP32 commonly used in robotics projects?
6. Why can't most microcontrollers run full ROS 2 distributions?
7. What responsibilities are typically assigned to an embedded controller?
8. How do embedded systems support autonomous mobile robots?

---

# 7.2 Introduction to micro-ROS

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the purpose of micro-ROS.
2. Describe how micro-ROS extends ROS 2 to microcontrollers.
3. Differentiate between ROS 2 and micro-ROS.
4. Explain the benefits of using micro-ROS in robotic systems.
5. Identify typical applications of micro-ROS.
6. Understand how micro-ROS enables communication between ROS 2 computers and embedded hardware.

---

## Introduction

In the previous section, we learned that robotic systems typically contain two computing layers:

### High-Level Computing

Examples:

```text
ROS 2
Nav2
MoveIt 2
Gazebo
RViz
```

These applications usually run on:

- Laptops
- Desktop computers
- Single-board computers
- Embedded Linux systems

---

### Low-Level Hardware Control

Examples:

```text
Motors
Encoders
IMUs
Battery Sensors
Servo Motors
```

These devices are often managed by:

- ESP32
- STM32
- Arduino

---

This creates an important challenge:

```text
ROS 2 Applications
          ↓
Need to Communicate
          ↓
Microcontroller Hardware
```

Traditional ROS 2 was designed primarily for Linux-based computers and cannot run directly on most microcontrollers.

To bridge this gap, ROS 2 provides:

```text
micro-ROS
```

---

## What is micro-ROS?

micro-ROS is an extension of ROS 2 designed specifically for resource-constrained microcontrollers.

### Definition

> micro-ROS is a framework that enables microcontrollers to participate as native components within a ROS 2 ecosystem.

It allows embedded devices to:

- Publish topics
- Subscribe to topics
- Use services
- Exchange ROS messages

just like ordinary ROS 2 nodes.

---

## Why Was micro-ROS Developed?

ROS 2 applications typically require:

```text
Linux Operating System
      +
Large Memory
      +
Significant Processing Power
```

Examples:

- Nav2
- MoveIt 2
- Gazebo
- RViz

Most microcontrollers cannot provide these resources.

Consider the following:

### ESP32

Typical applications:

```text
Motor Control
Sensor Reading
Encoder Processing
```

---

### ROS 2 Computer

Typical applications:

```text
SLAM
Localization
Navigation
Manipulation
```

micro-ROS allows both systems to work together within a single robotic platform.

---

## Traditional Robotics Architecture

Without micro-ROS:

```text
ROS 2 Computer
         ↓
Custom Communication
         ↓
Microcontroller
         ↓
Hardware
```

Developers often need to create:

- Custom serial protocols
- Custom network protocols
- Custom message formats

This increases system complexity.

---

## Architecture with micro-ROS

With micro-ROS:

```text
ROS 2 Computer
         ↓
micro-ROS Agent
         ↓
ESP32
         ↓
Hardware
```

The microcontroller becomes a native participant in the ROS 2 system.

---

## Why Use micro-ROS?

micro-ROS provides several advantages.

### Native ROS 2 Integration

Microcontrollers can communicate directly using ROS concepts.

Examples:

```text
Topics

Services

Parameters
```

---

### Reduced Development Time

Developers do not need to create custom communication protocols.

---

### Standardized Architecture

Robots follow a common ROS 2 ecosystem.

---

### Scalability

Multiple microcontrollers can communicate within the same robot.

Example:

```text
ROS 2 Computer
      ↓

ESP32 (Drive System)

ESP32 (Manipulator)

ESP32 (Battery Monitor)
```

---

### Reusability

Existing ROS 2 tools can be reused with embedded systems.

Examples:

- RViz
- rqt
- ros2 topic
- ros2 node

---

## ROS 2 versus micro-ROS

Although they are closely related, they serve different purposes.

| ROS 2 | micro-ROS |
|---------|---------|
| High-level robotics framework | Embedded robotics framework |
| Runs mainly on Linux | Runs on microcontrollers |
| Large computational resources | Resource-constrained devices |
| Navigation and manipulation | Hardware interfacing |
| Nav2 and MoveIt 2 | Sensor and actuator control |

---

## Typical Responsibilities

### ROS 2 Computer

Performs:

```text
SLAM
Localization
Nav2
MoveIt 2
Perception
```

---

### micro-ROS Device

Performs:

```text
Motor Control
Sensor Acquisition
Encoder Processing
PWM Generation
Battery Monitoring
```

---

## Embedded ROS 2 Node Concept

Traditional ROS 2 node:

```text
ROS 2 Computer
        ↓
Node
```

micro-ROS node:

```text
ESP32
   ↓
micro-ROS Node
```

Both participate within the same ROS 2 network.

---

## Example: Sensor Publishing

Suppose an ultrasonic sensor is connected to an ESP32.

Workflow:

```text
Ultrasonic Sensor
        ↓
ESP32
        ↓
micro-ROS Publisher
        ↓
ROS Topic
```

The sensor data becomes available to all ROS 2 applications.

---

## Example: Motor Control

Suppose Nav2 publishes:

```text
cmd_vel
```

Workflow:

```text
Nav2
   ↓
cmd_vel
   ↓
ESP32 Subscriber
   ↓
Motor Control
```

The ESP32 converts velocity commands into motor actions.

---

## micro-ROS in Modern Robotics

micro-ROS is commonly used in:

### Mobile Robots

```text
Motor Control
Encoder Feedback
```

---

### Robotic Arms

```text
Servo Control
Joint Feedback
```

---

### Smart Sensors

```text
Sensor
  ↓
ROS Topic
```

---

### Autonomous Systems

```text
ROS 2
  +
Embedded Hardware
```

---

## Why micro-ROS Matters

micro-ROS helps bridge the gap between:

```text
Software
```

and

```text
Hardware
```

making it possible to build complete robotic systems using a unified architecture.

---

## Looking Ahead

To understand how micro-ROS actually works, we must examine its communication architecture.

The next section introduces:

```text
micro-ROS Architecture
```

and explains how:

```text
ROS 2 Computer
        ↓
micro-ROS Agent
        ↓
ESP32
```

communicate within a robotic system.

---

## Key Takeaways

✅ micro-ROS extends ROS 2 to microcontrollers.

✅ micro-ROS enables ESP32 and other microcontrollers to participate in ROS 2 ecosystems.

✅ micro-ROS simplifies communication between ROS 2 software and embedded hardware.

✅ ROS 2 computers and microcontrollers perform different roles within robotic systems.

✅ micro-ROS supports topics, services, and ROS communication mechanisms.

✅ micro-ROS is widely used in mobile robots, robotic arms, and smart sensors.

---

## Reflection Questions

1. What is micro-ROS?
2. Why was micro-ROS developed?
3. What problem does micro-ROS solve?
4. What is the difference between ROS 2 and micro-ROS?
5. What type of devices typically run micro-ROS?
6. How does micro-ROS simplify robot development?
7. Give two examples of micro-ROS applications.
8. Why is micro-ROS important for real robot systems?

---
# 7.3 micro-ROS Architecture

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the architecture of micro-ROS.
2. Describe the roles of the micro-ROS Client and micro-ROS Agent.
3. Understand the Client-Agent communication model.
4. Explain the purpose of DDS-XRCE.
5. Identify common transport mechanisms used by micro-ROS.
6. Describe how microcontrollers communicate with the ROS 2 ecosystem.

---

## Introduction

In the previous section, we introduced micro-ROS as a framework that allows microcontrollers to participate in ROS 2 systems.

A natural question follows:

```text
How does an ESP32 communicate
with ROS 2?
```

Because most microcontrollers cannot run a full DDS implementation, micro-ROS uses a specialized communication architecture.

This architecture enables reliable communication between:

```text
ROS 2 Computer
```

and

```text
Microcontroller
```

while keeping memory and computational requirements low.

---

## Overview of micro-ROS Architecture

The fundamental architecture of micro-ROS consists of three major components:

```text
ROS 2 Node
      ↓
micro-ROS Agent
      ↓
micro-ROS Client
      ↓
Hardware
```

---

## Main Components

### ROS 2 Side

Runs on:

- Laptop
- Desktop
- SBC (Jetson, Raspberry Pi)

Responsible for:

```text
Nav2
MoveIt 2
RViz
ROS 2 Applications
```

---

### micro-ROS Agent

Acts as an intermediary.

Responsible for:

```text
ROS 2 Communication
        ↔
microcontroller Communication
```

---

### micro-ROS Client

Runs on:

```text
ESP32
STM32
Other Microcontrollers
```

Responsible for:

```text
Sensors
Actuators
Embedded Logic
```

---

## Overall Communication Flow

```text
ROS 2 Node
      ↓
DDS
      ↓
micro-ROS Agent
      ↓
DDS-XRCE
      ↓
micro-ROS Client
      ↓
Hardware
```

---

# 7.3.1 The micro-ROS Client

## What is a Client?

The micro-ROS Client runs directly on the microcontroller.

Examples:

```text
ESP32
STM32
```

---

## Responsibilities

The client:

- Publishes topics
- Subscribes to topics
- Provides services
- Controls hardware

---

## Example

```text
Encoder Sensor
      ↓
micro-ROS Client
      ↓
/odom Topic
```

---

## Hardware Interface

The micro-ROS Client directly accesses:

```text
GPIO
PWM
ADC
I2C
SPI
UART
```

interfaces available on the microcontroller.

---

# 7.3.2 The micro-ROS Agent

## What is the Agent?

The micro-ROS Agent runs on the ROS 2 computer.

It acts as a bridge between:

```text
ROS 2 DDS Network
```

and

```text
micro-ROS Devices
```

---

## Responsibilities

The Agent:

✅ Receives messages from microcontrollers

✅ Forwards messages to ROS 2

✅ Delivers ROS 2 messages to microcontrollers

✅ Manages communication sessions

---

## Conceptual View

```text
ESP32
   ↓
Agent
   ↓
ROS 2
```

The Agent translates communication between both worlds.

---

## Running an Agent

Example:

```bash
ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888
```

or

```bash
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0
```

depending on the transport method.

---

# 7.3.3 Client-Agent Architecture

The Client-Agent model is the foundation of micro-ROS.

### Client

```text
ESP32
```

### Agent

```text
ROS 2 Computer
```

Workflow:

```text
Client
   ↓
Agent
   ↓
ROS 2 Network
```

---

## Why Use This Approach?

Microcontrollers cannot efficiently run full ROS 2 DDS middleware.

Instead:

```text
Client
```

uses lightweight communication.

Meanwhile:

```text
Agent
```

handles full ROS 2 networking.

This significantly reduces processing and memory requirements.

---

# 7.3.4 DDS-XRCE Communication

## What is DDS-XRCE?

DDS-XRCE stands for:

```text
Data Distribution Service
for eXtremely Resource
Constrained Environments
```

It is a lightweight communication protocol designed for microcontrollers.

---

## Why Not Use Standard DDS?

Standard DDS requires:

```text
Large Memory
Large CPU Resources
```

which exceed the capabilities of many microcontrollers.

---

## DDS-XRCE Advantages

✅ Lightweight

✅ Low memory usage

✅ Low processing overhead

✅ Suitable for embedded systems

---

## Communication Model

```text
ESP32
   ↓
DDS-XRCE
   ↓
Agent
   ↓
DDS
   ↓
ROS 2
```

---

# 7.3.5 Communication Transports

micro-ROS supports several communication methods.

---

## Serial Communication

Architecture:

```text
ROS 2 Computer
       ↓
USB Serial
       ↓
ESP32
```

Advantages:

✅ Simple

✅ Reliable

✅ Easy setup

---

## Wi-Fi Communication

Architecture:

```text
ROS 2 Computer
       ↓
Wi-Fi
       ↓
ESP32
```

Advantages:

✅ Wireless

✅ Flexible deployment

✅ Suitable for mobile robots

---

## Ethernet Communication

Architecture:

```text
ROS 2 Computer
       ↓
Ethernet
       ↓
Embedded Controller
```

Common in industrial applications.

---

# 7.3.6 Example Robot Architecture

Consider a differential-drive mobile robot.

```text
Nav2
  ↓
cmd_vel
  ↓

ROS 2
Computer
  ↓

micro-ROS Agent
  ↓

ESP32
  ↓

Motor Driver
  ↓

Motors
```

Feedback path:

```text
Encoders
   ↓
ESP32
   ↓
micro-ROS
   ↓
ROS 2
```

The robot becomes fully integrated into the ROS 2 ecosystem.

---

# 7.3.7 Architecture for Future Chapters

The architecture developed in this chapter can support:

### Mobile Robots

```text
Nav2
```

---

### Manipulators

```text
MoveIt 2
```

---

### Mobile Manipulators

```text
Nav2
   +
MoveIt 2
   +
micro-ROS
```

This provides a complete hardware-software integration framework.

---

## Key Takeaways

✅ micro-ROS uses a Client-Agent architecture.

✅ The micro-ROS Client runs on the microcontroller.

✅ The micro-ROS Agent runs on a ROS 2 computer.

✅ DDS-XRCE enables lightweight communication for resource-constrained devices.

✅ The Agent bridges DDS-XRCE and the ROS 2 DDS network.

✅ Serial, Wi-Fi, and Ethernet communication are supported.

✅ The architecture enables seamless integration of embedded devices into ROS 2 robotic systems.

---

## Reflection Questions

1. What are the main components of the micro-ROS architecture?
2. What is the role of the micro-ROS Client?
3. What is the role of the micro-ROS Agent?
4. Why does micro-ROS use a Client-Agent architecture?
5. What is DDS-XRCE?
6. Why is DDS-XRCE more suitable for microcontrollers than standard DDS?
7. What communication transports are commonly used with micro-ROS?
8. How does the Agent connect a microcontroller to the ROS 2 ecosystem?

---

# 7.4 ESP32 and micro-ROS

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Describe the features of the ESP32 microcontroller.
2. Explain why ESP32 is commonly used in robotics projects.
3. Understand the role of ESP32 in a micro-ROS system.
4. Explain the software components required for ESP32 development.
5. Describe how an ESP32 communicates with ROS 2 through micro-ROS.
6. Understand the workflow for deploying micro-ROS applications on ESP32.

---

## Introduction

In the previous sections, we learned about:

- Embedded robotics
- micro-ROS
- Client-Agent architecture
- DDS-XRCE communication

The next step is to study a widely used microcontroller platform for robotics:

```text
ESP32
```

ESP32 is one of the most popular platforms for embedded robotics because it combines:

- Processing power
- Wireless connectivity
- Low cost
- Ease of development

When combined with micro-ROS, the ESP32 becomes a powerful bridge between ROS 2 software and physical robot hardware.

---

## What is ESP32?

ESP32 is a low-cost microcontroller developed by Espressif Systems.

It is designed for:

- Embedded systems
- Internet of Things (IoT)
- Robotics
- Wireless applications

---

### Typical ESP32 Features

✅ Dual-Core Processor

✅ Wi-Fi Connectivity

✅ Bluetooth Connectivity

✅ Multiple GPIO Pins

✅ PWM Support

✅ ADC Inputs

✅ UART Interfaces

✅ I2C and SPI Communication

These features make it suitable for robotics applications.

---

## Why Use ESP32 in Robotics?

Robotic systems frequently require:

```text
Motor Control
Sensor Acquisition
Wireless Communication
Real-Time Processing
```

ESP32 provides these capabilities on a compact and affordable platform.

---

### Advantages

✅ Low Cost

✅ Built-in Wi-Fi

✅ Large Community Support

✅ Extensive Documentation

✅ Excellent ROS Integration through micro-ROS

✅ Suitable for Mobile Robots

---

## ESP32 in a ROS 2 Robot

Consider a differential-drive robot.

```text
ROS 2 Computer
        ↓
micro-ROS Agent
        ↓
ESP32
        ↓
Motor Driver
        ↓
Motors
```

The ESP32 acts as the hardware controller.

---

## Responsibilities of ESP32

A typical ESP32 micro-ROS node may perform:

### Sensor Reading

```text
Encoder
IMU
Battery Voltage
Ultrasonic Sensor
```

---

### Actuator Control

```text
DC Motors
Servo Motors
LEDs
Relays
```

---

### Communication

```text
Publish Sensor Data

Receive ROS Commands
```

---

## ESP32 Hardware Overview

A simplified ESP32 architecture is shown below.

```text
ESP32
 ├── CPU
 ├── Memory
 ├── Wi-Fi
 ├── Bluetooth
 ├── GPIO
 ├── ADC
 ├── PWM
 ├── UART
 ├── SPI
 └── I2C
```

These interfaces allow the ESP32 to interact with a wide range of robotic hardware.

---

## Common Interfaces Used in Robotics

### GPIO

Used for:

```text
Switches
LEDs
Digital Sensors
```

---

### PWM

Used for:

```text
Motor Control
Servo Control
```

---

### I2C

Used for:

```text
IMU Sensors
Distance Sensors
Displays
```

---

### SPI

Used for:

```text
High-Speed Sensors
Displays
Communication Modules
```

---

### UART

Used for:

```text
Serial Communication
GPS Modules
micro-ROS Serial Transport
```

---

## Software Development Options

Several development environments support ESP32.

### Arduino IDE

Advantages:

✅ Easy to learn

✅ Beginner-friendly

✅ Large community

---

### PlatformIO

Advantages:

✅ Project management

✅ Professional workflow

✅ Advanced debugging

---

### ESP-IDF

Advantages:

✅ Native Espressif framework

✅ Maximum control

✅ Production-ready development

---

## ESP32 and micro-ROS

When running micro-ROS, the ESP32 becomes a micro-ROS Client.

Architecture:

```text
ESP32
     ↓
micro-ROS Client
     ↓
DDS-XRCE
     ↓
micro-ROS Agent
     ↓
ROS 2 System
```

This allows the ESP32 to operate like a ROS 2 node.

---

## Communication Modes

micro-ROS supports multiple transport methods.

### Serial Transport

```text
ROS 2 PC
      ↓
USB
      ↓
ESP32
```

Advantages:

✅ Simple

✅ Reliable

✅ Easy configuration

---

### Wi-Fi Transport

```text
ROS 2 PC
      ↓
Network
      ↓
ESP32
```

Advantages:

✅ Wireless

✅ Suitable for mobile robots

✅ Greater deployment flexibility

---

## Example Mobile Robot Architecture

```text
ROS 2 Computer
      ↓
Nav2
      ↓
cmd_vel
      ↓
micro-ROS Agent
      ↓
ESP32
      ↓
Motor Driver
      ↓
Wheel Motors
```

Feedback:

```text
Encoders
      ↓
ESP32
      ↓
micro-ROS
      ↓
ROS 2
```

This architecture forms the basis of many autonomous mobile robots.

---

## Program Workflow on ESP32

A typical micro-ROS application performs:

### Step 1

Initialize Wi-Fi or Serial transport.

---

### Step 2

Connect to micro-ROS Agent.

---

### Step 3

Create publishers and subscribers.

---

### Step 4

Read sensors.

---

### Step 5

Publish sensor data.

---

### Step 6

Receive ROS commands.

---

### Step 7

Control hardware.

---

## Example Application

Suppose an ESP32 controls a mobile robot.

Inputs:

```text
cmd_vel
```

Outputs:

```text
Motor Commands
```

Feedback:

```text
Encoder Data
```

Workflow:

```text
ROS 2
   ↓
ESP32 Subscriber
   ↓
Motor Controller
   ↓
Wheel Motion

Encoder
   ↓
ESP32 Publisher
   ↓
ROS 2
```

---

## Looking Ahead

Now that the hardware platform has been introduced, the next step is to learn how the ESP32 exchanges information with ROS 2.

The next section introduces:

```text
micro-ROS Communication
```

including:

- Publishers
- Subscribers
- Services
- Parameters

which enable the ESP32 to become an active participant in a ROS 2 system.

---

## Key Takeaways

✅ ESP32 is a powerful and affordable microcontroller for robotics.

✅ ESP32 provides Wi-Fi, Bluetooth, GPIO, PWM, ADC, UART, I2C, and SPI interfaces.

✅ ESP32 can function as a micro-ROS Client within a ROS 2 system.

✅ micro-ROS enables ESP32 devices to communicate with ROS 2 nodes.

✅ ESP32 commonly performs sensor acquisition and actuator control.

✅ Wi-Fi and serial communication are commonly used in robotics applications.

✅ ESP32 forms an important bridge between ROS 2 software and robot hardware.

---

## Reflection Questions

1. What is the ESP32?
2. Why is ESP32 commonly used in robotics?
3. What is the role of the ESP32 in a micro-ROS system?
4. What communication interfaces are available on the ESP32?
5. What is the difference between serial and Wi-Fi transport?
6. Why is ESP32 suitable for mobile robots?
7. How does ESP32 communicate with ROS 2?
8. What hardware tasks are typically performed by an ESP32?

---
# 7.5 micro-ROS Communication

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain how micro-ROS devices communicate within ROS 2 systems.
2. Create micro-ROS publishers and subscribers conceptually.
3. Understand service-based communication in micro-ROS.
4. Explain the role of parameters in embedded robotics applications.
5. Describe common communication workflows between ROS 2 computers and microcontrollers.
6. Understand how sensor and actuator data are exchanged through ROS topics.

---

## Introduction

One of the major advantages of micro-ROS is its ability to use familiar ROS 2 communication mechanisms.

Students have previously learned:

- Topics
- Publishers
- Subscribers
- Services
- Parameters

in ROS 2.

A major design goal of micro-ROS is to allow these same concepts to operate on microcontrollers.

As a result:

```text
ROS 2 Node
```

and

```text
micro-ROS Node
```

can communicate using common ROS interfaces.

---

## Communication in ROS-Based Robots

Consider a mobile robot.

Sensor data must travel from the robot hardware to ROS 2.

Commands must travel from ROS 2 back to the robot.

This creates a two-way communication system.

```text
Sensors
   ↓
ESP32
   ↓
ROS 2

ROS 2
   ↓
ESP32
   ↓
Actuators
```

micro-ROS enables this communication.

---

# 7.5.1 Publishers

## What is a Publisher?

A publisher sends information to a ROS topic.

### Definition

> A publisher is a ROS entity that sends messages to a topic.

---

## Publisher Workflow

```text
Sensor
   ↓
ESP32
   ↓
Publisher
   ↓
ROS Topic
```

---

## Example: Ultrasonic Sensor

```text
Ultrasonic Sensor
      ↓
Distance Measurement
      ↓
Publisher
      ↓
/range
```

Other ROS nodes can subscribe to the topic.

---

## Example: Encoder Publisher

```text
Encoder
    ↓
ESP32
    ↓
Publisher
    ↓
/odom
```

This information may be used by:

- Localization
- Navigation
- Monitoring systems

---

## Typical Published Data

Examples:

```text
Distance
```

```text
IMU
```

```text
Battery State
```

```text
Odometry
```

---

# 7.5.2 Subscribers

## What is a Subscriber?

A subscriber receives data from a ROS topic.

### Definition

> A subscriber is a ROS entity that receives messages from a topic.

---

## Subscriber Workflow

```text
ROS Topic
     ↓
Subscriber
     ↓
ESP32
     ↓
Hardware Action
```

---

## Example: LED Control

```text
ROS Topic
      ↓
ESP32 Subscriber
      ↓
LED ON/OFF
```

---

## Example: Motor Control

```text
cmd_vel
     ↓
ESP32 Subscriber
     ↓
Motor Driver
     ↓
Motors
```

This is one of the most common micro-ROS applications.

---

## Publisher and Subscriber Together

Two-way communication may occur simultaneously.

```text
Encoder
   ↓
Publisher
   ↓
ROS 2

ROS 2
   ↓
cmd_vel
   ↓
Subscriber
   ↓
Motors
```

This creates a complete control loop.

---

# 7.5.3 Services

## What is a Service?

Sometimes communication should occur only when requested.

This is handled using:

```text
Services
```

---

### Definition

> A service is a request-response communication mechanism within ROS 2.

---

## Service Workflow

```text
Request
   ↓
ESP32
   ↓
Response
```

---

## Example: Reset Encoder

Request:

```text
Reset Encoder?
```

Response:

```text
Encoder Reset Complete
```

---

## Example Applications

- Reset sensors
- Calibrate devices
- Start hardware
- Stop hardware

---

## Topics versus Services

| Topics | Services |
|----------|----------|
| Continuous communication | Request-response communication |
| Streaming data | Single transaction |
| Sensor data | Device commands |
| High frequency | On demand |

---

# 7.5.4 Parameters

## What are Parameters?

Parameters store configuration values.

Examples:

```text
Motor Gain
```

```text
Maximum Speed
```

```text
Sampling Rate
```

---

## Why Are Parameters Useful?

Without parameters:

```text
Code Change Required
```

for every modification.

With parameters:

```text
Configuration Updated
Without Reprogramming
```

---

## Example

```text
Wheel Radius
```

stored as a parameter.

The robot software can access and modify the value when necessary.

---

# 7.5.5 Communication Example: Mobile Robot

Consider a complete mobile robot architecture.

### Velocity Commands

```text
Nav2
  ↓
cmd_vel
  ↓
ESP32 Subscriber
```

---

### Motor Control

```text
ESP32
   ↓
Motor Driver
   ↓
Motors
```

---

### Feedback

```text
Encoders
   ↓
ESP32 Publisher
   ↓
odom
```

---

### Result

```text
ROS 2
 ↔
ESP32
 ↔
Hardware
```

This creates a complete closed-loop robotic system.

---

# 7.5.6 Common Robotics Communication Patterns

### Sensor Publisher

```text
Sensor
   ↓
Topic
```

---

### Actuator Subscriber

```text
Topic
   ↓
Actuator
```

---

### Service Command

```text
Request
   ↓
Action
   ↓
Response
```

---

### Configuration Parameter

```text
Parameter
   ↓
Runtime Configuration
```

---

## Relationship with Upcoming Sections

Now that communication concepts have been established, the next step is integrating real robot hardware.

The next sections will demonstrate how micro-ROS can be used to connect:

```text
Sensors
```

and

```text
Actuators
```

to ROS 2 systems using practical embedded robotics examples.

---

## Key Takeaways

✅ micro-ROS uses familiar ROS 2 communication concepts.

✅ Publishers send information to ROS topics.

✅ Subscribers receive information from ROS topics.

✅ Services provide request-response communication.

✅ Parameters provide configurable runtime settings.

✅ Publishers and subscribers form the basis of embedded ROS communication.

✅ micro-ROS enables bidirectional communication between ROS 2 and embedded hardware.

✅ Communication is the foundation of sensor integration and actuator control.

---

## Reflection Questions

1. What is a publisher?
2. What is a subscriber?
3. How does a micro-ROS publisher differ from a ROS 2 publisher?
4. What types of information are commonly published by embedded controllers?
5. When should services be used instead of topics?
6. What are parameters used for?
7. How does an ESP32 receive velocity commands from Nav2?
8. How does a mobile robot use publishers and subscribers to create a closed-loop control system?

---

# 7.6 Sensor Integration with micro-ROS

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the role of sensors in embedded robotic systems.
2. Interface sensors with an ESP32 running micro-ROS.
3. Publish sensor data to ROS 2 topics.
4. Identify common sensor message types used in ROS 2.
5. Understand how sensor information supports navigation and robot control.
6. Explain the complete sensor data flow from hardware to ROS 2 applications.

---

## Introduction

In the previous section, we learned how micro-ROS enables communication between:

```text
ROS 2
```

and

```text
Embedded Hardware
```

using:

- Publishers
- Subscribers
- Services
- Parameters

A major responsibility of embedded systems in robotics is collecting information from sensors.

Sensors allow robots to perceive:

- Their environment
- Their movement
- Their orientation
- Their internal status

Without sensors:

```text
Robot
  ↓
Cannot Perceive
Its Environment
```

In this section, we explore how sensors can be integrated with ROS 2 using micro-ROS and ESP32.

---

## Why Are Sensors Important?

Sensors provide the information required for robot decision-making.

Examples:

### Mobile Robots

Require:

```text
Encoders
IMU
LiDAR
```

for navigation.

---

### Service Robots

Require:

```text
Distance Sensors
Cameras
```

for obstacle detection.

---

### Industrial Robots

Require:

```text
Position Sensors
Force Sensors
```

for manipulation tasks.

---

## Sensor Integration Architecture

A typical sensor integration workflow is:

```text
Sensor
   ↓
ESP32
   ↓
micro-ROS Publisher
   ↓
ROS Topic
   ↓
ROS Application
```

Examples of ROS applications include:

- RViz
- Nav2
- Monitoring systems
- Control systems

---

## What is Sensor Integration?

Sensor integration refers to connecting physical sensors to a robotic system and making their data available to ROS 2.

### Definition

> Sensor integration is the process of acquiring sensor measurements and publishing them to ROS 2 applications through a communication framework such as micro-ROS.

---

# 7.6.1 Sensor Data Acquisition

## What is Data Acquisition?

Data acquisition is the process of reading measurements from a sensor.

Workflow:

```text
Physical Quantity
        ↓
Sensor
        ↓
ESP32
        ↓
Digital Data
```

Examples:

| Physical Quantity | Sensor |
|------------------|----------|
| Distance | Ultrasonic Sensor |
| Orientation | IMU |
| Rotation | Encoder |
| Battery Voltage | Voltage Sensor |

---

## General Workflow

```text
Sensor
   ↓
Read Value
   ↓
Process Data
   ↓
Publish Topic
```

This process repeats continuously while the robot operates.

---

# 7.6.2 Ultrasonic Sensors

## What is an Ultrasonic Sensor?

An ultrasonic sensor measures distance using sound waves.

Examples:

- HC-SR04
- JSN-SR04T

---

## Operating Principle

```text
Sound Pulse
      ↓
Obstacle
      ↓
Echo Returned
      ↓
Distance Calculated
```

---

## Applications

Used for:

- Obstacle detection
- Wall following
- Basic navigation
- Distance monitoring

---

## ROS Integration

Workflow:

```text
Ultrasonic Sensor
        ↓
ESP32
        ↓
micro-ROS Publisher
        ↓
/range
```

---

## Example Usage

```text
Robot
  ↓
Obstacle Detected
  ↓
Distance Published
```

A ROS 2 node can then react appropriately.

---

# 7.6.3 IMU Sensors

## What is an IMU?

An IMU (Inertial Measurement Unit) measures motion and orientation.

Typical measurements:

```text
Acceleration

Angular Velocity

Orientation
```

---

## Common IMUs

Examples:

- MPU6050
- MPU9250
- BNO055

---

## Applications

Used in:

- Localization
- Navigation
- Motion estimation
- Sensor fusion

---

## IMU Data Flow

```text
IMU
 ↓
ESP32
 ↓
micro-ROS Publisher
 ↓
/imu
```

---

## ROS Message Type

```text
sensor_msgs/msg/Imu
```

This message provides motion and orientation information to ROS 2 applications.

---

# 7.6.4 Wheel Encoders

## What is a Wheel Encoder?

An encoder measures wheel rotation.

Examples:

- Incremental encoders
- Quadrature encoders

---

## Applications

Encoders provide:

```text
Distance Travelled

Wheel Velocity

Odometry
```

---

## Encoder Workflow

```text
Wheel Rotation
       ↓
Encoder Pulses
       ↓
ESP32
       ↓
Odometry Calculation
```

---

## ROS Integration

```text
Encoder
    ↓
ESP32
    ↓
/odom
```

---

## Message Type

```text
nav_msgs/msg/Odometry
```

Odometry information is critical for:

- Localization
- Navigation
- Motion control

---

# 7.6.5 Battery Monitoring

## Why Monitor Batteries?

Robots rely on batteries for operation.

Low battery conditions may cause:

- Navigation failures
- Communication interruptions
- Hardware damage

---

## Battery Monitoring Workflow

```text
Battery
    ↓
Voltage Measurement
    ↓
ESP32
    ↓
ROS Topic
```

---

## Published Information

Examples:

```text
Battery Voltage

Battery Percentage

Battery State
```

---

## ROS Topic

```text
/battery_state
```

---

## Message Type

```text
sensor_msgs/msg/BatteryState
```

---

## Benefits

✅ Battery health monitoring

✅ Predictive maintenance

✅ Safer operation

✅ Autonomous charging systems

---

# 7.6.6 Sensor Fusion Overview

Modern robots often use multiple sensors simultaneously.

Example:

```text
IMU
 +
Encoder
 +
LiDAR
      ↓
Localization
```

---

## Why Use Multiple Sensors?

Each sensor has strengths and limitations.

| Sensor | Strength |
|----------|----------|
| IMU | Fast motion feedback |
| Encoder | Accurate wheel movement |
| LiDAR | Environmental awareness |
| Ultrasonic | Low-cost obstacle detection |

Combining sensors improves reliability.

---

## Sensor Fusion Architecture

```text
Sensors
     ↓
micro-ROS
     ↓
ROS 2 Topics
     ↓
Localization
     ↓
Navigation
```

---

# 7.6.7 Complete Sensor System Example

Consider a mobile robot.

### Hardware

```text
ESP32
 ├── IMU
 ├── Encoder
 ├── Battery Monitor
 └── Ultrasonic Sensor
```

---

### Published Topics

```text
/imu

/odom

/battery_state

/range
```

---

### ROS 2 Applications

```text
Localization
Navigation
Monitoring
Diagnostics
```

All use the sensor information provided through micro-ROS.

---

## Key Takeaways

✅ Sensor integration connects hardware measurements to ROS 2.

✅ ESP32 can publish sensor data through micro-ROS.

✅ Common sensors include ultrasonic sensors, IMUs, encoders, and battery monitors.

✅ Published sensor information is used by ROS 2 applications.

✅ Sensor data is essential for localization, navigation, and monitoring.

✅ Multiple sensors can be combined using sensor fusion techniques.

---

## Reflection Questions

1. What is sensor integration?
2. Why are sensors important in robotics?
3. How does an ultrasonic sensor measure distance?
4. What information does an IMU provide?
5. Why are wheel encoders important for navigation?
6. What ROS topic is commonly used for battery monitoring?
7. What is sensor fusion?
8. How does micro-ROS allow sensor data to be used in ROS 2 applications?

---

# 7.7 Actuator Control with micro-ROS

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the role of actuators in robotic systems.
2. Describe how micro-ROS controls actuators.
3. Differentiate between various actuator types.
4. Explain how ROS 2 commands are translated into hardware actions.
5. Control actuators using topics and subscribers.
6. Understand the relationship between micro-ROS, motor drivers, and physical hardware.

---

## Introduction

Sensors allow robots to observe the world.

Actuators allow robots to interact with the world.

Consider a mobile robot.

The robot receives:

```text
cmd_vel
```

but the wheels will not move until an actuator executes the command.

This creates the following pipeline:

```text
ROS 2 Command
       ↓
ESP32
       ↓
Actuator
       ↓
Physical Motion
```

In this section, we explore how actuators are integrated into robotic systems using micro-ROS.

---

## What is an Actuator?

An actuator is a device that converts electrical energy into physical motion or action.

### Definition

> An actuator is a hardware component that generates movement or performs an action in response to a control signal.

---

## Examples of Actuators

Common examples include:

### DC Motors

```text
Wheel Motion
```

---

### Servo Motors

```text
Angular Position Control
```

---

### LEDs

```text
Visual Indicators
```

---

### Relays

```text
Switching External Devices
```

---

### Linear Actuators

```text
Linear Motion
```

---

## Actuator Control Workflow

General architecture:

```text
ROS Topic
      ↓
micro-ROS Subscriber
      ↓
ESP32
      ↓
Control Signal
      ↓
Actuator
```

---

# 7.7.1 Digital Output Control

## What is Digital Output?

A digital output produces either:

```text
HIGH
```

or

```text
LOW
```

signals.

---

## Example: LED Control

Workflow:

```text
ROS Topic
      ↓
ESP32 Subscriber
      ↓
GPIO Output
      ↓
LED
```

---

### Commands

```text
ON
```

or

```text
OFF
```

This provides a simple example of actuator control.

---

## Applications

Examples:

- Status indicators
- Alarm systems
- Debugging
- Robot state visualization

---

# 7.7.2 Servo Motor Control

## What is a Servo Motor?

A servo motor is an actuator that moves to a specified angular position.

Example:

```text
0°
90°
180°
```

---

## Applications

Used in:

- Robot arms
- Camera gimbals
- Grippers

---

## Servo Workflow

```text
ROS Command
       ↓
ESP32
       ↓
PWM Signal
       ↓
Servo Position
```

---

## Example

```text
Desired Position
      ↓
90°
      ↓
Servo Moves
```

---

# 7.7.3 DC Motor Control

## What is a DC Motor?

A DC motor converts electrical energy into rotational motion.

It is commonly used for:

```text
Wheel Drive Systems
```

---

## Mobile Robot Example

```text
Left Motor
```

and

```text
Right Motor
```

drive the robot.

---

## Motor Control Inputs

Typically:

```text
Direction
```

and

```text
Speed
```

must be controlled.

---

## Motor Workflow

```text
cmd_vel
     ↓
ESP32
     ↓
Wheel Speeds
     ↓
Motor Driver
     ↓
Motors
```

---

# 7.7.4 Motor Drivers

## Why Use Motor Drivers?

Microcontrollers cannot supply sufficient current to drive motors directly.

Therefore:

```text
ESP32
```

controls

```text
Motor Driver
```

which powers the motor.

---

## Common Motor Drivers

Examples:

### TB6612FNG

Educational robots.

---

### BTS7960

High-current applications.

---

### Cytron MD10C

Mobile robots.

---

### Cytron MD13S

Differential-drive robots.

---

## Driver Architecture

```text
ESP32
   ↓
Motor Driver
   ↓
Motor
```

---

# 7.7.5 Velocity Control

## Velocity Commands

ROS 2 commonly uses:

```text
cmd_vel
```

for mobile robot movement.

---

## Message Type

```text
geometry_msgs/msg/Twist
```

---

## Example

```yaml
linear:
  x: 0.5

angular:
  z: 0.2
```

---

## ESP32 Processing

The ESP32 converts:

```text
Linear Velocity

Angular Velocity
```

into:

```text
Left Wheel Speed

Right Wheel Speed
```

for the motors.

---

# 7.7.6 Differential Drive Example

Complete ROS 2 architecture:

```text
Nav2
 ↓
cmd_vel
 ↓
micro-ROS Subscriber
 ↓
ESP32
 ↓
Motor Driver
 ↓
Wheel Motors
```

Robot motion occurs as a result of actuator control.

---

# 7.7.7 Closed-Loop Actuator Control

Advanced robotic systems use feedback.

Example:

```text
cmd_vel
      ↓
Motors
      ↓
Encoders
      ↓
Feedback
      ↓
ESP32
```

The controller adjusts motion continuously.

---

## Benefits

✅ Improved accuracy

✅ Better stability

✅ Reduced errors

✅ Reliable robot behaviour

---

# 7.7.8 Complete Robot Control Architecture

```text
Nav2
 ↓
cmd_vel
 ↓
ESP32
 ↓
Motor Driver
 ↓
Motors

Encoder Feedback
 ↓
ESP32
 ↓
Odometry
 ↓
ROS 2
```

This architecture forms the foundation of most ROS-enabled mobile robots.

---

## Key Takeaways

✅ Actuators convert commands into physical actions.

✅ micro-ROS subscribers receive commands from ROS 2.

✅ Common actuators include LEDs, servos, and DC motors.

✅ Motor drivers provide the required power for motor operation.

✅ Velocity commands are commonly received through `/cmd_vel`.

✅ ESP32 converts ROS commands into actuator control signals.

✅ Closed-loop control improves robot performance.

✅ Actuator control is essential for real robot operation.

---

## Reflection Questions

1. What is an actuator?
2. Why are actuators important in robotics?
3. How does a servo motor differ from a DC motor?
4. Why are motor drivers required?
5. What information is carried by `/cmd_vel`?
6. How does the ESP32 control actuators using micro-ROS?
7. What is closed-loop control?
8. Why is feedback important for actuator control?

---

# 7.8 Differential Drive Robot using micro-ROS

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain the architecture of a differential-drive robot.
2. Describe how micro-ROS is used in mobile robot control.
3. Explain the role of the `/cmd_vel` topic.
4. Convert velocity commands into wheel motions conceptually.
5. Publish odometry information from wheel encoders.
6. Understand the closed-loop architecture of a ROS-enabled mobile robot.
7. Integrate micro-ROS with Nav2 for real robot navigation.

---

## Introduction

In the previous sections, we learned how:

- Sensors can be integrated with ROS 2 using micro-ROS.
- Actuators can be controlled using ESP32-based systems.
- Publishers and subscribers enable communication between embedded devices and ROS 2.

The next step is to combine these concepts to build a complete mobile robot.

One of the most common robot configurations is the:

```text
Differential-Drive Robot
```

Examples include:

- TurtleBot
- Service robots
- Delivery robots
- Educational robots
- Autonomous Mobile Robots (AMRs)

This section explains how micro-ROS is used to connect ROS 2 navigation software with the physical hardware of a differential-drive robot.

---

## What is a Differential-Drive Robot?

A differential-drive robot is a mobile robot that moves using two independently controlled drive wheels.

General structure:

```text
Left Wheel

Robot Body

Right Wheel
```

Movement is achieved by changing the speed of each wheel.

---

## Basic Motion Principles

### Forward Motion

```text
Left Wheel  → →

Right Wheel → →
```

Both wheels rotate at the same speed.

---

### Reverse Motion

```text
← ← Left Wheel

← ← Right Wheel
```

Both wheels rotate backwards.

---

### Turn Left

```text
Left Wheel   Slow

Right Wheel  Fast
```

---

### Turn Right

```text
Left Wheel   Fast

Right Wheel  Slow
```

---

### Rotate in Place

```text
Left Wheel   Forward

Right Wheel  Backward
```

The robot rotates around its centre.

---

## Why Differential Drive is Popular

Differential-drive systems are widely used because they are:

✅ Simple

✅ Low cost

✅ Easy to control

✅ Suitable for indoor navigation

✅ Well supported by ROS 2

---

## Differential Drive Architecture

A complete differential-drive robot contains:

```text
ROS 2 Computer
       ↓
Nav2
       ↓
micro-ROS
       ↓
ESP32
       ↓
Motor Driver
       ↓
Wheel Motors
```

Feedback is provided through:

```text
Encoders
     ↓
ESP32
     ↓
ROS 2
```

---

## Role of micro-ROS

micro-ROS acts as the communication layer between ROS 2 and robot hardware.

The ESP32 receives:

```text
Velocity Commands
```

and produces:

```text
Motor Outputs
```

while simultaneously publishing:

```text
Encoder Data
```

and

```text
Odometry Information
```

---

# 7.8.1 Velocity Commands

## What is `/cmd_vel`?

ROS 2 mobile robots are commonly controlled using:

```text
/cmd_vel
```

which stands for:

```text
Commanded Velocity
```

---

## Message Type

```text
geometry_msgs/msg/Twist
```

---

## Linear Velocity

Represents forward or backward movement.

Example:

```yaml
linear:
  x: 0.50
```

Meaning:

```text
Move Forward
at 0.50 m/s
```

---

## Angular Velocity

Represents rotational movement.

Example:

```yaml
angular:
  z: 0.30
```

Meaning:

```text
Rotate
at 0.30 rad/s
```

---

## Typical Source of `/cmd_vel`

Commands may originate from:

### Keyboard Teleoperation

```text
teleop_twist_keyboard
```

---

### Navigation2 (Nav2)

```text
Planner
      ↓
Controller
      ↓
cmd_vel
```

---

### Custom ROS Nodes

```text
ROS Application
      ↓
cmd_vel
```

---

# 7.8.2 Receiving `/cmd_vel` on ESP32

The ESP32 subscribes to:

```text
/cmd_vel
```

using micro-ROS.

Workflow:

```text
ROS 2
   ↓
cmd_vel
   ↓
ESP32 Subscriber
```

---

## Subscriber Role

The subscriber receives:

```text
Linear Velocity

Angular Velocity
```

and converts them into wheel commands.

---

## Concept

Input:

```text
Linear Velocity

Angular Velocity
```

Output:

```text
Left Wheel Speed

Right Wheel Speed
```

---

# 7.8.3 Differential Drive Kinematics

To move the robot, wheel velocities must be calculated.

Inputs:

```text
Linear Velocity

Angular Velocity
```

Outputs:

```text
Left Wheel Velocity

Right Wheel Velocity
```

---

## Motion Concept

### Straight Motion

```text
Left Wheel = Right Wheel
```

---

### Turning Motion

```text
Left Wheel ≠ Right Wheel
```

---

### Rotation

```text
Left Wheel = -Right Wheel
```

---

## Example

Robot command:

```text
Move Forward
and Turn Left
```

may produce:

```text
Left Wheel  = 0.3 m/s

Right Wheel = 0.5 m/s
```

The robot follows a curved path.

---

# 7.8.4 Motor Driver Interface

The ESP32 does not directly power the motors.

Instead:

```text
ESP32
   ↓
Motor Driver
   ↓
Motors
```

is used.

---

## Responsibilities of the ESP32

### Determine Direction

```text
Forward

Backward
```

---

### Determine Speed

```text
PWM Output
```

---

### Send Driver Signals

```text
IN1
IN2
PWM
```

to the motor driver.

---

## Example Architecture

```text
cmd_vel
   ↓
ESP32
   ↓
Motor Driver
   ↓
DC Motors
```

---

# 7.8.5 Wheel Encoders

## Why Are Encoders Needed?

Commands alone do not indicate whether the robot actually moved.

Feedback is required.

This feedback is provided through:

```text
Wheel Encoders
```

---

## Encoder Workflow

```text
Wheel Rotation
       ↓
Encoder Pulses
       ↓
ESP32
```

---

## Information Obtained

Encoders provide:

```text
Distance Travelled

Wheel Speed

Robot Motion
```

---

## Closed-Loop Control

```text
Desired Motion
       ↓
Motor Control
       ↓
Robot Motion
       ↓
Encoder Feedback
```

The robot continuously monitors its behaviour.

---

# 7.8.6 Odometry Publishing

## What is Odometry?

Odometry is an estimate of robot motion based on wheel movement.

It describes:

```text
Robot Position

Robot Orientation

Robot Velocity
```

---

## Odometry Workflow

```text
Wheel Encoders
      ↓
ESP32
      ↓
Odometry Calculation
      ↓
/odom
```

---

## ROS Topic

```text
/odom
```

---

## Message Type

```text
nav_msgs/msg/Odometry
```

---

## Why Is Odometry Important?

Odometry is required for:

✅ Localization

✅ Navigation

✅ Mapping

✅ Path Planning

Without odometry:

```text
Robot Position
Unknown
```

---

# 7.8.7 Complete Control Loop

A complete differential-drive robot forms a closed-loop system.

```text
Nav2
 ↓
cmd_vel
 ↓
ESP32
 ↓
Motor Driver
 ↓
Motors
 ↓
Robot Motion
 ↓
Encoders
 ↓
ESP32
 ↓
Odometry
 ↓
ROS 2
```

This loop continuously repeats during robot operation.

---

# 7.8.8 Integration with Nav2

The ultimate goal is integration with autonomous navigation.

### Navigation Workflow

```text
Goal Pose
     ↓
Nav2
     ↓
Planner
     ↓
Controller
     ↓
cmd_vel
     ↓
ESP32
     ↓
Robot Motion
```

---

### Localization Workflow

```text
Encoders
     ↓
Odometry
     ↓
AMCL
     ↓
Robot Pose
```

---

### Result

```text
Autonomous Navigation
```

on a real robot.

---

## Real-World Applications

Differential-drive robots are commonly used in:

### Autonomous Delivery

```text
Indoor Delivery Robot
```

---

### Education

```text
TurtleBot
```

---

### Service Robotics

```text
Hospital Robot
```

---

### Research

```text
Autonomous Mobile Robot
```

---

## Key Takeaways

✅ Differential-drive robots use two independently controlled wheels.

✅ `/cmd_vel` is the standard ROS topic for velocity commands.

✅ ESP32 receives velocity commands through micro-ROS subscribers.

✅ Wheel velocities are derived from linear and angular velocity commands.

✅ Wheel encoders provide feedback for odometry estimation.

✅ Odometry is essential for localization and navigation.

✅ micro-ROS enables differential-drive robots to participate in ROS 2 ecosystems.

✅ Differential-drive architecture forms the foundation of many mobile robots.

---

## Reflection Questions

1. What is a differential-drive robot?
2. What information is contained in `/cmd_vel`?
3. How does the ESP32 use a `/cmd_vel` message?
4. Why are wheel encoders important?
5. What information is contained in odometry data?
6. Why is odometry required by Nav2?
7. How does micro-ROS support differential-drive robots?
8. Describe the complete control loop of a ROS-enabled mobile robot.

---

# 7.9 Real Robot Integration

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Explain how ROS 2 software is integrated with physical robot hardware.
2. Describe the architecture of a complete ROS-enabled robot.
3. Understand the flow of information between ROS 2, micro-ROS, sensors, and actuators.
4. Explain how Nav2 interacts with embedded systems.
5. Integrate sensors, actuators, and embedded controllers into a unified robotic platform.
6. Understand the software-hardware architecture of autonomous robots.

---

## Introduction

Throughout this chapter, students have learned:

- Embedded robotics
- micro-ROS
- ESP32 development
- Sensor integration
- Actuator control
- Differential-drive robots

The final step is bringing all these components together into a complete robotic system.

At this stage, the question becomes:

```text
How do all robot components
work together?
```

This section presents a complete real-world ROS 2 robot architecture.

---

## From Simulation to Real Robots

In previous chapters, robots existed primarily in simulation.

Example:

```text
Gazebo
```

with:

```text
URDF

Nav2

MoveIt 2
```

Simulation provides:

✅ Safe testing

✅ Rapid development

✅ Easy debugging

However, real robots require hardware integration.

---

## Real Robot Challenges

Physical robots introduce additional considerations:

### Hardware Constraints

```text
Motors
Sensors
Batteries
```

---

### Communication

```text
Networking
Wireless Connectivity
```

---

### Sensor Noise

```text
Real Measurements
```

are imperfect.

---

### Actuator Limitations

```text
Motors Have Limits
```

that simulations may not fully represent.

---

## Complete ROS Robot Architecture

A typical ROS-enabled mobile robot consists of:

```text
ROS 2 Computer
         ↓
micro-ROS Agent
         ↓
ESP32
         ↓
Hardware
```

Each layer has a specific responsibility.

---

# 7.9.1 High-Level Software Layer

## ROS 2 Computer

Runs:

```text
RViz

Nav2

MoveIt 2

Localization

SLAM
```

Responsibilities:

✅ Decision making

✅ Planning

✅ Visualization

✅ Monitoring

---

## Example

```text
Goal Pose
      ↓
Nav2
      ↓
Path Planning
```

The high-level layer determines what the robot should do.

---

# 7.9.2 Communication Layer

## micro-ROS Agent

The Agent forms the bridge between:

```text
ROS 2
```

and

```text
Embedded Hardware
```

---

## Workflow

```text
ROS 2
  ↓
Agent
  ↓
ESP32
```

The Agent handles communication transparently.

---

# 7.9.3 Embedded Control Layer

## ESP32 Controller

Responsibilities include:

### Sensor Acquisition

```text
IMU

Encoders

Battery
```

---

### Actuator Control

```text
Motors

Servos

Relays
```

---

### Embedded Processing

```text
Filtering

Control Logic
```

---

## Why Use an Embedded Controller?

The ESP32 provides:

✅ Real-time response

✅ Hardware access

✅ Reduced latency

✅ Efficient control

---

# 7.9.4 Sensor Layer

The robot may contain:

```text
LiDAR

IMU

Wheel Encoders

Battery Sensor

Ultrasonic Sensors
```

---

## Data Flow

```text
Sensor
   ↓
ESP32
   ↓
micro-ROS
   ↓
ROS 2
```

This allows ROS 2 applications to access hardware information.

---

# 7.9.5 Actuator Layer

Actuators provide physical action.

Examples:

```text
DC Motors

Servos

Robot Arms
```

---

## Command Flow

```text
ROS 2
   ↓
ESP32
   ↓
Motor Driver
   ↓
Actuator
```

Commands become physical motion.

---

# 7.9.6 Autonomous Navigation Architecture

Combining Nav2 and micro-ROS results in:

```text
Goal Pose
     ↓
Nav2
     ↓
cmd_vel
     ↓
ESP32
     ↓
Motor Driver
     ↓
Robot Motion
```

Feedback:

```text
Encoders
     ↓
Odometry
     ↓
Localization
```

The robot becomes capable of autonomous navigation.

---

# 7.9.7 Mobile Manipulator Architecture

Future robotic systems may combine:

```text
Navigation
```

and

```text
Manipulation
```

within a single platform.

Architecture:

```text
Nav2
  ↓
Mobile Base

MoveIt 2
  ↓
Robot Arm

ESP32
  ↓
Sensors and Actuators
```

---

## Example Workflow

```text
Navigate to Object
         ↓
Stop
         ↓
Move Arm
         ↓
Pick Object
```

Multiple subsystems work together.

---

# 7.9.8 System-Level Data Flow

The complete information flow can be summarized as:

```text
Sensors
   ↓
ESP32
   ↓
micro-ROS
   ↓
ROS 2

ROS 2
   ↓
Decisions
   ↓
Commands
   ↓
ESP32
   ↓
Actuators
```

This continuous cycle enables robot autonomy.

---

## Benefits of the Layered Architecture

✅ Modular design

✅ Easier debugging

✅ Hardware independence

✅ Scalability

✅ ROS ecosystem compatibility

---

## Example UTHM Mobile Robot Architecture

A mobile robot developed in this course may consist of:

```text
Laptop
  ↓
ROS 2

Wi-Fi
  ↓

ESP32

Sensors
  ├── IMU
  ├── Encoders
  └── Battery Monitor

Actuators
  ├── Motor Driver
  └── Wheel Motors
```

This architecture supports:

- Teleoperation
- Localization
- Navigation
- Autonomous missions

---

## Chapter Summary

In this chapter, students learned how embedded systems support ROS-enabled robotic platforms through the use of micro-ROS.

Key topics included:

- Embedded robotics
- micro-ROS architecture
- ESP32 integration
- ROS communication
- Sensor integration
- Actuator control
- Differential-drive robots
- Real robot integration

Together, these concepts bridge the gap between:

```text
ROS 2 Software
```

and

```text
Robot Hardware
```

---

## Key Takeaways

✅ Real robots require integration between software and hardware.

✅ micro-ROS enables microcontrollers to participate in ROS 2 systems.

✅ ESP32 acts as an embedded controller for sensors and actuators.

✅ Sensors publish data into ROS 2 through micro-ROS.

✅ Actuators receive commands from ROS 2 through micro-ROS.

✅ Differential-drive robots rely on velocity commands and encoder feedback.

✅ layered robot architectures improve scalability and maintainability.

✅ micro-ROS is an essential technology for real-world ROS 2 robotics applications.

---

## Reflection Questions

1. What are the major layers of a ROS-enabled robot architecture?
2. Why is an embedded controller needed in a robotic system?
3. How does micro-ROS connect ROS 2 to hardware?
4. What is the role of the ESP32 in a mobile robot?
5. How do sensors provide information to ROS 2 applications?
6. How do actuators receive commands from ROS 2?
7. What is the relationship between Nav2 and micro-ROS?
8. How does a complete ROS-enabled robot transform sensor data into physical actions?

---

# 7.10 Real-World Applications of micro-ROS

## Learning Outcomes

Upon completion of this section, students should be able to:

1. Identify real-world applications of micro-ROS.
2. Explain how micro-ROS is used in autonomous mobile robots.
3. Describe the role of micro-ROS in robotic manipulators.
4. Understand how micro-ROS supports industrial automation and IoT systems.
5. Explain the advantages of distributed robotic architectures.
6. Relate embedded robotics concepts to practical engineering applications.

---

## Introduction

Throughout this chapter, we have learned how micro-ROS enables communication between:

```text
ROS 2 Software
```

and

```text
Embedded Hardware
```

through:

- ESP32 microcontrollers
- Publishers and subscribers
- Sensors and actuators
- Embedded communication networks

By combining ROS 2 and embedded systems, robots can interact directly with the physical world.

This capability has made micro-ROS increasingly important in modern robotics, where many systems require reliable communication between high-level software and low-level hardware.

Examples include:

- Autonomous mobile robots
- Robot manipulators
- Industrial automation systems
- Agricultural robots
- Smart sensors
- IoT-enabled robotic systems

This section explores how micro-ROS is applied in real-world robotics applications.

---

## Why micro-ROS is Important

Modern robotic systems often contain multiple hardware devices.

Examples include:

```text
Motors

Encoders

IMUs

Battery Systems

Robot Arms

Safety Devices
```

Managing all these devices from a single computer can become complex.

micro-ROS provides a structured approach by allowing microcontrollers to participate directly in the ROS 2 ecosystem.

Example:

```text
ROS 2 Computer
      │
      ├── ESP32 (Drive System)
      ├── ESP32 (Manipulator)
      ├── ESP32 (Sensor Hub)
      └── ESP32 (Battery Monitor)
```

This architecture improves:

✅ Scalability

✅ Modularity

✅ Fault isolation

✅ System maintainability

---

# 7.10.1 Autonomous Mobile Robots

## Overview

Autonomous Mobile Robots (AMRs) are one of the most common applications of micro-ROS.

Examples include:

- Warehouse robots
- Delivery robots
- Hospital service robots
- Research robots
- Educational robots

These robots require continuous communication between:

```text
Navigation Software
```

and

```text
Robot Hardware
```

---

## AMR Architecture

```text
Nav2
 ↓
cmd_vel
 ↓
micro-ROS
 ↓
ESP32
 ↓
Motor Drivers
 ↓
Wheel Motors
```

Feedback:

```text
Encoders
 ↓
ESP32
 ↓
ROS 2
```

---

## Typical Responsibilities

### Motor Control

```text
Receive Velocity Commands
```

---

### Encoder Processing

```text
Wheel Feedback
```

---

### Battery Monitoring

```text
Battery Status
```

---

### Safety Functions

```text
Emergency Stop
```

---

## Benefits

✅ Real-time control

✅ Reliable navigation

✅ Modular architecture

✅ Reduced hardware costs

---

# 7.10.2 Robot Manipulators

## Overview

micro-ROS can also be used to control robotic manipulators.

In this architecture:

```text
MoveIt 2
```

handles motion planning, while micro-ROS manages low-level joint control.

---

## Manipulator Architecture

```text
MoveIt 2
      ↓
Trajectory
      ↓
micro-ROS
      ↓
ESP32
      ↓
Servo Motors
```

---

## Typical Tasks

### Joint Position Control

```text
Desired Angle
     ↓
Servo Motion
```

---

### Joint Feedback

```text
Joint States
```

published to ROS 2.

---

### Gripper Control

```text
Open Gripper

Close Gripper
```

---

## Benefits

✅ Distributed control

✅ Simplified wiring

✅ Modular hardware design

✅ Easy ROS integration

---

# 7.10.3 Smart Sensors

## Overview

micro-ROS enables sensors to become intelligent ROS-enabled devices.

Rather than simply generating electrical signals, sensors can publish ROS messages directly.

---

## Smart Sensor Architecture

```text
Sensor
   ↓
ESP32
   ↓
micro-ROS
   ↓
ROS Topic
```

---

## Examples

### IMU Node

Publishes:

```text
/imu
```

---

### Ultrasonic Sensor Node

Publishes:

```text
/range
```

---

### Environmental Sensor Node

Publishes:

```text
Temperature

Humidity

Pressure
```

---

## Benefits

✅ Standardized ROS messages

✅ Reusable sensor modules

✅ Simplified integration

✅ Distributed sensing systems

---

# 7.10.4 Industrial Automation

## Overview

Modern factories increasingly use ROS-based robotics and automation systems.

micro-ROS allows embedded devices to participate in industrial ROS networks.

---

## Example Architecture

```text
Factory Controller
        ↓
ROS 2
        ↓
micro-ROS Devices
```

---

## Applications

### Conveyor Control

```text
Sensor
   ↓
Conveyor System
```

---

### Automated Inspection

```text
Camera
 ↓
Processing
 ↓
Decision Making
```

---

### Material Handling

```text
Robot
  ↓
Product Transport
```

---

## Benefits

✅ Scalable systems

✅ Real-time responsiveness

✅ Standardized communication

✅ Easier maintenance

---

# 7.10.5 Agricultural Robotics

## Overview

Agriculture has become one of the fastest-growing areas of robotics.

micro-ROS supports many agricultural systems.

---

## Applications

### Environmental Monitoring

```text
Soil Moisture

Temperature

Humidity
```

---

### Autonomous Farm Vehicles

```text
Navigation
     ↓
Motor Control
```

---

### Precision Irrigation

```text
Sensor
   ↓
Decision
   ↓
Pump Control
```

---

## Benefits

✅ Low-power operation

✅ Wireless communication

✅ Distributed monitoring

✅ Large-area deployment

---

# 7.10.6 Internet of Things (IoT)

## Overview

micro-ROS combines robotics and IoT technologies.

Architecture:

```text
ROS 2
  ↓
Network
  ↓
ESP32 Devices
```

---

## Example Applications

### Smart Buildings

```text
Lighting
```

```text
Security Monitoring
```

---

### Smart Cities

```text
Environmental Monitoring
```

```text
Infrastructure Monitoring
```

---

### Research Platforms

```text
Distributed Sensors
```

```text
Robotic Networks
```

---

## Benefits

✅ Wireless communication

✅ Large-scale deployment

✅ Low-cost implementation

✅ High flexibility

---

# 7.10.7 Educational Robotics

## Overview

micro-ROS has become increasingly popular in robotics education.

A typical educational platform may include:

```text
Laptop
  +
ROS 2
  +
ESP32
  +
Mobile Robot
```

---

## Student Activities

Students can learn:

- Sensor integration
- Actuator control
- Embedded systems
- ROS communication
- Autonomous robotics

using affordable hardware platforms.

---

## Benefits for Education

✅ Low cost

✅ Easy experimentation

✅ Open-source ecosystem

✅ Industry-relevant skills

✅ Strong community support

---

# 7.10.8 Future Trends

The future of robotics increasingly relies on distributed intelligent systems.

Future robots will likely combine:

```text
Artificial Intelligence
```

```text
Cloud Computing
```

```text
ROS 2
```

```text
Embedded Robotics
```

into unified systems.

micro-ROS provides an important foundation for these future applications.

---

## Summary of Applications

| Application Area | Example Use of micro-ROS |
|-----------------|--------------------------|
| Mobile Robots | Motor control and odometry |
| Robot Arms | Servo and gripper control |
| Smart Sensors | ROS-enabled sensor nodes |
| Industrial Automation | Production equipment control |
| Agriculture | Environmental monitoring |
| IoT Systems | Distributed embedded devices |
| Education | Student robotics platforms |

---

## Key Takeaways

✅ micro-ROS is widely used in real-world robotics applications.

✅ Autonomous mobile robots use micro-ROS for embedded control and sensor integration.

✅ Robot manipulators can use micro-ROS for low-level joint and gripper control.

✅ Smart sensors can publish ROS messages directly into ROS 2 systems.

✅ Industrial automation systems benefit from distributed embedded architectures.

✅ micro-ROS supports both robotics and IoT applications.

✅ Educational robotics platforms commonly use ESP32 and micro-ROS.

✅ micro-ROS provides the foundation for scalable, ROS-enabled robotic systems.

---

## Reflection Questions

1. Why is micro-ROS important in modern robotics?
2. How is micro-ROS used in autonomous mobile robots?
3. How can micro-ROS support robotic manipulators?
4. What is a smart sensor?
5. How does micro-ROS contribute to industrial automation?
6. Why is micro-ROS suitable for agricultural robotics?
7. How does micro-ROS support IoT applications?
8. What advantages does a distributed robotic architecture provide?