---
type: concept
area: ros2
tags:
  - nav2
  - navigation
  - architecture
  - behavior-tree
  - lifecycle
sources:
  - https://docs.nav2.org/
  - https://github.com/ros-planning/navigation2
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/PdqRdmjyNov164x6S7Lcv1zWnRe
---

# Nav2 导航栈架构

Nav2（Navigation 2）是 ROS 2 中**专业级移动机器人导航框架**，是 ROS 1 Navigation Stack 的官方继任者。它将近自动驾驶车辆技术适配到移动机器人和水面机器人，支持几乎所有运动学类别的机器人。

## 整体架构概览

Nav2 基于 **ROS 2** 构建，使用 **Action Server** 进行通信，并通过 **Lifecycle Nodes + Bond** 机制管理节点状态。系统围绕多个专用服务器（Server）组织，各司其职。

### 核心设计原则

| 设计原则 | 说明 |
|---------|------|
| **模块化** | 各功能拆分为独立服务器，通过插件机制扩展 |
| **行为树编排** | 使用 Behavior Tree 灵活组合导航任务 |
| **生命周期管理** | 所有节点支持 Lifecycle 状态机（configure → activate → deactivate → shutdown） |
| **Action 通信** | 导航任务通过 Action Server 实现异步、可取消的长时操作 |
| **插件化算法** | 规划器、控制器、行为、平滑器均可通过插件替换 |

## 核心服务器（Navigation Servers）

### 服务器总览

| 服务器 | 功能 | 关键 Action/话题 |
|--------|------|-----------------|
| **Planner Server** | 计算全局路径 | `ComputePathToPose` Action |
| **Controller Server** | 执行局部轨迹跟踪 | `FollowPath` Action |
| **Behavior Server** | 托管恢复行为 | `Spin`、`BackUp`、`DriveOnHeading`、`AssistedTeleop` |
| **Smoother Server** | 路径平滑优化 | `SmoothPath` Action |
| **Route Server** | 基于图的路由导航 | `ComputeRoute` Action |
| **BT Navigator** | 行为树编排导航任务 | `NavigateToPose`、`NavigateThroughPoses` |
| **Collision Monitor** | 碰撞安全监控 | 速度多边形 + 去抖逻辑 |
| **Waypoint Follower** | 顺序路点执行 | `FollowWaypoints` Action |
| **Docking Server** | 自动对接充电坞 | 自主对接行为 |
| **Velocity Smoother** | 速度指令平滑 | 输出平滑后的 `cmd_vel` |
| **Lifecycle Manager** | 节点生命周期管理 | 协调所有节点状态转换 |
| **Map Server / Map Saver** | 地图加载与保存 | 提供静态地图服务 |

### 数据流架构

```
[传感器数据] → [Costmap 2D] → [Planner Server] → 全局路径
                                                    ↓
[BT Navigator] ←→ [Smoother Server] → [Controller Server] → [Velocity Smoother] → cmd_vel
       ↑                                                        ↓
[Behavior Server] ←→ [Collision Monitor]              [里程计/传感器]
       ↑
[AMCL / SLAM] → 位姿估计
```

## 行为树编排（BT Navigator）

Nav2 使用 **BehaviorTree.CPP** 库实现行为树编排，将导航任务分解为可组合的节点。

### 节点类型

| 类型 | 功能 | 示例节点 |
|------|------|---------|
| **Action Nodes** | 执行导航命令 | `NavigateToPose`、`ComputePathToPose`、`FollowPath`、`Spin` |
| **Condition Nodes** | 评估状态条件 | `IsBatteryCharging`、`IsPathValid`、`IsStopped` |
| **Decorator Nodes** | 修改子节点行为 | `RateController`、`DistanceController`、`GoalUpdater` |
| **Control Nodes** | 管理流程控制 | `PipelineSequence`、`Recovery`、`RoundRobin`、`NonblockingSequence` |

### 默认行为树

| 行为树 | 用途 |
|--------|------|
| **NavigateToPose** | 导航到单个目标位姿（含恢复机制） |
| **NavigateThroughPoses** | 依次导航通过多个位姿 |
| **NavigateOnRouteGraph** | 基于路由图的导航 |
| **FollowDynamicPoint** | 跟踪动态目标点 |

### 典型 NavigateToPose 行为树结构

```xml
<Root>
  <RecoveryNode number_of_retries="6">
    <PipelineSequence>
      <ComputePathToPose/>
      <FollowPath/>
      <Recovery>
        <Spin/>
        <BackUp/>
        <Wait/>
      </Recovery>
    </PipelineSequence>
  </RecoveryNode>
</Root>
```

## 生命周期管理

Nav2 所有核心节点均为 **Lifecycle Node**，通过 `nav2_lifecycle_manager` 统一管理：

```
Unconfigured → Inactive → Active → Finalized
     ↑___________|__________|
        (configure)  (activate)
```

- **Bond 机制**：管理器与每个节点建立 Bond 连接，监控节点存活状态
- **自动启动**：可配置为自动 configure + activate 所有节点
- **有序关闭**：按依赖顺序安全关闭所有节点

## 状态估计与传感器融合

Nav2 支持多种定位方案：

| 方案 | 适用场景 | 说明 |
|------|---------|------|
| **AMCL** | 已知地图定位 | 自适应蒙特卡洛定位（粒子滤波） |
| **SLAM Toolbox** | 未知环境建图定位 | 同步/异步 SLAM，支持 LifeLong 模式 |
| **GPS** | 室外定位 | 通过 Waypoint Follower 支持 |
| **Robot Localization** | 多传感器融合 | EKF/UKF 融合里程计 + IMU + GPS |

## 配置体系

Nav2 采用 **YAML 参数文件** 进行配置，每个服务器有独立的参数命名空间：

```yaml
# 典型 Nav2 配置结构
planner_server:
  ros__parameters:
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_smac_planner/SmacPlannerHybrid"
      minimum_turning_radius: 0.4

controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "nav2_mppi_controller/MppiController"

bt_navigator:
  ros__parameters:
    default_bt_xml_filename: "navigate_to_pose_w_replanning_and_recovery.xml"
```

## 通信话题与 Action

### 核心话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/cmd_vel` | `geometry_msgs/Twist` | 最终速度指令 |
| `/map` | `nav_msgs/OccupancyGrid` | 静态地图 |
| `/scan` | `sensor_msgs/LaserScan` | 激光扫描数据 |
| `/odom` | `nav_msgs/Odometry` | 里程计数据 |
| `/tf` | `tf2_msgs/TFMessage` | 坐标变换 |
| `/global_costmap/costmap` | `nav_msgs/OccupancyGrid` | 全局代价地图 |
| `/local_costmap/costmap` | `nav_msgs/OccupancyGrid` | 局部代价地图 |

### 核心 Action

| Action | 接口 | 说明 |
|--------|------|------|
| `NavigateToPose` | `nav2_msgs/NavigateToPose` | 导航到目标位姿 |
| `NavigateThroughPoses` | `nav2_msgs/NavigateThroughPoses` | 导航通过多个位姿 |
| `ComputePathToPose` | `nav2_msgs/ComputePathToPose` | 计算到目标的路径 |
| `FollowPath` | `nav2_msgs/FollowPath` | 跟随给定路径 |
| `SmoothPath` | `nav2_msgs/SmoothPath` | 平滑路径 |
| `FollowWaypoints` | `nav2_msgs/FollowWaypoints` | 顺序跟踪路点 |

## 启动与部署

### 使用 nav2_bringup 启动

```bash
# 仿真环境（TurtleBot3）
ros2 launch nav2_bringup tb3_simulation_launch.py \
  world:=/path/to/world.sdf \
  map:=/path/to/map.yaml

# 实际机器人
ros2 launch nav2_bringup bringup_launch.py \
  map:=/path/to/map.yaml \
  params_file:=/path/to/nav2_params.yaml
```

### 组合式启动（Composition）

Nav2 默认使用 **动态组合（Dynamic Composition）**，将所有节点组合到单个进程中，减少进程间通信开销：

```bash
# 禁用组合式启动（调试用）
ros2 launch nav2_bringup bringup_launch.py use_composition:=False
```

## 相关概念

- [[Nav2 Costmap 代价地图]] - 环境表示与代价计算
- [[Nav2 路径规划器]] - 全局路径规划算法
- [[Nav2 控制器]] - 局部轨迹跟踪控制
- [[SLAM 同步定位与建图]] - 同步定位与地图构建
- [[AMCL 自适应蒙特卡洛定位]] - 概率定位方法
