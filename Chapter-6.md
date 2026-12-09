# Robot Manipulation & MoveIt 2 Fundamentals

## Learning Outcomes
Upon completing this chapter, students will be able to:
1. Differentiate between robot mobility (**Nav2**) and physical manipulation (**MoveIt 2**).
2. Identify manipulator mechanical components (links, joints, kinematic chains, end-effectors) and evaluate Degrees of Freedom (DOF) and workspace limits.
3. Contrast Forward Kinematics (FK) and Inverse Kinematics (IK), including practical challenges such as multiple solutions, joint limits, and singularities.
4. Explain the MoveIt 2 software architecture (`move_group`, Planning Scene, Allowed Collision Matrix, OMPL planners, and `ros2_control` execution).
5. Use core MoveIt 2 tools—the **MoveIt Setup Assistant**, **RViz MotionPlanning Plugin**, and **MoveGroup APIs**—to configure, simulate, and execute pick-and-place operations.

---

## 6.1 From Mobility to Manipulation

In Chapter 5, **Nav2** enabled a mobile robot to map, localize, and navigate autonomously to a target location. However, navigation only answers *"Where should the robot go?"*—it cannot physically interact with objects once the robot arrives. **Robot manipulation** solves *"How does the robot physically interact with its environment?"* through reaching, grasping, lifting, transporting, and placing items.

Modern robotics applications in warehousing, assembly lines, healthcare delivery, and precision agriculture combine mobile bases with robotic manipulators to perform end-to-end tasks.

| Feature | Navigation (Nav2) | Manipulation (MoveIt 2) |
| :--- | :--- | :--- |
| **Primary Hardware** | Mobile Robot Base | Robotic Arm / Manipulator |
| **Core Objective** | Move robot through an environment | Position and orient an end-effector |
| **Planning Domain** | 2D/3D Map Path Planning | Joint-Space & Cartesian Motion Planning |
| **Environment Model** | 2D/3D Costmaps | Planning Scene (3D Collision Objects) |
| **Safety Mechanism** | Obstacle Avoidance | Self & Environment Collision Checking |
| **Execution Interface** | `cmd_vel` $\rightarrow$ Diff Drive Controller | Trajectories $\rightarrow$ `JointTrajectoryController` |

---

## 6.2 Manipulator Fundamentals

### Mechanical Structure & Kinematic Chains
A **manipulator** is an open serial kinematic chain of rigid **links** connected by movable **joints**, extending from a fixed or mobile `base_link` to an **end-effector**. Just as in Chapter 4, this structure is defined in ROS 2 using **URDF** and broadcast via **TF2**.

* **Links:** Rigid structural bodies (e.g., `upper_arm_link`, `forearm_link`) that determine the robot's physical reach and mechanical stiffness.
* **Joints:** Connections between links that enable relative motion:
  * **Fixed:** Zero motion; used for mounting sensors or rigid brackets.
  * **Revolute:** Rotational motion around an axis (e.g., shoulder, elbow, and wrist joints).
  * **Prismatic:** Linear sliding motion along an axis.
* **End-Effectors:** The task-specific tool attached to the wrist—such as parallel-jaw grippers, vacuum suction cups, welding torches, or spray guns.

### Degrees of Freedom (DOF) & Workspace
A **Degree of Freedom (DOF)** is an independent parameter defining the robot's configuration. In serial manipulators, each independently actuated joint typically adds **1 DOF**.

| Manipulator Type | DOF | Motion & Pose Capability | Typical Use Cases |
| :--- | :--- | :--- | :--- |
| **Planar / Simple Arm** | 2-DOF | Planar movement only; no independent orientation control. | Basic sorting, drawing, introductory labs. |
| **Course Lab Arm** | 4-DOF | Reaches 3D positions with basic wrist/gripper pitch control. | Educational MoveIt 2 labs & pick-and-place. |
| **Industrial Arm** | 6-DOF | Full 3D pose control: Position ($X, Y, Z$) + Orientation ($\text{Roll, Pitch, Yaw}$). | Welding, assembly, packaging (e.g., UR5). |
| **Redundant Arm** | 7+ DOF | Extra joints allow multiple postures for the exact same end-effector pose. | Obstacle avoidance, human-robot collaboration. |

The **workspace** is the total 3D volume reachable by the end-effector, bounded by link lengths, joint rotation limits, and total DOF. Within this volume, the **dexterous workspace** is the subset of points the end-effector can reach from multiple approach orientations.

---

## 6.3 Robot Kinematics

Kinematics models the geometric relationship between joint motion and end-effector motion without considering forces or torques.

![Forward vs Inverse Kinematics](https://github.com/ros-uthm/course/blob/main/Figure1.jpeg)
> **Figure 1: Forward vs. Inverse Kinematics & Kinematic Challenges**  

### Forward Kinematics (FK) vs. Inverse Kinematics (IK)

| Aspect | Forward Kinematics (FK) | Inverse Kinematics (IK) |
| :--- | :--- | :--- |
| **Known Input** | Joint angles $(\theta_1, \theta_2, \dots, \theta_n)$ | Target end-effector pose $(x, y, z, \text{Roll, Pitch, Yaw})$ |
| **Calculated Output** | Resulting end-effector pose | Required joint angles $(\theta_1, \theta_2, \dots, \theta_n)$ |
| **Solution Nature** | Unique, direct mathematical solution | Complex; may have multiple solutions or none |
| **ROS 2 / MoveIt 2 Role** | Used by `robot_state_publisher` to update TF2 frames | Used by `move_group` to convert target poses into joint goals |

### Practical IK Challenges
1. **Multiple Solutions:** A single target coordinate can often be reached using different arm postures (e.g., *elbow-up* vs. *elbow-down*). Motion planners select the configuration that best avoids obstacles and minimizes joint travel.
2. **Workspace & Joint Limits:** If a target lies outside the arm's reach or requires a joint to exceed its mechanical limits (e.g., $\pm 90^\circ$), IK fails to find a valid solution.
3. **Singularities:** Configurations—such as a fully outstretched arm—where two or more joint axes align and the manipulator loses degrees of freedom in certain directions. Near singularities, small Cartesian movements require extreme joint velocities, causing unstable motion.

---

## 6.4 MoveIt 2 Architecture & Motion Pipeline

**MoveIt 2** is the official manipulation framework for ROS 2. It acts as the planning layer between high-level task goals and low-level hardware controllers (`ros2_control`).

![MoveIt 2 Architecture](https://github.com/ros-uthm/course/blob/main/Figure%20Robot%20Manipulator.jpeg)
> **Figure 2: MoveIt 2 Architecture, Planning Scene & Trajectory Execution**  

### Core Architectural Components

1. **`move_group` Node:** The central coordinator that integrates the robot's **URDF** (kinematics/geometry) and **SRDF** (semantic groups/collision rules), processes sensor updates, invokes IK solvers and planners, and exposes ROS 2 actions/services to user code and RViz.
2. **Planning Scene & Collision Checking:** A real-time virtual model of the robot and its workspace used to validate every candidate trajectory before execution.
   * **Visual vs. Collision Geometry:** Detailed CAD meshes are used for RViz display, while simplified primitive shapes (**boxes, cylinders, spheres**) are used for fast real-time collision math.
   * **Self-Collision & Allowed Collision Matrix (ACM):** MoveIt 2 checks that arm links do not intersect one another. The **ACM** defines pairs of links (such as adjacent joints) that are permitted to touch or remain close, eliminating false collision errors and speeding up planning.
   * **Environment Collisions:** Static obstacles (tables, walls) and dynamic objects are added to the Planning Scene as `CollisionObject` entries so the planner routes around them.
 
![Planning Scene and ACM](https://github.com/ros-uthm/course/blob/main/Figure3.jpeg)
> **Figure 3: Planning Scene Monitor, Primitive Collision Geometry & Allowed Collision Matrix (ACM)** 

3. **Motion Planning & Trajectories:** MoveIt 2 relies on the **Open Motion Planning Library (OMPL)**—using sampling-based algorithms such as **RRT** (Rapidly-Exploring Random Trees) and **PRM** (Probabilistic Roadmaps)—to compute collision-free paths.
   * **Joint-Space Planning:** Interpolates directly between start and goal joint configurations; fast and ideal for large transit motions.
   * **Cartesian Planning:** Constrains the end-effector to follow a straight line in $(X, Y, Z)$ space; essential for precise vertical approaches and lifts during grasping.
   * **Trajectory Generation:** Converts a geometric path into a time-parameterized **trajectory** containing joint positions, velocities, and accelerations at discrete timestamps.
4. **Execution via `ros2_control`:** MoveIt 2 does not drive motors directly. Instead:
   * `joint_state_broadcaster` reads actuator encoders/simulation states and publishes live joint angles to `/joint_states` so MoveIt 2 knows the arm's current pose.
   * `joint_trajectory_controller` receives the planned trajectory from `move_group` and synchronizes multi-joint motor commands in **Gazebo** or on **real hardware**.

---

## 6.5 Essential MoveIt 2 Tools for Students

To configure, visualize, and program a manipulator in ROS 2, students work with four primary MoveIt 2 tools:

| Tool | Role | Key Student Tasks |
| :--- | :--- | :--- |
| **MoveIt Setup Assistant** | GUI configuration wizard that generates a `*_moveit_config` ROS 2 package from a URDF. | Generate the **SRDF**, compute the Self-Collision Matrix (ACM), define planning groups (`arm`, `gripper`), save named poses (`home`, `ready`), and configure `ros2_control` interfaces. |
| **RViz MotionPlanning Plugin** | Interactive 3D visualization and testing dashboard. | Drag interactive markers to set goal poses, preview planned paths before moving the robot, inspect collision warnings, and insert box obstacles into the Planning Scene. |
| **MoveGroup API (`moveit_py` / C++)** | High-level programming interface for autonomous scripts. | Command joint or pose targets in code, compute Cartesian paths, attach/detach grasped objects in the Planning Scene, and trigger trajectory execution. |
| **MoveIt Task Constructor (MTC)** | Hierarchical multi-stage planning framework. | Chain dependent pick-and-place stages together (*Approach $\rightarrow$ Grasp $\rightarrow$ Lift $\rightarrow$ Place $\rightarrow$ Retreat*) and debug individual stage failures. |

### Standard Student Workflow
1. **Configure:** Run `ros2 launch moveit_setup_assistant setup_assistant.launch.py`, load your 4-DOF manipulator URDF, define the `arm` and `gripper` groups, generate the ACM, and export the config package.
2. **Launch & Visualize:** Start your robot simulation (Gazebo + `ros2_control`) alongside `move_group` and RViz (`demo.launch.py`).
3. **Plan & Execute:** Drag the RViz interactive marker to a target pose, click **Plan** to verify a collision-free trajectory, and click **Execute** to drive the arm.

---

## 6.6 Pick-and-Place Operations

A complete pick-and-place task integrates kinematics, Planning Scene updates, and mixed joint/Cartesian planning into six structured phases:

1. **Pre-Grasp (Approach):** Move the arm to an offset pose slightly above the target object using fast **joint-space planning** to avoid colliding with the table.
2. **Grasp:** Open the gripper, descend along a straight-line **Cartesian path** to the grasp pose, and close the gripper. **Attach** the object to the gripper link in the Planning Scene so MoveIt 2 accounts for the object's size during transport.
3. **Lift (Post-Grasp):** Execute a vertical Cartesian lift to clear the table surface cleanly.
4. **Transport:** Plan a collision-free joint-space trajectory from the pickup zone to a pre-place pose above the destination.
5. **Place:** Lower the object via a Cartesian path, open the gripper to release it, and **detach** the object from the Planning Scene.
6. **Retreat:** Lift away from the placed object and return to the `home` configuration.

---

## Chapter Review & Troubleshooting

### Quick Troubleshooting Guide

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| **Planning fails immediately** | Target pose is outside the 4-DOF workspace, violates joint limits, or intersects an obstacle. | Move the target closer, adjust wrist pitch, or inspect obstacles in the RViz Planning Scene. |
| **Plan succeeds in RViz, but arm does not move** | `joint_trajectory_controller` or `joint_state_broadcaster` is inactive or misconfigured. | Run `ros2 control list_controllers` and verify both controllers are `active`. |
| **Arm passes through the table** | Table is missing from the Planning Scene or links lack `<collision>` tags in URDF. | Add the table as a `CollisionObject` and verify URDF `<collision>` primitives. |
| **Self-collision error at valid poses** | Missing or outdated Allowed Collision Matrix (ACM) in the SRDF. | Re-run the Self-Collision step in the **MoveIt Setup Assistant**. |

### Reflection Questions
1. Why does a 6-DOF manipulator achieve full 3D position and orientation control, whereas a 4-DOF arm has orientation constraints?
2. How does MoveIt 2 use both Forward Kinematics and Inverse Kinematics during a single pick-and-place cycle?
3. Why does MoveIt 2 use simplified primitive shapes (boxes/cylinders) instead of high-resolution CAD meshes for collision checking?
4. What is the purpose of attaching and detaching an object in the Planning Scene during a pick-and-place sequence?
5. Explain the division of responsibility between `move_group` and `ros2_control` when executing a trajectory.

## 🌐 Interactive Learning Resource

Enhance your understanding of Chapter 6 through an interactive learning experience that supports self-paced study, revision, and active engagement with MoveIt 2 and robot manipulation concepts.

### 🔗 Access the Interactive Lecture Notes

https://sites.google.com/uthm.edu.my/chapter6interactivelecturenote/full-page-embed

This resource complements the **ROS 2 UTHM Course Wiki – Chapter 6: Robot Manipulation** and provides an engaging environment for students to explore, review, and reinforce fundamental concepts in robot manipulation, including kinematics, motion planning, inverse kinematics, collision checking, path execution, and MoveIt 2 integration.

💡 **Recommended:** Use this resource before class for preparation, during class for active learning, and after class for revision and assessment preparation.