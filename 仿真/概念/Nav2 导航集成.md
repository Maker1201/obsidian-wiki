---
type: concept
area: simulation
tags:
  - isaac-sim
  - ros2
  - nav2
  - navigation
  - occupancy-map
  - amcl
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_navigation.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/OIjMd3WN4oAu4VxSB0zcakRfnUf
---

# Nav2 导航集成

> Isaac Sim 与 ROS2 Nav2 的完整集成方案，包括占用图生成、定位、路径规划和目标发送。

## 概述

Isaac Sim 集成了 NVIDIA Carter 和 iw.hub 机器人，支持完整的 Nav2 导航栈，包括：

- 占用图生成（Occupancy Map）
- AMCL 定位
- 全局/局部路径规划
- 动态避障
- 程序化目标发送

## 支持平台

| 平台 | 支持状态 |
|-----|---------|
| Linux | 完全支持 |
| Windows (Pixi) | 完全支持 |
| Windows (WSL) | 部分支持，可能出错 |
| 多 GPU Windows | 已知问题：加载场景可能崩溃 |

## Nav2 所需 Topic

| Topic | 消息类型 | 说明 |
|-------|---------|------|
| `/tf` | `tf2_msgs/TFMessage` | 坐标变换 |
| `/odom` | `nav_msgs/Odometry` | 里程计 |
| `/map` | `nav_msgs/OccupancyGrid` | 占用图 |
| `/point_cloud` | `sensor_msgs/PointCloud` | 点云数据 |
| `/scan` | `sensor_msgs/LaserScan` | 激光扫描（由 pointcloud_to_laserscan 节点发布） |

## 占用图生成步骤

### 1. 设置视角

1. 导航到 **Window > Examples > Robotics Examples**
2. 展开 **ROS2 > Navigation > Nova Carter**
3. 在视口左上角点击 **Camera** 选择 **Top**

### 2. 配置占用图参数

1. 转到 **Tools > Robotics > Occupancy Map**
2. 设置 Origin：`X: 0.0, Y: 0.0, Z: 0.0`
3. 设置 Lower Bound Z：`0.1`
4. 设置 Upper Bound Z：`0.62`（匹配 Nova Carter 激光雷达离地高度）

### 3. 生成占用图

1. 选择 `warehouse_with_forklifts` prim
2. 点击 **BOUND SELECTION**
3. 删除 `Nova_Carter_ROS` prim
4. 点击 **CALCULATE** 然后 **VISUALIZE IMAGE**
5. 选择 180 度旋转，Coordinate Type 选择 **ROS Occupancy Map Parameters File (YAML)**
6. 点击 **RE-GENERATE IMAGE**（补偿 ROS/Isaac Sim 相机坐标差异）
7. 点击 **Save YAML** 保存到 `~/<ros2_ws>/src/navigation/carter_navigation/maps/carter_warehouse_navigation.yaml`
8. 点击 **Save Image**，命名为 `carter_warehouse_navigation.png`，保存在同一目录

## 运行 Nav2

### Nova Carter 小型仓库场景

```bash
# 1. 打开场景并播放
# 在 Isaac Sim 中打开 ROS2 > Navigation > Nova Carter，点击 Play

# 2. 启动 Nav2
ros2 launch carter_navigation carter_navigation.launch.py

# 3. RViz2 加载占用图后，使用 2D Pose Estimate 设置机器人位置
# 4. 点击 Navigation2 Goal 设置目标
```

### Nova Carter 带机器人描述

```bash
# 1. 安装 nova_carter_description 包
# 2. 启动 robot_state_publisher
ros2 launch carter_navigation nova_carter_description_isaac_sim.launch.py

# 3. 打开 Nova Carter 场景，点击 Play
ros2 launch carter_navigation carter_navigation.launch.py
```

### Nova Carter 带 Joint States

使用 `Nova_Carter_Joint_States_ROS.usd` 资产，与 `Nova_Carter_ROS.usd` 的区别：

- 移除 `transform_tree_odometry` 动作图
- 替换为仅保留 Raw TF 发布器的里程计动作图
- 新增 `joint_states` 动作图，发布可由 robot_state_publisher 读取的关节状态
- Hawk 相机动作图包含静态 TF 发布器

```bash
# 1. 安装 nova_carter_description 包
# 2. 打开 Nova Carter Joint States 场景，点击 Play
# 终端 1
ros2 launch carter_navigation nova_carter_description_isaac_sim.launch.py
# 终端 2
ros2 launch carter_navigation carter_navigation.launch.py
```

### iw.hub 仓库场景

```bash
# 1. 打开 ROS2 > Navigation > iw_hub 场景，点击 Play
ros2 launch iw_hub_navigation iw_hub_navigation.launch.py
```

## 程序化目标发送

### 使用 isaac_ros_navigation_goal 包

**启动文件参数**：

| 参数 | 说明 | 默认值 |
|-----|------|-------|
| `goal_generator_type` | `RandomGoalGenerator` 或 `GoalReader` | - |
| `map_yaml_path` | 占用图 YAML 路径（RandomGoalGenerator 必需） | - |
| `iteration_count` | 目标数量 | - |
| `action_server_name` | Action 服务器名称 | - |
| `obstacle_search_distance_in_meters` | 生成姿态必须无障碍物的距离 | - |
| `goal_text_file_path` | 静态目标文件路径（GoalReader 必需） | - |
| `initial_pose` | 发布到 /initialpose 的初始姿态 | - |

**停止条件**：
- 已发布目标数 >= iteration_count
- GoalReader 所有目标已发布
- 目标被 Action 服务器拒绝
- RandomGoalGenerator 在密集地图中超过最大迭代次数

### 使用 ActionGraph 发送目标

1. 打开 Robotics Examples > ROS2 > Navigation > Nova Carter
2. 点击 **Load Sample Scene**
3. 转到 Robotics Examples > ROS2 > Navigation > Add Waypoint Follower
4. 配置参数：
   - **Graph Path**：Stage 路径位置
   - **Frame ID**：导航参考坐标系
   - **Navigation Modes**：Waypoint Mode（单目标）或 Patrolling Mode（2-50 个航点连续巡逻）
   - **Waypoint Count**：Patrolling 模式下的航点数量
5. 点击 **Load Waypoint Follower ActionGraph**
6. 点击 **Play**
7. 运行 Nav2 启动文件
8. 验证机器人定位

**运行模式**：

- **Waypoint**：在 XY 平面调整航点，打开 ROS_Nav2_Waypoint_Follower 图，点击 OnImpulseEvent 节点上的 **Send Impulse**。每个目标完成后重复。
- **Patrolling**：调整多个航点，点击 **Send Impulse**。机器人连续巡逻。

## 注意事项

- Nova Carter 默认使用 RTX Lidar，场景中的人物资产会被检测到
- Hawk 相机 ROS Image 发布管线**默认禁用**以提高性能，启用 `_camera_render_product` 节点开始发布
- 所有传感器/图像使用 Sensor Data QoS，在 RViz 中可视化需将 Topic > Reliability Policy 改为 **Best Effort**
- 开放空间定位问题可通过添加更多物体改善特征匹配
- 无害警告：`invalid dt 0.000000, cannot check for acceleration limits, skipping current step`

## 相关页面

- [[仿真/概念/MoveIt2 运动规划集成]]
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
- [[仿真/概念/ROS2 Simulation Control 服务与动作]]
