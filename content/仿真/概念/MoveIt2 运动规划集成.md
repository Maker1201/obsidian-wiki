---
type: concept
area: simulation
tags:
  - isaac-sim
  - ros2
  - moveit2
  - motion-planning
  - manipulation
  - franka
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_moveit.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/IZbnddUxCozLHzxR3TQckrI3n6g
---

# MoveIt2 运动规划集成

> Isaac Sim 与 MoveIt2 的集成方案，支持 Franka Emika Panda 等机器人的运动规划和抓取操作。

## 概述

Isaac Sim 提供 MoveIt2 集成，支持：

- 机械臂运动规划
- 末端执行器控制
- 碰撞检测
- 抓取操作

## 重要说明

> **注意**：MoveIt2 教程在 **ROS2 Humble** 上可能因性能限制间歇性失败。

> **不支持**：Windows Pixi 安装模式下不支持此教程。

**推荐**：使用 Linux ROS2 环境，优先选择 **ROS2 Jazzy** 而非 Humble。

## 前提条件

1. **必需包**：`isaac_moveit` 和 Isaac Sim 下载中的 ROS2 包，位于 `humble_ws` 或 `jazzy_ws`
2. 完成 [ROS2 安装（默认）](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_ros.html)
3. 多系统设置：在启动 Isaac Sim 前设置 `FASTRTPS_DEFAULT_PROFILES_FILE` 环境变量
4. 先完成 [ROS2 关节控制：扩展 Python 脚本](https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_manipulation.html) 教程

## 分步指南

### 步骤 1：加载环境

1. 导航到 **Window > Examples > Robotics Examples**
2. 点击 **Robotics Examples** 标签
3. 展开左侧部分
4. 打开：**ROS2 > MoveIt > Franka MoveIt**
5. 按 **Play** 开始仿真

### 步骤 2：启动 MoveIt2

```bash
ros2 launch isaac_moveit isaac_moveit.launch.py
```

### 步骤 3：规划并执行手部运动

RViz 启动后：
- 在 **Planning Group** 下选择 `hand`
- 在 **Goal State** 下选择 `open`

> **注意**：在某些机器上，选择 `close` 作为 `hand` 规划组的 Goal State 会导致执行失败/中止。

- 点击 **Plan** — 规划的手部运动将被可视化
- 点击 **Execute** — 手部按规划移动

### 步骤 4：规划并执行手臂运动

- 在 **Planning Group** 下选择 `panda_arm`
- 使用显示的箭头和旋转盘设置目标位置，或在 **Goal State** 下选择 `<random_valid>`
- 点击 **Plan** 然后点击 **Execute** 可视化和执行手臂运动

## 故障排除

### RViz 黑屏

如果机器人不出现，更新 mesa 驱动：

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:kisak/kisak-mesa
sudo apt install -y mesa-utils
sudo apt -y upgrade
```

### Humble 性能问题

> **注意**：在 **ROS2 Humble** 上，规划或执行过程中可能因性能问题间歇性失败。

如果故障持续，切换到 **ROS2 Jazzy**。

## 进一步学习

- [MoveIt2 文档](https://moveit.picknik.ai/humble/index.html)
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
- [[仿真/概念/Nav2 导航集成]]
