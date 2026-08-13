---
type: tutorial
area: simulation
tags:
  - isaac-sim
  - ros2-jazzy
  - mobile-manipulator
  - slam
  - nav2
  - moveit
  - complete-tutorial
sources:
  - raw/isaaclab/how-to/import_new_asset.html
  - raw/isaaclab/tutorials/01_assets/add_new_robot.html
  - raw/isaaclab/policy_deployment/02_gear_assembly/gear_assembly_policy.html
  - raw/isaaclab/setup/ecosystem.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/FF3DdrzYsowfpexUmpIc0zk0nrf
---

# Isaac Sim 5.1 + ROS2 Jazzy 移动操作机器人完整仿真教程

> **目标读者**：拥有 USD 场景 + URDF 机器人模型，希望搭建完整仿真系统（SLAM + Nav2 + MoveIt）的研发人员
>
> **机器人配置**：移动底盘 + 机械臂 + RGB-D 相机 + 激光雷达 + 关节编码器 + IMU
>
| 版本要求 | 版本 |
|---------|------|
| Isaac Sim | 5.1.0 |
| Isaac Lab | 2.x (main) |
| ROS2 | Jazzy |
| Python (Isaac Sim) | 3.11 (bundled) |
| Python (ROS2) | 3.11 或 3.12 |
| Ubuntu | 24.04 |

---

## 目录

1. [## 1. 整体架构概览](#1-整体架构概览)
2. [## 2. 环境准备与安装](#2-环境准备与安装)
3. [## 3. 阶段-1资产准备](#3-阶段-1资产准备)
4. [## 4. 阶段-2isaac-lab-场景配置](#4-阶段-2isaac-lab-场景配置)
5. [## 5. 阶段-3ros2-bridge-配置](#5-阶段-3ros2-bridge-配置)
6. [## 6. 阶段-4ros2_control-集成](#6-阶段-4ros2_control-集成)
7. [## 7. 阶段-5isaac-ros-集成slam--nav2--moveit](#7-阶段-5isaac-ros-集成slam--nav2--moveit)
8. [## 8. 阶段-6启动与测试](#8-阶段-6启动与测试)
9. [[#9-故障排除]]
10. [[#附录-aisaac-ros-包清单]]
11. [[#附录-b文件结构总览]]
12. [[#附录-c关键-topic-映射]]

---

## 1. 整体架构概览

### 1.1 系统架构图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           完整仿真系统架构                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                   Isaac Sim 5.1 (Python 3.11)                       │    │
│  │                                                                     │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐   │    │
│  │  │  USD 场景     │  │  机器人 USD   │  │  传感器模拟               │   │    │
│  │  │  (环境)       │  │  (从URDF转换) │  │  - RGB-D 相机            │   │    │
│  │  │              │  │              │  │  - 激光雷达               │   │    │
│  │  │              │  │              │  │  - IMU                   │   │    │
│  │  └──────────────┘  └──────────────┘  └──────────────────────────┘   │    │
│  │                              │                                      │    │
│  │                              ▼                                      │    │
│  │  ┌──────────────────────────────────────────────────────────────┐   │    │
│  │  │                    ROS2 Bridge                               │   │    │
│  │  │  - 发布: /joint_states, /tf, /scan, /camera/*, /imu           │   │    │
│  │  │  - 订阅: /joint_commands, /cmd_vel, /goal_pose                │   │    │
│  │  └──────────────────────────────────────────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                              │                                              │
│                              │ ROS2 Topic                                   │
│                              ▼                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │                   ROS2 Jazzy (Python 3.12)                          │    │
│  │                                                                     │    │
│  │  ┌───────────────────────────────────────────────────────────────┐  │    │
│  │  │              ros2_control (Controller Manager)                │  │    │
│  │  │  ┌──────────────────┐  ┌────────────────┐  ┌───────────────┐  │  │    │
│  │  │  │ HardwareInterface│  │ DiffDrive      │  │ Arm           │  │  │    │
│  │  │  │ (Isaac Sim桥接)   │  │ Controller     │  │ Controller    │  │  │    │
│  │  │  └──────────────────┘  └────────────────┘  └───────────────┘  │  │    │
│  │  └───────────────────────────────────────────────────────────────┘  │    │
│  │                              │                                      │    │
│  │          ┌──────────────────┼──────────────────┐                    │    │
│  │          ▼                  ▼                  ▼                    │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐   │    │
│  │  │ Isaac ROS    │  │ Nav2         │  │ MoveIt                   │   │    │
│  │  │ Visual SLAM  │  │ (导航栈)      │  │ (运动规划 + 抓取)          │   │    │
│  │  │ (建图+定位)   │  │              │  │                          │   │    │
│  │  └──────────────┘  └──────────────┘  └──────────────────────────┘   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 数据流

```
传感器数据流（Isaac Sim → ROS2）：
  相机图像 → /camera/color/image_raw, /camera/depth/image_rect_raw
  激光扫描 → /scan
  IMU数据 → /imu
  关节状态 → /joint_states
  TF变换 → /tf, /tf_static

控制指令流（ROS2 → Isaac Sim）：
  底盘速度 → /cmd_vel
  关节轨迹 → /arm_controller/joint_trajectory
  导航目标 → /goal_pose
```

### 1.3 关键设计决策

| 决策                    | 选择                    | 原因                    |
| --------------------- | --------------------- | --------------------- |
| Isaac Sim 与 ROS2 通信方式 | ROS2 Topic            | 版本隔离，互不影响             |
| 控制框架                  | ros2_control          | SLAM/Nav2/MoveIt 标准接口 |
| SLAM 方案               | Isaac ROS Visual SLAM | NVIDIA 官方优化，支持立体相机    |
| 导航方案                  | Nav2                  | ROS2 标准导航栈            |
| 抓取方案                  | MoveIt                | ROS2 标准运动规划框架         |

---

## 2. 环境准备与安装

### 2.1 系统要求

| 组件     | 要求                                         |
| ------ | ------------------------------------------ |
| 操作系统   | Ubuntu 24.04                               |
| GPU    | NVIDIA RTX 3060 或更高（推荐 RTX 4080+）          |
| GPU 驱动 | 535 或更高                                    |
| CUDA   | 12.0+                                      |
| 磁盘空间   | 50 GB+（Isaac Sim ~20GB，ROS2 ~5GB，模型 ~25GB） |
| 内存     | 32 GB+                                     |

### 2.2 安装 Isaac Sim 5.1

```bash
# 方法 A：通过 NVIDIA Omniverse Launcher（推荐）
# 1. 下载 Omniverse Launcher: https://www.nvidia.com/en-us/omniverse/
# 2. 安装 Isaac Sim 5.1.0
# 3. 默认安装路径: ~/isaac-sim/

# 方法 B：通过 pip（无 GUI）
pip install "isaacsim[all,extscache]==5.1.0" --extra-index-url https://pypi.nvidia.com

# 验证安装
~/isaac-sim/python.sh -c "import isaacsim; print('Isaac Sim OK')"
~/isaac-sim/python.sh -c "import omni; print('Omniverse OK')"
```

### 2.3 安装 Isaac Lab

```bash
# 克隆 Isaac Lab
git clone https://github.com/isaac-sim/IsaacLab.git
cd IsaacLab

# 安装（使用 Isaac Sim 自带的 Python 3.11）
./isaaclab.sh --install

# 验证安装
./isaaclab.sh -p source/isaaclab/test/dummy.py
```

### 2.4 安装 ROS2 Jazzy

```bash
# 添加 ROS2 仓库
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] https://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# 安装 ROS2 Jazzy
sudo apt update
sudo apt install ros-jazzy-desktop python3-rosdep -y

# 初始化 rosdep
sudo rosdep init
rosdep update

# 验证安装
source /opt/ros/jazzy/setup.bash
ros2 --version
```

### 2.5 安装 Isaac ROS 和 ROS2 工具

```bash
# ========== Isaac ROS（NVIDIA 官方 ROS2 包）==========

# Isaac ROS Visual SLAM（建图+定位）
sudo apt install ros-jazzy-isaac-ros-visual-slam

# Isaac ROS Image Pipeline（图像处理流水线）
sudo apt install ros-jazzy-isaac-ros-image-pipeline

# Isaac ROS FoundationPose（6D 位姿估计，用于抓取）
sudo apt install ros-jazzy-isaac-ros-foundation-pose

# ========== ROS2 导航与操作工具 ==========

# Nav2（导航栈）
sudo apt install ros-jazzy-navigation2 ros-jazzy-nav2-bringup

# MoveIt（运动规划）
sudo apt install ros-jazzy-moveit

# ros2_control（硬件接口框架）
sudo apt install ros-jazzy-ros2-control ros-jazzy-ros2-controllers

# 其他工具
sudo apt install ros-jazzy-joint-state-publisher-gui
sudo apt install ros-jazzy-robot-state-publisher
sudo apt install ros-jazzy-rviz2
```

### 2.6 创建工作空间

```bash
# 创建 ROS2 工作空间
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src

# 创建机器人启动包
ros2 pkg create --build-type ament_cmake \
    --dependencies rclcpp std_msgs sensor_msgs geometry_msgs \
    trajectory_msgs nav_msgs \
    my_robot_bringup

# 创建 HardwareInterface 包（C++）
ros2 pkg create --build-type ament_cmake \
    --dependencies rclcpp hardware_interface sensor_msgs trajectory_msgs \
    my_robot_hardware

# 创建机器人描述包
ros2 pkg create --build-type arobot_description

# 编译工作空间
cd ~/ros2_ws
colcon build --symlink-install
source install/setup.bash
```

### 2.7 环境变量配置

```bash
# ~/.bashrc 中添加以下内容

# Isaac Sim 环境（自带 Python 3.11）
export ISAAC_PATH="$HOME/isaac-sim"
export PATH="$ISAAC_PATH:$PATH"

# Isaac Lab 环境
export ISAAC_LAB_PATH="$HOME/IsaacLab"

# ROS2 Jazzy 环境
source /opt/ros/jazzy/setup.bash

# ROS2 工作空间
export ROS2_WS="$HOME/ros2_ws"
source $ROS2_WS/install/setup.bash

# 使用仿真时间
export ROS_SIM_TIME=true

# 避免 Python 版本冲突
# Isaac Sim 使用自带 Python，不影响系统 Python
```

---

## 3. 阶段 1：资产准备

### 3.1 URDF 文件预处理

在转换前，需要清理 URDF 文件，**保留 ros2_control 配置，删除 Gazebo 插件**：

```xml
<?xml version="1.0"?>
<robot name="my_mobile_manipulator">

  <!-- ========== 保留的内容 ========== -->
  
  <!-- 连杆定义 -->
  <link name="base_footprint"/>
  <link name="base_link">
    <visual>
      <geometry><box size="0.6 0.4 0.2"/></geometry>
      <material name="blue"><color rgba="0 0 1 1"/></material>
    </visual>
    <collision>
      <geometry><box size="0.6 0.4 0.2"/></geometry>
    </collision>
    <inertial>
      <mass value="20.0"/>
      <inertia ixx="0.1" ixy="0" ixz="0" iyy="0.1" iyz="0" izz="0.1"/>
    </inertial>
  </link>

  <!-- 关节定义 -->
  <joint name="base_joint" type="fixed">
    <parent link="base_footprint"/>
    <child link="base_link"/>
  </joint>

  <!-- 移动底盘关节 -->
  <link name="left_wheel_link"/>
  <joint name="left_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="left_wheel_link"/>
    <limit effort="100" velocity="10"/>
    <axis xyz="0 0 1"/>
    <dynamics damping="0.0" friction="0.0"/>
  </joint>

  <link name="right_wheel_link"/>
  <joint name="right_wheel_joint" type="continuous">
    <parent link="base_link"/>
    <child link="right_wheel_link"/>
    <limit effort="100" velocity="10"/>
    <axis xyz="0 0 1"/>
    <dynamics damping="0.0" friction="0.0"/>
  </joint>

  <!-- 机械臂关节 -->
  <link name="arm_base_link"/>
  <joint name="arm_base_joint" type="fixed">
    <parent link="base_link"/>
    <child link="arm_base_link"/>
  </joint>

  <link name="arm_link1"/>
  <joint name="arm_joint1" type="revolute">
    <parent link="arm_base_link"/>
    <child link="arm_link1"/>
    <limit lower="-3.14" upper="3.14" effort="80" velocity="10"/>
    <axis xyz="0 0 1"/>
    <dynamics damping="0.0" friction="0.0"/>
  </joint>

  <!-- 其他关节... -->

  <!-- 传感器链接 -->
  <link name="camera_link"/>
  <joint name="camera_joint" type="fixed">
    <parent link="base_link"/>
    <child link="camera_link"/>
    <origin xyz="0.3 0 0.5" rpy="0 0 0"/>
  </joint>

  <link name="lidar_link"/>
  <joint name="lidar_joint" type="fixed">
    <parent link="base_link"/>
    <child link="lidar_link"/>
    <origin xyz="0 0 0.3" rpy="0 0 0"/>
  </joint>

  <link name="imu_link"/>
  <joint name="imu_joint" type="fixed">
    <parent link="base_link"/>
    <child link="imu_link"/>
  </joint>

  <!-- ========== ros2_control 配置（保留！）========== -->
  <ros2_control name="IsaacSimSystem" type="system">
    <hardware>
      <plugin>my_robot_hardware/IsaacSimSystemHardware</plugin>
    </hardware>
    
    <!-- 底盘关节 -->
    <joint name="left_wheel_joint">
      <command_interface name="velocity"/>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
    <joint name="right_wheel_joint">
      <command_interface name="velocity"/>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
    
    <!-- 机械臂关节 -->
    <joint name="arm_joint1">
      <command_interface name="position"/>
      <state_interface name="position"/>
      <state_interface name="velocity"/>
    </joint>
    <!-- 其他关节... -->
  </ros2_control>

  <!-- ========== 必须删除的内容 ========== -->
  
  <!-- ❌ 删除所有 <gazebo> 标签 -->
  <!-- <gazebo>
    <plugin name="..." filename="...">...</plugin>
  </gazebo> -->
  
  <!-- ❌ 删除 <transmission> 标签（除非使用 ros2_control 的 transmission）-->
  
  <!-- ❌ 删除 Gazebo 材质标签 -->
  <!-- <gazebo reference="link_name">
    <material>Gazebo/Red</material>
  </gazebo> -->

</robot>
```

### 3.2 URDF → USD 转换

```bash
# 进入 Isaac Lab 目录
cd ~/IsaacLab

# 转换机器人 URDF
./isaaclab.sh -p scripts/tools/convert_urdf.py \
  ~/ros2_ws/src/my_robot_description/urdf/my_robot.urdf \
  source/my_robot_project/data/Robots/my_robot/my_robot.usd \
  --merge-joints \
  --joint-stiffness 0.0 \
  --joint-damping 0.0 \
  --joint-target-type none \
  --headless

# 验证转换结果
./isaaclab.sh -p scripts/tools/convert_urdf.py \
  ~/ros2_ws/src/my_robot_description/urdf/my_robot.urdf \
  source/my_robot_project/data/Robots/my_robot/my_robot.usd \
  --headless
```

**转换参数说明**：

| 参数                    | 说明       | 推荐值                     |
| --------------------- | -------- | ----------------------- |
| `--fix-base`          | 固定基座     | 移动机器人不加                 |
| `--merge-joints`      | 合并固定关节   | 推荐开启                    |
| `--joint-stiffness`   | 关节刚度     | 0.0（由 ros2_control 控制）  |
| `--joint-damping`     | 关节阻尼     | 0.0（由 ros2_control 控制）  |
| `--joint-target-type` | 目标类型     | none（由 ros2_control 控制） |
| `--headless`          | 无 GUI 模式 | 转换时使用                   |

### 3.3 USD 场景准备

如果你的 USD 场景来自其他软件（Blender、Maya 等），确保：

| 检查项 | 要求              |
| --- | --------------- |
| 单位  | 米（meters）       |
| 坐标系 | Z 轴向上（与 ROS 一致） |
| 实例化 | 大规模场景使用实例化资产    |
| 碰撞体 | 简化碰撞体以提高性能      |
| 材质  | 使用 MDL 或预览材质    |

---

## 4. 阶段 2：Isaac Lab 场景配置

### 4.1 创建项目结构

```bash
cd ~/IsaacLab
./isaaclab.sh --new

# 选择：
# - 外部项目（external）
# - Manager-based 工作流
# - 选择 RL 框架（后续可忽略）

# 或者手动创建
mkdir -p source/my_robot_project/my_robot_project/{config,scripts,data}
mkdir -p source/my_robot_project/data/Robots/my_robot
mkdir -p source/my_robot_project/data/Scenes/my_scene
```

### 4.2 机器人配置（config/robot_cfg.py）

```python
# source/my_robot_project/my_robot_project/config/robot_cfg.py

import isaaclab.sim as sim_utils
from isaaclab.actuators import ImplicitActuatorCfg, DifferentialDriveActuatorCfg
from isaaclab.assets import ArticulationCfg
from isaaclab.utils import configclass


@configclass
class MyRobotCfg(ArticulationCfg):
    """完整移动操作机器人配置"""
    
    spawn=sim_utils.UsdFileCfg(
        usd_path="/path/to/my_robot.usd",
        rigid_props=sim_utils.RigidBodyPropertiesCfg(
            disable_gravity=False,
            max_depenetration_velocity=5.0,
            enable_gyroscopic_forces=True,
        ),
        articulation_props=sim_utils.ArticulationRootPropertiesCfg(
            enabled_self_collisions=False,
            solver_position_iteration_count=8,
            solver_velocity_iteration_count=0,
        ),
    ),
    
    init_state=ArticulationCfg.InitialStateCfg(
        pos=(0.0, 0.0, 0.1),
        joint_pos={
            "left_wheel_joint": 0.0,
            "right_wheel_joint": 0.0,
            "arm_joint1": 0.0,
            "arm_joint2": 0.0,
            "arm_joint3": 0.0,
            "arm_joint4": 0.0,
            "arm_joint5": 0.0,
            "arm_joint6": 0.0,
        },
    ),
    
    actuators={
        # 底盘差速驱动
        "diff_drive": DifferentialDriveActuatorCfg(
            joint_names_expr=["left_wheel_joint", "right_wheel_joint"],
            wheel_radius=0.1,
            wheel_separation=0.5,
            effort_limit_sim=50.0,
            velocity_limit_sim=10.0,
        ),
        # 机械臂关节
        "arm_joints": ImplicitActuatorCfg(
            joint_names_expr=["arm_joint[1-6]"],
            effort_limit_sim=80.0,
            velocity_limit_sim=10.0,
            stiffness=0.0,
            damping=0.0,
        ),
    },
```

### 4.3 传感器配置（config/sensor_cfg.py）

```python
# source/my_robot_project/my_robot_project/config/sensor_cfg.py

import isaaclab.sim as sim_utils
from isaaclab.sensors import CameraCfg, ImuCfg, RayCasterCfg, patterns
from isaaclab.utils import configclass


@configclass
class RGBCameraCfg:
    """RGB-D 相机（如 Intel RealSense D435）"""
    
    camera = CameraCfg(
        prim_path="{ENV_REGEX_NS}/Robot/camera_link/camera",
        update_period=1/30,  # 30 Hz
        data_types=["rgb", "distance_to_image_plane"],
        width=640,
        height=480,
        offset=CameraCfg.OffsetCfg(
            pos=(0.0, 0.0, 0.0),
            rot=(0.5, -0.5, 0.5, -0.5),
            convention="ros",
        ),
    )


@configclass
class LidarCfg:
    """2D 激光雷达（如 RPLiDAR S2）"""
    
    lidar = RayCasterCfg(
        prim_path="{ENV_REGEX_NS}/Robot/lidar_link/lidar",
        update_period=1/10,  # 10 Hz
        offset=RayCasterCfg.OffsetCfg(pos=(0.0, 0.0, 0.0)),
        attach_yaw_only=True,
        pattern_cfg=patterns.LidarPatternCfg(
            channels=1,  # 2D 激光
            vertical_fov_range=(0.0, 0.0),
            horizontal_fov_range=(-180.0, 180.0),
            horizontal_res=2.0,
        ),
        debug_vis=False,
        max_distance=30.0,
        min_distance=0.1,
    )


@configclass
class ImuCfgWrapper:
    """IMU 传感器"""
    
    imu = ImuCfg(
        prim_path="{ENV_REGEX_NS}/Robot/imu_link/imu",
        update_period=1/100,  # 100 Hz
        gravity_bias=(0.0, 0.0, -9.81),
    )
```

### 4.4 场景配置（config/scene_cfg.py）

```python
# source/my_robot_project/my_robot_project/config/scene_cfg.py

import isaaclab.sim as sim_utils
from isaaclab.scene import InteractiveSceneCfg
from isaaclab.terrains import TerrainImporterCfg
from isaaclab.utils import configclass

from .robot_cfg import MyRobotCfg
from .sensor_cfg import RGBCameraCfg, LidarCfg, ImuCfgWrapper


@configclass
class MySceneCfg(InteractiveSceneCfg):
    """场景配置"""
    
    num_envs = 1  # ROS2 控制通常用 1 个环境
    env_spacing = 2.0
    replicate_physics = True
    
    # 地形/环境
    terrain = TerrainImporterCfg(
        prim_path="/World/ground",
        terrain_type="plane",
        physics_material=sim_utils.RigidBodyMaterialCfg(
            friction_combine_mode="average",
            restitution_combine_mode="average",
            static_friction=1.0,
            dynamic_friction=1.0,
        ),
    )
    
    # 或者加载自定义 USD 场景
    # environment = sim_utils.UsdFileCfg(
    #     usd_path="/path/to/your_scene.usd",
    # )
    
    # 机器人
    robot = MyRobotCfg(
        prim_path="{ENV_REGEX_NS}/Robot",
    )
    
    # 传感器
    camera = RGBCameraCfg().camera
    lidar = LidarCfg().lidar
    imu = ImuCfgWrapper().imu
    
    # 光源
    light = sim_utils.DistantLightCfg(
        prim_path="/World/Light",
        intensity=3000.0,
        color=(1.0, 1.0, 1.0),
    )
```

### 4.5 仿真脚本（scripts/run_sim.py）

```python
# source/my_robot_project/my_robot_project/scripts/run_sim.py

import argparse
from isaaclab.app import AppLauncher


def main():
    # 1. 解析参数
    parser = argparse.ArgumentParser(description="My Robot Simulation")
    AppLauncher.add_app_launcher_args(parser)
    args_cli = parser.parse_args()
    
    # 2. 启动 Isaac Sim
    app_launcher = AppLauncher(args_cli)
    simulation_app = app_launcher.app
    
    # 3. 导入 Isaac Lab 模块（必须在应用启动后）
    import isaaclab.sim as sim_utils
    from isaaclab.sim import SimulationCfg, SimulationContext
    from isaaclab.scene import InteractiveScene
    from isaaclab.utils.timer import Timer
    
    from config.scene_cfg import MySceneCfg
    
    # 4. 创建仿真上下文
    sim_cfg = SimulationCfg(dt=1/120, render_interval=2)
    sim = SimulationCfg(sim_cfg)
    
    # 5. 创建场景
    scene = MySceneCfg()
    interactive_scene = InteractiveScene(scene)
    
    # 6. 设置相机视角
    sim.set_camera_view([3.0, 3.0, 2.0], [0.0, 0.0, 0.0])
    
    # 7. 主循环
    time_step = 0
    while simulation_app.is_running():
        # 仿真步进
        sim.step()
        sim.render()
        
        # 更新场景
        interactive_scene.update(dt=sim_cfg.dt)
        
        time_step += 1
    
    # 8. 关闭
    simulation_app.close()


if __name__ == "__main__":
    main()
```

---

## 5. 阶段 3：ROS2 Bridge 配置

### 5.1 启用 ROS2 Bridge

Isaac Sim 5.1 的 ROS2 Bridge 通过命令行参数启用：

```bash
# 启动 Isaac Sim + ROS2 Bridge
cd ~/IsaacLab
./isaaclab.sh -p source/my_robot_project/scripts/run_sim.py \
    --ros2 \
    --ros2_bridge \
    --enable_cameras
```

### 5.2 ROS2 Bridge 自动发布的 Topic

启用 ROS2 Bridge 后，以下 Topic 会自动发布：

| Topic | 类型 | 说明 |
|-------|------|------|
| `/joint_states` | `sensor_msgs/JointState` | 关节位置/速度/力矩 |
| `/tf` | `tf2_msgs/TFMessage` | 坐标变换 |
| `/tf_static` | `tf2_msgs/TFMessage` | 静态坐标变换 |
| `/scan` | `sensor_msgs/LaserScan` | 激光雷达数据 |
| `/imu` | `sensor_msgs/Imu` | IMU 数据 |
| `/camera/color/image_raw` | `sensor_msgs/Image` | RGB 图像 |
| `/camera/depth/image_rect_raw` | `sensor_msgs/Image` | 深度图像 |
| `/camera/camera_info` | `sensor_msgs/CameraInfo` | 相机内参 |

### 5.3 ROS2 Bridge 自动订阅的 Topic

| Topic | 类型 | 说明 |
|-------|------|------|
| `/cmd_vel` | `geometry_msgs/Twist` | 底盘速度指令 |
| `/joint_commands` | `trajectory_msgs/JointTrajectory` | 关节轨迹指令 |

### 5.4 验证 ROS2 Bridge

```bash
# 终端 1：启动 Isaac Sim + ROS2 Bridge
./isaaclab.sh -p run_sim.py --ros2 --ros2_bridge --enable_cameras

# 终端 2：检查 Topic
source /opt/ros/jazzy/setup.bash
ros2 topic list
ros2 topic echo /joint_states
ros2 topic echo /scan
ros2 topic hz /joint_states
```

---

## 6. 阶段 4：ros2_control 集成

### 6.1 重要说明：Isaac ROS ≠ ros2_control HardwareInterface

> ⚠️ **常见误解澄清**：Isaac ROS 提供的是**感知和 AI 功能**（SLAM、图像处理、位姿估计），**不包含** ros2_control 的 HardwareInterface 实现。

| 来源 | 提供的内容 | 是否包含 HardwareInterface |
|------|-----------|--------------------------|
| Isaac Sim ROS2 Bridge | 基础 Topic 发布/订阅 | ❌ 不包含 |
| Isaac ROS | 视觉 SLAM、图像处理、AI 推理 | ❌ 不包含 |
| 你需要做的 | 桥接 Isaac Sim ↔ ros2_control | ✅ 必须自己实现 |

### 6.2 三种实现方案对比

| 方案 | 复杂度 | 适用场景 |
|------|--------|---------|
| **A. TopicBasedSystem** | ⭐⭐ 低 | 快速验证，无需 C++ |
| **B. Python 桥接节点** | ⭐⭐⭐ 中 | 中等复杂度，灵活 |
| **C. C++ HardwareInterface** | ⭐⭐⭐⭐ 高 | 生产环境，性能要求高 |

### 6.3 方案 A：TopicBasedSystem（推荐快速验证）

`ros2_control` 提供了基于 Topic 的通用 HardwareInterface，**不需要自己写 C++**：

```bash
# 安装 TopicBasedSystem
sudo apt install ros-jazzy-ros2-control-topic-based
```

```yaml
# config/topic_based_controllers.yaml
controller_manager:
  ros__parameters:
    update_rate: 100
    
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster
    
    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController
    
    arm_controller:
      type: joint_trajectory_controller/JointTrajectoryController

# ========== TopicBasedSystem 配置 ==========
topic_based_system:
  ros__parameters:
    # 订阅 Isaac Sim 发布的关节状态
    state_topics:
      - /joint_states
    
    # 发布关节指令到 Isaac Sim
    command_topics:
      - /joint_commands
    
    # 关节名称映射
    joint_names:
      - left_wheel_joint
      - right_wheel_joint
      - arm_joint1
      - arm_joint2
      - arm_joint3
      - arm_joint4
      - arm_joint5
      - arm_joint6
```

### 6.4 方案 B：Python 桥接节点（中等复杂度）

```python
# ~/ros2_ws/src/my_robot_bringup/scripts/simple_bridge.py
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import JointState
from trajectory_msgs.msg import JointTrajectory
from geometry_msgs.msg import Twist


class SimpleBridgeNode(Node):
    """简单的 Topic 桥接节点（替代 C++ HardwareInterface）"""
    
    def __init__(self):
        super().__init__('simple_bridge')
        
        # 订阅 Isaac Sim 的关节状态
        self.joint_state_sub = self.create_subscription(
            JointState, '/joint_states', self.joint_state_cb, 10)
        
        # 发布关节状态（供 Nav2/MoveIt 使用）
        self.joint_state_pub = self.create_publisher(
            JointState, '/joint_states_ros2', 10)
        
        # 订阅底盘速度指令（来自 Nav2）
        self.cmd_vel_sub = self.create_subscription(
            Twist, '/cmd_vel', self.cmd_vel_cb, 10)
        
        # 发布底盘速度到 Isaac Sim
        self.cmd_vel_pub = self.create_publisher(
            Twist, '/cmd_vel', 10)
        
        # 订阅机械臂轨迹指令（来自 MoveIt）
        self.arm_traj_sub = self.create_subscription(
            JointTrajectory, '/arm_controller/joint_trajectory',
            self.arm_traj_cb, 10)
        
        # 发布关节指令到 Isaac Sim
        self.joint_cmd_pub = self.create_publisher(
            JointTrajectory, '/joint_commands', 10)
    
    def joint_state_cb(self, msg):
        """转发关节状态"""
        self.joint_state_pub.publish(msg)
    
    def cmd_vel_cb(self, msg):
        """转发底盘速度指令"""
        self.cmd_vel_pub.publish(msg)
    
    def arm_traj_cb(self, msg):
        """转发机械臂轨迹指令"""
        self.joint_cmd_pub.publish(msg)


def main(args=None):
    rclpy.init(args=args)
    node = SimpleBridgeNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()


if __name__ == '__main__':
    main()
```

### 6.5 方案 C：C++ HardwareInterface（生产环境）

如果需要更高性能，可以实现 C++ HardwareInterface：

```cpp
// ~/ros2_ws/src/my_robot_hardware/src/isaac_sim_system_hardware.cpp

#include <rclcpp/rclcpp.hpp>
#include <hardware_interface/system_interface.hpp>
#include <hardware_interface/handle.hpp>
#include <hardware_interface/types/hardware_interface_return_values.hpp>
#include <pluginlib/class_list_macros.hpp>
#include <sensor_msgs/msg/joint_state.hpp>
#include <trajectory_msgs/msg/joint_trajectory.hpp>
#include <geometry_msgs/msg/twist.hpp>

namespace my_robot_hardware
{

using CallbackReturn = hardware_interface::CallbackReturn;
using return_type = hardware_interface::return_type;

class IsaacSimSystemHardware : public hardware_interface::SystemInterface
{
public:
  CallbackReturn on_init(const hardware_interface::HardwareInfo & info) override
  {
    // 初始化关节数据
    joint_positions_.resize(info_.joints.size(), 0.0);
    joint_velocities_.resize(info_.joints.size(), 0.0);
    joint_commands_.resize(info_.joints.size(), 0.0);
    
    // 创建 ROS2 节点
    node_ = rclcpp::Node::make_shared("isaac_hardware_interface");
    
    // 订阅 Isaac Sim 发布的关节状态
    joint_state_sub_ = node_->create_subscription<sensor_msgs::msg::JointState>(
      "/joint_states", 10,
      std::bind(&IsaacSimSystemHardware::joint_state_callback, this, std::placeholders::_1));
    
    // 发布关节指令到 Isaac Sim
    joint_cmd_pub_ = node_->create_publisher<trajectory_msgs::msg::JointTrajectory>(
      "/joint_commands", 10);
    
    // 订阅底盘速度指令
    cmd_vel_sub_ = node_->create_subscription<geometry_msgs::msg::Twist>(
      "/cmd_vel", 10,
      std::bind(&IsaacSimSystemHardware::cmd_vel_callback, this, std::placeholders::_1));
    
    return CallbackReturn::SUCCESS;
  }

  std::vector<hardware_interface::StateInterface> export_state_interfaces() override
  {
    std::vector<hardware_interface::StateInterface> state_interfaces;
    
    for (size_t i = 0; i < info_.joints.size(); i++)
    {
      state_interfaces.emplace_back(
        hardware_interface::StateInterface(
          info_.joints[i].name, "position", &joint_positions_[i]));
      state_interfaces.emplace_back(
        hardware_interface::StateInterface(
          info_.joints[i].name, "velocity", &joint_velocities_[i]));
    }
    
    return state_interfaces;
  }

  std::vector<hardware_interface::CommandInterface> export_command_interfaces() override
  {
    std::vector<hardware_interface::CommandInterface> command_interfaces;
    
    for (size_t i = 0; i < info_.joints.size(); i++)
    {
      command_interfaces.emplace_back(
        hardware_interface::CommandInterface(
          info_.joints[i].name, "position", &joint_commands_[i]));
    }
    
    return command_interfaces;
  }

  return_type read(const rclcpp::Time & time, const rclcpp::Duration & period) override
  {
    // 从 Isaac Sim 读取关节状态（通过回调已更新）
    rclcpp::spin_some(node_);
    return return_type::OK;
  }

  return_type write(const rclcpp::Time & time, const rclcpp::Duration & period) override
  {
    // 向 Isaac Sim 写入关节指令
    auto msg = trajectory_msgs::msg::JointTrajectory();
    msg.joint_names = joint_names_;
    
    auto point = trajectory_msgs::msg::JointTrajectoryPoint();
    for (size_t i = 0; i < joint_commands_.size(); i++)
    {
      point.positions.push_back(joint_commands_[i]);
    }
    point.time_from_start.sec = 0;
    point.time_from_start.nanosec = 10000000;  // 10ms
    msg.points.push_back(point);
    
    joint_cmd_pub_->publish(msg);
    return return_type::OK;
  }

private:
  void joint_state_callback(const sensor_msgs::msg::JointState::SharedPtr msg)
  {
    for (size_t i = 0; i < msg->name.size(); i++)
    {
      auto it = std::find(joint_names_.begin(), joint_names_.end(), msg->name[i]);
      if (it != joint_names_.end())
      {
        size_t idx = std::distance(joint_names_.begin(), it);
        if (i < msg->position.size()) joint_positions_[idx] = msg->position[i];
        if (i < msg->velocity.size()) joint_velocities_[idx] = msg->velocity[i];
      }
    }
  }
  
  void cmd_vel_callback(const geometry_msgs::msg::Twist::SharedPtr msg)
  {
    // 将速度指令转换为左右轮速度
    double v = msg->linear.x;
    double w = msg->angular.z;
    double r = 0.1;   // 轮子半径
    double L = 0.5;   // 轮子间距
    
    double v_left = (v - w * L / 2.0) / r;
    double v_right = (v + w * L / 2.0) / r;
    
    // 更新底盘关节指令
    // ...
  }

  std::vector<double> joint_positions_;
  std::vector<double> joint_velocities_;
  std::vector<double> joint_commands_;
  std::vector<std::string> joint_names_ = {
    "left_wheel_joint", "right_wheel_joint",
    "arm_joint1", "arm_joint2", "arm_joint3",
    "arm_joint4", "arm_joint5", "arm_joint6"
  };
  
  rclcpp::Node::SharedPtr node_;
  rclcpp::Subscription<sensor_msgs::msg::JointState>::SharedPtr joint_state_sub_;
  rclcpp::Publisher<trajectory_msgs::msg::JointTrajectory>::SharedPtr joint_cmd_pub_;
  rclcpp::Subscription<geometry_msgs::msg::Twist>::SharedPtr cmd_vel_sub_;
};

}  // namespace my_robot_hardware

PLUGINLIB_EXPORT_CLASS(
  my_robot_hardware::IsaacSimSystemHardware,
  hardware_interface::SystemInterface)
```

### 6.3 控制器配置 YAML

```yaml
# ~/ros2_ws/src/my_robot_bringup/config/controllers.yaml

controller_manager:
  ros__parameters:
    update_rate: 100  # Hz
    
    # 关节状态发布器
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster
    
    # 底盘差速控制器
    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController
    
    # 机械臂轨迹控制器
    arm_controller:
      type: joint_trajectory_controller/JointTrajectoryController

diff_drive_controller:
  ros__parameters:
    left_wheel_names: ["left_wheel_joint"]
    right_wheel_names: ["right_wheel_joint"]
    wheel_separation: 0.5
    wheel_radius: 0.1
    cmd_vel_timeout: 0.5
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    publish_rate: 50.0

arm_controller:
  ros__parameters:
    joints:
      - arm_joint1
      - arm_joint2
      - arm_joint3
      - arm_joint4
      - arm_joint5
      - arm_joint6
    command_interfaces:
      - position
    state_interfaces:
      - position
      - velocity
```

---

## 7. 阶段 5：Isaac ROS 集成（SLAM + Nav2 + MoveIt）

### 7.1 Isaac ROS Visual SLAM 配置

```yaml
# ~/ros2_ws/src/my_robot_bringup/config/visual_slam.yaml

isaac_ros_visual_slam:
  ros__parameters:
    # 输入 Topic
    image_topic: "/camera/color/image_raw"
    depth_topic: "/camera/depth/image_rect_raw"
    camera_info_topic: "/camera/camera_info"
    imu_topic: "/imu"
    
    # 输出 Topic
    odom_topic: "/visual_slam/odom"
    pose_topic: "/visual_slam/pose"
    
    # 帧 ID
    base_frame: "base_footprint"
    odom_frame: "odom"
    map_frame: "map"
    
    # 参数
    enable_imu: true
    enable_observability: true
    rectified_images: true
    publish_map_to_odom_tf: true
    enable_slam_visualization: true
```

### 7.2 Nav2 配置

```yaml
# ~/ros2_ws/src/my_robot_bringup/config/nav2.yaml

amcl:
  ros__parameters:
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    map_frame_id: "map"
    scan_topic: "/scan"
    min_particles: 500
    max_particles: 2000

bt_navigator:
  ros__parameters:
    global_frame: "map"
    robot_base_frame: "base_footprint"
    odom_topic: "/odom"
    default_bt_xml_filename: "navigate_w_replanning_and_recovery.xml"

controller_server:
  ros__parameters:
    controller_frequency: 20.0
    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      min_vel_x: 0.0
      max_vel_x: 0.5
      max_vel_theta: 1.0
      min_speed_xy: 0.0
      max_speed_xy: 0.5
      min_speed_theta: 0.0
      accel_lim_x: 2.5
      accel_lim_theta: 3.2
      decel_lim_x: -2.5
      decel_lim_theta: -3.2

local_costmap:
  local_costmap:
    ros__parameters:
      global_frame: "odom"
      robot_base_frame: "base_footprint"
      rolling_window: true
      width: 3
      height: 3
      resolution: 0.05
      plugins: ["obstacle_layer", "inflation_layer"]
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        observation_sources: "scan"
        scan:
          topic: "/scan"
          max_obstacle_height: 2.0
          clearing: true
          marking: true
          data_type: "LaserScan"
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        inflation_radius: 0.55

global_costmap:
  global_costmap:
    ros__parameters:
      global_frame: "map"
      robot_base_frame: "base_footprint"
      resolution: 0.05
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: true
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        observation_sources: "scan"
        scan:
          topic: "/scan"
          max_obstacle_height: 2.0
          clearing: true
          marking: true
          data_type: "LaserScan"
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        inflation_radius: 0.55
```

### 7.3 MoveIt 配置

```yaml
# ~/ros2_ws/src/my_robot_bringup/config/moveit.yaml

moveit_controller_manager: moveit_simple_controller_manager/MoveItSimpleControllerManager

moveit_simple_controller_manager:
  ros__parameters:
    controller_names:
      - arm_controller
    
    arm_controller:
      action_ns: follow_joint_trajectory
      type: FollowJointTrajectory
      joints:
        - arm_joint1
        - arm_joint2
        - arm_joint3
        - arm_joint4
        - arm_joint5
        - arm_joint6

move_group:
  ros__parameters:
    planning_plugin: ompl_interface/OMPLPlanner
    request_adapters: >-
      default_planner_request_adapters/AddTimeOptimalParameterization
      default_planner_request_adapters/FixWorkspaceBounds
      default_planner_request_adapters/FixStartStateBounds
      default_planner_request_adapters/FixStartStateCollision
      default_planner_request_adapters/FixStartStatePathConstraints
    start_state_max_bounds_error: 0.1
```

### 7.4 完整 Launch 文件

```python
# ~/ros2_ws/src/my_robot_bringup/launch/full_system.launch.py

from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription, TimerAction
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node
from launch.substitutions import PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare
import os


def generate_launch_description():
    pkg_bringup = FindPackageShare("my_robot_bringup")
    
    # ========== 1. 机器人描述 ==========
    robot_state_publisher = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        parameters=[{
            'robot_description': open(
                PathJoinSubstitution([pkg_bringup, 'urdf', 'my_robot.urdf'])
            ).read(),
            'use_sim_time': True
        }]
    )
    
    # ========== 2. ros2_control Controller Manager ==========
    controller_manager = Node(
        package='controller_manager',
        executable='ros2_control_node',
        parameters=[
            {'robot_description': open(
                PathJoinSubstitution([pkg_bringup, 'urdf', 'my_robot.urdf'])
            ).read()},
            PathJoinSubstitution([pkg_bringup, 'config', 'controllers.yaml'])
        ],
        output='screen'
    )
    
    # ========== 3. 控制器加载 ==========
    joint_state_broadcaster = Node(
        package='controller_manager',
        executable='spawner',
        arguments=['joint_state_broadcaster', '-c', '/controller_manager'],
    )
    
    diff_drive_controller = Node(
        package='controller_manager',
        executable='spawner',
        arguments=['diff_drive_controller', '-c', '/controller_manager'],
    )
    
    arm_controller = Node(
        package='controller_manager',
        executable='spawner',
        arguments=['arm_controller', '-c', '/controller_manager'],
    )
    
    # ========== 4. Isaac ROS Visual SLAM ==========
    visual_slam = Node(
        package='isaac_ros_visual_slam',
        executable='isaac_ros_visual_slam_node',
        parameters=[PathJoinSubstitution([pkg_bringup, 'config', 'visual_slam.yaml'])],
        remappings=[
            ('/image', '/camera/color/image_raw'),
            ('/depth', '/camera/depth/image_rect_raw'),
            ('/camera_info', '/camera/camera_info'),
            ('/imu', '/imu'),
        ],
        output='screen'
    )
    
    # ========== 5. Nav2 ==========
    nav2_bringup = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            FindPackageShare('nav2_bringup'), '/launch/bringup_launch.py'
        ]),
        launch_arguments={
            'params_file': PathJoinSubstitution([pkg_bringup, 'config', 'nav2.yaml']),
            'use_sim_time': 'true',
        }.items()
    )
    
    # ========== 6. MoveIt ==========
    moveit_bringup = IncludeLaunchDescription(
        PythonLaunchDescriptionSource([
            FindPackageShare('moveit_bringup'), '/launch/move_group.launch.py'
        ]),
        launch_arguments={
            'params_file': PathJoinSubstitution([pkg_bringup, 'config', 'moveit.yaml']),
            'use_sim_time': 'true',
        }.items()
    )
    
    # ========== 7. RViz ==========
    rviz = Node(
        package='rviz2',
        executable='rviz2',
        arguments=['-d', PathJoinSubstitution([pkg_bringup, 'rviz', 'default.rviz'])],
        parameters=[{'use_sim_time': True}]
    )
    
    return LaunchDescription([
        robot_state_publisher,
        controller_manager,
        joint_state_broadcaster,
        diff_drive_controller,
        arm_controller,
        visual_slam,
        nav2_bringup,
        moveit_bringup,
        rviz,
    ])
```

---

## 8. 阶段 6：启动与测试

### 8.1 启动顺序

```bash
# ========== 终端 1：Isaac Sim + Isaac Lab + ROS2 Bridge ==========
cd ~/IsaacLab
./isaaclab.sh -p source/my_robot_project/scripts/run_sim.py \
    --ros2 \
    --ros2_bridge \
    --enable_cameras \
    --num_envs 1

# ========== 终端 2：ROS2 系统 ==========
source /opt/ros/jazzy/setup.bash
source ~/ros2_ws/install/setup.bash
export ROS_SIM_TIME=true

ros2 launch my_robot_bringup full_system.launch.py

# ========== 终端 3：监控 ==========
source /opt/ros/jazzy/setup.bash
ros2 topic list
ros2 topic echo /joint_states
ros2 topic hz /joint_states
```

### 8.2 验证步骤

```bash
# 1. 检查 Topic 连接
ros2 topic list
# 预期输出应包含：
# /joint_states, /tf, /tf_static, /scan, /imu
# /camera/color/image_raw, /camera/depth/image_rect_raw

# 2. 检查关节状态
ros2 topic echo /joint_states --once

# 3. 测试底盘运动
ros2 topic pub /cmd_vel geometry_msgs/Twist "{linear: {x: 0.5}, angular: {z: 0.0}}" --once

# 4. 测试机械臂
ros2 topic pub /arm_controller/joint_trajectory trajectory_msgs/JointTrajectory "{
  joint_names: ['arm_joint1', 'arm_joint2', 'arm_joint3', 'arm_joint4', 'arm_joint5', 'arm_joint6'],
  points: [{positions: [0.1, 0.2, 0.3, 0.4, 0.5, 0.6], time_from_start: {sec: 1}}]
}"

# 5. 检查 SLAM 输出
ros2 topic echo /visual_slam/odom --once

# 6. 发送导航目标
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose "{
  pose: {header: {frame_id: 'map'}, pose: {position: {x: 1.0, y: 2.0}, orientation: {w: 1.0}}}
}"
```

### 8.3 RViz 可视化

```bash
# 启动 RViz 并加载配置
rviz2 -d ~/ros2_ws/src/my_robot_bringup/rviz/default.rviz

# RViz 中应显示：
# - 机器人模型（RobotModel）
# - 激光扫描（LaserScan）
# - 相机图像（Image）
# - 地图（Map）
# - TF 坐标系
# - 路径规划（Path）
```

---

## 9. 故障排除

### 9.1 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| Isaac Sim 启动失败 | GPU 驱动不兼容 | 更新驱动到 535+ |
| ROS2 Bridge 未启动 | 参数错误 | 检查 `--ros2 --ros2_bridge` |
| Topic 无数据 | 传感器未启用 | 检查 `--enable_cameras` |
| 关节无响应 | 执行器配置错误 | 检查 `joint_names_expr` |
| SLAM 漂移 | IMU 未启用 | 检查 IMU Topic |
| Nav2 无地图 | SLAM 未运行 | 检查 Visual SLAM 节点 |
| MoveIt 规划失败 | 碰撞体配置错误 | 简化碰撞体 |

### 9.2 调试命令

```bash
# 检查 Isaac Sim 日志
tail -f ~/.nvidia-omniverse/logs/Kit/Isaac-Sim/5.1/kit.log

# 检查 ROS2 节点图
ros2 node list
ros2 topic list
ros2 service list

# 检查 TF 树
ros2 run tf2_tools view_frames

# 检查控制器状态
ros2 control list_controllers
ros2 control list_hardware_interfaces

# 性能监控
ros2 topic hz /joint_states
ros2 topic hz /scan
nvidia-smi  # GPU 使用率
```

### 9.3 Python 版本冲突

```bash
# 确认 Isaac Sim 使用自带 Python 3.11
~/isaac-sim/python.sh -c "import sys; print(sys.version)"
# 输出: 3.11.x

# 确认 ROS2 使用系统 Python
source /opt/ros/jazzy/setup.bash
python3 --version
# 输出: 3.12.x 或 3.11.x

# 两者独立，互不干扰！
```

---

## 附录 A：Isaac ROS 包清单

| 包名 | 用途 | 是否必需 |
|------|------|---------|
| `isaac_ros_visual_slam` | 视觉 SLAM（建图+定位） | ✅ 必需 |
| `isaac_ros_image_pipeline` | 图像处理（校正、缩放） | ✅ 必需 |
| `isaac_ros_foundationpose` | 6D 位姿估计（抓取） | ⚠️ 推荐 |
| `isaac_ros_dnn_inference` | 深度学习推理 | ❌ 可选 |
| `isaac_ros_nitros` | 高性能消息格式 | ⚠️ 推荐 |
| `isaac_ros_apriltag` | AprilTag 检测 | ❌ 可选 |
| `isaac_ros_stereo_image_proc` | 立体视觉处理 | ❌ 可选 |

## 附录 B：文件结构总览

```
~/IsaacLab/
├── source/
│   └── my_robot_project/
│       ├── my_robot_project/
│       │   ├── config/
│       │   │   ├── robot_cfg.py
│       │   │   ├── sensor_cfg.py
│       │   │   └── scene_cfg.py
│       │   └── scripts/
│       │       └── run_sim.py
│       └── data/
│           ├── Robots/my_robot/
│           │   └── my_robot.usd
│           └── Scenes/my_scene/
│               └── my_scene.usd

~/ros2_ws/src/
├── my_robot_bringup/
│   ├── launch/
│   │   └── full_system.launch.py
│   ├── config/
│   │   ├── controllers.yaml
│   │   ├── visual_slam.yaml
│   │   ├── nav2.yaml
│   │   └── moveit.yaml
│   ├── urdf/
│   │   └── my_robot.urdf
│   └── rviz/
│       └── default.rviz
├── my_robot_hardware/
│   ├── src/
│   │   └── isaac_sim_system_hardware.cpp
│   ├── include/
│   │   └── my_robot_hardware/
│   │       └── isaac_sim_system_hardware.hpp
│   ├── description/
│   │   └── my_robot_hardware.xml
│   └── CMakeLists.txt
└── my_robot_description/
    └── urdf/
        └── my_robot.urdf
```

## 附录 C：关键 Topic 映射

| Isaac Sim 内部 | ROS2 Topic | 消息类型 |
|---------------|-----------|---------|
| 关节状态 | `/joint_states` | `sensor_msgs/JointState` |
| 底盘速度指令 | `/cmd_vel` | `geometry_msgs/Twist` |
| 机械臂轨迹 | `/arm_controller/joint_trajectory` | `trajectory_msgs/JointTrajectory` |
| 激光雷达 | `/scan` | `sensor_msgs/LaserScan` |
| RGB 图像 | `/camera/color/image_raw` | `sensor_msgs/Image` |
| 深度图像 | `/camera/depth/image_rect_raw` | `sensor_msgs/Image` |
| IMU | `/imu` | `sensor_msgs/Imu` |
| TF 变换 | `/tf` | `tf2_msgs/TFMessage` |
| SLAM 里程计 | `/visual_slam/odom` | `nav_msgs/Odometry` |

---

> **教程版本**: v1.0 | **创建日期**: 2026-07-28 | **作者**: Claudian (基于 Isaac Lab 官方文档)
>
> **相关页面**:
> - [[仿真/来源/2026-07-28 Isaac Lab 官方文档]]
> - [[仿真/实体/Isaac Lab]]
> - [[仿真/概念/任务设计工作流]]
> - [[仿真/概念/Sim-to-Real 迁移]]

