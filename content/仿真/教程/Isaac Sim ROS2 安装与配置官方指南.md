---
type: tutorial
area: simulation
tags:
  - isaac-sim
  - ros2
  - jazzy
  - installation
  - setup
  - workspace
  - dds
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_ros.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Qls5dFzCxobtMLxHE8YcP5Tcn2b
---

# Isaac Sim ROS2 安装与配置官方指南

> 基于 NVIDIA 官方文档的 Isaac Sim + ROS2 Jazzy 完整安装与配置指南。

## 支持的平台与 ROS 版本

| 平台 | 支持的 ROS2 版本 |
|------|-----------------|
| Ubuntu 24.04 | **Jazzy（推荐）** |
| Ubuntu 22.04 | Humble, Jazzy |
| Windows 11 | Humble |

> **推荐**：ROS2 Jazzy on Ubuntu 24.04 是官方推荐配置。

## 前提条件（Ubuntu 24.04 + ROS2 Jazzy）

### 1. 安装 ROS2 Jazzy

按照官方安装说明为 Ubuntu 24.04 安装 ROS2 Jazzy。

### 2.（可选）安装 vision_msgs

仅当运行 vision_msgs 发布器时需要。`Detection2DArray` 和 `Detection3DArray` 消息类型（用于发布边界框）依赖此包：

```bash
sudo apt install ros-jazzy-vision-msgs
```

### 3.（可选）安装 ackermann_msgs

仅当需要 `ackermann_msgs` 发布器/订阅器时需要。`AckermannDriveStamped` 消息类型依赖此包：

```bash
sudo apt install ros-jazzy-ackermann-msgs
```

### 4. 配置 ROS 环境

在终端或 `~/.bashrc` 中 source ROS 环境，每次使用 ROS 命令前必须执行：

```bash
source /opt/ros/jazzy/setup.bash
```

## Isaac Sim ROS 工作空间

工作空间包含 ROS2 教程和示例所需的包。每次打开新终端都需要 source ROS2 工作空间。

### 包含的 ROS2 包

| 包名 | 说明 |
|-----|------|
| `carter_navigation` | NVIDIA Carter 机器人的启动文件和导航参数 |
| `cmdvel_to_ackermann` | 将 Twist 消息转换为 AckermannDriveStamped |
| `custom_message` | 自定义消息类型 |
| `h1_fullbody_controller` | H1 人形全身控制器启动文件和参数 |
| `isaac_compressed_image_decoder` | 使用 PyAV 的 H.264 压缩图像解码器节点 |
| `isaac_moveit` | MoveIt2 集成启动文件和参数 |
| `isaac_ros_navigation_goal` | 设置随机或用户定义的导航目标 |
| `isaac_ros2_messages` | 自定义 ROS2 服务接口（位姿和 prim 操作） |
| `isaacsim_bringup` | 将 Isaac Sim 作为 ROS2 节点运行的启动文件 |
| `isaac_tutorials` | 教程启动文件、RViz2 配置和脚本 |
| `iw_hub_navigation` | iw.hub 机器人导航启动文件和参数 |

### 工作空间设置步骤

```bash
# 1. 克隆仓库
git clone https://github.com/isaac-sim/IsaacSim-ros_workspaces

# 2. 安装构建工具
sudo apt install python3-rosdep build-essential
sudo apt install python3-colcon-common-extensions

# 3. Source ROS2
source /opt/ros/jazzy/setup.bash

# 4. 解决依赖
cd jazzy_ws
git submodule update --init --recursive
rosdep install -i --from-path src --rosdistro jazzy -y

# 5. 构建工作空间
colcon build

# 6. Source 工作空间
source /opt/ros/jazzy/setup.bash
cd jazzy_ws
source install/local_setup.bash
```

## 内部 ROS 库（可选）

如果没有原生 ROS2 安装，Isaac Sim 可以使用其**内部 ROS2 Jazzy**库（Ubuntu 24.04）。如果未 source 其他 ROS 库，Isaac Sim 会自动加载这些库。

### Standalone Python 脚本

在运行 Isaac Sim 前设置以下环境变量（如果安装在其他位置，调整 `isaac_sim_package_path`）：

```bash
export isaac_sim_package_path=$HOME/isaacsim
export ROS_DISTRO=jazzy
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$isaac_sim_package_path/exts/isaacsim.ros2.core/jazzy/lib
$isaac_sim_package_path/python.sh <path/to/standalone/script>
```

> **注意**：`LD_LIBRARY_PATH` 导出"每个终端只能设置一次"以避免冲突。

## 启用 ROS2 Bridge

### 选项 1：Fast DDS（推荐）

**单机**：使用默认 FastDDS 配置，使用共享内存传输，性能最佳。

**多机或 Docker**：在所有终端通过设置 `FASTRTPS_DEFAULT_PROFILES_FILE` 启用 UDP 传输：

- 如果设置了 ROS2 工作空间，文件位于 `<ros2_ws>/fastdds.xml`
- 否则，创建 `~/.ros/fastdds.xml` 并配置 UDP 传输配置文件

```bash
export FASTRTPS_DEFAULT_PROFILES_FILE=~/.ros/fastdds.xml
export ROS_DOMAIN_ID=(id_number)  # 可选
```

### 选项 2：Cyclone DDS

Linux 上支持 ROS2 Humble 和 Jazzy。切换方法：

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

### 选项 3：Zenoh

Linux 上支持 ROS2 Jazzy。安装和运行：

```bash
# 1. 安装
sudo apt install ros-jazzy-rmw-zenoh-cpp

# 2. 在单独终端启动 Zenoh 路由器
source /opt/ros/jazzy/setup.bash
ros2 run rmw_zenoh_cpp rmw_zenohd

# 3. 启动 Isaac Sim 前设置环境变量
export RMW_IMPLEMENTATION=rmw_zenoh_cpp
```

> **注意**：没有 Zenoh 路由器，节点将无法相互发现。

### 禁用 ROS Bridge

编辑 `~/isaacsim/apps/isaacsim.exp.full.kit`，将：

```
isaac.startup.ros_bridge_extension = "isaacsim.ros2.bridge"
```

改为：

```
isaac.startup.ros_bridge_extension = ""
```

## Docker 中运行 ROS

```bash
# 1. 克隆 Isaac Sim ROS 工作空间仓库并更新子模块
cd ~/IsaacSim-ros_workspaces
git submodule update --init --recursive

# 2. 启动容器（x86_64 示例）
xhost +
docker run -it --rm --net=host --env="DISPLAY" --env="ROS_DOMAIN_ID" \
  -v ~/IsaacSim-ros_workspaces/jazzy_ws:/jazzy_ws \
  --name ros_ws_docker osrf/ros:jazzy-desktop /bin/bash

# 3. 在容器内构建和 source
cd /${ROS_DISTRO}_ws
rosdep install --from-paths src --ignore-src --rosdistro=$ROS_DISTRO -y
source /opt/ros/$ROS_DISTRO/setup.sh
colcon build
source install/local_setup.bash

# 4. 打开运行中容器的新终端
docker exec -it ros_ws_docker /bin/bash -c 'source /opt/ros/$ROS_DISTRO/setup.bash; exec bash'
```

## Isaac Sim 5.1 + Jazzy 特殊说明

Isaac Sim 5.1 需要 Python 3.11，用户应遵循 Ubuntu 24.04 > Jazzy 说明。文档指出："在 Isaac Sim 终端中 source 系统级 ROS2 安装仅在使用 Python 3.11 从源码构建 Isaac Sim 时才有效。"

## NITROS Bridge

启用 NITROS bridge 选项可实现 Isaac Sim 和 Isaac ROS 之间的零拷贝 GPU 数据传输，但无论是否使用都会预分配 IPC GPU 内存：

```bash
./isaac-sim.sh --/exts/isaacsim.ros2.bridge/enable_nitros_bridge=true
```

## 相关页面

- [[仿真/概念/ROS2 Bridge 内部机制]]
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
- [[仿真/教程/传感器 ROS2 集成教程]]
