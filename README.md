# Autoware Development Environment on Windows 11 using WSL2, Docker, VS Code, and CARLA

## What This Guide Solves

Setting up Autoware on Windows using WSL2, Docker, and CARLA can be difficult due to compatibility issues, GPU integration problems, ROS 2 dependencies, container configuration, and simulator communication errors.

This guide provides a complete step-by-step workflow for building a stable Autoware development and simulation environment on Windows 11.

The guide helps solve:

* WSL2 installation and Linux environment setup
* Docker Desktop integration with WSL2
* NVIDIA GPU support inside Docker containers
* VS Code Dev Container configuration
* ROS 2 Humble development environment setup
* Autoware workspace creation and build process
* CARLA simulator integration with Autoware
* Common dependency and build failures
* DDS/network communication issues
* Container rebuild and recovery workflows
* Reproducible development environment configuration

This documentation is intended for:

* Students
* Robotics developers
* Autonomous driving researchers
* ROS 2 beginners
* Autoware contributors
* Windows users transitioning to Linux-based robotics development

---

# 1. Introduction

## Overview

This document describes a complete development and simulation environment for running [Autoware](https://autoware.org/) on Windows 11 using:

* Windows Subsystem for Linux 2 (WSL2)
* Ubuntu Linux
* Docker Desktop
* Visual Studio Code Dev Containers
* ROS 2 Humble
* CARLA Simulator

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

Before beginning installation, ensure the following requirements are met:

* Windows virtualization is enabled
* BIOS virtualization extensions are enabled
* Windows Update is fully updated
* NVIDIA drivers are installed if GPU acceleration is required
* Docker Desktop virtualization support is enabled

---

# 6. Host Environment Setup

## Enable Virtualization

### Verify BIOS Virtualization

Open Windows Task Manager:

```text
Ctrl + Shift + Esc
```

Navigate to:

```text
Performance → CPU
```

Verify the following status:

```text
Virtualization: Enabled
```

If virtualization is disabled:

1. Restart the computer.
2. Enter the BIOS/UEFI setup.
3. Enable:

   * Intel VT-x
   * AMD-V
4. Save changes and reboot the system.

---

## Install WSL2

### Install WSL

Open Windows PowerShell as Administrator.

#### Run in Windows PowerShell

```powershell
wsl --install
```

This command automatically:

* Enables the WSL feature
* Installs WSL2
* Downloads the default Linux distribution
* Configures required virtualization components

Restart the system after the installation completes.

---

## Install Ubuntu

After restarting Windows, install Ubuntu 22.04 LTS from the Microsoft Store.

Recommended distribution:

* Ubuntu 22.04 LTS

Launch Ubuntu from the Windows Start Menu after installation.

---

### Verify WSL Installation

Open Windows PowerShell.

#### Run in Windows PowerShell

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

## Install NVIDIA Drivers on Windows Host

> [!NOTE]
> This section is required only for systems with NVIDIA GPUs.

CUDA and NVIDIA drivers must be installed on the Windows host system before setting up the Autoware development environment.

When using:

* WSL2
* Docker Desktop
* VS Code Dev Containers

The Linux container accesses GPU resources through the Windows NVIDIA driver.

NVIDIA drivers should **not** be installed inside the Dev Container.

---

### Download NVIDIA Drivers

Download and install the latest NVIDIA driver for your GPU from:

[NVIDIA Driver Downloads](https://www.nvidia.com/Download/index.aspx)

Restart Windows after installation completes.

---

### Verify GPU Access in WSL2

Open the Ubuntu WSL terminal.

#### Run inside Ubuntu (WSL)

```bash
nvidia-smi
```

If GPU support is correctly configured, the command should display:

* GPU model
* Driver version
* CUDA version

---

## Configure Ubuntu

### Update System Packages

Open the Ubuntu WSL terminal.

#### Run inside Ubuntu (WSL)

```bash
sudo apt update && sudo apt upgrade -y
```

This updates:

* Package indexes
* Installed packages
* Security patches

---

## Install Essential Development Tools

### Run inside Ubuntu (WSL)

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

### Package Overview

| Package         | Purpose            |
| --------------- | ------------------ |
| build-essential | Compiler toolchain |
| git             | Version control    |
| curl            | HTTP downloads     |
| wget            | File downloads     |
| unzip           | Archive extraction |

---

## Configure Git

### Run inside Ubuntu (WSL)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

---

### Verify Git Configuration

```bash
git config --list
```

Expected output should display the configured username and email.

---

# 7. Docker Environment Setup

## Install Docker Desktop

Download and install Docker Desktop for Windows from:

[Docker Desktop](https://www.docker.com/products/docker-desktop/)

During installation:

* Enable the WSL2 backend
* Enable Ubuntu integration if prompted

Restart Windows if requested by the installer.

---

## Configure Docker Desktop for WSL2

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

## Enable Docker Integration in WSL2

> The following steps are adapted from the official Docker documentation:
> [https://docs.docker.com/desktop/features/wsl/](https://docs.docker.com/desktop/features/wsl/)

Docker Desktop allows Docker commands to run directly from the Ubuntu WSL terminal.

This enables:

* Linux-native Docker workflows
* Dev Container support
* ROS 2 containerized development
* Autoware container execution

---

### Verify WSL Distribution Version

Open Windows PowerShell.

#### Run in Windows PowerShell

```powershell
wsl.exe -l -v
```

Verify that the Ubuntu distribution uses:

```text
VERSION 2
```

---

### Upgrade Distribution to WSL2

If the Ubuntu distribution is not using WSL2:

#### Run in Windows PowerShell

```powershell
wsl.exe --set-version <distribution name> 2
```

Example:

```powershell
wsl.exe --set-version Ubuntu 2
```

---

### Set WSL2 as Default Version

Configure future Linux distributions to use WSL2 by default.

#### Run in Windows PowerShell

```powershell
wsl.exe --set-default-version 2
```

---

### Configure Default WSL Distribution

Docker Desktop integrates with the default WSL distribution.

Set Ubuntu as the default distribution if required.

#### Run in Windows PowerShell

```powershell
wsl.exe --set-default Ubuntu
```

---

### Verify Docker Desktop Uses Linux Containers

If the **WSL Integration** section does not appear in Docker Desktop:

1. Open the Docker Desktop system tray menu.
2. Select:

```text
Switch to Linux containers
```

Docker Desktop must run in Linux container mode for ROS 2 and Autoware development.

---

## Verify Docker Installation

Open the Ubuntu WSL terminal.

### Run inside Ubuntu (WSL)

```bash
docker --version
```

Expected output:

```text
Docker version XX.X.X
```

---

## Verify Docker Container Execution

### Run inside Ubuntu (WSL)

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

## Install Visual Studio Code

Download and install Visual Studio Code from:

[Visual Studio Code](https://code.visualstudio.com/download)

---

## Install Required VS Code Extensions

Install the following extensions inside Visual Studio Code.

| Extension                            | Purpose                   |
| ------------------------------------ | ------------------------- |
| Dev Containers                       | Containerized development |
| Robot Developer Extensions for ROS 2 | ROS 2 development support |

---

### Optional Extensions

The following extensions are recommended for improved development workflows.

| Extension | Purpose            |
| --------- | ------------------ |
| C/C++     | Native development |
| Docker    | Docker integration |
| Python    | Python tooling     |
| GitLens   | Git visualization  |

---

# 9. Autoware Workspace and Development Environment Setup

## Clone the Autoware Repository

Open the Ubuntu WSL terminal.

### Run inside Ubuntu (WSL)

```bash
cd ~
git clone https://github.com/autowarefoundation/autoware.git
cd autoware
git checkout 1.8.0
```

---

## Install Ansible

Autoware uses Ansible to automate dependency installation and development environment configuration.

### Run inside Ubuntu (WSL)

```bash
bash ansible/scripts/install-ansible.sh
```

This script installs:

* Ansible
* Required Python dependencies
* Development environment tooling

---

## Install Required Ansible Collections

### Run inside Ubuntu (WSL)

```bash
ansible-galaxy collection install -f -r ansible-galaxy-requirements.yaml
```

This command installs the required Ansible collections used by the Autoware setup system.

---

## Install Docker and Development Dependencies

### Run inside Ubuntu (WSL)

```bash
ansible-playbook autoware.dev_env.install_docker
```

This process installs and configures:

* Docker-related tooling
* Development environment utilities
* Required system dependencies
* ROS development support packages

---

## Download Runtime Artifacts

Autoware requires runtime artifacts that are not included directly in the repository.

These artifacts include:

* Machine learning models
* Neural network parameters
* Perception configuration files
* Runtime calibration data

Without these artifacts, certain Autoware modules may fail during launch.

Example error:

```text
centerpoint_tiny_ml_package.param.yaml not found
```

---

### Download Required Artifacts

### Run inside Dev Container

```bash
ansible-playbook \
/home/autoware/.ansible/collections/ansible_collections/autoware/dev_env/playbooks/download_artifacts.yaml \
-e data_dir=/home/autoware/autoware_data \
-e rosdistro=humble
```

The download process may require several minutes depending on:

* Internet speed
* Disk performance
* Artifact repository availability

---

## Verify Runtime Artifact Installation

### Run inside Dev Container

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

## Set Up the Autoware Workspace

Autoware uses a multi-repository workspace managed through `vcs`.

The following steps create the workspace structure and import all required repositories.

---

### Create the Workspace Source Directory

### Run inside Ubuntu (WSL)

```bash
mkdir -p src
```

---

### Import Autoware Dependencies

### Run inside Ubuntu (WSL)

```bash
vcs import src < repositories/autoware.repos
```

This command downloads all required Autoware repositories into the workspace.

Depending on internet speed, the import process may require several minutes.

---

## Open the Workspace in VS Code

After completing the dependency import process, open the Autoware workspace using Visual Studio Code.

### Run inside Ubuntu (WSL)

```bash
code .
```

This command opens the current WSL workspace directly inside Visual Studio Code.

---

## Open Autoware in a Dev Container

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

## Select Dev Container Configuration

Choose the development container appropriate for your system configuration.

| Container           | Includes             | GPU Support | Recommended For         |
| ------------------- | -------------------- | ----------- | ----------------------- |
| core-devel          | Minimal tools        | No          | Lightweight development |
| universe-devel      | Full Autoware        | No          | CPU-only systems        |
| universe-devel-cuda | Full Autoware + CUDA | Yes         | NVIDIA GPU + CARLA + AI |

Visual Studio Code automatically initializes the development container environment.

---

## Dev Container Initialization

Visual Studio Code automatically performs the following operations:

* Builds the development container
* Installs ROS dependencies
* Configures development tools
* Mounts the workspace into Docker

Initial container creation may require:

* 20 to 60 minutes
* Multiple gigabytes of downloads

Do not close Docker Desktop, WSL, or Visual Studio Code during initialization.

---

## Verify Dev Container Environment

After the Dev Container finishes initializing, open the VS Code integrated terminal.

---

### Verify Workspace Location

### Run inside Dev Container

```bash
pwd
```

Expected output:

```text
/workspaces/autoware
```

---

## Update System Packages

Open the VS Code integrated terminal after the Dev Container finishes initialization.

### Run inside Dev Container

```bash
sudo apt update && sudo apt upgrade -y
```

---

## Verify ROS 2 Installation

### Run inside Dev Container

```bash
ros2 --version
```

Successful output confirms:

* ROS 2 is installed
* The Dev Container initialized correctly
* The Autoware development environment is operational

---

## Update rosdep Database

Autoware uses `rosdep` to automatically install ROS dependencies.

### Run inside Dev Container

```bash
rosdep update
```

---

## Install ROS Dependencies

### Run inside Dev Container

```bash
rosdep install -y --from-paths src --ignore-src --rosdistro humble
```

This command installs:

* Missing ROS dependencies
* Required system libraries
* Development packages
* ROS middleware dependencies

---

# 10. Build Autoware

Autoware uses `colcon` as the ROS 2 workspace build system.

---

## Recommended Stable Build Configuration

### Run inside Dev Container

```bash id="y9igzd"
MAKEFLAGS="-j1" colcon build \
  --symlink-install \
  --parallel-workers 1 \
  --executor sequential \
  --cmake-args -DCMAKE_BUILD_TYPE=Release
```

---

## Build Configuration Overview

| Parameter                  | Description                                  |
| -------------------------- | -------------------------------------------- |
| MAKEFLAGS="-j1"            | Forces compiler-level single-threaded builds |
| --parallel-workers 1       | Limits package-level parallelism             |
| --executor sequential      | Prevents parallel package execution          |
| --symlink-install          | Uses symbolic links for development          |
| -DCMAKE_BUILD_TYPE=Release | Enables optimized Release builds             |

---

## Why `MAKEFLAGS="-j1"` Is Important

Even when using:

```bash id="3w8w9f"
--parallel-workers 1
```

Some packages may still internally create multiple compiler jobs during compilation.

This can cause:

* Sudden memory spikes
* Docker instability
* WSL2 out-of-memory crashes
* Killed compiler processes
* Random build failures

The following option forces internal compiler jobs into single-threaded mode:

```bash id="5m7nj3"
MAKEFLAGS="-j1"
```

This significantly improves build stability on:

* WSL2
* Docker Desktop
* Low-memory systems
* Systems with 16 GB RAM
* Systems with limited swap space

---

## Build Duration Expectations

Initial builds may require:

* 30 minutes to several hours
* Significant CPU usage
* High memory consumption
* Multiple gigabytes of storage

Build duration depends on:

* CPU performance
* Available RAM
* Docker resource allocation
* Storage speed

---

## Build Completion Verification

A successful build ends with output similar to:

```text id="o8isf3"
Summary: X packages finished
```

---

## Rebuild Failed Packages Only

If the build fails during execution, rebuilding the entire workspace is usually unnecessary.

You can rebuild only the failed package.

Example failed package:

```text id="clqzqf"
eagleye_rt
```

---

### Rebuild a Specific Failed Package

### Run inside Dev Container

```bash id="xfr0ae"
MAKEFLAGS="-j1" colcon build \
  --packages-select eagleye_rt \
  --symlink-install \
  --parallel-workers 1 \
  --executor sequential \
  --cmake-args -DCMAKE_BUILD_TYPE=Release
```

---

## Continue Remaining Packages After a Failure

To continue building only the remaining unfinished packages:

### Run inside Dev Container

```bash id="m06ng6"
MAKEFLAGS="-j1" colcon build \
  --packages-skip-build-finished \
  --symlink-install \
  --parallel-workers 1 \
  --executor sequential \
  --cmake-args -DCMAKE_BUILD_TYPE=Release
```

This command:

* Skips already completed packages
* Resumes the remaining build process
* Reduces unnecessary rebuild time

---

## Verify Installation Directories

### Run inside Dev Container

```bash id="v1g47k"
ls install
```

Successful output confirms that:

* The build completed successfully
* ROS packages were installed correctly
* The workspace is ready for runtime usage

---

## Configure ROS Environment Sourcing

ROS 2 workspaces must be sourced before ROS commands become available.

---

### Source the Workspace Manually

### Run inside Dev Container

```bash id="9jlwm7"
source install/setup.bash
```

This command configures:

* ROS environment variables
* Executable paths
* Package discovery paths
* Workspace overlays
* DDS middleware configuration

---

### Configure Automatic Workspace Sourcing

Automatically source the workspace whenever a new terminal session opens.

### Run inside Dev Container

```bash id="1qg8qm"
echo "source /workspaces/autoware/install/setup.bash" >> ~/.bashrc
```

Apply the updated shell configuration:

```bash id="llkg3f"
source ~/.bashrc
```

---

## Verify ROS Environment Availability

### Run inside Dev Container

```bash id="shufr4"
ros2 pkg list | head
```

Successful output confirms:

* The workspace is sourced correctly
* ROS 2 packages are discoverable
* The environment is operational

---

## Verify ROS 2 Communication

Open a second terminal inside the Dev Container.

### Run inside Dev Container

```bash id="ztopj8"
source install/setup.bash
```

List ROS nodes:

```bash id="12h9dk"
ros2 node list
```

List ROS topics:

```bash id="g17dz1"
ros2 topic list
```

At this stage, the output may be minimal because no major runtime systems are launched yet.

---

## Workspace Directory Structure

The Autoware workspace contains several important directories.

| Directory            | Purpose                      |
| -------------------- | ---------------------------- |
| /workspaces/autoware | Main source workspace        |
| build                | Intermediate build artifacts |
| install              | Installed ROS packages       |
| log                  | Build logs and diagnostics   |

---

## Persistent Workspace Behavior

The Dev Container mounts the Autoware workspace into Docker-managed storage.

Benefits include:

* Persistent source code
* Persistent build outputs
* Reproducible development environments
* Isolated dependency management

Workspace data remains available across:

* Container restarts
* Docker restarts
* VS Code restarts

---

# 11. RViz GUI Configuration

## Overview

RViz provides the primary visualization environment for:

* ROS 2 topic visualization
* Point cloud rendering
* Map visualization
* Localization verification
* Trajectory visualization
* Autonomous driving debugging

Because Autoware runs inside:

* WSL2
* Docker containers
* VS Code Dev Containers

Graphical display forwarding must be configured correctly.

---

## GUI Forwarding Architecture

The graphical pipeline is organized as follows:

```text id="sbyx1u"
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

## WSLg and X11 Considerations

Windows 11 includes built-in Linux GUI support through WSLg.

However, some Docker container environments may still require:

* X11 forwarding
* External X servers
* Manual DISPLAY configuration

This section configures a stable RViz environment compatible with:

* WSL2
* Docker Desktop
* VS Code Dev Containers
* Autoware

---

## Configure DISPLAY Environment Variable

Open the VS Code integrated terminal inside the Dev Container.

### Run inside Dev Container

```bash id="m2bjpd"
export DISPLAY=host.docker.internal:0
unset WAYLAND_DISPLAY
```

---

### DISPLAY Configuration Overview

| Variable        | Purpose                                  |
| --------------- | ---------------------------------------- |
| DISPLAY         | Enables X11 display forwarding           |
| WAYLAND_DISPLAY | Prevents Wayland compatibility conflicts |

---

## Verify DISPLAY Configuration

### Run inside Dev Container

```bash id="i2s9qn"
echo $DISPLAY
```

Expected output:

```text id="m3x6hu"
host.docker.internal:0
```

---

## Launch RViz

### Run inside Dev Container

```bash id="1q8v4h"
rviz2
```

RViz initialization may require several seconds during first launch.

---

## Expected RViz Startup Behavior

A successful RViz startup should display:

* The RViz graphical interface
* 3D visualization panels
* Coordinate frames
* ROS visualization tools
* Autoware visualization plugins

The application window should appear directly on the Windows desktop.

---

## Launch Autoware for Visualization Testing

Open a second terminal inside the Dev Container.

### Run inside Dev Container

```bash id="pzhpm5"
source install/setup.bash
```

Launch Autoware using the included sample map:

```bash id="gcejlwm"
ros2 launch autoware_launch autoware.launch.xml \
map_path:=/workspaces/autoware/install/autoware_test_utils/share/autoware_test_utils/test_map
```

---

## Expected Autoware Launch Behavior

Successful startup should display:

* ROS 2 node initialization
* Localization modules
* Planning modules
* Perception modules
* DDS discovery messages
* RViz-related topic publication

Initial startup may require several minutes depending on system performance.

---

## Verify ROS 2 Communication

Open an additional terminal inside the Dev Container.

### Run inside Dev Container

```bash id="7nqyzj"
source install/setup.bash
```

---

### List Active ROS Nodes

```bash id="i4xvsa"
ros2 node list
```

Expected output should include Autoware-related nodes.

---

### List Active ROS Topics

```bash id="ab1o6j"
ros2 topic list
```

Expected output should include:

* Localization topics
* Planning topics
* TF topics
* RViz visualization topics

---

## Initial RViz Configuration

After RViz launches successfully:

1. Locate the **Global Options** panel.
2. Set the **Fixed Frame** value to:

```text id="pb6k34"
map
```

This configures RViz to use the Autoware map coordinate frame.

---

## Set Initial Vehicle Pose

Inside RViz:

1. Select:

```text id="66w7r0"
2D Pose Estimate
```

2. Click on a valid road location.
3. Drag to define the vehicle heading direction.

This initializes the localization system.

---

## Set Navigation Goal

Inside RViz:

1. Select:

```text id="p5g1y7"
2D Goal Pose
```

2. Click a destination point on the map.

Autoware then generates:

* Route planning
* Trajectory planning
* Control commands

---

## Verify Visualization Data

The RViz environment should begin displaying:

* Map data
* TF transforms
* Planned trajectories
* Localization markers
* Perception visualization
* Point cloud data

---

## Current Runtime Limitations

At this stage, the environment provides:

| Component      | Status        |
| -------------- | ------------- |
| Autoware       | Running       |
| ROS 2          | Running       |
| RViz           | Running       |
| Vehicle Motion | Not Available |

Vehicle motion is not yet available because:

* No simulator is connected
* No vehicle interface exists
* No sensor streams are active

Full autonomous driving functionality requires CARLA integration.

---

## Recommended Runtime Workflow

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

## Install CARLA Simulator

Download the Windows packaged release of CARLA from:

[CARLA Simulator](https://carla.org/?utm_source=chatgpt.com)

---

## Recommended CARLA Versions

| CARLA Version | ROS 2 Compatibility |
| ------------- | ------------------- |
| 0.9.14        | ROS 2 Humble        |
| 0.9.15        | ROS 2 Humble        |

---

## Extract CARLA

Extract the downloaded CARLA archive to a directory with sufficient storage space.

Example installation path:

```text id="ctj1h6"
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

## Launch CARLA Simulator

Open Windows PowerShell.

Navigate to the CARLA installation directory.

### Run in Windows PowerShell

```powershell id="j0g5ul"
cd C:\CARLA_0.9.15
```

Launch the simulator:

```powershell id="g6egxk"
.\CarlaUE4.exe
```

---

## Expected CARLA Startup Behavior

Successful startup should display:

* Unreal Engine rendering window
* Simulation environment
* Rendered map
* Simulator HUD

Initial startup may require several minutes depending on:

* GPU performance
* Storage speed
* Shader compilation time

---

## Verify GPU Utilization

Open Windows Task Manager.

Navigate to:

```text id="ny7ydr"
Performance → GPU
```

Verify:

* Active GPU utilization
* Increasing VRAM usage
* Active 3D rendering load

---

## Spawn a Manual Vehicle

Initially, the CARLA world may contain no active vehicles.

Navigate to the CARLA Python examples directory.

### Run in Windows PowerShell

```powershell id="7vj3kh"
cd PythonAPI\examples
```

Spawn a controllable vehicle:

```powershell id="s1g7lw"
python manual_control.py
```

This launches:

* A controllable ego vehicle
* A pygame control window
* Keyboard driving controls

---

## Manual Control Script Overview

The `manual_control.py` script:

* Connects to CARLA
* Spawns a vehicle
* Attaches sensors
* Enables keyboard control

This is useful for:

* Simulator validation
* Sensor testing
* Graphics verification
* Environment testing

---

## Verify CARLA Python Dependencies

If Python dependency errors occur, install the required packages.

### Run in Windows PowerShell

```powershell id="uj95xw"
pip install pygame numpy
```

---

## CARLA Networking Overview

The default CARLA networking configuration:

| Component | Default Value |
| --------- | ------------- |
| Host      | localhost     |
| Port      | 2000          |

The CARLA ROS bridge communicates with the simulator through TCP networking.

---

# 13. CARLA ROS Bridge Setup

## Install CARLA ROS Bridge

Open the VS Code integrated terminal inside the Dev Container.

### Run inside Dev Container

```bash id="c0y9u2"
cd ~
git clone --recurse-submodules https://github.com/carla-simulator/ros-bridge.git
```

---

## Version Compatibility Requirements

CARLA simulator versions and ROS bridge branches must remain compatible.

Recommended combinations:

| CARLA  | ROS Bridge |
| ------ | ---------- |
| 0.9.14 | humble     |
| 0.9.15 | humble     |

Version mismatches may cause:

* Connection failures
* Sensor initialization failures
* API incompatibilities
* Actor spawning failures

---

## Install ROS Bridge Dependencies

### Run inside Dev Container

```bash id="7noynd"
cd ~/ros-bridge
```

Update `rosdep`:

```bash id="p6zbjb"
rosdep update
```

Install dependencies:

```bash id="nq6txz"
rosdep install --from-paths src --ignore-src -r -y
```

---

## Build CARLA ROS Bridge

### Run inside Dev Container

```bash id="dhl6ut"
colcon build --symlink-install --parallel-workers 1
```

---

## Source the ROS Bridge Workspace

### Run inside Dev Container

```bash id="x7zv5i"
source install/setup.bash
```

This command exposes:

* ROS bridge packages
* Launch files
* CARLA integration nodes
* ROS topic interfaces

---

## Start CARLA Before Launching the Bridge

Before launching the ROS bridge, ensure that:

* The simulator is fully loaded
* Rendering is stable
* The simulation environment is responsive

---

## Launch CARLA ROS Bridge

### Run inside Dev Container

```bash id="n0zq2t"
ros2 launch carla_ros_bridge carla_ros_bridge.launch.py
```

---

## Expected Bridge Startup Behavior

Successful startup should display:

* CARLA connection established
* Sensor initialization
* ROS topic publication
* Simulation clock synchronization

---

## Verify CARLA ROS Topics

Open a second terminal inside the Dev Container.

### Run inside Dev Container

```bash id="6w6b1g"
source install/setup.bash
```

List CARLA topics:

```bash id="6drw9u"
ros2 topic list | grep carla
```

Expected topics may include:

```text id="2m0d8z"
/carla/ego_vehicle/odometry
/carla/ego_vehicle/lidar
/carla/ego_vehicle/camera
/carla/ego_vehicle/imu
```

---

## Verify Simulation Clock

### Run inside Dev Container

```bash id="8g7o4i"
ros2 topic echo /clock
```

Expected behavior:

* Continuously updating timestamps
* Synchronized simulation time

---

## Spawn Ego Vehicle

If no ego vehicle is automatically created:

### Run inside Dev Container

```bash id="f3rvl2"
ros2 launch carla_spawn_objects carla_example_ego_vehicle.launch.py
```

---

## Verify Ego Vehicle Topics

### Run inside Dev Container

```bash id="kzw5pd"
ros2 topic list | grep ego_vehicle
```

Expected topics may include:

```text id="l5e1g8"
/carla/ego_vehicle/vehicle_status
/carla/ego_vehicle/odometry
/carla/ego_vehicle/lidar
```

---

# 14. Autoware–CARLA Integration

## Integrated Runtime Architecture

After successful integration, the runtime communication architecture becomes:

```text id="n6v43o"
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

## Connect CARLA to Autoware

Autoware now receives:

* LiDAR data
* Camera streams
* IMU data
* Odometry
* GNSS information

These inputs are processed for:

* Localization
* Perception
* Planning
* Control

---

## Launch the Integrated Stack

Ensure the following components are running simultaneously:

| Component        | Status  |
| ---------------- | ------- |
| CARLA Simulator  | Running |
| CARLA ROS Bridge | Running |
| Autoware         | Running |
| RViz             | Running |

---

## Engage Autoware

Some configurations require explicit engagement before autonomous driving begins.

### Run inside Dev Container

```bash id="a1pt5m"
ros2 topic pub --once /autoware/engage autoware_auto_vehicle_msgs/msg/Engage "{engage: true}"
```

---

## Autonomous Driving Workflow

Inside RViz:

1. Set the initial vehicle pose.
2. Set a navigation destination.
3. Verify route generation.
4. Engage Autoware.
5. Observe autonomous vehicle motion inside CARLA.

---

## Verify Planning Output

### Run inside Dev Container

```bash id="2fxq7m"
ros2 topic echo /planning/scenario_planning/trajectory
```

Expected behavior:

* Trajectory points continuously published
* Active planning updates
* Dynamic trajectory generation

---

## Verify Sensor Data Availability

Verify that Autoware receives sensor streams from CARLA.

### Run inside Dev Container

```bash id="a98c3h"
ros2 topic list | grep carla
```

Expected data sources include:

* LiDAR topics
* Camera topics
* IMU topics
* Odometry topics
* Vehicle status topics

---