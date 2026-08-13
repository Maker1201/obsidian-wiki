---
type: entity
area: ros2
tags: [ros2, navigation, framework]
sources: [https://navigation.ros.org/]
created: 2026-07-29
updated: 2026-07-29
---

# Nav2

## 基本信息

| 项目 | 内容 |
|------|------|
| **名称** | Navigation2 (Nav2) |
| **类型** | 导航框架 |
| **官网** | https://navigation.ros.org/ |
| **GitHub** | https://github.com/ros-planning/navigation2 |
| **当前版本** | 1.1.x (Jazzy) |
| **许可证** | BSD-3-Clause |

## 简介

Nav2 是 ROS2 中用于**自主导航**的模块化框架，集成定位、路径规划、速度控制、行为树等功能，实现从起点到目标点的安全导航。

## 核心模块

| 模块 | 功能 |
|------|------|
| **bt_navigator** | 行为树导航器 |
| **planner_server** | 全局路径规划 |
| **controller_server** | 局部速度控制 |
| **recovery_server** | 恢复行为 |
| **smoother_server** | 路径平滑 |
| **costmap_2d** | 2D 代价地图 |
| **map_server** | 地图服务 |
| **amcl** | 自适应蒙特卡洛定位 |

## 常用插件

### 规划器

| 插件 | 说明 |
|------|------|
| `NavFnPlugin` | 基于 Dijkstra 的全局规划 |
| `SmacPlannerHybrid` | 混合 A* 规划器 |
| `SmacPlanner2D` | 2D 网格规划器 |

### 控制器

| 插件 | 说明 |
|------|------|
| `DWBController` | 动态窗口法控制器 |
| `TEBController` | 时间弹性带控制器 |
| `MPPIController` | 模型预测路径积分控制器 |

## 相关概念

- [[Nav2 导航栈]] — Nav2 概念详解
- [[tf2 变换库]] — Nav2 依赖 TF
- [[动作]] — Nav2 使用动作接口
