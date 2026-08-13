---
type: entity
area: ros2
tags:
  - ros2
  - control
  - hardware
sources:
  - https://control.ros.org/
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/W29fd1udVoZdECxe8fkc0hQUnwX
---

# ros2_control

## 基本信息

| 项目 | 内容 |
|------|------|
| **名称** | ros2_control |
| **类型** | 实时控制框架 |
| **官网** | https://control.ros.org/ |
| **GitHub** | https://github.com/ros-controls/ros2_control |
| **当前版本** | 4.x (Jazzy) |
| **许可证** | Apache-2.0 |

## 简介

ros2_control 是 ROS2 中用于**实时机器人控制**的框架，提供硬件抽象层、控制器管理和资源管理，实现硬件接口与控制算法的解耦。

## 核心组件

| 组件 | 功能 |
|------|------|
| **Controller Manager** | 控制器加载/切换/管理 |
| **Resource Manager** | 硬件资源分配 |
| **Hardware Interface** | 硬件抽象接口 |
| **Controllers** | 控制算法实现 |

## 内置控制器

| 控制器 | 功能 |
|--------|------|
| `diff_drive_controller` | 差速驱动控制 |
| `joint_trajectory_controller` | 关节轨迹执行 |
| `forward_command_controller` | 前向指令控制 |
| `joint_state_broadcaster` | 关节状态广播 |
| `imu_sensor_broadcaster` | IMU 数据广播 |
| `force_torque_sensor_broadcaster` | 力传感器广播 |

## 相关概念

- [[ROS2 Control]] — ros2_control 概念详解
- [[URDF 机器人描述]] — 硬件接口定义
- [[Gazebo (Ignition/GZ)]] — 仿真集成
