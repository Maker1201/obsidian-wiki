---
type: entity
area: ros2
tags:
  - organization
  - open-robotics
  - osrf
  - ros-maintainer
  - governance
sources:
  - ros2-design
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Svi2d7FStocI9Cxqf6ycDQ8fnCe
---

# Open Robotics

> Open Robotics 是 ROS2 的主要维护者和开发者，负责 ROS 核心基础设施、Gazebo 仿真器和相关开源工具的开发。

## 基本信息

| 属性 | 值 |
|------|-----|
| **名称** | Open Robotics |
| **前身** | Open Source Robotics Foundation (OSRF) |
| **成立时间** | 2012 年 |
| **类型** | 非营利组织 |
| **总部** | 美国加利福尼亚州 |
| **主要项目** | ROS, Gazebo, Open-RMF |

## 组织历史

### 发展阶段

| 时期 | 事件 |
|------|------|
| **2012** | OSRF 成立，由 Willow Garage 孵化 |
| **2014** | 开始 ROS2 早期研发 |
| **2016** | 更名为 Open Robotics |
| **2017** | ROS2 首个发行版 Ardent Apalone |
| **2018** | 与丰田研究院合作开发 Open-RMF |
| **2022** | ROS2 Humble Hawksbill 发布 |
| **2024** | ROS2 Jazzy Jalisco 发布 |

## 核心项目

### ROS (Robot Operating System)

| 方面 | 说明 |
|------|------|
| **ROS1** | 2010 年发布，已 EOL（Noetic 于 2025 年 EOL） |
| **ROS2** | 2017 年首个发行版，当前主力 |
| **发行版管理** | 每年 5 月 23 日发布新版本 |
| **LTS 支持** | 每两年一个 LTS 版本，支持 5 年 |

### Gazebo 仿真器

| 版本 | 说明 |
|------|------|
| **Gazebo Classic** | 传统版本，基于 ODE 物理引擎 |
| **Gazebo (Ignition)** | 新一代版本，模块化架构 |
| **Gazebo Harmonic** | 当前推荐版本，与 ROS2 Jazzy 配合 |

### Open-RMF (Open Robotics Middleware Framework)

| 方面 | 说明 |
|------|------|
| **目的** | 多机器人系统中间件框架 |
| **应用** | 商业建筑、医院、仓库 |
| **特性** | 交通管理、任务分配、冲突解决 |

## ROS2 治理结构

### ROS2 技术 steering 委员会 (TSC)

| 角色 | 职责 |
|------|------|
| **TSC 主席** | 主持委员会会议 |
| **包维护者** | 负责特定包的维护 |
| **发行版管理者 (ROS Boss)** | 管理特定发行版的发布 |

### 贡献者组织

| 组织 | 角色 |
|------|------|
| **Open Robotics** | 核心基础设施维护 |
| **ROS2 技术指导委员会** | 技术方向决策 |
| **各大公司** | Intel, NVIDIA, AMD, Bosch, Toyota 等 |
| **学术界** | 各大学和研究机构 |

## 关键贡献

### 核心基础设施

| 组件 | 说明 |
|------|------|
| **rclcpp/rclpy** | C++/Python 客户端库 |
| **rmw** | ROS 中间件抽象层 |
| **ros2cli** | 命令行工具 |
| **Launch 启动系统]] | 启动和配置系统 |
| **ros2bag** | 数据记录和回放 |

### 工具链

| 工具 | 说明 |
|------|------|
| **colcon** | 构建工具 |
| **ament** | 构建系统 |
| **rosdep** | 依赖管理工具 |
| **bloom** | 发布工具 |

### 文档与教程

| 资源 | 说明 |
|------|------|
| **docs.ros.org** | 官方文档 |
| **design.ros2.org** | 设计文档 |
| **ROS Discourse** | 社区论坛 |
- **ROS Answers** | 问答平台 |

## 与其他实体的关系

- [[ROS2 Jazzy]] - Open Robotics 维护的最新 LTS 发行版
- [[ROS2 Humble]] - Open Robotics 维护的 LTS 发行版
- [[Fast DDS]] - Open Robotics 与 eProsima 合作维护 rmw_fastrtps
- [[CycloneDDS]] - Open Robotics 与 Eclipse 合作维护 rmw_cyclonedds

## 社区参与

### 参与方式

| 方式 | 说明 |
|------|------|
| **GitHub** | 提交 PR、报告 Issue |
| **ROS Discourse** | 参与讨论 |
| **ROS Answers** | 回答问题 |
| **ROSCon** | 年度会议 |
| **ROS 工业联盟** | 工业应用推广 |

### 代码仓库

| 仓库 | 说明 |
|------|------|
| [github.com/ros2](https://github.com/ros2) | ROS2 核心包 |
| [github.com/ros-planning](https://github.com/ros-planning) | 运动规划 (MoveIt, Nav2) |
| [github.com/gazebosim](https://github.com/gazebosim) | Gazebo 仿真器 |

## 参考资源

- [Open Robotics 官网](https://www.openrobotics.org/)
- [ROS.org](https://www.ros.org/)
- [ROS2 Design](https://design.ros2.org/)
- [ROS2 GitHub](https://github.com/ros2)
