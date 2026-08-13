---
type: tutorial
area: ros2
tags:
  - nav2
  - installation
  - setup
  - configuration
  - bringup
  - tutorial
sources:
  - https://docs.nav2.org/
  - https://navigation.ros.org/
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/FkHndY5TIolgZoxXMFocssthnWf
---

# Nav2 安装与配置教程

本教程详细介绍如何在 ROS 2 中安装和配置 Nav2 导航栈，从环境准备到成功运行导航系统。

## 前置条件

### 系统要求

| 项目 | 要求 |
|------|------|
| **操作系统** | Ubuntu 22.04 (Jazzy) / 24.04 (Kilted) |
| **ROS 2 版本** | Humble / Jazzy / Kilted |
| **Python** | 3.8+ |
| **编译器** | GCC 9+ / Clang 11+ |

### 依赖包

```bash
# 基础 ROS 2 安装
sudo apt update
sudo apt install ros-<distro>-desktop

# 常用依赖
sudo apt install ros-<distro>-navigation2
sudo apt install ros-<distro>-nav2-bringup
sudo apt install ros-<distro>-turtlebot3*
```

---

## 安装 Nav2

### 方式一：二进制安装（推荐）

```bash
# 替换 <distro> 为你的 ROS 2 发行版（humble/jazzy/kilted）
sudo apt install ros-<distro>-navigation2
sudo apt install ros-<distro>-nav2-bringup
```

### 方式二：源码编译

```bash
# 创建工作空间
mkdir -p ~/nav2_ws/src
cd ~/nav2_ws/src

# 克隆源码
git clone https://github.com/ros-planning/navigation2.git -b main

# 安装依赖
cd ~/nav2_ws
rosdep install -y --from-paths src --ignore-src -r -y

# 编译
colcon build --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release

#  source 环境
source install/setup.bash
```

### 方式三：Docker

```bash
# 拉取镜像
pull osrf/ros:<distro>-desktop

# 运行容器
docker run -it --rm \
  --name nav2_container \
  osrf/ros:<distro>-desktop \
  bash
```

---

## 机器人配置

### URDF 配置

机器人需要正确的 URDF（Unified Robot Description Format）描述：

```xml
<?xml version="1.0"?>
<robot name="my_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">
  
  <!-- 基础链接 -->
  <link name="base_footprint"/>
  
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.5 0.3 0.1"/>
      </geometry>
      <material name="blue">
        <color rgba="0.0 0.0 1.0 1.0"/>
      </material>
    </visual>
    <collision>
      <geometry>
        <box size="0.5 0.3 0.1"/>
      </geometry>
    </collision>
  </link>
  
  <joint name="base_joint" type="fixed">
    <parent link="base_footprint"/>
    <child link="base_link"/>
    <origin xyz="0 0 0.1" rpy="0 0 0"/>
  </joint>
  
  <!-- 激光雷达 -->
  <link name="laser_frame">
    <visual>
      <geometry>
        <cylinder radius="0.05" length="0.04"/>
      </geometry>
    </visual>
  </link>
  
  <joint name="laser_joint" type="fixed">
    <parent link="base_link"/>
    <child link="laser_frame"/>
    <origin xyz="0.2 0 0.1" rpy="0 0 0"/>
  </joint>
  
  <!-- Gazebo 插件 -->
  <gazebo reference="laser_frame">
    <sensor type="ray" name="laser">
      <pose>0 0 0 0 0 0</pose>
      <visualize>true</visualize>
      <update_rate>10</update_rate>
      <ray>
        <scan>
          <horizontal>
            <samples>360</samples>
            <resolution>1</resolution>
            <min_angle>-3.14159</min_angle>
            <max_angle>3.14159</max_angle>
          </horizontal>
        </scan>
        <range>
          <min>0.12</min>
          <max>10.0</max>
        </range>
      </ray>
      <plugin name="laser_controller" filename="libgazebo_ros_ray_sensor.so">
        <ros>
          <argument>~/out:=scan</argument>
        </ros>
        <output_type>sensor_msgs/LaserScan</output_type>
        <frame_name>laser_frame</frame_name>
      </plugin>
    </sensor>
  </gazebo>
  
  <!-- 差速驱动插件 -->
  <gazebo>
    <plugin name="diff_drive" filename="libgazebo_ros_diff_drive.so">
      <ros>
        <namespace>/</namespace>
        <remapping>cmd_vel:=cmd_vel</remapping>
        <remapping>odom:=odom</remapping>
      </ros>
      <update_rate>30</update_rate>
      <left_joint>left_wheel_joint</left_joint>
      <right_joint>right_wheel_joint</right_joint>
      <wheel_separation>0.287</wheel_separation>
      <wheel_diameter>0.066</wheel_diameter>
      <max_wheel_torque>20</max_wheel_torque>
      <max_wheel_acceleration>1.0</max_wheel_acceleration>
      <publish_odom>true</publish_odom>
      <publish_odom_tf>true</publish_odom_tf>
      <publish_wheel_tf>false</publish_wheel_tf>
      <odometry_frame>odom</odometry_frame>
      <robot_base_frame>base_footprint</robot_base_frame>
    </plugin>
  </gazebo>
  
</robot>
```

### TF 树配置

Nav2 需要正确的 TF 变换树：

```
map → odom → base_footprint → base_link → laser_frame
```

| 变换 | 发布节点 | 说明 |
|------|---------|------|
| `map → odom` | AMCL / SLAM | 定位系统发布 |
| `odom → base_footprint` | 里程计节点 | 轮式里程计或仿真 |
| `base_footprint → base_link` | Robot State Publisher | 静态变换（URDF） |
| `base_link → laser_frame` | Robot State Publisher | 静态变换（URDF） |

### 传感器配置

#### 激光雷达

```yaml
# 激光扫描话题配置
scan_topic: /scan
scan_frame: laser_frame
min_range: 0.12
max_range: 10.0
```

#### 里程计

```yaml
# 里程计配置
odom_topic: /odom
odom_frame: odom
base_frame: base_footprint
```

---

## Nav2 参数配置

### 完整参数文件示例

```yaml
# nav2_params.yaml

amcl:
  ros__parameters:
    use_sim_time: True
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_footprint"
    beam_skip_distance: 0.5
    beam_skip_error_threshold: 0.9
    beam_skip_threshold: 0.3
    do_beamskip: True
    global_frame_id: "map"
    lambda_short: 0.1
    laser_likelihood_max_dist: 2.0
    laser_max_range: 100.0
    laser_min_range: -1.0
    laser_model_type: "likelihood_field"
    max_beams: 60
    max_particles: 2000
    min_particles: 500
    odom_frame_id: "odom"
    pf_err: 0.05
    pf_z: 0.99
    recovery_alpha_fast: 0.0
    recovery_alpha_slow: 0.0
    resample_interval: 1
    robot_model_type: "nav2_amcl::DifferentialMotionModel"
    save_pose_rate: 0.5
    sigma_hit: 0.2
    tf_broadcast: True
    transform_tolerance: 1.0
    update_min_a: 0.2
    update_min_d: 0.25
    z_hit: 0.5
    z_max: 0.05
    z_rand: 0.5
    z_short: 0.05
    scan_topic: scan
    set_map_topic: map
    always_reset_initial_pose: False
    first_map_only: False
    initial_pose:
      x: 0.0
      y: 0.0
      z: 0.0
      yaw: 0.0

bt_navigator:
  ros__parameters:
    use_sim_time: True
    global_frame: map
    robot_base_frame: base_footprint
    odom_topic: /odom
    bt_loop_duration: 10
    default_server_timeout: 20
    wait_for_service_timeout: 1000
    # Groot 监控（调试用）
    plugin_lib_names:
    - nav2_compute_path_to_pose_action_bt_node
    - nav2_compute_path_through_poses_action_bt_node
    - nav2_follow_path_action_bt_node
    - nav2_back_up_action_bt_node
    - nav2_spin_action_bt_node
    - nav2_wait_action_bt_node
    - nav2_clear_costmap_service_bt_node
    - nav2_is_stuck_condition_bt_node
    - nav2_goal_reached_condition_bt_node
    - nav2_goal_updated_condition_bt_node
    - nav2_initial_pose_received_condition_bt_node
    - nav2_reinitialize_global_localization_service_bt_node
    - nav2_rate_controller_bt_node
    - nav2_distance_controller_bt_node
    - nav2_speed_controller_bt_node
    - nav2_truncate_path_action_bt_node
    - nav2_truncate_path_local_action_bt_node
    - nav2_goal_updater_node_bt_node
    - nav2_recovery_node_bt_node
    - nav2_pipeline_sequence_bt_node
    - nav2_round_robin_node_bt_node
    - nav2_transform_available_condition_bt_node
    - nav2_time_expired_condition_bt_node
    - nav2_distance_traveled_condition_bt_node
    - nav2_single_trigger_bt_node
    - nav2_goal_updated_controller_bt_node
    - nav2_is_battery_low_condition_bt_node
    - nav2_navigate_through_poses_action_bt_node
    - nav2_navigate_to_pose_action_bt_node
    - nav2_remove_passed_goals_action_bt_node
    - nav2_planner_selector_bt_node
    - nav2_controller_selector_bt_node
    - nav2_goal_checker_selector_bt_node
    - nav2_controller_cancel_bt_node
    - nav2_path_on_approach_bt_node
    - nav2_wait_cancel_bt_node
    - nav2_spin_cancel_bt_node
    - nav2_back_up_cancel_bt_node
    - nav2_assisted_teleop_cancel_bt_node
    - nav2_drive_on_heading_cancel_bt_node
    - nav2_is_battery_charging_condition_bt_node

bt_navigator_navigate_through_poses_rclcpp_node:
  ros__parameters:
    use_sim_time: True

bt_navigator_navigate_to_pose_rclcpp_node:
  ros__parameters:
    use_sim_time: True

controller_server:
  ros__parameters:
    use_sim_time: True
    controller_frequency: 20.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.001
    min_theta_velocity_threshold: 0.001
    failure_tolerance: 0.3
    progress_checker_plugin: "progress_checker"
    goal_checker_plugins: ["general_goal_checker"]
    controller_plugins: ["FollowPath"]
    odom_topic: /odom
    
    # Progress Checker
    progress_checker:
      plugin: "nav2_controller::SimpleProgressChecker"
      required_movement_radius: 0.5
      movement_time_allowance: 10.0
    
    # Goal Checker
    general_goal_checker:
      plugin: "nav2_controller::SimpleGoalChecker"
      xy_goal_tolerance: 0.25
      yaw_goal_tolerance: 0.25
      stateful: True
    
    # MPPI Controller
    FollowPath:
      plugin: "nav2_mppi_controller/MppiController"
      motion_model: "diff_drive"
      iteration_count: 1
      batch_size: 1000
      time_steps: 56
      model_dt: 0.05
      vx_std: 0.2
      vy_std: 0.2
      wz_std: 0.4
      vx_max: 0.5
      vx_min: -0.35
      vy_max: 0.5
      wz_max: 1.9
      temperature: 0.3
      gamma: 0.015
      visualize: False
      retry_attempt_limit: 1
      critics: ["Constraint", "Cost", "Goal", "GoalAngle", "Obstacles",
                "PathAlign", "PathAngle", "PathFollow", "PreferForward",
                "Twirling", "VelocityDeadband"]
      
      Constraint:
        cost_weight: 4.0
        cost_power: 1
      
      GoalAngle:
        cost_weight: 3.0
        cost_power: 1
        threshold_to_consider: 0.5
        symmetric_yaw_tolerance: false
      
      Goal:
        cost_weight: 5.0
        cost_power: 1
        threshold_to_consider: 1.4
      
      Obstacles:
        consider_footprint: false
        critical_weight: 20.0
        repulsion_weight: 1.5
        cost_power: 1
        collision_cost: 100000.0
        collision_margin_distance: 0.10
        near_goal_distance: 0.5
      
      Cost:
        consider_footprint: false
        cost_weight: 3.81
        cost_power: 1
        collision_cost: 1000000.0
        critical_cost: 300.0
        near_goal_distance: 0.5
      
      PathAlign:
        cost_weight: 10.0
        cost_power: 1
        threshold_to_consider: 0.5
        offset_from_furthest: 20
        trajectory_point_step: 4
        max_path_occupancy_ratio: 0.07
        use_path_orientations: false
      
      PathAngle:
        cost_weight: 2.2
        cost_power: 1
        threshold_to_consider: 0.5
        offset_from_furthest: 4
        max_angle_to_furthest: 0.785398
        mode: 0
      
      PathFollow:
        cost_weight: 5.0
        cost_power: 1
        offset_from_furthest: 6
        threshold_to_consider: 1.4
      
      PreferForward:
        cost_weight: 5.0
        cost_power: 1
        threshold_to_consider: 0.5
      
      Twirling:
        cost_weight: 10.0
        cost_power: 1
      
      VelocityDeadband:
        cost_weight: 35.0
        cost_power: 1
        deadband_velocities: [0.0, 0.0, 0.0]

local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 5.0
      publish_frequency: 2.0
      global_frame: odom
      robot_base_frame: base_footprint
      use_sim_time: True
      rolling_window: true
      width: 3
      height: 3
      resolution: 0.05
      robot_radius: 0.22
      plugins: ["voxel_layer", "inflation_layer"]
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55
      voxel_layer:
        plugin: "nav2_costmap_2d::VoxelLayer"
        enabled: True
        publish_voxel_map: True
        origin_z: 0.0
        z_resolution: 0.05
        z_voxels: 16
        mark_threshold: 0
        observation_sources: scan
        scan:
          topic: /scan
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
      always_send_full_costmap: True

global_costmap:
  global_costmap:
    ros__parameters:
      update_frequency: 1.0
      publish_frequency: 1.0
      global_frame: map
      robot_base_frame: base_footprint
      use_sim_time: True
      robot_radius: 0.22
      resolution: 0.05
      track_unknown_space: true
      plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        enabled: True
        observation_sources: scan
        scan:
          topic: /scan
          max_obstacle_height: 2.0
          clearing: True
          marking: True
          data_type: "LaserScan"
          raytrace_max_range: 3.0
          raytrace_min_range: 0.0
          obstacle_max_range: 2.5
          obstacle_min_range: 0.0
      static_layer:
        plugin: "nav2_costmap_2d::StaticLayer"
        map_subscribe_transient_local: True
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.55
      always_send_full_costmap: True

map_server:
  ros__parameters:
    use_sim_time: True
    # Overridden in launch file by "map" substitution arg
    yaml_filename: ""

map_saver:
  ros__parameters:
    use_sim_time: True
    save_map_timeout: 5.0
    free_thresh_default: 0.25
    occupied_thresh_default: 0.65
    map_subscribe_transient_local: True

planner_server:
  ros__parameters:
    expected_planner_frequency: 20.0
    use_sim_time: True
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_smac_planner/SmacPlannerHybrid"
      tolerance: 0.5                      # 容差（m）
      downsample_costmap: True            # 降采样
      downsampling_factor: 2              # 降采样因子
      allow_unknown: True                 # 允许未知区域
      max_iterations: 1000000             # 最大迭代次数
      max_on_approach_iterations: 1000     # 接近目标时最大迭代
      max_planning_time: 5.0              # 最大规划时间（s）
      motion_model_for_search: "DUBIN"    # 运动模型
      cost_penalty: 2.0                   # 代价惩罚
      change_penalty: 0.3                 # 换向惩罚
      non_straight_penalty: 1.25          # 非直线惩罚
      reverse_penalty: 2.0                # 后退惩罚
      analytic_expansion_ratio: 3.5       # 解析扩展比率
      analytic_expansion_max_length: 3.0   # 解析扩展最大长度
      minimum_turning_radius: 0.4         # 最小转弯半径（m）
      lookup_table_size: 20.0             # 查找表大小
      cache_obstacle_heuristic: True      # 缓存启发式

smoother_server:
  ros__parameters:
    use_sim_time: True
    smoother_plugins: ["simple_smoother"]
    simple_smoother:
      plugin: "nav2_smoother::SimpleSmoother"
      tolerance: 1e-10
      max_its: 1000
      do_refinement: True

behavior_server:
  ros__parameters:
    costmap_topic: local_costmap/costmap_raw
    footprint_topic: local_costmap/published_footprint
    cycle_frequency: 10.0
    behavior_plugins: ["spin", "backup", "drive_on_heading", "assisted_teleop"]
    spin:
      plugin: "nav2_behaviors/Spin"
    backup:
      plugin: "nav2_behaviors/BackUp"
    drive_on_heading:
      plugin: "nav2_behaviors/DriveOnHeading"
    assisted_teleop:
      plugin: "nav2_behaviors/AssistedTeleop"
    global_frame: odom
    robot_base_frame: base_footprint
    transform_tolerance: 0.1
    use_sim_time: True
    simulate_ahead_time: 2.0
    max_rotational_vel: 1.0
    min_rotational_vel: 0.4
    rotational_acc_lim: 3.2

robot_state_publisher:
  ros__parameters:
    use_sim_time: True

waypoint_follower:
  ros__parameters:
    use_sim_time: True
    loop_rate: 20
    stop_on_failure: false
    waypoint_task_executor_plugin: "wait_at_waypoint"
    wait_at_waypoint:
      plugin: "nav2_waypoint_follower::WaitAtWaypoint"
      enabled: True
      waypoint_pause_duration: 2000

velocity_smoother:
  ros__parameters:
    use_sim_time: True
    smoothing_frequency: 20.0
    scale_velocities: False
    feedback: "OPEN_LOOP"
    max_velocity: [0.5, 0.0, 1.5]
    min_velocity: [-0.5, 0.0, -1.5]
    max_accel: [2.5, 0.0, 3.2]
    max_decel: [-2.5, 0.0, -3.2]
    odom_topic: "odom"
    odom_duration: 0.1
    deadband_velocity: [0.0, 0.0, 0.0]
    velocity_timeout: 1.0
```

---

## 启动 Nav2

### 仿真环境启动（TurtleBot3）

```bash
# 设置环境变量
export TURTLEBOT3_MODEL=waffle
export GAZEBO_MODEL_PATH=$GAZEBO_MODEL_PATH:/opt/ros/<distro>/share/turtlebot3_gazebo/models

# 启动仿真 + Nav2
ros2 launch nav2_bringup tb3_simulation_launch.py \
  world:=/opt/ros/<distro>/share/turtlebot3_gazebo/worlds/turtlebot3_world.sdf \
  map:=/path/to/map.yaml \
  params_file:=/path/to/nav2_params.yaml
```

### 实际机器人启动

```bash
# 1. 启动机器人接口
ros2 launch my_robot_bringup robot.launch.py

# 2. 启动 Nav2
ros2 launch nav2_bringup bringup_launch.py \
  map:=/path/to/map.yaml \
  params_file:=/path/to/nav2_params.yaml \
  use_sim_time:=False
```

### 启动参数说明

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `map` | 地图 YAML 文件路径 | - |
| `params_file` | Nav2 参数文件路径 | - |
| `use_sim_time` | 使用仿真时间 | True |
| `use_composition` | 使用组合式启动 | True |
| `autostart` | 自动启动所有节点 | True |
| `use_respawn` | 节点崩溃后自动重启 | False |

---

## 验证导航系统

### 检查节点状态

```bash
# 列出所有 Nav2 节点
ros2 node list

# 检查节点状态
ros2 lifecycle /bt_navigator get_state
ros2 lifecycle /controller_server get_state
ros2 lifecycle /planner_server get_state
```

### 检查话题

```bash
# 列出所有话题
ros2 topic list

# 检查 cmd_vel 输出
ros2 topic echo /cmd_vel

# 检查代价地图
ros2 topic echo /global_costmap/costmap --once
```

### RViz 可视化

在 RViz 中添加以下显示：

| 显示类型 | 话题 | 说明 |
|---------|------|------|
| Map | `/map` | 静态地图 |
| Map | `/global_costmap/costmap` | 全局代价地图 |
| Map | `/local_costmap/costmap` | 局部代价地图 |
| LaserScan` | `/scan` | 激光扫描 |
| Path | `/plan` | 全局路径 |
| Path | `/local_plan` | 局部路径 |
| Pose | `/goal_pose` | 目标位姿 |
| PoseWithCovariance` | `/amcl_pose` | 估计位姿 |
| RobotModel | - | 机器人模型 |

### 设置初始位姿

1. 在 RViz 中点击 "2D Pose Estimate" 按钮
2. 在地图上点击并拖动设置初始位姿
3. 粒子云会收敛到该位置

### 发送导航目标

1. 在 RViz 中点击 "Nav2 Goal" 按钮
2. 在地图上点击并拖动设置目标位姿
3. 机器人开始规划并导航