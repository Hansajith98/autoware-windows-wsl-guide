# Autoware Development Environment on Windows 11 using WSL2, Docker, VS Code, and CARLA

## What This Guide Solves

Setting up Autoware on Windows using WSL2, Docker, and CARLA can be difficult due to compatibility issues, GPU integration problems, ROS 2 dependencies, container configuration, and simulator communication errors.

This guide provides a complete step-by-step workflow for building a stable Autoware development and simulation environment on Windows 11.

The guide helps solve:

- WSL2 installation and Linux environment setup
- Docker Desktop integration with WSL2
- NVIDIA GPU support inside Docker containers
- VS Code Dev Container configuration
- ROS 2 Humble development environment setup
- Autoware workspace creation and build process
- CARLA simulator integration with Autoware
- Common dependency and build failures
- DDS/network communication issues
- Container rebuild and recovery workflows
- Reproducible development environment configuration

This documentation is intended for:
- students
- robotics developers
- autonomous driving researchers
- ROS 2 beginners
- Autoware contributors
- Windows users transitioning to Linux-based robotics development

---

# 1. Introduction

## Overview

This document describes a complete development and simulation environment for running [Autoware](https://autoware.org/) on Windows 11 using:

* Windows Subsystem for Linux 2 (WSL2)
* Ubuntu Linux
* Docker Desktop
* Visual Studio Code Dev Containers
* ROS 2 Humble
* CARLA simulator

The environment supports:

* Autoware development
* ROS 2 middleware communication
* RViz visualization
* CARLA simulation
* CARLA–Autoware integration
* Autonomous driving experimentation

This guide is intended for developers using Windows-based workstations for Autoware development and testing.

---

# 2. System Architecture

## Runtime Architecture

The complete software stack is organized as follows:

```text
Windows 11
├── WSL2 (Ubuntu)
│   ├── Docker Engine Integration
│   ├── VS Code Dev Container
│   │   ├── ROS 2 Humble
│   │   ├── Autoware
│   │   ├── colcon Workspace
│   │   └── CARLA ROS Bridge
│   └── GUI Forwarding (RViz)
└── CARLA Simulator (Windows Native)
```

---

## Runtime Communication Flow

```text
CARLA Simulator
    ↓
CARLA ROS Bridge
    ↓
ROS 2 Topics
    ↓
Autoware
    ↓
Planning and Control
    ↓
Vehicle Commands
    ↓
CARLA Vehicle Motion
```

---

# 3. System Requirements

## Recommended Hardware

| Component        | Recommendation            |
| ---------------- | ------------------------- |
| Operating System | Windows 11                |
| CPU              | 6 cores or higher         |
| Memory           | 32 GB RAM or higher       |
| Storage          | 100 GB free space minimum |
| GPU              | NVIDIA GPU recommended    |
| Virtualization   | Enabled in BIOS/UEFI      |

---

## Minimum Hardware

| Component | Minimum          |
| --------- | ---------------- |
| CPU       | 4 cores          |
| Memory    | 16 GB RAM        |
| Storage   | 60 GB free space |

> [!WARNING]
> Building Autoware is memory intensive. Systems with 16 GB RAM may require reduced build parallelism and additional swap memory.

---

# 4. Compatibility Matrix

## Recommended Software Versions

| Component      | Version          |
| -------------- | ---------------- |
| Windows        | Windows 11       |
| Ubuntu         | 22.04 LTS        |
| ROS 2          | Humble           |
| Autoware       | Main branch      |
| Docker Desktop | Latest stable    |
| CARLA          | 0.9.14 or 0.9.15 |
| VS Code        | Latest stable    |

---

# 5. Prerequisites

Before beginning installation, ensure:

* Windows virtualization is enabled
* BIOS virtualization extensions are enabled
* Windows Update is fully updated
* NVIDIA drivers are installed if GPU acceleration is required
* Docker Desktop virtualization support is enabled

---

# 6. Host Environment Setup

# Enable Virtualization

## Verify BIOS Virtualization

Open Windows Task Manager:

```text
Ctrl + Shift + Esc
```

Navigate to:

```text
Performance → CPU
```

Verify:

```text
Virtualization: Enabled
```

If virtualization is disabled:

1. Restart the computer

2. Enter BIOS/UEFI setup

3. Enable:

   * Intel VT-x
   * AMD-V

4. Save changes and reboot the system

---

# Install WSL2

## Install WSL

Open Windows PowerShell as Administrator.

## Run in Windows PowerShell

```powershell
wsl --install
```

This command automatically:

* enables the WSL feature
* installs WSL2
* downloads the default Linux distribution
* configures required virtualization components

Restart the system after installation completes.

---

# Install Ubuntu

After restarting Windows, install Ubuntu 22.04 LTS from the Microsoft Store.

Recommended distribution:

* Ubuntu 22.04 LTS

Launch Ubuntu from the Windows Start Menu after installation.

---

## Verify WSL Installation

Open Windows PowerShell.

## Run in Windows PowerShell

```powershell
wsl --status
```

Expected output should indicate:

```text
Default Version: 2
```

List installed Linux distributions:

```powershell
wsl -l -v
```

Expected output:

```text
NAME      STATE           VERSION
Ubuntu    Running         2
```

---

# Install NVIDIA Drivers on Windows Host

> [!NOTE]
> This section is required only for systems with NVIDIA GPUs.

CUDA and NVIDIA drivers must be installed on the Windows host system before setting up the Autoware development environment.

When using:

* WSL2
* Docker Desktop
* VS Code Dev Containers

the Linux container accesses GPU resources through the Windows NVIDIA driver.

NVIDIA drivers should **NOT** be installed inside the Dev Container.

---

## Download NVIDIA Drivers

Download and install the latest NVIDIA driver for your GPU from:

[NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx)

Restart Windows after installation completes.

---

## Verify GPU Access in WSL2

Open the Ubuntu WSL terminal.

## Run inside Ubuntu (WSL)

```bash
nvidia-smi
```

If GPU support is correctly configured, the command should display:

* GPU model
* Driver version
* CUDA version

---

# Configure Ubuntu

## Update System Packages

Open the Ubuntu WSL terminal.

## Run inside Ubuntu (WSL)

```bash
sudo apt update && sudo apt upgrade -y
```

This updates:

* package indexes
* installed packages
* security patches

---

# Install Essential Development Tools

## Run inside Ubuntu (WSL)

```bash
sudo apt install -y \
    build-essential \
    curl \
    git \
    wget \
    unzip \
    software-properties-common \
    ca-certificates \
    gnupg \
    lsb-release
```

---

## Package Overview

| Package         | Purpose            |
| --------------- | ------------------ |
| build-essential | Compiler toolchain |
| git             | Version control    |
| curl            | HTTP downloads     |
| wget            | File downloads     |
| unzip           | Archive extraction |

---

# Configure Git

## Run inside Ubuntu (WSL)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

## Verify Git Configuration

```bash
git config --list
```

Expected output should display the configured username and email.

---

# 7. Docker Environment Setup

# Install Docker Desktop

Download and install Docker Desktop for Windows from:

[Docker Desktop](https://www.docker.com/products/docker-desktop/)

During installation:

* enable the WSL2 backend
* enable Ubuntu integration if prompted

Restart Windows if requested by the installer.

---

# Configure Docker Desktop for WSL2

Launch Docker Desktop.

Navigate to:

```text
Settings → Resources → WSL Integration
```

<p align="center" style="margin: 40px 0;">
  <img 
    src="images/docker-wsl-integration-settings.png"
    alt="docker-wsl-integration-settings"
    width="800"
    style="border-radius: 10px;"
  >
</p>

Enable WSL integration for:

* Ubuntu

Apply changes and restart Docker Desktop if requested.

---

# Enable Docker Integration in WSL2

> The following steps are adapted from the official Docker documentation:  
> https://docs.docker.com/desktop/features/wsl/

Docker Desktop allows Docker commands to run directly from the Ubuntu WSL terminal.

This enables:

* Linux-native Docker workflows
* Dev Container support
* ROS 2 containerized development
* Autoware container execution

---

## Verify WSL Distribution Version

Open Windows PowerShell.

## Run in Windows PowerShell

```powershell
wsl.exe -l -v
```

Verify that the Ubuntu distribution uses:

```text
VERSION 2
```

---

## Upgrade Distribution to WSL2

If the Ubuntu distribution is not using WSL2:

## Run in Windows PowerShell

```powershell
wsl.exe --set-version <distribution name> 2
```

Example:

```powershell
wsl.exe --set-version Ubuntu 2
```

---

## Set WSL2 as Default Version

Configure future Linux distributions to use WSL2 by default.

## Run in Windows PowerShell

```powershell
wsl.exe --set-default-version 2
```

---

## Configure Default WSL Distribution

Docker Desktop integrates with the default WSL distribution.

Set Ubuntu as the default distribution if required.

## Run in Windows PowerShell

```powershell
wsl.exe --set-default Ubuntu
```

---

## Verify Docker Desktop Uses Linux Containers

If the **WSL Integration** section does not appear in Docker Desktop:

1. Open the Docker Desktop system tray menu
2. Select:

```text
Switch to Linux containers
```

Docker Desktop must run in Linux container mode for ROS 2 and Autoware development.

---

# Verify Docker Installation

Open the Ubuntu WSL terminal.

## Run inside Ubuntu (WSL)

```bash
docker --version
```

Expected output:

```text
Docker version XX.X.X
```

---

# Verify Docker Container Execution

## Run inside Ubuntu (WSL)

```bash
docker run hello-world
```

Expected output should include:

```text
Hello from Docker!
```

This confirms:

* Docker Desktop is operational
* WSL integration is functional
* Docker containers can execute successfully

---

# 8. Visual Studio Code Setup

# Install Visual Studio Code

Download and install Visual Studio Code from:

[Visual Studio Code](https://code.visualstudio.com/download?utm_source=chatgpt.com)

---

# Install Required VS Code Extensions

Install the following extensions inside Visual Studio Code.

| Extension                            | Purpose                   |
| ------------------------------------ | ------------------------- |
| Dev Containers                       | Containerized development |
| Robot Developer Extensions for ROS 2 | ROS 2 development support |

---

## Optional Extensions

The following extensions are recommended for improved development workflows.

| Extension | Purpose            |
| --------- | ------------------ |
| C/C++     | Native development |
| Docker    | Docker integration |
| Python    | Python tooling     |
| GitLens   | Git visualization  |

---

# Configure VS Code WSL Integration

Open the Ubuntu WSL terminal.

## Run inside Ubuntu (WSL)

```bash
code .
```

This command opens the current WSL directory directly inside Visual Studio Code.

---

## Verify VS Code CLI Availability

If the `code` command is unavailable:

1. Open Visual Studio Code
2. Install the WSL extension
3. Reopen the Ubuntu terminal

Verify installation:

```bash
code --version
```

Expected output should display the installed VS Code version.

---

# 9. Autoware Dev Container Setup

# Clone Autoware Repository

Open the Ubuntu WSL terminal.

## Run inside Ubuntu (WSL)

```bash
cd ~
git clone https://github.com/autowarefoundation/autoware.git
cd autoware
```

---

# Open the Workspace in VS Code

## Run inside Ubuntu (WSL)

```bash
code .
```

Visual Studio Code opens the Autoware workspace inside the WSL environment.

---

# Open Autoware in a Dev Container

Inside Visual Studio Code:

1. Press:

```text
Ctrl + Shift + P
```

2. Select:

```text
Dev Containers: Reopen in Container
```

---

# Select Dev Container Configuration

Choose the development container appropriate for your system configuration.

| Container           | Includes             | GPU Support | Recommended For         |
| ------------------- | -------------------- | ----------- | ----------------------- |
| core-devel          | Minimal tools        | No          | Lightweight development |
| universe-devel      | Full Autoware        | No          | CPU-only systems        |
| universe-devel-cuda | Full Autoware + CUDA | Yes         | NVIDIA GPU + CARLA + AI |

---

# Dev Container Initialization

Visual Studio Code automatically performs the following operations:

* builds the development container
* installs ROS dependencies
* configures development tools
* mounts the workspace into Docker

Initial container creation may require:

* 20 to 60 minutes
* multiple gigabytes of downloads

Do not close Docker Desktop, WSL, or Visual Studio Code during initialization.

---

# Verify Dev Container Environment

After the Dev Container finishes initializing, open the VS Code integrated terminal.

---

## Verify Workspace Location

## Run inside Dev Container

```bash
pwd
```

Expected output:

```text
/workspaces/autoware
```

---

## Verify ROS 2 Installation

## Run inside Dev Container

```bash
ros2 --version
```

Successful output confirms:

* ROS 2 is installed
* the Dev Container initialized correctly
* the Autoware development environment is operational

---


# 10. Autoware Workspace Setup

# Install the Autoware Development Environment

Open the Visual Studio Code integrated terminal inside the Dev Container.

## Run inside Dev Container

```bash
bash ansible/scripts/install-ansible.sh
ansible-playbook autoware.dev_env.install_dev_env --skip-tags nvidia
```

This process:

* installs Ansible dependencies
* configures the Autoware development environment
* installs required ROS tooling
* installs build dependencies
* prepares the development workspace

---

## NVIDIA Driver Considerations

The following option is required for WSL2 + Docker environments:

```text
--skip-tags nvidia
```

NVIDIA drivers must remain installed on the Windows host system rather than inside the Dev Container.

GPU resources are exposed to the container through:

* WSL2 GPU integration
* Docker Desktop GPU support
* Windows NVIDIA drivers

---

# Configure Python Local Binary Path

Some tooling is installed into:

```text
~/.local/bin
```

Add this directory to the shell `PATH`.

## Run inside Dev Container

```bash
echo 'export PATH=$HOME/.local/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

---

## Verify Ansible Installation

## Run inside Dev Container

```bash
ansible-playbook --version
```

Successful output confirms:

* Ansible installed correctly
* PATH configuration applied successfully

---

# Download Runtime Artifacts

Autoware requires runtime artifacts that are not included directly in the repository.

These artifacts include:

* machine learning models
* neural network parameters
* perception configuration files
* runtime calibration data

Without these artifacts, certain Autoware modules may fail during launch.

Example error:

```text
centerpoint_tiny_ml_package.param.yaml not found
```

---

## Download Required Artifacts

## Run inside Dev Container

```bash
ansible-playbook \
/home/autoware/.ansible/collections/ansible_collections/autoware/dev_env/playbooks/download_artifacts.yaml \
-e data_dir=/home/autoware/autoware_data \
-e rosdistro=humble
```

The download process may require several minutes depending on:

* internet speed
* disk performance
* artifact repository availability

---

# Verify Runtime Artifact Installation

## Run inside Dev Container

```bash
ls /home/autoware/autoware_data
```

Expected directories may include:

```text
map
models
perception
```

---

# Build Autoware

Autoware uses `colcon` as the ROS 2 workspace build system.

---

## Recommended Stable Build Configuration

## Run inside Dev Container

```bash
colcon build --symlink-install --parallel-workers 1
```

---

# Build Configuration Overview

| Parameter          | Description                                |
| ------------------ | ------------------------------------------ |
| --symlink-install  | Uses symbolic links for faster development |
| --parallel-workers | Number of parallel build jobs              |

---

## Build Duration Expectations

Initial builds may require:

* 30 minutes to several hours
* significant CPU usage
* high memory consumption
* multiple gigabytes of storage

Build duration depends on:

* CPU performance
* available RAM
* Docker resource allocation
* storage speed

---

# Build Completion Verification

A successful build ends with output similar to:

```text
Summary: X packages finished
```

---

## Verify Installation Directories

## Run inside Dev Container

```bash
ls install
```

Successful output confirms that:

* the build completed successfully
* ROS packages were installed correctly
* the workspace is ready for runtime usage

---

# Configure ROS Environment Sourcing

ROS 2 workspaces must be sourced before ROS commands become available.

---

## Source the Workspace Manually

## Run inside Dev Container

```bash
source install/setup.bash
```

This command configures:

* ROS environment variables
* executable paths
* package discovery paths
* workspace overlays
* DDS middleware configuration

---

# Configure Automatic Workspace Sourcing

Automatically source the workspace whenever a new terminal session opens.

## Run inside Dev Container

```bash
echo "source /workspaces/autoware/install/setup.bash" >> ~/.bashrc
```

Apply the updated shell configuration:

```bash
source ~/.bashrc
```

---

# Verify ROS Environment Availability

## Run inside Dev Container

```bash
ros2 pkg list | head
```

Successful output confirms:

* the workspace is sourced correctly
* ROS 2 packages are discoverable
* the environment is operational

---

# Verify ROS 2 Communication

Open a second terminal inside the Dev Container.

## Run inside Dev Container

```bash
source install/setup.bash
```

List ROS nodes:

```bash
ros2 node list
```

List ROS topics:

```bash
ros2 topic list
```

At this stage, the output may be minimal because no major runtime systems are launched yet.

---

# Workspace Directory Structure

The Autoware workspace contains several important directories.

| Directory            | Purpose                      |
| -------------------- | ---------------------------- |
| /workspaces/autoware | Main source workspace        |
| build                | Intermediate build artifacts |
| install              | Installed ROS packages       |
| log                  | Build logs and diagnostics   |

---

# Persistent Workspace Behavior

The Dev Container mounts the Autoware workspace into Docker-managed storage.

Benefits include:

* persistent source code
* persistent build outputs
* reproducible development environments
* isolated dependency management

Workspace data remains available across:

* container restarts
* Docker restarts
* VS Code restarts

---


# 11. RViz GUI Configuration

# Overview

RViz provides the primary visualization environment for:

* ROS 2 topic visualization
* point cloud rendering
* map visualization
* localization verification
* trajectory visualization
* autonomous driving debugging

Because Autoware runs inside:

* WSL2
* Docker containers
* VS Code Dev Containers

graphical display forwarding must be configured correctly.

---

# GUI Forwarding Architecture

The graphical pipeline is organized as follows:

```text
RViz (Docker Container)
        ↓
Docker Networking
        ↓
WSL2
        ↓
Windows Display System
        ↓
RViz Window on Windows Desktop
```

---

# WSLg and X11 Considerations

Windows 11 includes built-in Linux GUI support through WSLg.

However, some Docker container environments may still require:

* X11 forwarding
* external X servers
* manual DISPLAY configuration

This section configures a stable RViz environment compatible with:

* WSL2
* Docker Desktop
* VS Code Dev Containers
* Autoware

---

# Configure DISPLAY Environment Variable

Open the VS Code integrated terminal inside the Dev Container.

## Run inside Dev Container

```bash
export DISPLAY=host.docker.internal:0
unset WAYLAND_DISPLAY
```

---

## DISPLAY Configuration Overview

| Variable        | Purpose                                  |
| --------------- | ---------------------------------------- |
| DISPLAY         | Enables X11 display forwarding           |
| WAYLAND_DISPLAY | Prevents Wayland compatibility conflicts |

---

# Verify DISPLAY Configuration

## Run inside Dev Container

```bash
echo $DISPLAY
```

Expected output:

```text
host.docker.internal:0
```

---

# Launch RViz

## Run inside Dev Container

```bash
rviz2
```

RViz initialization may require several seconds during first launch.

---

# Expected RViz Startup Behavior

A successful RViz startup should display:

* the RViz graphical interface
* 3D visualization panels
* coordinate frames
* ROS visualization tools
* Autoware visualization plugins

The application window should appear directly on the Windows desktop.

---

# Launch Autoware for Visualization Testing

Open a second terminal inside the Dev Container.

## Run inside Dev Container

```bash
source install/setup.bash
```

Launch Autoware using the included sample map:

```bash
ros2 launch autoware_launch autoware.launch.xml \
map_path:=/workspaces/autoware/install/autoware_test_utils/share/autoware_test_utils/test_map
```

---

# Expected Autoware Launch Behavior

Successful startup should display:

* ROS 2 node initialization
* localization modules
* planning modules
* perception modules
* DDS discovery messages
* RViz-related topic publication

Initial startup may require several minutes depending on system performance.

---

# Verify ROS 2 Communication

Open an additional terminal inside the Dev Container.

## Run inside Dev Container

```bash
source install/setup.bash
```

---

## List Active ROS Nodes

```bash
ros2 node list
```

Expected output should include Autoware-related nodes.

---

## List Active ROS Topics

```bash
ros2 topic list
```

Expected output should include:

* localization topics
* planning topics
* TF topics
* RViz visualization topics

---

# Initial RViz Configuration

After RViz launches successfully:

1. Locate the **Global Options** panel
2. Set the **Fixed Frame** value to:

```text
map
```

This configures RViz to use the Autoware map coordinate frame.

---

# Set Initial Vehicle Pose

Inside RViz:

1. Select:

```text
2D Pose Estimate
```

2. Click on a valid road location
3. Drag to define the vehicle heading direction

This initializes the localization system.

---

# Set Navigation Goal

Inside RViz:

1. Select:

```text
2D Goal Pose
```

2. Click a destination point on the map

Autoware then generates:

* route planning
* trajectory planning
* control commands

---

# Verify Visualization Data

The RViz environment should begin displaying:

* map data
* TF transforms
* planned trajectories
* localization markers
* perception visualization
* point cloud data

---

# Current Runtime Limitations

At this stage, the environment provides:

| Component      | Status        |
| -------------- | ------------- |
| Autoware       | Running       |
| ROS 2          | Running       |
| RViz           | Running       |
| Vehicle Motion | Not Available |

Vehicle motion is not yet available because:

* no simulator is connected
* no vehicle interface exists
* no sensor streams are active

Full autonomous driving functionality requires CARLA integration.

---

# Recommended Runtime Workflow

Recommended startup order for visualization testing:

1. Start Docker Desktop
2. Open Ubuntu WSL
3. Open VS Code Dev Container
4. Source the ROS environment
5. Launch Autoware
6. Launch RViz
7. Verify ROS topics
8. Set initial pose
9. Set navigation goal

---


# 12. CARLA Simulator Setup

# Install CARLA Simulator

Download the Windows packaged release of CARLA from:

[CARLA Simulator](https://carla.org/?utm_source=chatgpt.com)

---

## Recommended CARLA Versions

| CARLA Version | ROS 2 Compatibility |
| ------------- | ------------------- |
| 0.9.14        | ROS 2 Humble        |
| 0.9.15        | ROS 2 Humble        |

---

# Extract CARLA

Extract the downloaded CARLA archive to a directory with sufficient storage space.

Example installation path:

```text
C:\CARLA_0.9.15
```

---

## CARLA Directory Structure Overview

The extracted directory contains several important components.

| Component    | Purpose                   |
| ------------ | ------------------------- |
| CarlaUE4.exe | Main simulator executable |
| PythonAPI    | Python control API        |
| Import Tools | Asset import utilities    |

---

# Launch CARLA Simulator

Open Windows PowerShell.

Navigate to the CARLA installation directory.

## Run in Windows PowerShell

```powershell
cd C:\CARLA_0.9.15
```

Launch the simulator:

```powershell
.\CarlaUE4.exe
```

---

# Expected CARLA Startup Behavior

Successful startup should display:

* Unreal Engine rendering window
* simulation environment
* rendered map
* simulator HUD

Initial startup may require several minutes depending on:

* GPU performance
* storage speed
* shader compilation time

---

# Verify GPU Utilization

Open Windows Task Manager.

Navigate to:

```text
Performance → GPU
```

Verify:

* active GPU utilization
* increasing VRAM usage
* active 3D rendering load

---

# Spawn a Manual Vehicle

Initially, the CARLA world may contain no active vehicles.

Navigate to the CARLA Python examples directory.

## Run in Windows PowerShell

```powershell
cd PythonAPI\examples
```

Spawn a controllable vehicle:

```powershell
python manual_control.py
```

This launches:

* a controllable ego vehicle
* a pygame control window
* keyboard driving controls

---

# Manual Control Script Overview

The `manual_control.py` script:

* connects to CARLA
* spawns a vehicle
* attaches sensors
* enables keyboard control

This is useful for:

* simulator validation
* sensor testing
* graphics verification
* environment testing

---

# Verify CARLA Python Dependencies

If Python dependency errors occur, install the required packages.

## Run in Windows PowerShell

```powershell
pip install pygame numpy
```

---

# CARLA Networking Overview

The default CARLA networking configuration:

| Component | Default Value |
| --------- | ------------- |
| Host      | localhost     |
| Port      | 2000          |

The CARLA ROS bridge communicates with the simulator through TCP networking.

---

# 13. CARLA ROS Bridge Setup

# Install CARLA ROS Bridge

Open the VS Code integrated terminal inside the Dev Container.

## Run inside Dev Container

```bash
cd ~
git clone --recurse-submodules https://github.com/carla-simulator/ros-bridge.git
```

---

# Version Compatibility Requirements

CARLA simulator versions and ROS bridge branches must remain compatible.

Recommended combinations:

| CARLA  | ROS Bridge |
| ------ | ---------- |
| 0.9.14 | humble     |
| 0.9.15 | humble     |

Version mismatches may cause:

* connection failures
* sensor initialization failures
* API incompatibilities
* actor spawning failures

---

# Install ROS Bridge Dependencies

## Run inside Dev Container

```bash
cd ~/ros-bridge
```

Update rosdep:

```bash
rosdep update
```

Install dependencies:

```bash
rosdep install --from-paths src --ignore-src -r -y
```

---

# Build CARLA ROS Bridge

## Run inside Dev Container

```bash
colcon build --symlink-install --parallel-workers 1
```

---

# Source the ROS Bridge Workspace

## Run inside Dev Container

```bash
source install/setup.bash
```

This command exposes:

* ROS bridge packages
* launch files
* CARLA integration nodes
* ROS topic interfaces

---

# Start CARLA Before Launching the Bridge

Before launching the ROS bridge, ensure that:

* the simulator is fully loaded
* rendering is stable
* the simulation environment is responsive

---

# Launch CARLA ROS Bridge

## Run inside Dev Container

```bash
ros2 launch carla_ros_bridge carla_ros_bridge.launch.py
```

---

# Expected Bridge Startup Behavior

Successful startup should display:

* CARLA connection established
* sensor initialization
* ROS topic publication
* simulation clock synchronization

---

# Verify CARLA ROS Topics

Open a second terminal inside the Dev Container.

## Run inside Dev Container

```bash
source install/setup.bash
```

List CARLA topics:

```bash
ros2 topic list | grep carla
```

Expected topics may include:

```text
/carla/ego_vehicle/odometry
/carla/ego_vehicle/lidar
/carla/ego_vehicle/camera
/carla/ego_vehicle/imu
```

---

# Verify Simulation Clock

## Run inside Dev Container

```bash
ros2 topic echo /clock
```

Expected behavior:

* continuously updating timestamps
* synchronized simulation time

---

# Spawn Ego Vehicle

If no ego vehicle is automatically created:

## Run inside Dev Container

```bash
ros2 launch carla_spawn_objects carla_example_ego_vehicle.launch.py
```

---

# Verify Ego Vehicle Topics

## Run inside Dev Container

```bash
ros2 topic list | grep ego_vehicle
```

Expected topics may include:

```text
/carla/ego_vehicle/vehicle_status
/carla/ego_vehicle/odometry
/carla/ego_vehicle/lidar
```

---

# 14. Autoware–CARLA Integration

# Integrated Runtime Architecture

After successful integration, the runtime communication architecture becomes:

```text
CARLA
    ↓
CARLA ROS Bridge
    ↓
ROS 2 Topics
    ↓
Autoware
    ↓
Perception
    ↓
Planning
    ↓
Control
    ↓
Vehicle Commands
    ↓
CARLA Vehicle
```

---

# Connect CARLA to Autoware

Autoware now receives:

* LiDAR data
* camera streams
* IMU data
* odometry
* GNSS information

These inputs are processed for:

* localization
* perception
* planning
* control

---

# Launch the Integrated Stack

Ensure the following components are running simultaneously:

| Component        | Status  |
| ---------------- | ------- |
| CARLA Simulator  | Running |
| CARLA ROS Bridge | Running |
| Autoware         | Running |
| RViz             | Running |

---

# Engage Autoware

Some configurations require explicit engagement before autonomous driving begins.

## Run inside Dev Container

```bash
ros2 topic pub --once /autoware/engage autoware_auto_vehicle_msgs/msg/Engage "{engage: true}"
```

---

# Autonomous Driving Workflow

Inside RViz:

1. Set the initial vehicle pose
2. Set a navigation destination
3. Verify route generation
4. Engage Autoware
5. Observe autonomous vehicle motion inside CARLA

---

# Verify Planning Output

## Run inside Dev Container

```bash
ros2 topic echo /planning/scenario_planning/trajectory
```

Expected behavior:

* trajectory points continuously published
* active planning updates
* dynamic trajectory generation

---

# Verify Sensor Data Availability

Verify that Autoware receives sensor streams from CARLA.

## Run inside Dev Container

```bash
ros2 topic list | grep carla
```

Expected data sources include:

* LiDAR topics
* camera topics
* IMU topics
* odometry topics
* vehicle status topics

---
