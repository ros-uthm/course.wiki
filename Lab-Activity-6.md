# Robot Manipulation Using MoveIt 2

## Course Information

| Item | Details |
| :--- | :--- |
| **Course** | BEE41603 Robot Operating System |
| **Platform** | Ubuntu 24.04 / ROS 2 Jazzy |
| **Manipulation Framework** | MoveIt 2 |
| **Simulation / Visualization** | RViz2 (`ros2_control` Mock Hardware) & Gazebo Harmonic |
| **Duration** | 3 Hours |

### Learning Outcomes
Upon completion of this laboratory activity, students will be able to:
1. Configure and inspect a MoveIt 2 package (`SRDF`, Allowed Collision Matrix, and planning groups) using the **MoveIt Setup Assistant**.
2. Verify kinematic chains, TF2 frames, and `ros2_control` interfaces for a 4-DOF manipulator.
3. Execute joint-space, pose-goal (with approximate IK), and Cartesian motion plans in **RViz2**.
4. Configure static obstacles and attach/detach dynamic collision objects in the **Planning Scene**.
5. Automate a multi-stage pick-and-place sequence using the **MoveIt 2 Python API (`moveit_py`)**.

### Assessment Mapping

| Domain | Description | Marks | Weight |
| :--- | :--- | :---: | :---: |
| **P4** | Perform manipulator configuration, motion planning, and scripting tasks | 10 | 5% |
| **C4** | Analyze kinematic constraints, collision checking, and planning behavior | 4 | 2% |
| **A3** | Code quality, documentation, and professional practice | 4 | 2% |
| **Total** | | **18** | **9%** |

---

## System Architecture Overview

This lab uses the course's **4-DOF simulated manipulator** (`base_link` $\rightarrow$ `shoulder_joint` $\rightarrow$ `upper_arm_link` $\rightarrow$ `elbow_joint` $\rightarrow$ `forearm_link` $\rightarrow$ `wrist_joint` $\rightarrow$ `wrist_link` $\rightarrow$ `gripper_joint` $\rightarrow$ `gripper_link`).

```text
MoveIt Setup Assistant (URDF ─▶ SRDF + ACM)
       │
       ▼
RViz2 / moveit_py Script ──▶ move_group (IK + OMPL + Collision Check) ──▶ ros2_control ──▶ Robot Arm
```

---

## Part A: MoveIt Setup Assistant & System Inspection (20 mins)

Before planning motions, inspect how MoveIt 2 defines planning groups and self-collision rules from the robot's URDF.

1. Launch the **MoveIt Setup Assistant**:
   ```bash
   ros2 launch moveit_setup_assistant setup_assistant.launch.py
   ```
2. Click **Edit Existing MoveIt Configuration Package** and load `robot_arm_moveit_config`.
3. Inspect the **Self-Collisions** tab (Allowed Collision Matrix), **Planning Groups** (`arm` and `gripper`), and **Robot Poses** (`home`, `open`, `close`), then close the Setup Assistant.
4. Launch the MoveIt 2 demo environment in RViz2:
   ```bash
   ros2 launch robot_arm_moveit_config demo.launch.py
   ```
5. In a second terminal, verify that `ros2_control` and TF2 are active:
   ```bash
   ros2 control list_controllers
   ros2 topic echo /joint_states --once
   ```

* **Task A1:** Capture a screenshot showing the **Self-Collisions (ACM)** matrix in MoveIt Setup Assistant and the active `joint_trajectory_controller` output in your terminal.
* **Analysis Question A (C4):** Why does the Setup Assistant mark adjacent links (e.g., `upper_arm_link` and `forearm_link`) as *Disabled/Allowed* in the Allowed Collision Matrix, and what would happen during motion planning if the ACM were empty?

---

## Part B: Forward Kinematics & Joint-Space Planning (25 mins)

1. In the RViz2 **MotionPlanning** panel, go to the **Joints** tab and move `shoulder_joint`, `elbow_joint`, and `wrist_joint` individually. Observe how `/tf` updates the `gripper_link` pose in real time via Forward Kinematics.
2. Go to the **Planning** tab:
   * Set **Start State** to `current` and **Goal State** to `home`. Click **Plan & Execute**.
   * Set **Goal State** to `<random valid>` (or enter custom joint angles in the **Joints** tab), click **Plan** to preview the orange ghost trajectory, and click **Execute**.

* **Task B1:** Provide a screenshot showing a planned joint-space trajectory (with the trajectory trail enabled under *MotionPlanning $\rightarrow$ Planned Path $\rightarrow$ Show Trail*).
* **Analysis Question B (C4):** Compare the end-effector path during a **joint-space plan** versus a straight line in Cartesian space. Why does MoveIt 2 generate a time-parameterized trajectory rather than commanding the motors to jump directly to the goal angles?

---

## Part C: Pose-Goal Planning & 4-DOF IK Constraints (30 mins)

Because our lab manipulator has **4 Degrees of Freedom** (3 positioning joints + 1 wrist pitch joint), it cannot reach arbitrary 3D roll and yaw orientations.

1. In the RViz2 **MotionPlanning $\rightarrow$ Context** tab, ensure **Allow Approximate IK Solutions** is checked (if supported by your kinematics solver).
2. Drag the 3D **Interactive Marker** at the `gripper_link` to a reachable position in front of the base, keeping the gripper aligned with the arm's plane.
3. Click **Plan** and **Execute**.
4. Next, drag the interactive marker far outside the arm's reach, or twist its **Roll/Yaw** ring $90^\circ$ sideways, and click **Plan**. Observe the terminal log output.

* **Task C1:** Capture two screenshots: (1) a successful pose-goal execution, and (2) the terminal/RViz2 error when requesting an unreachable pose or unsupported orientation.
* **Analysis Question C (C4):** Explain why a 4-DOF manipulator fails exact 6-DOF Inverse Kinematics when commanded to twist its gripper roll/yaw, whereas a 6-DOF industrial arm (such as a UR5) succeeds.

---

## Part D: Collision-Aware Planning in the Planning Scene (30 mins)

1. In the RViz2 **MotionPlanning** panel, open the **Scene Objects** tab.
2. Under **Add/Remove Scene Object**, insert a **Box** (`size: 0.30 x 0.05 x 0.25 m`) positioned directly between the arm's current pose and a target pose on the opposite side. Click **Publish** to update the Planning Scene.
3. Move the interactive marker to the target pose behind the box obstacle.
4. Click **Plan** and observe how the **OMPL (RRTConnect)** planner routes the trajectory over or around the obstacle.

* **Task D1:** Capture a screenshot showing the green collision object in the Planning Scene and the collision-free trajectory curving around it.
* **Analysis Question D (C4):** Why does MoveIt 2 use simplified geometric primitives (boxes and cylinders) for collision checking instead of the robot's detailed CAD meshes, and why must you click **Publish** after editing Scene Objects in RViz2?

---

## Part E: Pick-and-Place Challenge (RViz2 + Python API) (75 mins)

### Scenario
A target cube (`0.04 x 0.04 x 0.04 m`) sits on a workstation table (`0.60 x 0.60 x 0.02 m` at $z = -0.01\text{ m}$). You must pick up the cube, transport it over a small divider obstacle, place it at a target zone, and return to `home`.

### Stage 1: Interactive Pick-and-Place with Object Attachment (RViz2)
1. Add the **Table** (`Box`) and **Target Cube** (`Box`, named `target_cube`) in the **Scene Objects** tab and click **Publish**.
2. Set the `gripper` planning group to `open` and click **Plan & Execute**.
3. Move the `arm` group to a **Pre-Grasp** pose $5\text{ cm}$ above `target_cube`, then descend vertically to the **Grasp** pose (enable **Use Cartesian Path** in the Planning tab for the vertical descent).
4. Set the `gripper` group to `close` and execute.
5. **Attach the Object:** In the **Scene Objects** tab, select `target_cube` and click **Attach** (attaching it to `gripper_link`). Notice the cube turns purple—MoveIt 2 now treats the cube as part of the robot for collision checking.
6. Lift vertically (Cartesian path), transport the cube to the drop-off zone, open the gripper, **Detach** `target_cube`, and return the arm to `home`.

### Stage 2: Automated Pick-and-Place Script (`moveit_py`)
Create a ROS 2 Python node `pick_and_place_node.py` inside your workspace package that automates the sequence above using `MoveItPy`:

```python
#!/usr/bin/env python3
import time
import rclpy
from rclpy.logging import get_logger
from moveit.planning import MoveItPy
from geometry_msgs.msg import PoseStamped

def plan_and_execute(robot, planning_component, logger, single_plan_parameters=None):
    """Helper function to plan and execute a motion trajectory."""
    plan_result = planning_component.plan(single_plan_parameters=single_plan_parameters)
    if plan_result:
        logger.info("Plan succeeded. Executing trajectory...")
        robot.execute(plan_result.trajectory, controllers=[])
        return True
    logger.error("Planning failed!")
    return False

def create_pose_stamped(frame_id, x, y, z, qx, qy, qz, qw):
    """Helper function to construct a PoseStamped message."""
    pose = PoseStamped()
    pose.header.frame_id = frame_id
    pose.pose.position.x = x
    pose.pose.position.y = y
    pose.pose.position.z = z
    pose.pose.orientation.x = qx
    pose.pose.orientation.y = qy
    pose.pose.orientation.z = qz
    pose.pose.orientation.w = qw
    return pose

def main():
    rclpy.init()
    logger = get_logger("pick_and_place_node")

    # Initialize MoveItPy instance
    robot = MoveItPy(node_name="moveit_py_pick_place")
    arm = robot.get_planning_component("arm")
    gripper = robot.get_planning_component("gripper")

    # 1. Move to Home and Open Gripper
    arm.set_start_state_to_current_state()
    arm.set_goal_state(configuration_name="home")
    plan_and_execute(robot, arm, logger)

    gripper.set_start_state_to_current_state()
    gripper.set_goal_state(configuration_name="open")
    plan_and_execute(robot, gripper, logger)

    # 2. Define Pre-Grasp and Grasp Poses (adjust coordinates for your 4-DOF arm)
    pre_grasp_pose = create_pose_stamped("base_link", 0.20, 0.00, 0.15, 0.0, 0.707, 0.0, 0.707)
    grasp_pose = create_pose_stamped("base_link", 0.20, 0.00, 0.08, 0.0, 0.707, 0.0, 0.707)
    place_pose = create_pose_stamped("base_link", 0.00, 0.20, 0.12, 0.0, 0.707, 0.0, 0.707)

    # 3. Move to Pre-Grasp Pose
    arm.set_start_state_to_current_state()
    arm.set_goal_state(pose_stamped_msg=pre_grasp_pose, pose_link="gripper_link")
    plan_and_execute(robot, arm, logger)

    # 4. TODO: Descend to grasp_pose, close gripper, transport to place_pose, open gripper, and return home
    # arm.set_start_state_to_current_state()
    # arm.set_goal_state(pose_stamped_msg=grasp_pose, pose_link="gripper_link")
    # plan_and_execute(robot, arm, logger)

    time.sleep(1.0)
    rclpy.shutdown()

if __name__ == "__main__":
    main()
```

* **Task E1:** Complete `pick_and_place_node.py` to execute a full pick-and-place cycle (Pre-Grasp $\rightarrow$ Grasp $\rightarrow$ Close Gripper $\rightarrow$ Lift $\rightarrow$ Transport $\rightarrow$ Place $\rightarrow$ Open Gripper $\rightarrow$ Home). Include your commented Python code and screenshots of the **attached (purple) cube during transport** and final placement.
* **Analysis Question E (C4):** Why is attaching `target_cube` to `gripper_link` in the Planning Scene essential during the transport phase, and why should the final grasp approach use a **Cartesian path** instead of standard OMPL joint-space planning?

---

## Self-Directed Troubleshooting

| Issue | Likely Cause | Solution |
| :--- | :--- | :--- |
| **IK / Planning fails on Pose Goal** | Target is outside the 4-DOF workspace or requires unsupported roll/yaw orientation. | Enable *Allow Approximate IK Solutions*, keep target within reach, and align gripper pitch with the arm plane. |
| **Robot does not move after Execute** | `joint_trajectory_controller` is inactive or misconfigured. | Check `ros2 control list_controllers` and verify `joint_trajectory_controller` is `active`. |
| **Gripper collides with cube during approach** | Planning Scene treats `target_cube` as a forbidden obstacle before attachment. | Use a Pre-Grasp pose $5\text{ cm}$ above the cube first, or allow collision between `gripper_link` and `target_cube` when grasping. |

---

## Assessment Rubric

### P4: Practical Skills (10 Marks)

| Criteria | Marks |
| :--- | :---: |
| Inspect MoveIt Setup Assistant configuration and verify `ros2_control` controllers (Part A) | 1 |
| Demonstrate Forward Kinematics and joint-space trajectory planning (Part B) | 1 |
| Execute pose-goal planning and demonstrate 4-DOF IK limits (Part C) | 2 |
| Configure a Planning Scene obstacle and execute collision-aware planning (Part D) | 2 |
| Execute interactive pick-and-place with object attachment in RViz2 (Part E, Stage 1) | 2 |
| Implement automated pick-and-place sequence in Python (`moveit_py`) (Part E, Stage 2) | 2 |
| **Total** | **10** |

### C4: Analysis and Understanding (4 Marks)
Assessed through written answers to **Analysis Questions A–E**.

| Marks | Description |
| :---: | :--- |
| **4** | Accurately analyzes ACM behavior, 4-DOF IK constraints, primitive collision geometry, and Cartesian vs. joint-space planning with clear technical justification. |
| **3** | Good technical explanation with minor gaps in kinematic or Planning Scene reasoning. |
| **2** | Surface-level definitions without explaining underlying MoveIt 2 mechanisms. |
| **1** | Minimal or inaccurate understanding. |

### A3: Documentation and Professional Practice (4 Marks)
> **Submission Policy:** Submit a single PDF report (`Lab6_<MatricNo>.pdf`) before the deadline. Late submissions receive **0 marks** for A3.

| Criteria | Marks |
| :--- | :---: |
| Python code neatness, modularity, and meaningful comments (`pick_and_place_node.py`) | 1 |
| Report organization, formatting, and clear figure captions | 1 |
| Completeness of all tasks (A1–E1), screenshots, and analysis answers (A–E) | 2 |
| **Total** | **4** |

### Submission Checklist
Submit a single PDF report named **`Lab6_<MatricNo>.pdf`** containing:
1. **Cover Page:** Course code (`BEE41603`), Lab title, student name, matric number, and section.
2. **Part A–E Results:** Clearly labeled screenshots for Tasks **A1, B1, C1, D1, and E1**.
3. **Source Code:** Complete, commented `pick_and_place_node.py` script.
4. **C4 Analysis:** Detailed technical answers to **Analysis Questions A–E**.
5. **Reflection:** Brief summary of planning failures encountered during the lab and how they were resolved.