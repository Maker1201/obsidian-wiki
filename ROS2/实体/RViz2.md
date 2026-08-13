---
type: entity
area: ros2
tags:
  - ros2
  - visualization
  - gui
sources:
  - https://github.com/ros2/rviz
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/BD3cdKjRRo4ujnxx5SbcKJLDn7M
---

# RViz2

## 基本信息

| 项目 | 内容 |
|------|------|
| **名称** | RViz2 (ROS Visualization) |
| **类型** | 3D 可视化工具 |
| **GitHub** | https://github.com/ros2/rviz |
| **许可证** | BSD-3-Clause |

## 简介

RViz2 是 ROS2 的**官方 3D 可视化工具**，用于显示传感器数据、机器人模型、路径规划结果等，是 ROS2 开发中最常用的调试和可视化工具。

## 显示类型

| 显示类型 | 说明 |
|---------|------|
| **RobotModel** | 机器人 URDF 模型 |
| **TF** | 坐标变换树 |
| **PointCloud2** | 点云数据 |
| **LaserScan** | 激光雷达扫描 |
| **Image** | 相机图像 |
| **Map** | 占用栅格地图 |
| **Path** | 路径 |
| **Pose** | 位姿 |
| **Marker** | 标记 |
| **InteractiveMarkers** | 交互式标记 |

## 常用操作

```bash
# 启动 RViz2
rviz2

# 加载配置文件
rviz2 -d my_config.rviz
```

## 配置文件

RViz2 配置保存在 `.rviz` 文件中，包含：
- 显示类型及参数
- 固定坐标系
- 视角设置
- 话题订阅

## 相关实体

- [[Gazebo (Ignition/GZ)]] — 仿真器
- [[Nav2]] — 导航可视化
- [[MoveIt 2]] — 运动规划可视化
