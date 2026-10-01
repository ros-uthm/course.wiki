# Lab Activity 1: ROS 2 Jazzy & Autodesk Fusion Workstation Setup Guide

Welcome to the official setup manual for **Lab Activity 1**. This guide provides complete, step-by-step instructions for deploying a modern robotics development environment on **Windows 11 Home** using **Windows Subsystem for Linux 2 (WSL2)**, **Ubuntu 24.04 LTS (Noble Numbat)**, **ROS 2 Jazzy Jalisco**, **Visual Studio Code**, and **Autodesk Fusion (Education Version)**.

## 📑 Table of Contents

1. [Overview & System Architecture](#1-overview--system-architecture)

2. [Phase 1: WSL2 & Ubuntu 24.04 LTS Setup](#2-phase-1-wsl2--ubuntu-2404-lts-setup)

3. [Phase 2: Networking (.wslconfig) & Software Rendering Fixes](#3-phase-2-networking-wslconfig--software-rendering-fixes)

4. [Phase](#4-phase-3-ros-2-jazzy-jalisco-installation) 3: ROS 2 Jazzy Jalisco[ Installation](#4-phase-3-ros-2-jazzy-jalisco-installation)

5. [Phase 4: VS Code Remote WSL Integration](#5-phase-4-vs-code-remote-wsl-integration)

6. [Exercise 1: Linux Command Line Mastery](#6-exercise-1-linux-command-line-mastery)

7. [Exercise 2: ROS 2 Python Package Creation & Testing](#7-exercise-2-ros-2-python-package-creation--testing)

8. [Phase 7: Autodesk Fusion (Education Version) Verification](#8-phase-7-autodesk-fusion-education-version-verification)

9. [Phase 8: Submission Guidelines & Deliverable Checklist](#9-phase-8-submission-guidelines--deliverable-checklist)

## 1. Overview & System Architecture

Robot Operating System (ROS 2) development is natively grounded in Linux. To avoid dual-boot complexity or heavy Virtual Machine overhead on Windows 11 Home, we use **WSL2**. WSL2 executes a real Linux 6.x kernel using a lightweight Hyper-V utility VM, delivering full system-call compatibility and near-native execution speed.

```
+-------------------------------------------------------------------+
|                        WINDOWS 11 HOST                            |
|  +--------------------+   +------------------------------------+  |
|  |  Autodesk Fusion   |   |   VS Code Frontend (GUI Client)    |  |
|  +--------------------+   +------------------------------------+  |
|                                             |                     |
|  ====== Mirrored Networking / WSLg ======== | (WSL Remote IPC)    |
|                                             v                     |
|  +-------------------------------------------------------------+  |
|  |                  WSL2 (UBUNTU 24.04 LTS)                    |  |
|  |  +---------------------+   +-----------------------------+  |  |
|  |  | ROS 2 Jazzy Jalisco |   | VS Code Server (Backend)    |  |  |
|  |  | (DDS / Colcon)      |   | (Python Language Server)    |  |  |
|  |  +---------------------+   +-----------------------------+  |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+

```

### Key Trade-Offs & Optimizations

* **File System Access:** Access Linux files directly from Windows via `\\wsl$\Ubuntu-24.04\home\<username>\`.

* **DDS Multicast Isolation:** Fixed using WSL2 **Mirrored Networking Mode**.

* **OpenGL / Gazebo Stability:** Resolved by forcing **Mesa Software Rendering** (`LIBGL_ALWAYS_SOFTWARE=1`).

## 2. Phase 1: WSL2 & Ubuntu 24.04 LTS Setup

### Step 1.1: Deploy Ubuntu 24.04 via PowerShell

1. Open **PowerShell as Administrator** (`Win + X` -> *Terminal (Admin)* or *PowerShell (Admin)*).

2. Run the deployment command:

```
wsl --install -d Ubuntu-24.04

```

> **Note:** If WSL is already installed on your system, verify your default distribution version using `wsl -l -v`. Ensure `Ubuntu-24.04` is running in **WSL 2** mode.

### Step 1.2: Initial Boot & Credentials

1. Restart your machine if prompted by Windows.

2. Upon initial boot, Ubuntu will prompt you to create a **UNIX Username** and **Password**.

> ⚠️ **Security Feature Note:** When typing your password in Linux terminals, **no visual indicators or asterisks** will appear on screen. Type your password blindly and press `Enter`.

### Step 1.3: Update System Packages

Inside your new Ubuntu terminal, execute:

```
# Refresh package indexes and upgrade system libraries
sudo apt update && sudo apt upgrade -y

# Install essential compilation and development tools
sudo apt install -y build-essential gcc make cmake git curl wget software-properties-common

```

## 3. Phase 2: Networking (.wslconfig) & Software Rendering Fixes

By default, WSL2 uses Network Address Translation (NAT), which blocks ROS 2 Data Distribution Service (DDS) UDP Multicast discovery between hosts. Additionally, hardware GPU translation in WSLg frequently causes Gazebo Harmonic and RViz2 to crash.

### Fix A: Configure Mirrored Networking Mode for DDS

1. On your **Windows host**, open File Explorer and navigate to your user profile folder: `C:\Users\<YourWindowsUsername>\`

2. Create a text file named `.wslconfig` (ensure it has no `.txt` extension).

3. Paste the following configuration:

```
[wsl2]
networkingMode=mirrored
localhostForwarding=true
hostAddressLoopback=true

```

4. Restart WSL by running this command in Windows PowerShell:

```
wsl --shutdown

```

5. Relaunch Ubuntu 24.04 and verify network mode:

```
wslinfo --networking-mode

```

*(Expected output: `mirrored`. If you receive a `nat`, don't worry; just leave it as it is.)*

### Fix B: Force Mesa Software Rendering for Gazebo & RViz2

To prevent OpenGL translation crashes when rendering 3D physics or robot URDF models, force software rendering in your Linux shell configuration:

```
echo "export LIBGL_ALWAYS_SOFTWARE=1" >> ~/.bashrc
source ~/.bashrc

```

## 4. Phase 3: ROS 2 Jazzy Jalisco Installation

Ubuntu 24.04 LTS is the Tier 1 target distribution for **ROS 2 Jazzy Jalisco**.

### Step 3.1: Set Locale & Add Official ROS 2 Repository Keys

```
# Set locale supporting UTF-8
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# Enable Universe repository
sudo add-apt-repository universe -y

# Download and authorize ROS 2 GPG keyring
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

# Add ROS 2 apt repository to sources list
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

```

### Step 3.2: Install ROS 2 Desktop Meta-Package & Dev Tools

```
sudo apt update
sudo apt install -y ros-jazzy-desktop ros-dev-tools python3-colcon-common-extensions

# Initialize rosdep dependency manager
sudo rosdep init
rosdep update

```

### Step 3.3: Environment Sourcing & Domain ID Configuration

Prevent network cross-talk on university Wi-Fi networks by setting a custom `ROS_DOMAIN_ID` and choosing **Cyclone DDS**:

```
# Append automatic sourcing to .bashrc
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
echo "export ROS_DOMAIN_ID=30" >> ~/.bashrc
echo "export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp" >> ~/.bashrc

# Source immediate environment
source ~/.bashrc

```

#### ROS 2 Middleware (RMW) Selection Reference

| Middleware | Strengths | Wi-Fi / Multicast Handling | Recommended Use | 
 | ----- | ----- | ----- | ----- | 
| **Fast DDS** (Default) | High throughput, native baseline | Requires strict interface binding | Single-host / local setups | 
| **Eclipse Cyclone DDS** | Rock-solid discovery, low latency | Handles lossy Wi-Fi & WSL mirrored subnets | Multi-robot & academic labs *(Recommended)* | 
| **eProsima Zenoh** | Zero-overhead, unicast architecture | Bypasses DDS UDP multicast limitations | Swarm robotics & cloud links | 

## 5. Phase 4: VS Code Remote WSL Integration

VS Code operates using a client-server model: the visual UI runs on Windows 11, while the VS Code Server runs inside Ubuntu 24.04 via the WSL extension bridge.

### Step 4.1: Windows & Extension Setup

1. Download and install **Visual Studio Code** on Windows.

   * ⚠️ **Mandatory:** Check the box **"Add to PATH (requires shell restart)"** during setup.

2. Launch VS Code on Windows, press `Ctrl + Shift + X`, search for **"Remote Development"** (by Microsoft), and click **Install**.

### Step 4.2: Launch Workspace from Linux Terminal

Inside your Ubuntu terminal, navigate to any folder and launch VS Code:

```
cd ~
code .

```

VS Code will automatically download the VS Code Server inside WSL2 and connect.

### Step 4.3: Install Extensions in WSL Remote Server

With VS Code connected to Ubuntu:

1. Open Extensions (`Ctrl + Shift + X`).

2. Notice the split view between **Local - Installed** and **WSL: UBUNTU-24.04 - Installed**.

3. Search and install the following extensions under **WSL**:

   * **Python** (by Microsoft)

   * **Robotics Developer Environment** (by Ranch Hand Robotics LLC)

   * **C/C++** (by Microsoft)

> 🔍 **Verification Check:** Look at the bottom-left corner of VS Code. It must show a green badge: `[WSL: Ubuntu-24.04]`.

## 6. Exercise 1: Linux Command Line Mastery

Master these foundational Linux commands required for workspace maintenance, package configuration, and log manipulation.

### Linux Command Reference Table

| Command | Full Name | Function Description | Robotics Practical Context | 
 | ----- | ----- | ----- | ----- | 
| `pwd` | Print Working Directory | Outputs the absolute file path of your shell location | Verify path prior to running `colcon build` | 
| `mkdir -p` | Make Directory | Creates folders (including missing parent folders) | Provision `~/ros2_ws/src` workspace trees | 
| `cd` | Change Directory | Navigates between directory structures | Enter package folders or source directories | 
| `ls -la` | List All (Long Format) | Lists files, hidden dotfiles (`.bashrc`), permissions, sizes | Inspect build output (`install/`, `build/`, `log/`) | 
| `touch` | Touch File | Creates an empty file or updates timestamps | Create new script templates (`.py`, `.cpp`) | 
| `echo` | Echo Output | Prints text or redirects output streams into files | Append environment settings to `~/.bashrc` | 

### Task Execution Sequence

Run the following step-by-step commands in your terminal:

```
# Task 1: Verify home starting location
pwd

# Task 2: Create nested workspace folder and navigate into it
mkdir -p ~/workspace && cd ~/workspace

# Task 3: Provision an empty text log file
touch notes.txt

# Task 4: Redirect text into a file using overwrite operator (>)
echo "Learning Linux for ROS 2 Development" > combined.txt

# Task 5: Append a second line using append operator (>>)
echo "Mastering ROS 2 Jazzy & WSL2" >> combined.txt

# Task 6: Display detailed contents of folder including permissions
ls -la

# Task 7: View file contents
cat combined.txt

```

## 7. Exercise 2: ROS 2 Python Package Creation & Testing

Upgrade from running standalone Python scripts to creating a full, modular **`ament_python`** ROS 2 package containing a publisher node, entry points, and workspace overlay sourcing.

### Step 7.1: Create Workspace & Package

```
# 1. Create ROS 2 workspace source directory
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src

# 2. Generate ament_python ROS 2 package with dependencies
ros2 pkg create --build-type ament_python --dependencies rclpy std_msgs --node-name simple_node my_package

```

### Step 7.2: Code Structure & Files

Navigate to your package folder and open VS Code:

```
cd ~/ros2_ws/src/my_package
code .

```

#### File 1: Node Script (`my_package/simple_node.py`)

Edit `my_package/my_package/simple_node.py` and replace its content with:

```
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class SimplePublisher(Node):
    def __init__(self):
        super().__init__('simple_node')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        self.timer = self.create_timer(1.0, self.timer_callback)
        self.i = 0
        self.get_logger().info('SimplePublisher Node has been initialized!')

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello, ROS 2 Jazzy Jalisco! Count: {self.i}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    node = SimplePublisher()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()

```

#### File 2: Build Configuration (`my_package/setup.py`)

Ensure your `setup.py` defines the console script entry point:

```
from setuptools import find_packages, setup

package_name = 'my_package'

setup(
    name=package_name,
    version='0.0.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='student',
    maintainer_email='student@uthm.edu.my',
    description='ROS 2 Jazzy Workstation Setup Package',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'simple_node = my_package.simple_node:main',
        ],
    },
)

```

#### File 3: Package Manifest (`my_package/package.xml`)

Verify that dependencies are declared:

```
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd" schematypens="http://www.w3.org/2001/XMLSchema"?>
<package format="3">
  <name>my_package</name>
  <version>0.0.0</version>
  <description>ROS 2 Jazzy Workstation Setup Package</description>
  <maintainer email="student@uthm.edu.my">student</maintainer>
  <license>Apache-2.0</license>

  <depend>rclpy</depend>
  <depend>std_msgs</depend>

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>

```

### Step 7.3: Build Workspace & Run ROS Node

```
# 1. Return to workspace root
cd ~/ros2_ws

# 2. Build package with symlink-install (allows updating Python code without re-building)
colcon build --symlink-install --packages-select my_package

# 3. Source overlay workspace
source ~/ros2_ws/install/setup.bash

# 4. Execute node
ros2 run my_package simple_node

```

#### Expected Terminal Output:

```
[INFO] [1727773200.123456789] [simple_node]: SimplePublisher Node has been initialized!
[INFO] [1727773201.123456789] [simple_node]: Publishing: "Hello, ROS 2 Jazzy Jalisco! Count: 0"
[INFO] [1727773202.123456789] [simple_node]: Publishing: "Hello, ROS 2 Jazzy Jalisco! Count: 1"

```

## 8. Phase 7: Autodesk Fusion (Education Version) Verification

Autodesk Fusion is used in robotics modeling to design mechanical assemblies, calculate inertial matrices, and export URDF/SDFormat files for Gazebo simulation.

### Step 8.1: Account Creation & Educational Verification

1. Visit the [Autodesk Education Hub](https://www.autodesk.com/education/edu-software/overview).

2. Register an account using your official university email address (`@uthm.edu.my` or equivalent).

3. Complete the **SheerID Academic Verification** form.

### Step 8.2: SheerID Proof Criteria Guide

To guarantee immediate automated approval by SheerID, ensure your submitted proof document meets all three requirements:

```
+-----------------------------------------------------------------------+
| MANDATORY SHEERID VERIFICATION PROOF CRITERIA                         |
|                                                                       |
| [1] FULL LEGAL NAME           --> Must match your Autodesk Profile    |
| [2] OFFICIAL INSTITUTION NAME --> Selected from drop-down list        |
| [3] CURRENT ACADEMIC DATE     --> Clearly visible current term/date   |
+-----------------------------------------------------------------------+

```

| Document Type | Approval Probability | Requirements / Warnings | 
 | ----- | ----- | ----- | 
| **Official Transcript** | **High (>95%)** | Must contain official university header, full name, and current term dates. | 
| **Student ID Card** | **Medium (50%)** | Accepted **ONLY IF** an explicit expiration date for the current academic year is printed on the card. Undated cards will be rejected. | 
| **Portal Screenshot** | **Low (<20%)** | Informal web screenshots lacking official university branding or precise term dates will trigger manual rejection. | 

### Step 8.3: Installation & Verification on Windows Host

1. Download and run the **Autodesk Fusion Installer** on **Windows 11**.

2. Sign in with your verified educational account.

3. Confirm that the title bar displays **"Education License"** next to your profile avatar.

## 9. Phase 8: Submission Guidelines & Deliverable Checklist

### Required Screenshot Artifacts

Before submitting your final report, capture the following four screenshots:

* \[ \] **Artifact 1 (Linux Terminal Mastery):** Clear terminal capture showing execution of `pwd`, `mkdir -p ~/workspace`, `touch notes.txt`, `echo` redirection, and `ls -la` output in Ubuntu 24.04 WSL2.

* \[ \] **Artifact 2 (VS Code Connection Status):** Full VS Code window showing the Explorer view AND the green **`[WSL: Ubuntu-24.04]`** status badge in the bottom-left corner.

* \[ \] **Artifact 3 (ROS 2 Package Execution):** Split view showing `setup.py` with `console_scripts` entry point AND the integrated terminal executing `ros2 run my_package simple_node` with publisher outputs visible.

* \[ \] **Artifact 4 (Autodesk Fusion Educational License):** Full-screen capture of Autodesk Fusion running on Windows 11 with the **"Education License"** badge