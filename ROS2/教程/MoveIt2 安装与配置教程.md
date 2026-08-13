---
type: tutorial
area: ros2
tags:
  - moveit2
  - installation
  - configuration
  - setup
  - ros2
sources:
  - https://moveit.ai/install-moveit2/binary/
  - https://moveit.ai/install-moveit2/source/
  - https://moveit.ros.org/documentation/
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/ENgZdeZPNoH5xVx7QBgcTkfRn8c
---

# MoveIt 2 安装与配置教程

> 本教程介绍 MoveIt 2 的安装、配置和基础知识，包括二进制安装、源码编译和初始配置。

## 1. 系统要求

### 1.1 支持的平台

| ROS 2 发行版 | Ubuntu 版本 | 类型 | 状态 |
|---|---|---|---|
| Humble Hawksbill | 22.04 | LTS | 稳定（即将停止维护） |
| Jazzy Jalisco | 24.04 | LTS | **推荐** |
| Rolling Ridley | 24.04 | 持续更新 | 最新特性 |

### 1.2 硬件要求

- **CPU**：x86_64 架构
- **RAM**：至少 4GB（推荐 8GB+）
- **磁盘**：至少 10GB 可用空间

## 2. 二进制安装

### 2.1 安装 ROS 2

首先安装对应的 ROS 2 发行版：

```bash
# 设置 locale
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# 添加 ROS 2 源
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo apt update && sudo apt install curl -y
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update
sudo apt upgrade -y

# 安装 ROS 2
sudo apt install ros-$ROS_DISTRO-desktop
```

### 2.2 安装 MoveIt 2

```bash
# Humble
sudo apt install ros-humble-moveit

# Jazzy
sudo apt install ros-jazzy-moveit

# Rolling
sudo apt install ros-rolling-moveit
```

### 2.3 配置中间件

推荐使用 CycloneDDS：

```bash
# 安装 CycloneDDS
sudo apt install ros-$ROS_DISTRO-rmw-cyclonedds-cpp

# 设置环境变量
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp

# 持久化配置
echo "export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp" >> ~/.bashrc
```

> **注意**：使用 CycloneDDS 的节点与使用其他 RMW 实现的节点不兼容。

## 3. 源码编译

### 3.1 安装依赖

```bash
# 安装构建工具
sudo apt install \
  build-essential \
  cmake \
  git \
  python3-colcon-common-extensions \
  python3-flake8 \
  python3-rosdep \
  python3-setuptools \
  python3-vcstool \
  wget

# 更新系统
sudo apt update
sudo apt dist-upgrade
rosdep update

# 确保 ROS 2 已 source
source /opt/ros/$ROS_DISTRO/setup.bash
```

### 3.2 创建工作空间

```bash
# 移除冲突的包（如果有）
sudo apt remove ros-$ROS_DISTRO-moveit*

# 创建工作空间
export COLCON_WS=~/ws_moveit2/
mkdir -p $COLCON_WS/src
cd $COLCON_WS/src
```

### 3.3 下载源码

**稳定版（Humble/Jazzy）**：

```bash
git clone https://github.com/moveit/moveit2.git -b $ROS_DISTRO
```

**开发版（Rolling/Jazzy/Humble）**：

```bash
git clone https://github.com/moveit/moveit2.git -b main
```

**导入所有依赖**：

```bash
for repo in moveit2/moveit2.repos $(f="moveit2/moveit2_$ROS_DISTRO.repos"; test -r $f && echo $f); do
  vcs import < "$repo"
done

# 安装依赖
rosdep install -r --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y
```

### 3.4 编译

```bash
cd $COLCON_WS
colcon build --event-handlers desktop_notification- status- --cmake-args -DCMAKE_BUILD_TYPE=Release
```

### 3.5 配置环境

```bash
# Source 工作空间
source $COLCON_WS/install/setup.bash

# 持久化
echo "source $COLCON_WS/install/setup.bash" >> ~/.bashrc
```

## 4. MoveIt Setup Assistant

### 4.1 启动

```bash
ros2 run moveit_setup_assistant moveit_setup_assistant
```

### 4.2 配置流程

| 步骤 | 说明 |
|---|---|
| 开始屏幕 | 加载 URDF/XACRO 文件 |
| 默认碰撞 | 配置自碰撞矩阵 |
| 虚拟关节 | 定义机器人与世界的连接 |
| 规划组 | 定义运动学链 |
| 机器人姿态 | 定义命名姿态 |
| 末端执行器 | 配置夹爪/工具 |
| 被动关节 | 定义被动关节 |
| 控制器 | 配置 ROS 2 控制器 |
| 感知 | 配置 3D 传感器 |
| 启动文件 | 生成启动文件 |

### 4.3 规划组配置

```yaml
# 示例：定义 arm 组
groups:
  - name: panda_arm
    base_link: panda_link0
    tip_link: panda_link8
    kinematics_solver: kdl_kinematics_plugin/KDLKinematicsPlugin
    kinematics_solver_search_resolution: 0.005
    kinematics_solver_timeout: 0.005
```

## 5. SRDF 配置

### 5.1 SRDF 结构

```xml
<?xml version="1.0" encoding="UTF-8"?>
<robot name="panda">
  <!-- 规划组 -->
  <group name="panda_arm">
    <chain base_link="panda_link0" tip_link="panda_link8"/>
  </group>
  
  <group name="hand">
    <link name="panda_hand"/>
    <link name="panda_leftfinger"/>
    <link name="panda_rightfinger"/>
  </group>
  
  <!-- 组状态 -->
  <group_state name="ready" group="panda_arm">
    <joint name="panda_joint1" value="0"/>
    <joint name="panda_joint2" value="-0.785"/>
    <joint name="panda_joint3" value="0"/>
    <joint name="panda_joint4" value="-2.356"/>
    <joint name="panda_joint5" value="0"/>
    <joint name="panda_joint6" value="1.571"/>
    <joint name="panda_joint7" value="0.785"/>
  </group_state>
  
  <!-- 末端执行器 -->
  <end_effector name="hand" parent_link="panda_link8" group="hand"/>
  
  <!-- 虚拟关节 -->
  <virtual_joint name="fixed_base" type="fixed" parent_frame="world" child_link="panda_link0"/>
  
  <!-- 禁用碰撞 -->
  <disable_collisions link1="panda_link0" link2="panda_link1" reason="Adjacent"/>
  <disable_collisions link1="panda_link1" link2="panda_link2" reason="Adjacent"/>
</robot>
```

## 6. 启动配置

### 6.1 Demo 启动

```bash
# 启动 Panda 机器人 demo
ros2 launch moveit_resources_panda_moveit_config demo.launch.py
```

### 6.2 自定义启动

```python
# launch/move_group.launch.py
from launch import LaunchDescription
from launch_ros.actions import Node
from moveit_configs_utils import MoveItConfigsBuilder

def generate_launch_description():
    moveit_config = MoveItConfigsBuilder("panda").to_moveit_configs()
    
    # Move Group 节点
    move_group_node = Node(
        package="moveit_ros_move_group",
        executable="move_group",
        output="screen",
        parameters=[
            moveit_config.to_dict(),
            {"use_sim_time": False},
        ],
    )
    
    # RViz
    rviz_node = Node(
        package="rviz2",
        executable="rviz2",
        name="rviz2",
        output="screen",
        arguments=["-d", "config/moveit.rviz"],
        parameters=[
            moveit_config.robot_description,
            moveit_config.robot_description_semantic,
        ],
    )
    
    return LaunchDescription([move_group_node, rviz_node])
```

## 7. 验证安装

### 7.1 检查包

```bash
# 列出 MoveIt 包
ros2 pkg list | grep moveit

# 检查可执行文件
ros2 run moveit_ros_move_group move_group --help
```

### 7.2 运行 Demo

```bash
# 终端 1：启动 demo
ros2 launch moveit_resources_panda_moveit_config demo.launch.py

# 终端 2：检查话题
ros2 topic list | grep planning_scene
ros2 topic echo /planning_scene
```

### 7.3 RViz 验证

1. 打开 RViz
2. 添加 Motion Planning 显示
3. 设置 Start State 和 Goal State
4. 点击 Plan 验证规划功能

## 8. 常见问题

### 8.1 编译问题

| 问题 | 解决方案 |
|---|---|
| 找不到依赖 | `rosdep install -r --from-paths . --ignore-src --rosdistro $ROS_DISTRO -y` |
| 编译失败 | 检查 CMake 版本 ≥ 3.22 |
| 内存不足 | 使用 `colcon build --executor sequential` |

### 8.2 运行时问题

| 问题 | 解决方案 |
|---|---|
| 规划失败 | 检查 URDF/SRDF 配置 |
| 碰撞检查失败 | 检查碰撞几何体 |
| 控制器不工作 | 检查 ros2_control 配置 |

## 9. 下一步

- [[MoveIt2 运动规划实战教程]]
- [[MoveIt2 抓取操作教程]]
- [[MoveIt2 运动规划架构]]
- [[运动规划算法 OMPL]]
