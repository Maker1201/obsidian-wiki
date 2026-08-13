---
type: concept
area: ros2
tags:
  - ros2
  - nav2
  - navigation
  - path-planning
sources:
  - Nav2 官方文档 https://navigation.ros.org/
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/SvwidqR4Boh64HxuWwDcASOtnKh
---

# Nav2 导航栈 (Navigation2)

## 定义

Nav2 是 ROS2 中用于**自主导航**的模块化框架，集成定位、路径规划、速度控制、行为树等功能，实现从起点到目标点的安全导航。

> **设计哲学**：Nav2 采用行为树（Behavior Tree）组织导航逻辑，通过可插拔的插件机制实现路径规划、控制、恢复等功能的灵活组合。

## 架构

```
┌─────────────────────────────────────────┐
│            Behavior Tree (BT)           │
│    (导航逻辑编排：规划→控制→恢复)        │
├─────────────────────────────────────────┤
│  Planner Server  │   Controller Server  │
│  (全局路径规划)   │   (局部速度控制)      │
├─────────────────────────────────────────┤
│  Recovery Server │   Smoother Server    │
│  (恢复行为)       │   (路径平滑)          │
├─────────────────────────────────────────┤
│  Costmap 2D      │   AMCL / SLAM        │
│  (代价地图)       │   (定位)              │
├─────────────────────────────────────────┤
│  Map Server      │   TF / Sensor Data   │
│  (地图服务)       │   (传感器数据)        │
└─────────────────────────────────────────┘
```

## 核心模块

### 1. Planner Server（规划器）

- 全局路径规划
- 常用插件：`NavFnPlanner`, `SmacPlannerHybrid`, `SmacPlanner2D`

### 2. Controller Server（控制器）

- 局部速度控制
- 常用插件：`DWBController`, `TEBController`, `MPPIController`

### 3. Recovery Server（恢复行为）

- 处理导航失败情况
- 可用行为：`Spin`, `BackUp`, `Wait`, `ClearCostmap`

### 4. Costmap 2D（代价地图）

- 表示环境障碍物
- 多层结构：静态层、障碍层、膨胀层

### 5. Behavior Tree（行为树）

- 导航逻辑组织
- BT XML 文件定义导航流程

## 行为树示例

```xml
<root main_tree_to_execute="MainTree">
    <BehaviorTree ID="MainTree">
        <RecoveryNode number_of_retries="6" name="NavigateRecovery">
            <PipelineSequence name="NavigateWithReplanning">
                <RateController hz="1.0">
                    <RecoveryNode number_of_retries="1" name="ComputePathToPose">
                        <ComputePathToPose goal="{goal}" path="{path}" planner_id="GridBased"/>
                        <ClearEntireCostmap name="ClearGlobalCostmap-Context"
                                          service_name="global_costmap/clear_entirely_global_costmap"/>
                    </RecoveryNode>
                </RateController>
                <RecoveryNode number_of_retries="1" name="FollowPath">
                    <FollowPath path="{path}" controller_id="FollowPath"/>
                    <ClearEntireCostmap name="ClearLocalCostmap-Context"
                                          service_name="local_costmap/clear_entirely_local_costmap"/>
                </RecoveryNode>
            </PipelineSequence>
            <SequenceStar name="RecoveryActions">
                <ClearEntireCostmap name="ClearLocalCostmap-Subtree"
                                  service_name="local_costmap/clear_entirely_local_costmap"/>
                <ClearEntireCostmap name="ClearGlobalCostmap-Subtree"
                                  service_name="global_costmap/clear_entirely_global_costmap"/>
                <Spin spin_dist="1.57"/>
                <Wait wait_duration="5"/>
            </SequenceStar>
        </RecoveryNode>
    </BehaviorTree>
</root>
```

## 配置文件示例

```yaml
# nav2_params.yaml
amcl:
  ros__parameters:
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    global_frame_id: "map"
    scan_topic: scan

bt_navigator:
  ros__parameters:
    global_frame: map
    robot_base_frame: base_link
    odom_topic: /odom
    default_bt_xml_filename: "navigate_w_replanning_and_recovery.xml"
    plugin_lib_names:
    - nav2_compute_path_to_pose_action_bt_node
    - nav2_follow_path_action_bt_node
    - nav2_back_up_action_bt_node
    - nav2_spin_action_bt_node
    - nav2_wait_action_bt_node

controller_server:
  ros__parameters:
    controller_frequency: 20.0
    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      min_vel_x: 0.0
      max_vel_x: 0.26
      max_vel_theta: 1.0
      min_speed_xy: 0.0
      max_speed_xy: 0.26
      min_speed_theta: 0.0
      acc_lim_x: 2.5
      acc_lim_theta: 3.2
      decel_lim_x: -2.5
      decel_lim_theta: -3.2

local_costmap:
  local_costmap:
    ros__parameters:
      global_frame: odom
      robot_base_frame: base_link
      rolling_window: true
      width: 3
      height: 3
      resolution: 0.05
      plugins: ["obstacle_layer", "inflation_layer"]
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        observation_sources: scan
        scan:
          topic: /scan
          data_type: "LaserScan"
          marking: true
          clearing: true
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        inflation_radius: 0.55

global_costmap:
  global_costmap:
    ros__parameters:
      global_frame: map
      robot_base_frame: base_link
      rolling_window: false
      resolution: 0.05
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: true
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        observation_sources: scan
        scan:
          topic: /scan
          data_type: "LaserScan"
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        inflation_radius: 0.55
```

## CLI 操作

```bash
# 启动 Nav2
ros2 launch nav2_bringup bringup_launch.py map:=/path/to/map.yaml

# 设置初始位姿
ros2 topic initialpose
# 或使用 RViz 的 "2D Pose Estimate" 工具

# 发送导航目标
ros2 topic goal_pose
# 或使用 RViz 的 "Nav2 Goal" 工具

# 查看导航状态
ros2 topic echo /behavior_tree_log
```

## 相关概念

- [[节点]] — Nav2 由多个节点组成
- [[动作]] — Nav2 使用动作接口（NavigateToPose）
- [[tf2 变换库]] — Nav2 依赖 TF 进行坐标变换
- [[话题]] — Nav2 订阅传感器数据
- [[行为树]] — Nav2 使用 BT 组织导航逻辑
