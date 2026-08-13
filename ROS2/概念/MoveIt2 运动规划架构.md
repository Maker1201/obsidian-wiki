---
type: concept
area: ros2
tags:
  - moveit2
  - motion-planning
  - architecture
  - ros2
  - manipulation
sources:
  - https://moveit.ros.org/documentation/
  - https://github.com/ros-planning/moveit2
  - https://moveit.pick.ai/main/doc/tutorials/tutorials.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Pr5TdDtzQoznE8xQ7x0cZ0ejnre
---

# MoveIt 2 运动规划架构

> MoveIt 2 是 ROS 2 版本的 MoveIt 运动规划框架，是面向商业应用、原型设计和算法基准测试的开源机器人操作平台。

## 1. 总体架构

MoveIt 2 的核心设计以 **move_group** 节点为中心集成器，整合各个独立组件并暴露 ROS 2 动作（Action）和服务（Service）。

### 1.1 核心交互方式

| 交互方式 | 包名 | 语言 | 说明 |
|---|---|---|---|
| C++ API | `moveit_ros_planning_interface` | C++ | 高性能，推荐用于生产 |
| Python API | `moveit_py` / `moveit_commander` | Python | 快速原型开发 |
| GUI | RViz Motion Planning 插件 | 可视化 | 调试与演示 |

### 1.2 配置数据

move_group 从 ROS 2 参数服务器获取三类配置数据：

| 配置类型 | 参数名 | 来源 |
|---|---|---|
| URDF | `robot_description` | 机器人描述文件 |
| SRDF | `robot_description_semantic` | MoveIt Setup Assistant 生成 |
| MoveIt 配置 | 各类 YAML 文件 | 关节限制、运动学、运动规划、感知 |

## 2. 核心软件包

### 2.1 包结构总览

| 类别 | 包名 | 功能说明 |
|---|---|---|
| **核心** | `moveit_core` | 核心功能（运动学、碰撞检测、规划接口） |
| **运动学** | `moveit_kinematics` | 运动学求解器插件 |
| **规划器** | `moveit_planners_ompl` | OMPL 集成 |
| | `moveit_planners_chomp` | CHOMP 优化器 |
| | `moveit_planners_stomp` | STOMP 优化器 |
| | `pilz_industrial_motion_planner` | 工业运动规划 |
| **ROS 集成** | `moveit_ros_planning` | 规划组件 |
| | `moveit_ros_move_group` | Move Group 节点 |
| | `moveit_ros_perception` | 感知管线 |
| | `moveit_ros_occupancy_map_monitor` | 碰撞环境 |
| | `moveit_ros_visualization` | RViz 工具 |
| **控制器** | `moveit_servo` | 实时伺服 |
| | `moveit_simple_controller_manager` | 简单控制器管理 |
| **配置** | `moveit_setup_assistant` | 配置向导 |
| | `moveit_configs_utils` | 配置工具 |
| **Python** | `moveit_py` | Python 绑定 |
| **混合规划** | `moveit_hybrid_planning` | 混合规划（全局+局部） |

### 2.2 moveit_core 核心库

`moveit_core` 包含 MoveIt 的核心库，设计为模块化且不依赖 ROS（除 ROS 消息外），可独立使用：

- 运动学模型表示
- 碰撞检测接口与实现
- 运动学求解器插件接口
- 运动规划插件接口
- 控制器和传感器接口

## 3. 机器人接口

### 3.1 通信接口

| 接口 | 类型 | 说明 |
|---|---|---|
| `/joint_states` | Topic (订阅) | 获取当前关节位置，支持多发布者部分状态 |
| TF | Transform 监听 | 监听坐标变换（需外部 `robot_state_publisher`） |
| `FollowJointTrajectoryAction` | Action (客户端) | 向机器人控制器发送轨迹指令 |
| `/planning_scene` | Topic | 维护世界和机器人状态表示 |

### 3.2 规划场景监视器 (Planning Scene Monitor)

规划场景监视器负责维护世界和机器人状态的完整表示：

- 订阅关节状态数据
- 通过世界几何监视器接收传感器输入
- 接收用户提供的几何信息（`/planning_scene` 话题）
- 世界几何监视器包含 **Occupancy Map Monitor**，支持点云和深度图像更新器
- 使用 **Octomap** 进行 3D 环境表示

## 4. 运动规划管线 (Motion Planning Pipeline)

### 4.1 插件架构

MoveIt 通过 ROS Action/Service 接口与规划器通信，默认规划器选项包括：

- **OMPL**（默认，随机化规划库）
- **Pilz Industrial Motion Planner**（工业规划）
- **CHOMP**（梯度优化）
- **STOMP**（随机轨迹优化）

### 4.2 规划请求 (Plan Request)

规划请求指定期望运动，支持以下约束类型：

| 约束类型 | 说明 |
|---|---|
| 位置约束 (Position Constraint) | 末端执行器位置约束 |
| 方向约束 (Orientation Constraint) | 末端执行器姿态约束 |
| 可见性约束 (Visibility Constraint) | 传感器可见性约束 |
| 关节约束 (Joint Constraint) | 关节位置约束 |
| 用户自定义回调 | 通过回调函数定义 |

### 4.3 规划请求适配器 (Plan Request Adapters)

规划管线包含一系列预/后处理适配器：

| 适配器 | 功能 |
|---|---|
| `FixStartStateBounds` | 将超出关节限制的起始状态拉回 |
| `FixWorkspaceBounds` | 设置默认 10m 立方工作空间 |
| `FixStartStateCollision` | 在无效起始附近采样无碰撞配置 |
| `FixStartStatePathConstraints` | 规划到满足路径约束的状态 |
| `AddTimeParameterization` | 对运动学路径应用速度/加速度限制 |
| `ResolveConstraintFrames` | 将子帧约束转换为物体或机器人帧 |

## 5. 碰撞检测

MoveIt 使用 **FCL** (Flexible Collision Library) 作为主要碰撞检测库：

- 支持网格、基本几何体（盒、圆柱、圆锥、球、平面）和 Octomap
- **Allowed Collision Matrix (ACM)** 编码可跳过的物体对，减少计算开销
- 碰撞检测占运动规划计算量的近 90%

## 6. 轨迹处理

运动规划器输出无时间信息的运动学路径，MoveIt 的轨迹处理器生成时间参数化轨迹：

- 遵循 `joint_limits.yaml` 中定义的每关节速度和加速度限制
- 支持时间参数化算法（如 Iterative Parabolic Time Parameterization）

## 7. 抓取与操作

MoveIt 通过插件架构支持抓取与操作：

- 通过 `moveit_msgs::Grasp` 消息定义抓取操作
- 支持预抓取姿态、抓取姿态、接近/回退方向
- 集成 [[MoveIt Task Constructor]] 实现复杂任务级规划
- 支持 [[抓取规划 Grasp Planning]] 管线

## 8. 支持的 ROS 2 发行版

| 分支 | 发行版 | 类型 |
|---|---|---|
| `main` | Rolling | 开发版（所有活跃发行版） |
| `humble` | Humble Hawksbill | 稳定版（Ubuntu 22.04） |
| `jazzy` | Jazzy Jalisco | 稳定版（Ubuntu 24.04，推荐 LTS） |
| `kilted` | Kilted | 稳定版 |

## 9. 开发信息

- **主导开发**：PickNik Inc
- **许可证**：BSD-3-Clause
- **ROS 2 移植支持**：ROSIN (ROS-Industrial)
- **资金**：欧盟 Horizon 2020 计划（资助协议号 732287）

## 10. 相关概念

- [[运动规划算法 OMPL]]
- [[逆运动学求解器]]
- [[碰撞检测 FCL]]
- [[轨迹处理与优化]]
- [[抓取规划 Grasp Planning]]
- [[MoveIt Task Constructor]]
- [[URDF 机器人描述]]
- [[ROS2 Control]]
