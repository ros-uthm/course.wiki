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

- Robot modelling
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

> An embedded system is a specialised computing system designed to perform dedicated functions within a larger mechanical or electrical system.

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

- Smart watches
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