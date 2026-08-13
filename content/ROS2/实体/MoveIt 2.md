---
type: entity
area: ros2
tags: [ros2, motion-planning, manipulation]
sources: [https://moveit.ros.org/]
created: 2026-07-29
updated: 2026-07-29
---

# MoveIt 2

## 基本信息

| 项目 | 内容 |
|------|------|
| **名称** | MoveIt 2 |
| **类型** | 运动规划框架 |
| **官网** | https://moveit.ros.org/ |
| **GitHub** | https://github.com/ros-planning/moveit2 |
| **当前版本** | 2.12.x (Jazzy) |
| **许可证** | BSD-3-Clause |

## 简介

MoveIt 2 是 ROS2 中用于**机械臂运动规划、操作、3D 感知**的集成开发平台，是 ROS1 MoveIt 的 ROS2 重写版本。

## 核心组件

| 组件 | 功能 |
|------|------|
| **move_group** | 统一接口节点 |
| **OMPL** | 开源运动规划库 |
| **FCL** | 灵活碰撞库 |
| **TRAC-IK** | 逆运动学求解器 |
| **Pilz** | 工业运动规划器 |
| **OctoMap** | 3D 占用地图 |

## 功能模块

| 模块 | 说明 |
|------|------|
| **运动规划** | 路径规划、轨迹优化 |
| **碰撞检测** | 实时碰撞检查 |
| **逆运动学** | 关节角度求解 |
| **抓取** | 抓取规划、放置规划 |
| **3D 感知** | 点云处理、物体识别 |
| **仿真集成** | Gazebo、Isaac Sim 集成 |

## 相关概念

- [[MoveIt 运动规划]] — MoveIt 概念详解
- [[ROS2 Control]] — 硬件接口
- [[URDF 机器人描述]] — 机器人模型
