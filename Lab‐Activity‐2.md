# Lab Activity 2: Mobile Robot Status & Visual Indication System (ROS 2 Topics)

## 1. Overview & Learning Objectives

| Domain | Taxonomy Level | Assessment Focus | Marks | Weightage | 
| ----- | ----- | ----- | ----- | ----- | 
| **Psychomotor** | **P4 (Mechanism)** | Live demonstration of workspace setup, node implementation, and CLI verification | 10 | 5% | 
| **Cognitive** | **C4 (Analysis)** | Practical code analysis of standard publisher/subscriber execution and lifecycle patterns | 4 | 2% | 
| **Affective** | **A3 (Valuing)** | Quality and neatness of technical report (including full source code attachments), submission timeliness, and work ethics | 4 | 2% | 
| **Grand Total** |  |  | **18** | **9%** | 

### Educational Goal

To develop practical mechanism proficiency (P4) in creating a multi-node ROS 2 pub/sub communication pipeline for mobile robot condition monitoring, critically deconstruct standard ROS 2 coding patterns and executor behaviors (C4), and demonstrate professional valuation through neat technical documentation, complete source code attachment, punctual submission, and professional ethics (A3).

---

## 2. System Architecture

In autonomous mobile robotics, onboard subsystems regularly broadcast condition and diagnostic telemetry. You will construct a simulated health monitor and visual alert indicator system adhering to the following communication architecture:

```
+-----------------------------------+                       +----------------------------------+
|               Node:               |        Topic:         |              Node:               |
|      `robot_state_publisher`      | --------------------> |       `status_led_monitor`       |
|  Simulates battery level & state  |   `/robot_condition`  |  Parses payload & drives visual  |
|          broadcast @ 5 Hz         |   (std_msgs/String)   |      status alert indicator      |
+-----------------------------------+                       +----------------------------------+
```

---

## 3. Part A: Psychomotor Domain Assessment [P4 — Mechanism] (10 Marks / 5%)

> **Instructor Direct Observation & Live Verification**  
> Students must independently set up, code, build, and demonstrate the operational robot status pipeline on their workstation to the lab instructor.

### 3.1 Step-by-Step Practical Tasks

#### Step 1: Overlay Workspace & Package Initialization
1. Create and navigate into an overlay workspace directory structure named `~/lab2_ws/src`:
   ```bash
   mkdir -p ~/lab2_ws/src
   cd ~/lab2_ws/src
   ```
2. Create a new ROS 2 Python package named `robot_status_indicator` with `rclpy` and `std_msgs` dependencies:
   ```bash
   ros2 pkg create --build-type ament_python robot_status_indicator --dependencies rclpy std_msgs
   ```

#### Step 2: Publisher Node Implementation (`robot_state_publisher.py`)
1. In `~/lab2_ws/src/robot_status_indicator/robot_status_indicator/`, create `robot_state_publisher.py`.
2. Implement a node class named `RobotStatePublisher` inheriting from `rclpy.node.Node`:
   * Periodically publish status messages to the topic `/robot_condition` at **5 Hz** (timer period = $0.2\text{ s}$).
   * Publish a formatted string matching: `"STATE:<MODE>,BATT:<VOLTAGE>V"`.
   * Dynamically simulate battery voltage discharge from $12.6\text{ V}$ down to $10.5\text{ V}$ in decrements of $0.05\text{ V}$.
   * Cycle through states: `NAVIGATING`, `CHARGING`, and `EMERGENCY_STOP`.

#### Step 3: Subscriber Node Implementation (`status_led_monitor.py`)
1. In the same module folder, create `status_led_monitor.py`.
2. Implement a node class named `StatusLEDMonitor` subscribing to `/robot_condition`:
   * Parse the incoming string message into operational mode and numerical battery voltage.
   * Trigger the corresponding terminal indication:
     * **NORMAL (Green LED):** Voltage $\ge 11.4\text{ V}$ and Mode = `NAVIGATING` $\rightarrow$ Print: `[LED: GREEN] Robot Operating Normally (XX.XV)`.
     * **LOW BATTERY (Yellow Flash LED):** Voltage $< 11.4\text{ V}$ $\rightarrow$ Print: `[LED: YELLOW FLASH] Low Battery Alert! Return to Dock (XX.XV)`.
     * **CRITICAL FAULT (Red Solid LED):** Mode = `EMERGENCY_STOP` or Voltage $< 10.8\text{ V}$ $\rightarrow$ Print: `[LED: RED SOLID] CRITICAL FAULT - System Halted!`.

#### Step 4: Build, Register & Run
1. Modify `setup.py` to register both executables inside `console_scripts`:
   * `robot_state_publisher = robot_status_indicator.robot_state_publisher:main`
   * `status_led_monitor = robot_status_indicator.status_led_monitor:main`
2. Build the workspace from `~/lab2_ws`:
   ```bash
   cd ~/lab2_ws
   colcon build --packages-select robot_status_indicator
   source install/setup.bash
   ```
3. Execute the nodes in separate terminals:
   * **Terminal 1:** `ros2 run robot_status_indicator robot_state_publisher`
   * **Terminal 2:** `ros2 run robot_status_indicator status_led_monitor`

#### Step 5: Verification & Proof Capture
1. In a third terminal, verify publishing rate:
   ```bash
   ros2 topic hz /robot_condition
   ```
2. Verify live payload data:
   ```bash
   ros2 topic echo /robot_condition
   ```
3. Inspect and visualize the computation graph:
   ```bash
   ros2 run rqt_graph rqt_graph
   ```
4. Collect required verification evidence:
   * Screenshot of both nodes running and actively displaying all three LED conditions.
   * Screenshot of `ros2 topic hz` confirming 5 Hz transmission rate.
   * Screenshot of `rqt_graph` verifying topic connectivity.

---

### 3.2 Psychomotor Marking Rubric (P4: 10 Marks / 5%)

| Evaluation Criterion | Poor (0–1 Mark) | Developing (2 Marks) | Competent (3 Marks) | Excellent (4–5 Marks) | Score |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **Workspace & Code Architecture (P4)** | Fails to create overlay workspace or package; missing dependencies or invalid build configuration. | Builds with manual overrides or missing entry points; files unstructured. | Successfully configured and built with minor execution warnings or syntax fixes needed. | Overlay workspace (`~/lab2_ws`), `setup.py`, dependencies, and nodes strictly follow conventions; builds cleanly without errors. | /3 |
| **Pub/Sub Implementation & Parsing Logic (P4)** | Nodes do not communicate; publisher or subscriber code incomplete. | One node operational; data transmission occurs but string parsing/state logic fails. | Nodes communicate successfully; state logic triggers with occasional timing/parsing bugs. | Publisher broadcasts at exact 5 Hz; subscriber flawlessly parses data and updates LED states dynamically. | /4 |
| **System Diagnostics & Tool Execution (P4)** | Unable to operate ROS 2 CLI tools (`hz`, `echo`, `rqt_graph`). | Executes CLI commands only with instructor assistance; incomplete proof capture. | Executes CLI diagnostic tools independently, but misinterprets output graphs or rates. | Confidently executes all CLI verification steps, provides complete diagnostic proof, and validates architecture. | /3 |
| **Total** | | | | | **/10** |

---

## 4. Part B: Cognitive Domain Assessment [C4 — Analysis] (4 Marks / 2%)

> **To be answered individually in the Lab Report with supporting evidence and analytical breakdown.**

### Question 1: Architectural Deconstruction of Standard Publisher Pattern (2 Marks)
In standard ROS 2 Python development, a timer-driven publisher is structured using Object-Oriented Programming (OOP) inheriting from `rclpy.node.Node`, rather than an unencapsulated procedural `while rclpy.ok():` loop.

Consider the two patterns below:

* **Pattern A (Standard OOP Node Structure):**
  ```python
  class RobotStatePublisher(Node):
      def __init__(self):
          super().__init__('robot_state_publisher')
          self.pub = self.create_publisher(String, '/robot_condition', 10)
          self.timer = self.create_timer(0.2, self.timer_callback)

      def timer_callback(self):
          msg = String()
          msg.data = "STATE:NAVIGATING,BATT:12.4V"
          self.pub.publish(msg)
  ```

* **Pattern B (Procedural Loop):**
  ```python
  def main():
      rclpy.init()
      node = rclpy.create_node('robot_state_publisher')
      pub = node.create_publisher(String, '/robot_condition', 10)
      msg = String()
      while rclpy.ok():
          msg.data = "STATE:NAVIGATING,BATT:12.4V"
          pub.publish(msg)
          time.sleep(0.2)  # Blocking standard Python sleep
  ```

**Tasks:**
1. **Analyze** the architectural drawbacks of **Pattern B** regarding the ROS 2 executor model. What happens to parameter callbacks, incoming service requests, or subscription events if a node is blocked by `time.sleep()`? (1 Mark)
2. **Explain** how `self.create_timer()` in **Pattern A** integrates with `rclpy.spin()` to ensure non-blocking, event-driven execution. (1 Mark)

---

### Question 2: Code Dissection & Callback Execution Analysis in Subscriber (2 Marks)
Examine the following subscriber implementation:

```python
class StatusLEDMonitor(Node):
    def __init__(self):
        super().__init__('status_led_monitor')
        self.subscription = self.create_subscription(
            String,
            '/robot_condition',
            self.status_callback,
            10
        )

    def status_callback(self, msg):
        self.parse_and_display(msg.data)

    def parse_and_display(self, data):
        # Line X: Missing try-except validation block
        voltage = float(data.split(',')[1].split(':')[1].replace('V', ''))
        # Line Y: Display status
        self.get_logger().info(f'Voltage: {voltage}')
```

**Tasks:**
1. **Trace and analyze** what occurs to the subscriber node's process lifecycle if the publisher broadcasts a corrupted string payload (e.g., `"STATE:EMERGENCY_STOP,BATT:ERR"` or empty `""`). Why does an unhandled exception inside a callback terminate the entire node process rather than just skipping the packet? (1 Mark)
2. In ROS 2, subscriber callbacks default to running on a `SingleThreadedExecutor`. **Deduce** the operational risk if `parse_and_display()` contains a slow, long-running operation (e.g., waiting 1 second for a hardware response). What happens to subsequent messages arriving on `/robot_condition` during that 1-second period? (1 Mark)

---

### 4.1 Cognitive Marking Rubric (C4: 4 Marks / 2%)

| Question | Unsatisfactory (0 Marks) | Partially Competent (1 Mark) | Fully Analytical & Accurate (2 Marks) |
| :--- | :--- | :--- | :--- |
| **Q1: Publisher Execution Pattern [C4]** | Superficial answer; fails to address thread blocking or executor functionality. | Correctly notes `time.sleep` causes delay/lag, but fails to connect it to executor starvation or timer-based spin dispatching. | Rigorously explains how `time.sleep` blocks thread execution and starves concurrent event handling; clearly articulates how `create_timer` works cooperatively with `rclpy.spin()`. |
| **Q2: Subscriber Execution & Error Analysis [C4]** | Incorrect deduction of process failure or queue consequences. | Identifies node crash and message lag, but lacks clear breakdown of unhandled exception propagation to root or queue saturation effects. | Accurately explains exception propagation to root causing node crash; comprehensively details callback serialization under `SingleThreadedExecutor` and resultant buffer saturation/latency. |
| **Total** | | | **/4** |

---

## 5. Part C: Affective Domain Assessment [A3 — Valuing] (4 Marks / 2%)

> **Instructor Evaluation via Lab Observation & Report Submission**  
> Evaluates student commitment to professional communication standards, diligence in generating neat engineering documentation, inclusion of complete source code, and timely delivery.

### 5.1 Criteria & Valuation Dimensions

1. **Neatness, Quality & Complete Code Attachment in Technical Report (2 Marks)**
   * Delivers a well-structured, neat report adhering strictly to engineering formatting standards (clear sectioning, legible typography, proper figure/table captions).
   * **Mandatory Source Code Inclusion:** The report must attach the complete, uncropped source code as clean, formatted text/code blocks (not blurry screenshots):
     * `robot_state_publisher.py` (Full implementation with docstrings and comments)
     * `status_led_monitor.py` (Full implementation with error handling logic)
     * `setup.py` (Full file showing entry point definitions)
   * Incorporates clear, neatly cropped screenshots of terminal outputs and `rqt_graph` with relevant captions.

2. **Submission Timeliness & Professional Ethics (2 Marks)**
   * Submits the complete lab report, diagnostic artifacts, and source files on or before the established deadline.
   * Upholds academic honesty by submitting original, authentic work and properly attributing any external references.
   * Demonstrates good digital hygiene and workspace organization during development.

---

### 5.2 Affective Marking Rubric (A3: 4 Marks / 2%)

| Dimension | Poor (0 Marks) | Capable (1 Mark) | Exemplary (2 Marks) | Score |
| :--- | :--- | :--- | :--- | :---: |
| **Report Neatness & Complete Code Attachment [A3]** | Disorganized layout; blurry images; truncated or missing source code files; sloppy presentation. | Report is legible; includes source code but has formatting inconsistencies, poor indentation, or missing figure captions. | Exceptionally neat, polished layout; all three core code files are attached completely with proper syntax highlighting and comments; images are crisp and captioned. | /2 |
| **Punctuality & Professional Ethics [A3]** | Late submission without valid justification; suspected uncredited copying or plagiarized work. | Submitted on time; authentic work but lacks organized presentation or proper attribution of references. | Submitted punctually; demonstrates authentic, self-authored work and professional engineering standards throughout. | /2 |
| **Total** | | | | **/4** |

---

## 6. Report Submission Checklist

Before submitting your lab report, verify that your document contains the following:

- [ ] **Part A Evidence:**
  - [ ] Screenshot of `robot_state_publisher` and `status_led_monitor` terminals running together across all 3 indicator conditions.
  - [ ] Screenshot of `ros2 topic hz /robot_condition` demonstrating steady 5 Hz publishing.
  - [ ] Screenshot of `rqt_graph` verifying active communication between nodes.
- [ ] **Part B Answers:**
  - [ ] Complete answers to Question 1 (Publisher Pattern Analysis).
  - [ ] Complete answers to Question 2 (Subscriber Lifecycle & Queue Analysis).
- [ ] **Complete Source Code Attached with essential comments:**
  - [ ] Complete `robot_state_publisher.py`.
  - [ ] Complete `status_led_monitor.py`.
  - [ ] Complete `setup.py`.