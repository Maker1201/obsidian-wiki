---
type: entity
area: ros2
tags: [ros2, simulation, physics]
sources: [https://gazebosim.org/]
created: 2026-07-29
updated: 2026-07-29
---

# Gazebo (Ignition/GZ)

## 基本信息

| 项目 | 内容 |
|------|------|
| **名称** | Gazebo (原 Ignition Gazebo) |
| **类型** | 机器人仿真器 |
| **官网** | https://gazebosim.org/ |
| **GitHub** | https://github.com/gazebosim/gz-sim |
| **当前版本** | Harmonic (LTS) |
| **许可证** | Apache-2.0 |

## 简介

Gazebo 是 ROS2 的**官方物理仿真引擎**，提供高保真物理模拟、传感器仿真、3D 可视化，是 ROS2 开发中不可或缺的工具。

## 版本历史

| 版本 | 代号 | 状态 | ROS2 集成 |
|------|------|------|-----------|
| 11 | Gazebo Classic | 维护中 | ROS2 Humble/Iron |
| 7 | Fortress | EOL | ROS2 Humble |
| 8 | Garden | EOL | ROS2 Iron |
| 9 | Harmonic | LTS | ROS2 Jazzy |

## 核心功能

| 功能 | 说明 |
|------|------|
| **物理引擎** | ODE, Bullet, DART, Simbody |
| **传感器仿真** | 相机、激光雷达、IMU、GPS |
| **3D 可视化** | 内置渲染器 |
| **世界编辑** | GUI 场景编辑 |
| **插件系统** | 自定义传感器、控制器 |

## ROS2 集成

```bash
# 安装 Gazebo Harmonic
sudo apt install gz-harmonic

# ROS2-Gazebo 桥接
sudo apt install ros-jazzy-ros-gz
```

## 相关实体

- [[Open Robotics]] — 维护组织
- [[RViz2]] — 可视化工具
- [[ros2_control]] — 仿真硬件接口
