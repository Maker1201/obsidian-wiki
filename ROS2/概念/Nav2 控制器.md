---
type: concept
area: ros2
tags:
  - nav2
  - controller
  - local-planner
  - dwb
  - mppi
  - pure-pursuit
  - trajectory
sources:
  - https://docs.nav2.org/
  - https://github.com/ros-planning/navigation2/tree/main/nav2_mppi_controller
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/SSWzdB9aDobQ5ZxUOEUcA2winad
---

# Nav2 控制器

Nav2 的控制器（Controller）负责**局部轨迹跟踪与避障**，接收全局规划器输出的路径，结合实时传感器数据生成速度指令（`cmd_vel`）。

## 控制器架构

### Controller Server

控制器封装在 **Controller Server** 中，通过 `FollowPath` Action 对外服务：

```
全局路径 → FollowPath Action → Controller Server → 加载插件 → 生成 cmd_vel
                                    ↑
                              [传感器数据 / Costmap]
```

### 插件接口

所有控制器继承自 `nav2_core::Controller` 接口：

```cpp
class Controller {
public:
  virtual void configure(...);
  virtual void setPlan(const nav_msgs::msg::Path& path) = 0;
  virtual geometry_msgs::msg::TwistStamped computeVelocityCommands(
    const geometry_msgs::msg::PoseStamped& pose,
    const geometry_msgs::msg::Twist& velocity) = 0;
  virtual void setSpeedLimit(const double& speed_limit) = 0;
};
```

## 可用控制器插件

### 控制器对比总览

| 控制器 | 算法 | 适用机器人 | 特点 |
|--------|------|-----------|------|
| **DWB** | Dynamic Window Approach | 差速/全向 | 多评价函数，高度可配置 |
| **MPPI** | Model Predictive Path Integral | 差速/全向/阿克曼 | 预测控制，高性能 |
| **Regulated Pure Pursuit** | 调节纯追踪 | 差速/全向 | 简单稳定，开箱即用 |
| **Graceful Controller** | 优雅运动控制 | 差速/全向 | 平滑运动，迭代目标选择 |
| **Rotation Shim** | 旋转垫片 | 差速 | 先旋转对准再主控制 |

---

## DWB Controller（Dynamic Window Approach）

### 算法原理

DWA 是一种**局部轨迹规划算法**：

1. **轨迹生成**：在速度空间（v, ω）中采样多组速度
2. **前向模拟**：对每组速度模拟短时间内的轨迹
3. **评价打分**：使用多个 Critic 评价每条轨迹
4. **选择最优**：选择总分最高的轨迹对应的速度

### 轨迹生成器

| 生成器 | 说明 |
|--------|------|
| **StandardTrajectoryGenerator** | 类似 ROS 1 base_local_planner 的轨迹展开 |
| **LimitedAccelGenerator** | 类似 ROS 1 DWA，考虑加速度限制 |

### Critic（评价函数）

DWB 的核心设计是**可插拔的评价函数**，多个 Critic 分数叠加：

| Critic | 功能 | 说明 |
|--------|------|------|
| **BaseObstacle** | 障碍物代价评估 | 需要膨胀层 |
| **ObstacleFootprint** | 足迹碰撞检查 | 检查机器人足迹是否接触障碍物 |
| **GoalAlign** | 目标对齐 | 评估轨迹终点与目标位姿的对齐程度 |
| **GoalDist** | 目标距离 | 评估轨迹终点与目标的距离 |
| **PathAlign** | 路径对齐 | 评估轨迹与全局路径的对齐程度 |
| **PathDist** | 路径距离 | 评估轨迹终点与全局路径的距离 |
| **PreferForward** | 前进偏好 | 偏好前进方向轨迹 |
| **RotateToGoal** | 目标旋转 | 仅在接近目标时允许旋转对准 |
| **Oscillation** | 振荡抑制 | 防止前后振荡运动 |
| **Twirling** | 旋转抑制 | 防止全向机器人原地旋转 |

### 配置示例

```yaml
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      debug_trajectory_details: True
      min_vel_x: 0.0
      min_vel_y: 0.0
      max_vel_x: 0.26
      max_vel_y: 0.0
      max_vel_theta: 1.0
      min_speed_xy: 0.0
      max_speed_xy: 0.26
      min_speed_theta: 0.0
      accel_x: 2.5
      accel_y: 0.0
      accel_theta: 3.2
      decel_x: -2.5
      decel_y: 0.0
      decel_theta: -3.2
      vx_samples: 20
      vy_samples: 5
      vtheta_samples: 20
      sim_time: 1.7
      linear_granularity: 0.05
      angular_granularity: 0.025
      transform_tolerance: 0.1
      xy_goal_tolerance: 0.25
      trans_stopped_velocity: 0.25
      short_circuit_trajectory_evaluation: True
      stateful: True
      critics: ["RotateToGoal", "Oscillation", "BaseObstacle", "GoalAlign",
                "PathAlign", "PathDist", "GoalDist"]
```

---

## MPPI Controller（Model Predictive Path Integral）

### 算法原理

MPPI 是一种**基于采样的模型预测控制（MPC）**算法：

1. **轨迹采样**：从高斯分布采样多组扰动控制序列
2. **前向模拟**：使用运动模型模拟每条轨迹
3. **代价评估**：通过 Critic 函数评估每条轨迹
4. **软最大化加权**：使用 softmax 函数加权平均得到最优控制
5. **迭代优化**：多次迭代收敛到最优解

### 核心优势

- **预测能力**：考虑未来一段时间的运动
- **自适应避障**：动态调整以避开移动障碍物
- **高性能**：CPU 优化（AVX2 向量化），50+ Hz 运行
- **多模型支持**：差速、全向、阿克曼

### 运动模型

| 模型 | 说明 | 适用 |
|------|------|------|
| `mppi::DiffDriveMotionModel` | 差速驱动 | TurtleBot3 等 |
| `mppi::OmniMotionModel` | 全向移动 | Mecanum 轮 |
| `mppi::AckermannMotionModel` | 阿克曼转向 | 车式机器人 |

### 配置示例

```yaml
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "nav2_mppi_controller/MppiController"
      motion_model: "diff_drive"        # diff_drive / omni / ackermann
      iteration_count: 1                # 迭代次数（推荐 1 + 大 batch）
      batch_size: 1000                  # 采样轨迹数量
      time_steps: 56                    # 每条轨迹点数
      model_dt: 0.05                    # 时间步长（s）
      vx_std: 0.2                       # VX 采样标准差
      vy_std: 0.2                       # VY 采样标准差
      wz_std: 0.4                       # WZ 采样标准差
      vx_max: 0.5                       # 最大 VX
      vx_min: -0.35                     # 最小 VX
      vy_max: 0.5                       # 最大 VY（全向）
      wz_max: 1.9                       # 最大 WZ
      temperature: 0.3                  # 轨迹选择度
      gamma: 0.015                      # 平滑度/能量权衡
      visualize: False                  # 可视化（消耗 CPU）
      retry_attempt_limit: 1            # 失败重试次数
      critics: ["Constraint", "Cost", "Goal", "GoalAngle", "Obstacles",
                "PathAlign", "PathAngle", "PathFollow", "PreferForward",
                "Twirling", "VelocityDeadband"]
```

### Critic 配置

```yaml
FollowPath:
  # ... 基础参数 ...
  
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
    mode: 0                          # 0: 前进偏好, 1: 无方向偏好, 2: 考虑可行方向
  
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
```

### 调优指南

| 问题 | 调优方法 |
|------|---------|
| 路径跟踪不精确 | 增大 `PathAlign` 和 `PathFollow` 的 `cost_weight` |
| 避障过于保守 | 降低 `Obstacles` 的 `repulsion_weight` |
| 速度波动大 | 降低 `wz_std`，增大 `gamma` |
| 无法达到最大速度 | 增大 `vx_std` 和 `wz_std` |
| 计算超时 | 减小 `batch_size` 或 `time_steps` |

### 预测视野与 Costmap 尺寸

```
预测视野 = time_steps × model_dt × vx_max
示例：56 × 0.05 × 0.5 = 1.4 m
```

> **重要**：预测视野不应超过 costmap 半径，否则无法有效避障。

---

## Regulated Pure Pursuit Controller

### 算法原理

基于**纯追踪（Pure Pursuit）**算法的改进版本：

1. 在路径上选择**前视距离（lookahead）**处的目标点
2. 计算到达该点所需的线速度和角速度
3. 重复直到到达终点

### 增强特性

| 特性 | 说明 |
|------|------|
| **碰撞检测** | 前向投影速度命令检查碰撞 |
| **速度缩放前视** | 根据速度动态调整前视距离 |
| **接近减速** | 接近目标时自动减速 |
| **曲率调节** | 根据路径曲率调节速度 |
| **代价调节** | 根据障碍物距离调节速度 |

### 配置示例

```yaml
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "nav2_regulated_pure_pursuit_controller/RegulatedPurePursuitController"
      max_linear_vel: 0.5
      min_linear_vel: 0.1
      max_angular_vel: 1.0
      min_angular_vel: -1.0
      max_linear_accel: 2.5
      max_linear_decel: -2.5
      max_angular_accel: 3.2
      max_angular_decel: -3.2
      lookahead_dist: 0.6
      min_lookahead_dist: 0.3
      max_lookahead_dist: 0.9
      lookahead_time: 1.5
      use_velocity_scaled_lookahead_dist: True
      use_collision_detection: True
      max_allowed_time_to_collision_up_to_carrot: 1.0
      use_regulated_linear_velocity_scaling: True
      use_cost_regulated_linear_velocity_scaling: True
      cost_scaling_dist: 0.3
      cost_scaling_gain: 1.0
      inflation_cost_scaling_factor: 3.0
      regulated_linear_scaling_min_radius: 0.9
      regulated_linear_scaling_min_speed: 0.25
      use_rotate_to_heading: True
      rotate_to_heading_angular_vel: 1.8
      rotate_to_heading_min_angle: 0.785
      min_approach_linear_velocity: 0.05
      approach_velocity_scaling_dist: 1.0
      min_distance_to_obstacle: 0.1
      use_dynamic_window: False
      allow_obstacle_checking_beyond_goal: True
```

### 调优指南

| 模式 | 配置方法 |
|------|---------|
| **自适应纯追踪** | 仅启用 `use_velocity_scaled_lookahead_dist`，调节 `lookahead_time`、`min/max_lookahead_dist` |
| **基础纯追踪** | 所有布尔值设为 False，仅调节 `lookahead_dist` |
| **狭窄空间** | 启用 `use_collision_detection` + `use_cost_regulated_linear_velocity_scaling` |
| **高速运行** | 增大 `max_lookahead_dist`，减小 `cost_scaling_gain` |

---

## Graceful Controller

### 算法原理

Graceful Controller 通过以下方式实现平滑运动：

1. **迭代目标选择**：在路径上迭代搜索最优目标点
2. **曲线拟合**：使用曲线连接机器人与目标点
3. **碰撞检查**：检查拟合曲线是否与障碍物碰撞
4. **速度调节**：根据曲率和障碍物距离调节速度

### 配置示例

```yaml
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "nav2_graceful_controller/GracefulController"
      min_linear_velocity: 0.1
      max_linear_velocity: 1.0
      min_angular_velocity: 0.5
      max_angular_velocity: 1.5
      initial_rotation: True
      initial_rotation_min_angle: 0.785
      max_rotation_y: 0.5
      linear_velocity_target: 0.5
      backup_distance: 0.5
      backup_velocity: -0.2
      curve_type: 1                    # 0: 直线, 1: 贝塞尔曲线
      debug: False
```

---

## Rotation Shim Controller

### 算法原理

Rotation Shim Controller 是一个**预控制器**：

1. 当机器人朝向与路径方向偏差过大时
2. 先控制机器人**原地旋转**对准路径方向
3. 对准后将控制权交给主控制器（如 DWB、MPPI）

### 适用场景

- 机器人启动时朝向与路径方向不同
- 需要重新定位后的导航任务

### 配置示例

```yaml
controller_server:
  ros__parameters:
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "nav2_rotation_shim_controller/RotationShimController"
      primary_controller: "dwb_core::DWBLocalPlanner"
      angular_dist_threshold: 0.785   # 角度阈值（rad）
      forward_sampling_distance: 0.5
      rotate_to_heading_angular_vel: 1.8
      max_angular_accel: 3.2
      simulate_ahead_time: 1.0
```

---

## 控制器选择指南

### 按机器人类型

| 机器人类型 | 推荐控制器 | 原因 |
|-----------|-----------|------|
| 差速驱动（TurtleBot3） | MPPI 或 Regulated Pure Pursuit | 开箱即用，性能优秀 |
| 全向移动（Mecanum） | MPPI（Omni 模型） | 全向运动支持 |
| 阿克曼转向 | MPPI（Ackermann 模型） | 运动学约束 |
| 腿式机器人 | MPPI | 平滑运动 |
| 高速场景 | MPPI | 预测能力 |

### 按场景

| 场景 | 推荐控制器 |
|------|-----------|
| 狭窄走廊 | DWB 或 MPPI |
| 动态环境 | MPPI（预测避障） |
| 室外开阔 | Regulated Pure Pursuit |
| 高精度跟踪 | DWB（精细调节 Critic） |
| 快速部署 | Regulated Pure Pursuit（默认） |

---

## 完整配置示例

```yaml
controller_server:
  ros__parameters:
    controller_frequency: 20.0           # 控制频率 (Hz)
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.001
    min_theta_velocity_threshold: 0.001
    failure_tolerance: 0.3
    progress_checker_plugin: "progress_checker"
    goal_checker_plugins: ["general_goal_checker"]
    controller_plugins: ["FollowPath"]
    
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
    
    # Controller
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
```

---

## 相关概念

- [[Nav2 导航栈架构]] - 控制器在整体架构中的位置
- [[Nav2 路径规划器]] - 生成控制器跟踪的全局路径
- [[Nav2 Costmap 代价地图]] - 控制器的障碍物输入数据
- [[AMCL 自适应蒙特卡洛定位]] - 提供控制器所需的位姿估计