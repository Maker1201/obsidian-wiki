---
type: concept
area: ros2
tags:
  - ros2
  - ros2-control
  - hardware
  - controller
sources:
  - ros2_control 官方文档
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/VPCadZd11oZGPNxNpeycP3zEnOc
---

# ROS2 Control

## 定义

ROS2 Control 是 ROS2 中用于**实时机器人控制**的框架，提供硬件抽象层、控制器管理和资源管理。

> **设计哲学**：将硬件接口与控制算法解耦，实现"一次编写，多硬件运行"——同一控制器可运行在仿真器、真实硬件或不同机器人上。

## 架构

```
┌─────────────────────────────────────────┐
│           Controller Manager            │
│         (控制器加载/切换/管理)            │
├─────────────────────────────────────────┤
│         Controllers (控制器)             │
│  diff_drive_controller                  │
│  joint_trajectory_controller            │
│  forward_command_controller             │
├─────────────────────────────────────────┤
│       Resource Manager (资源管理)        │
│      (硬件资源分配/冲突检测)              │
├─────────────────────────────────────────┤
│      Hardware Interface (硬件接口)       │
│   (System/Actuator/Sensor 接口)         │
├─────────────────────────────────────────┤
│           Hardware (硬件)                │
│     真实硬件 / Gazebo / Isaac Sim        │
└─────────────────────────────────────────┘
```

## 核心组件

### 1. Hardware Interface (硬件接口)

硬件接口是 ROS2 Control 与物理硬件之间的桥梁：

| 类型 | 说明 | 适用场景 |
|------|------|----------|
| `System` | 多关节系统 | 完整机器人 |
| `Actuator` | 单执行器 | 模块化执行器 |
| `Sensor` | 传感器 | 传感器硬件 |

### 2. Controller Manager (控制器管理器)

- 加载、启动、停止、切换控制器
- 管理控制回路频率
- 提供 ROS2 服务接口

### 3. Controllers (控制器)

| 控制器 | 功能 | 适用场景 |
|--------|------|----------|
| `diff_drive_controller` | 差速驱动控制 | 差速移动机器人 |
| `joint_trajectory_controller` | 关节轨迹执行 | 机械臂 |
| `forward_command_controller` | 前向指令控制 | 简单关节控制 |
| `joint_state_broadcaster` | 关节状态广播 | 所有机器人 |
| `imu_sensor_broadcaster` | IMU 数据广播 | 带 IMU 的机器人 |

## URDF 配置

在 URDF 中定义硬件接口：

```xml
<?xml version="1.0"?>
<robot name="my_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">

    <link name="base_link"/>
    <link name="left_wheel"/>
    <link name="right_wheel"/>

    <joint name="left_wheel_joint" type="continuous">
        <parent link="base_link"/>
        <child link="left_wheel"/>
        <origin xyz="0 0.15 0.05" rpy="-1.57 0 0"/>
        <axis xyz="0 0 1"/>
    </joint>

    <joint name="right_wheel_joint" type="continuous">
        <parent link="base_link"/>
        <child link="right_wheel"/>
        <origin xyz="0 -0.15 0.05" rpy="-1.57 0 0"/>
        <axis xyz="0 0 1"/>
    </joint>

    <!-- ros2_control 配置 -->
    <ros2_control name="my_robot_hardware" type="system">
        <hardware>
            <plugin>gazebo_ros2_control/GazeboSystem</plugin>
            <!-- 真实硬件示例 -->
            <!-- <plugin>my_robot/MyRobotHardware</plugin> -->
        </hardware>

        <joint name="left_wheel_joint">
            <command_interface name="velocity">
                <param name="min">-10</param>
                <param name="max">1