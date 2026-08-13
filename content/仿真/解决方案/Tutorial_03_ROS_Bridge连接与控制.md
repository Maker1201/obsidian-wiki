---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/UnUAdIbDTozt8vxUfQ7cNO0Nnuh
---
# 教程三：导入机器人模型后通过 ROS Bridge 联通 ROS 2 Jazzy 并实现控制

> 本教程承接[教程二：往 Isaac Sim / Isaac Lab 导入 USD 场景模型与机器人模型](./Tutorial_02_导入USD场景与机器人模型.md)，介绍导入机器人模型后，如何通过 Isaac Sim 官方 ROS 2 Bridge 联通 ROS 2 Jazzy 系统，并实现对机器人的实际控制。

---

## 目录

1. [整体数据流](#1-整体数据流)
2. [理解官方 ROS 2 Bridge 的工作机制](#2-理解官方-ros-2-bridge-的工作机制)
3. [Isaac 端：构建 Fabric OmniGraph](#3-isaac-端构建-fabric-omnigraph)
4. [Isaac 端：状态注入（写 Fabric 属性）](#4-isaac-端状态注入写-fabric-属性)
5. [Jazzy 端：rclcpp 适配节点](#5-jazzy-端-rclcpp-适配节点)
6. [Jazzy 端：底盘运动学控制节点](#6-jazzy-端底盘运动学控制节点)
7. [Jazzy 端：启动 TF 和系统](#7-jazzy-端启动-tf-和系统)
8. [完整启动流程](#8-完整启动流程)
9. [验证与测试](#9-验证与测试)
10. [安全机制](#10-安全机制)
11. [排错指南](#11-排错指南)

---

## 1. 整体数据流

```
┌─── Isaac Sim 5.1 / IsaacLab（Python 3.11）──────────────────────────────┐
│                                                                          │
│  isaac_sim_core.py                                                       │
│    ├── open_world_stage()          → 打开 world.usd                      │
│    ├── create_robot()              → 创建 Articulation                   │
│    ├── build_r1_pro_ros2_graph()   → 构建 Fabric OmniGraph               │
│    └── 主循环:                                                           │
│          sim.step()                                                       │
│          robot.update(dt)                                                 │
│          write_r1_pro_state(robot)  → 写 Fabric 属性（非 ROS 直接发布）  │
│                                                                          │
│  /R1ProRos2Graph (Fabric OmniGraph, update_usd=False)                    │
│    ├── OnPlaybackTick → PublishClock       → /clock                      │
│    ├── OnPlaybackTick → PublishJointState   → /joint_states              │
│    ├── OnPlaybackTick → PublishOdometry     → /odom                      │
│    ├── SubscribeJointState → ArticulationController  ← /r1_pro/joint_command │
│    ├── SubscribeSteeringJointState → SteeringController ← /r1_pro/steering_joint_command │
│    └── SubscribeWheelJointState → WheelController ← /r1_pro/wheel_joint_command │
│                                                                          │
│  ※ Isaac Python 不导入 rclpy，不直接做 ROS 序列化/DDS                     │
│  ※ 官方 C++ Bridge 节点负责 ROS 消息序列化和 DDS 收发                     │
└───────────────────────────── DDS (ROS_DOMAIN_ID=6) ─────────────────────┘

                              DDS 通信

┌──────────────────────────────────────────────────────────────────────────┐
│  ROS 2 Jazzy（Python 3.12 / C++）                                        │
│                                                                          │
│  isaac_bridge_adapter (C++)                                              │
│    ├── 订阅 /r1_pro/control/cmd_vel       → 转发 → /cmd_vel              │
│    ├── 订阅 /r1_pro/control/joint_command → 转发 → /r1_pro/joint_command │
│    ├── 订阅 /r1_pro/control/steering_joint_command → 转发 → /r1_pro/steering_joint_command │
│    ├── 订阅 /r1_pro/control/wheel_joint_command    → 转发 → /r1_pro/wheel_joint_command    │
│    ├── 订阅 /clock, /joint_states, /odom, /scan     ← 健康监控           │
│    └── 发布 /r1_pro/bridge/health (JSON)                                 │
│                                                                          │
│  r1_pro_control_node (C++)  ← 订阅 /cmd_vel, /joint_states               │
│    ├── 三舵轮运动学解算                                                   │
│    ├── 发布 /r1_pro/control/steering_joint_command (位置)                │
│    ├── 发布 /r1_pro/control/wheel_joint_command (速度)                   │
│    └── 发布 /r1_pro/control/joint_command (躯干+手臂姿态)                │
│                                                                          │
│  robot_state_publisher  ← 订阅 /joint_states → 发布 TF                   │
│  odom_tf_broadcaster    ← 订阅 /odom → 发布 odom→base_link TF            │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 理解官方 ROS 2 Bridge 的工作机制

### 2.1 为什么需要官方 Bridge？

Isaac Sim 5.1 内置了 NVIDIA 官方的 `isaacsim.ros2.bridge` 扩展，它提供了一系列 C++ OmniGraph 节点，能够：

1. **直接与 DDS 通信**：发布/订阅 ROS 2 topic
2. **自动序列化**：将数据转为 ROS 消息
3. **时间同步**：读取仿真时间作为消息时间戳

### 2.2 核心设计约束

| 约束 | 说明 |
| --- | --- |
| Isaac Python 不导入 rclpy | 避免 Python 3.11/3.12 ABI 冲突 |
| Isaac Python 只写 Fabric 属性 | 通过 `og.DataView.set(..., update_usd=False)` 写入 |
| ROS 序列化由 C++ 节点完成 | 官方 Bridge 节点负责实际的 DDS 收发 |
| 同一 topic 只有一个权威发布者 | 防止数据竞争 |

### 2.3 启用 Bridge 扩展

```python
from isaacsim.core.utils.extensions import enable_extension
enable_extension("isaacsim.ros2.bridge")
```

---

## 3. Isaac 端：构建 Fabric OmniGraph

### 3.1 图的创建

在 `isaac_graph.py` 中，`build_r1_pro_ros2_graph()` 函数创建 `/R1ProRos2Graph`：

```python
import omni.graph.core as og

GRAPH_PATH = "/R1ProRos2Graph"

controller = og.Controller(
    graph_id={"graph_path": GRAPH_PATH, "evaluator_name": "execution"},
    update_usd=False,  # 不覆盖 world.usd
)
```

**关键参数 `update_usd=False`**：图不会修改 USD 场景，只在内存中运行。

### 3.2 创建的节点

```python
keys.CREATE_NODES: [
    ("OnPlaybackTick", "omni.graph.action.OnPlaybackTick"),
    ("ReadSimTime", "isaacsim.core.nodes.IsaacReadSimulationTime"),
    ("PublishClock", "isaacsim.ros2.bridge.ROS2PublishClock"),
    ("SubscribeJointState", "isaacsim.ros2.bridge.ROS2SubscribeJointState"),
    ("ArticulationController", "isaacsim.core.nodes.IsaacArticulationController"),
    ("SubscribeSteeringJointState", "isaacsim.ros2.bridge.ROS2SubscribeJointState"),
    ("SteeringController", "isaacsim.core.nodes.IsaacArticulationController"),
    ("SubscribeWheelJointState", "isaacsim.ros2.bridge.ROS2SubscribeJointState"),
    ("WheelController", "isaacsim.core.nodes.IsaacArticulationController"),
    ("PublishJointState", "isaacsim.ros2.bridge.ROS2Publisher"),
    ("PublishOdometry", "isaacsim.ros2.bridge.ROS2PublishOdometry"),
]
```

### 3.3 节点属性设置

```python
keys.SET_VALUES: [
    ("PublishClock.inputs:topicName", "/clock"),
    ("SubscribeJointState.inputs:topicName", "/r1_pro/joint_command"),
    ("ArticulationController.inputs:robotPath", robot_prim_path),
    ("SubscribeSteeringJointState.inputs:topicName", "/r1_pro/steering_joint_command"),
    ("SteeringController.inputs:robotPath", robot_prim_path),
    ("SubscribeWheelJointState.inputs:topicName", "/r1_pro/wheel_joint_command"),
    ("WheelController.inputs:robotPath", robot_prim_path),
    ("PublishJointState.inputs:topicName", "/joint_states"),
    ("PublishOdometry.inputs:topicName", "/odom"),
    ("PublishOdometry.inputs:odomFrameId", "odom"),
    ("PublishOdometry.inputs:chassisFrameId", "base_link"),
    ("PublishOdometry.inputs:publishRawVelocities", False),
]
```

### 3.4 节点连接（ wiring ）

```python
keys.CONNECT: [
    # 时钟链路
    ("OnPlaybackTick.outputs:tick", "PublishClock.inputs:execIn"),
    ("ReadSimTime.outputs:simulationTime", "PublishClock.inputs:timeStamp"),

    # 关节命令链路
    ("OnPlaybackTick.outputs:tick", "SubscribeJointState.inputs:execIn"),
    ("SubscribeJointState.outputs:execOut", "ArticulationController.inputs:execIn"),
    ("SubscribeJointState.outputs:jointNames", "ArticulationController.inputs:jointNames"),
    ("SubscribeJointState.outputs:positionCommand", "ArticulationController.inputs:positionCommand"),
    ("SubscribeJointState.outputs:velocityCommand", "ArticulationController.inputs:velocityCommand"),
    ("SubscribeJointState.outputs:effortCommand", "ArticulationController.inputs:effortCommand"),

    # 舵向命令链路
    ("OnPlaybackTick.outputs:tick", "SubscribeSteeringJointState.inputs:execIn"),
    ("SubscribeSteeringJointState.outputs:execOut", "SteeringController.inputs:execIn"),
    ("SubscribeSteeringJointState.outputs:jointNames", "SteeringController.inputs:jointNames"),
    ("SubscribeSteeringJointState.outputs:positionCommand", "SteeringController.inputs:positionCommand"),

    # 轮速命令链路
    ("OnPlaybackTick.outputs:tick", "SubscribeWheelJointState.inputs:execIn"),
    ("SubscribeWheelJointState.outputs:execOut", "WheelController.inputs:execIn"),
    ("SubscribeWheelJointState.outputs:jointNames", "WheelController.inputs:jointNames"),
    ("SubscribeWheelJointState.outputs:velocityCommand", "WheelController.inputs:velocityCommand"),

    # 状态发布链路
    ("OnPlaybackTick.outputs:tick", "PublishJointState.inputs:execIn"),
    ("OnPlaybackTick.outputs:tick", "PublishOdometry.inputs:execIn"),
    ("ReadSimTime.outputs:simulationTime", "PublishOdometry.inputs:timeStamp"),
]
```

### 3.5 通用 JointState 发布器的特殊配置

由于 Isaac Sim 5.1 的 Fabric 动态图不能设置 `targetPrim` 这类 USD relationship，需要使用 generic `ROS2Publisher` 并手动配置消息类型：

```python
publisher = og.Controller.node(f"{GRAPH_PATH}/PublishJointState")
og.Controller.attribute("inputs:messagePackage", publisher).set("sensor_msgs")
og.Controller.attribute("inputs:messageSubfolder", publisher).set("msg")
og.Controller.attribute("inputs:messageName", publisher).set("JointState")

# 验证必要字段存在
required_fields = (
    "inputs:header:stamp:sec",
    "inputs:header:stamp:nanosec",
    "inputs:header:frame_id",
    "inputs:name",
    "inputs:position",
    "inputs:velocity",
    "inputs:effort",
)
```

---

## 4. Isaac 端：状态注入（写 Fabric 属性）

### 4.1 每帧写入流程

在主循环中，每帧调用 `write_r1_pro_state(robot)` 将 IsaacLab 仿真张量写入 Fabric 属性：

```python
def write_r1_pro_state(robot) -> None:
    """Feed IsaacLab state into official C++ JointState and Odometry publishers."""
    import omni.graph.core as og

    # 1. 获取 JointState 发布节点
    joint_node = og.Controller.node(f"{GRAPH_PATH}/PublishJointState")

    # 2. 从 ReadSimTime 获取仿真时间
    simulation_time = float(og.DataView.get(
        og.Controller.attribute(f"{GRAPH_PATH}/ReadSimTime.outputs:simulationTime")
    ))
    stamp_sec = int(simulation_time)
    stamp_nanosec = int((simulation_time - stamp_sec) * 1_000_000_000)

    # 3. 写入 JointState 消息字段
    og.DataView.set(og.Controller.attribute("inputs:header:stamp:sec", joint_node), stamp_sec, update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:header:stamp:nanosec", joint_node), stamp_nanosec, update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:header:frame_id", joint_node), "base_link", update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:name", joint_node), list(robot.joint_names), update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:position", joint_node),
                     robot.data.joint_pos[0].detach().cpu().tolist(), update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:velocity", joint_node),
                     robot.data.joint_vel[0].detach().cpu().tolist(), update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:effort", joint_node),
                     robot.data.applied_torque[0].detach().cpu().tolist(), update_usd=False)

    # 4. 写入 Odometry 消息字段
    position = robot.data.root_pos_w[0].detach().cpu().tolist()
    orientation = robot.data.root_quat_w[0].detach().cpu().tolist()
    linear_velocity = robot.data.root_lin_vel_w[0].detach().cpu().tolist()
    angular_velocity = robot.data.root_ang_vel_w[0].detach().cpu().tolist()
    odom_node = og.Controller.node(f"{GRAPH_PATH}/PublishOdometry")
    og.DataView.set(og.Controller.attribute("inputs:position", odom_node), tuple(position), update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:orientation", odom_node), tuple(orientation), update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:linearVelocity", odom_node), tuple(linear_velocity), update_usd=False)
    og.DataView.set(og.Controller.attribute("inputs:angularVelocity", odom_node), tuple(angular_velocity), update_usd=False)
```

### 4.2 关键要点

| 要点 | 说明 |
| --- | --- |
| `update_usd=False` | 不修改 USD 场景，只在内存中运行 |
| `.detach().cpu().tolist()` | 将 GPU tensor 转为 CPU Python list |
| 时间戳来自 `ReadSimTime` | 使用仿真时间，不是 wall clock |
| `frame_id = "base_link"` | 关节状态的参考坐标系 |

### 4.3 主循环

```python
while simulation_app.is_running():
    sim.step()                     # 推进物理仿真
    robot.update(dt)               # 更新 Articulation 缓冲区
    write_r1_pro_state(robot)      # 写入 Fabric 属性 → C++ 节点自动发布
    if camera is not None:
        camera.update(dt)          # 更新相机
    if lidar is not None:
        lidar.update(dt)           # 更新 LiDAR
```

---

## 5. Jazzy 端：rclcpp 适配节点

### 5.1 isaac_bridge_adapter 节点

这是 Jazzy 端的 C++ 节点，负责**双向转发**和**健康监控**。

#### 发布的话题（Jazzy → Isaac）

| Topic | 类型 | 来源 | 说明 |
| --- | --- | --- | --- |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | `/r1_pro/control/cmd_vel` | 底盘速度命令转发 |
| `/r1_pro/joint_command` | `sensor_msgs/msg/JointState` | `/r1_pro/control/joint_command` | 关节命令转发 |
| `/r1_pro/steering_joint_command` | `sensor_msgs/msg/JointState` | `/r1_pro/control/steering_joint_command` | 舵向命令转发 |
| `/r1_pro/wheel_joint_command` | `sensor_msgs/msg/JointState` | `/r1_pro/control/wheel_joint_command` | 轮速命令转发 |
| `/r1_pro/posture/command` | `std_msgs/msg/String` | `/r1_pro/control/posture/command` | 姿态命令转发 |
| `/r1_pro/joint_trajectory` | `trajectory_msgs/msg/JointTrajectory` | `/r1_pro/control/joint_trajectory` | 轨迹命令转发 |
| `/r1_pro/bridge/health` | `std_msgs/msg/String` | 自身生成 | 健康状态 JSON |

#### 订阅的话题（Isaac → Jazzy）

| Topic | 类型 | QoS | 说明 |
| --- | --- | --- | --- |
| `/r1_pro/control/cmd_vel` | `Twist` | 10 | 导航输入 |
| `/r1_pro/control/joint_command` | `JointState` | 10 | 基础关节命令 |
| `/r1_pro/control/steering_joint_command` | `JointState` | 10 | 舵向命令 |
| `/r1_pro/control/wheel_joint_command` | `JointState` | 10 | 轮速命令 |
| `/r1_pro/control/posture/command` | `String` | 10 | 姿态请求 |
| `/r1_pro/control/joint_trajectory` | `JointTrajectory` | 10 | 轨迹命令 |
| `/joint_states` | `JointState` | SensorDataQoS | 健康监控 |
| `/clock` | `Clock` | best_effort | 健康监控 |
| `/odom` | `Odometry` | SensorDataQoS | 健康监控 |
| `/scan` | `LaserScan` | SensorDataQoS | 健康监控 |

### 5.2 看门狗（Watchdog）机制

```cpp
void watchdog()
{
    if (!command_active_ || fresh(last_command_time_, command_timeout_)) {
        return;
    }
    // 超时 → 发布零速度（安全停车）
    cmd_vel_pub_->publish(geometry_msgs::msg::Twist{});
    command_active_ = false;
    RCLCPP_WARN(get_logger(), "Control command timed out; published zero Twist");
}
```

- 定时器周期：**50ms**
- 超时阈值：**0.5s**（`command_timeout` 参数）
- 动作：发布零 Twist，使机器人停止

### 5.3 健康状态发布

```cpp
void publish_health()
{
    // 每 1s 发布一次 JSON 格式健康状态
    message.data = "{\"clock\":true/false,\"joint_states\":true/false,...}"
}
```

健康状态判断标准：消息在 **2s** 内收到即为"新鲜"。

### 5.4 参数配置

`bridge_topics.yaml`：

```yaml
isaac_bridge_adapter:
  ros__parameters:
    command_timeout: 0.5
    use_sim_time: true
```

---

## 6. Jazzy 端：底盘运动学控制节点

### 6.1 r1_pro_control_node 概述

这是三舵轮底盘的 C++ 控制节点，运行频率 **50Hz**（20ms 周期）。

#### 订阅的话题

| Topic | 类型 | 说明 |
| --- | --- | --- |
| `/r1_pro/navigation/cmd_vel` | `Twist` | 导航速度命令（会被 remapping 到 `/cmd_vel`） |
| `/joint_states` | `JointState` | 关节状态反馈（用于舵向闭环） |
| `/r1_pro/posture/request` | `String` | 姿态请求（"navigation" 或 "manipulation"） |
| `/r1_pro/manipulation/joint_command` | `JointState` | 操作模式关节命令 |
| `/r1_pro/manipulation/joint_trajectory` | `JointTrajectory` | 操作模式轨迹命令 |

#### 发布的话题

| Topic | 类型 | 说明 |
| --- | --- | --- |
| `/r1_pro/control/joint_command` | `JointState` | 躯干+手臂姿态命令 |
| `/r1_pro/control/steering_joint_command` | `JointState` | 舵向位置命令 |
| `/r1_pro/control/wheel_joint_command` | `JointState` | 轮速命令 |
| `/r1_pro/control/posture/command` | `String` | 姿态命令 |
| `/r1_pro/control/status` | `String` | 状态 JSON |

### 6.2 控制算法核心（control_step）

```cpp
void control_step()
{
    // 1. 计算 dt（来自 steady_clock，限制在 0.001-0.1s）
    const double dt = std::clamp(
        std::chrono::duration<double>(steady_now - last_control_step_).count(),
        0.001, 0.1);

    // 2. 超时或不在导航模式 → 清零速度请求
    if ((now() - last_command_time_).seconds() > command_timeout_ || mode_ != "navigation") {
        requested_x_ = requested_y_ = requested_yaw_ = 0.0;
    }

    // 3. 加速度限制（平滑速度）
    applied_x_ += delta_x * maximum_linear_delta / delta_norm;
    applied_y_ += delta_y * maximum_linear_delta / delta_norm;
    applied_yaw_ = move_toward(applied_yaw_, requested_yaw_, max_angular_acceleration_ * dt);

    // 4. 读取当前舵向角度，取反得到数学角度
    const auto current_angles = steering_angles();
    std::transform(current_angles.begin(), current_angles.end(),
                   mathematical_angles.begin(),
                   [](double physical_angle) {return -physical_angle;});

    // 5. 三舵轮运动学解算
    auto commands = compute_modules(applied_x_, applied_y_, applied_yaw_,
                                     mathematical_angles, wheel_radius_);

    // 6. 符号修正（舵向反向 + 限幅 ±π/2）
    for (auto & command : commands) {
        command.steering = -command.steering;
        if (command.steering <= -kPi / 2.0) {
            command.steering += kPi;
            command.wheel_velocity = -command.wheel_velocity;
        }
    }

    // 7. 舵向对齐闭锁：未对齐时轮子不转
    // 对齐后余弦补偿

    // 8. 发布舵向位置命令和轮速命令（独立路径）
}
```

### 6.3 三舵轮运动学

#### 模块位置（base_link 坐标系，单位：米）

```cpp
constexpr std::array<std::array<double, 2>, 3> kWheelModulePositions{{
    {{0.21516, 0.28001}},   // 前左模块
    {{0.21516, -0.27999}},  // 前右模块
    {{-0.28085, 0.0}}       // 后模块
}};
```

#### 运动学解算

对于每个模块：
```
module_vx = vx - wz * module_y
module_vy = vy + wz * module_x
linear_speed = hypot(module_vx, module_vy)
target_angle = atan2(module_vy, module_vx)
wheel_velocity = linear_speed / wheel_radius
```

#### 最近解选择（nearest_solution）

选择需要 ≤90° 转动的等效舵向目标，必要时反转轮子方向：

```cpp
inline ModuleCommand nearest_solution(double angle, double speed, double current_angle)
{
    double target = wrap_to_pi(angle);
    const double delta = wrap_to_pi(target - current_angle);
    if (delta > kPi / 2.0) {
        target = wrap_to_pi(target - kPi);
        speed = -speed;
    } else if (delta < -kPi / 2.0) {
        target = wrap_to_pi(target + kPi);
        speed = -speed;
    }
    // 限幅 ±π/2
    if (target > kPi / 2.0) { target -= kPi; speed = -speed; }
    else if (target <= -kPi / 2.0) { target += kPi; speed = -speed; }
    return ModuleCommand{target, speed};
}
```

### 6.4 舵向对齐闭锁

```cpp
// 舵向未对齐时，沿舵向滚动轮子（避免卡死）
if (!steering_aligned && std::abs(steering_errors[index]) > steering_tolerance_) {
    target_wheel_velocities[index] = std::copysign(
        std::max(1.0, std::abs(commands[index].wheel_velocity)),
        kSteeringAssistSigns[index] * steering_errors[index]);
}
```

- 对齐容差：**15°**（`steering_tolerance_degrees` 参数）
- 对齐后：余弦补偿 `wheel_velocity * cos(error)`

### 6.5 符号修正

```cpp
constexpr std::array<double, 3> kSteeringAssistSigns{{1.0, -1.0, 1.0}};
constexpr std::array<double, 3> kWheelDriveSigns{{1.0, 1.0, -1.0}};  // 后模块镜像
```

### 6.6 姿态控制

| 模式 | 躯干位置 | 说明 |
| --- | --- | --- |
| navigation | `(1.74, -2.70, -0.96, 0.0)` | 低重心，便于移动 |
| manipulation | `(0.0, 0.0, 0.0, 0.0)` | 直立，便于操作 |

双臂中立姿态：`(±1.56, 2.94, -2.54, 0, 0, 0)`

姿态切换通过 `/r1_pro/posture/request` topic 触发：

```bash
ros2 topic pub --once /r1_pro/posture/request std_msgs/msg/String "{data: manipulation}"
ros2 topic pub --once /r1_pro/posture/request std_msgs/msg/String "{data: navigation}"
```

### 6.7 控制参数

`control.yaml`：

```yaml
r1_pro_control:
  ros__parameters:
    wheel_radius: 0.07
    max_linear_speed: 0.3          # m/s
    max_angular_speed: 0.05        # rad/s
    max_linear_acceleration: 0.3   # m/s²
    max_angular_acceleration: 0.1  # rad/s²
    steering_tolerance_degrees: 15.0
    command_timeout: 0.5           # s
    use_sim_time: true
```

---

## 7. Jazzy 端：启动 TF 和系统

### 7.1 system.launch.py

```python
def generate_launch_description() -> LaunchDescription:
    # 1. robot_state_publisher：根据 /joint_states 发布 base_link 以下关节 TF
    Node(package="robot_state_publisher", executable="robot_state_publisher", ...)

    # 2. odom_tf_broadcaster：订阅 /odom，发布 odom→base_link TF
    Node(package="r1_bringup", executable="odom_tf_broadcaster.py",
         condition=IfCondition(publish_odom_tf), ...)

    # 3. isaac_bridge_adapter：双向转发 + 健康监控
    Node(package="ros2_bridge", executable="isaac_bridge_adapter", ...)

    # 4. r1_pro_control_node：底盘运动学
    Node(package="r1_pro_control", executable="r1_pro_control_node",
         remappings=[("/r1_pro/navigation/cmd_vel", "/cmd_vel")], ...)
```

### 7.2 bringup.yaml

```yaml
/**:
  ros__parameters:
    use_sim_time: true

r1_odom_tf_broadcaster:
  ros__parameters:
    odom_topic: /odom
    parent_frame: odom
    child_frame: base_link
```

### 7.3 autonomy.launch.py

在 system.launch 基础上增加：

```python
Node(package="r1_navigation", executable="named_place_server", ...)
Node(package="r1_perception", executable="detection_server", ...)
Node(package="r1_manipulation", executable="manipulation_server", ...)
Node(package="r1_task_manager", executable="task_server", ...)
```

---

## 8. 完整启动流程

### 8.1 第一步：启动 Isaac Sim（终端 1）

```bash
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh --headless --disable-rgbd --disable-lidar
```

**注意**：
- 不要 source `/opt/ros/jazzy/setup.bash`
- 脚本会自动设置 `ROS_DISTRO=jazzy`、`ROS_DOMAIN_ID=6`、`unset PYTHONPATH`

### 8.2 第二步：构建 ROS 2 包（终端 2）

```bash
cd /home/robot/LLM-as-BT-Planner
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp

colcon build --base-paths src --symlink-install --packages-select \
  r1_interfaces ros2_bridge r1_pro_control r1_navigation \
  r1_perception r1_manipulation r1_task_manager r1_bringup
source install/setup.bash
```

### 8.3 第三步：启动 Jazzy 端（终端 2）

```bash
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
source install/setup.bash
ros2 launch r1_bringup system.launch.py publish_odom_tf:=true
```

### 8.4 第四步：验证

```bash
# 检查 topic 列表
ros2 topic list -t

# 检查时钟
ros2 topic echo --once /clock

# 检查关节状态
ros2 topic echo --once /joint_states

# 检查里程计
ros2 topic echo --once /odom

# 检查 TF
ros2 run tf2_ros tf2_echo odom base_link

# 检查健康状态
ros2 topic echo --once /r1_pro/bridge/health
```

---

## 9. 验证与测试

### 9.1 Phase 1 验证（已验收）

#### 单关节闭环测试

```bash
# 发送关节命令
ros2 topic pub --once /r1_pro/joint_command sensor_msgs/msg/JointState \
  "{name: [left_arm_joint1], position: [1.40]}"

# 验证关节是否移动
ros2 topic echo --once /joint_states --field position
```

**实机验收结果（2026-07-26）**：
- 四个 DDS 端点均能被 Jazzy CLI 发现
- `/clock` 连续递增
- `/joint_states` 使用仿真时间戳，`frame_id=base_link`
- `/odom` 返回实际根位姿和速度
- `left_arm_joint1` 从 `1.5671 rad` 变化到 `1.4295 rad`

### 9.2 Phase 2 验证（待完成）

#### 底盘运动测试

```bash
# 前进
ros2 topic pub /r1_pro/navigation/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.1, y: 0.0}, angular: {z: 0.0}}"

# 横移
ros2 topic pub /r1_pro/navigation/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.1}, angular: {z: 0.0}}"

# 原地旋转
ros2 topic pub /r1_pro/navigation/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.0}, angular: {z: 0.05}}"
```

#### 验收标准

- 底盘实际位移与 `/odom`、TF 同步
- 停止发布 `/cmd_vel` 后机器人自动停止（0.5s 超时停车）

### 9.3 Phase 2 离线单元测试

```bash
# C++ gtest（三舵轮运动学）
./build/r1_pro_control/test_swerve_kinematics

colcon test --base-paths src --packages-select r1_pro_control --event-handlers console_direct+
```

---

## 10. 安全机制

### 10.1 超时停车

| 层级 | 超时时间 | 动作 |
| --- | --- | --- |
| isaac_bridge_adapter | 0.5s | 发布零 Twist |
| r1_pro_control_node | 0.5s | 清零速度请求 |

### 10.2 速度限制

| 参数 | 最大值 | 说明 |
| --- | --- | --- |
| 线速度 | 0.3 m/s | 防止高速碰撞 |
| 角速度 | 0.05 rad/s | 防止快速旋转 |
| 线加速度 | 0.3 m/s² | 平滑加速 |
| 角加速度 | 0.1 rad/s² | 平滑旋转 |

### 10.3 舵向对齐闭锁

- 舵向未对齐（误差 >15°）时，轮子不转或沿舵向滚动
- 防止轮子卡死或损坏

### 10.4 姿态模式互锁

- 只有在 `navigation` 模式下才能发送底盘速度命令
- 只有在 `manipulation` 模式下才能发送机械臂关节命令
- 模式切换时速度请求自动清零

### 10.5 健康监控

```bash
ros2 topic echo /r1_pro/bridge/health
```

输出示例：
```json
{"clock":true,"joint_states":true,"odom":true,"scan":false,
 "clock_count":120,"joint_state_count":120,"odom_count":120,"scan_count":0}
```

---

## 11. 排错指南

### 11.1 Topic 不通

**症状**：`ros2 topic list` 看不到预期话题

**排查步骤**：

1. 检查 `ROS_DOMAIN_ID` 是否一致（两端都应为 6）
2. 检查 `RMW_IMPLEMENTATION` 是否一致（都应为 `rmw_fastrtps_cpp`）
3. 检查 Isaac 端是否启用了 Bridge 扩展
4. 检查 Jazzy 端是否 source 了正确的 setup.bash

```bash
# 检查环境变量
echo $ROS_DOMAIN_ID
echo $RMW_IMPLEMENTATION

# 检查 DDS 发现
ros2 topic list -t
ros2 topic info -v /clock
```

### 11.2 TF 缺失

**症状**：RViz 中 TF 显示异常

**排查步骤**：

1. 确认 `publish_odom_tf:=true`
2. 确认 `robot_state_publisher` 正常运行
3. 确认 `/joint_states` 有数据

```bash
ros2 run tf2_ros tf2_echo odom base_link
ros2 run tf2_ros tf2_echo base_link torso_link1
```

### 11.3 关节不响应

**症状**：发送命令后关节无反应

**排查步骤**：

1. 检查 topic 是否正确（`/r1_pro/joint_command`）
2. 检查消息格式（`name` 字段必须匹配关节名）
3. 检查 `robotPath` 是否正确设置
4. 检查关节是否被 ArticulationController 正确绑定

```bash
ros2 topic pub --once /r1_pro/joint_command sensor_msgs/msg/JointState \
  "{name: [left_arm_joint1], position: [1.40]}"
ros2 topic echo --once /joint_states --field position
```

### 11.4 底盘不动

**症状**：发送 `/cmd_vel` 但机器人不动

**排查步骤**：

1. 确认 `/r1_pro/navigation/cmd_vel` 有数据（注意 remapping 到 `/cmd_vel`）
2. 确认处于 `navigation` 模式
3. 确认舵向已对齐（检查 `/r1_pro/control/status`）
4. 确认没有超时停车

```bash
ros2 topic echo /r1_pro/control/status
ros2 topic echo /r1_pro/control/steering_joint_command
ros2 topic echo /r1_pro/control/wheel_joint_command
```

### 11.5 Python 导入错误

**症状**：`ImportError: rclpy` 或类似错误

**原因**：Isaac Python 3.11 导入了 Jazzy 的 `rclpy`

**解决**：
- Isaac 终端确保 `unset PYTHONPATH`
- Jazzy 终端确保 `source /opt/ros/jazzy/setup.bash`

---

## 完整接口契约图

```
Isaac 端                               Jazzy 端
─────────                              ─────────
                                        
Publish:                               Subscribe:
  /clock ───────────────────────────→   /clock
  /joint_states ────────────────────→   /joint_states
  /odom ────────────────────────────→   /odom
                                        
Subscribe:                             Publish:
  /r1_pro/joint_command ←───────────   /r1_pro/control/joint_command
  /r1_pro/steering_joint_command ←─   /r1_pro/control/steering_joint_command
  /r1_pro/wheel_joint_command ←────   /r1_pro/control/wheel_joint_command
                                       
                                       Subscribe:
  /cmd_vel ←───────────────────────   /r1_pro/navigation/cmd_vel
                                       (remapped to /cmd_vel)
```

---

## 关键文件索引

| 路径 | 作用 |
| --- | --- |
| `simulated_world/run_official_bridge.sh` | Isaac Bridge 启动入口 |
| `simulated_world/isaac_sim_core.py` | 主仿真进程 |
| `src/ros2_bridge/isaac_graph.py` | Fabric 图构建与状态注入 |
| `src/ros2_bridge/src/isaac_bridge_adapter.cpp` | Jazzy rclcpp 适配节点 |
| `src/ros2_bridge/config/bridge_topics.yaml` | 适配节点参数 |
| `src/r1_pro_control/src/r1_pro_control_node.cpp` | 底盘运动学控制节点 |
| `src/r1_pro_control/include/r1_pro_control/swerve_kinematics.hpp` | 三舵轮运动学 |
| `src/r1_pro_control/config/control.yaml` | 控制参数 |
| `src/r1_bringup/launch/system.launch.py` | 系统启动文件 |
| `src/r1_bringup/launch/autonomy.launch.py` | 自主模式启动文件 |
| `src/r1_bringup/config/bringup.yaml` | 启动参数 |
| `scripts/check_phase2_interfaces.sh` | Phase 2 接口检查脚本 |

---

> **返回总览**：[教程一：Isaac Sim 联合 ROS 2 完整仿真流程](./Tutorial_01_IsaacSim联合ROS2完整仿真流程.md)
>
> **上一步**：[教程二：往 Isaac Sim / Isaac Lab 导入 USD 场景模型与机器人模型](./Tutorial_02_导入USD场景与机器人模型.md)
>
> **下一步**：[教程四：通过代码单独导入机器人模型](./Tutorial_04_通过代码单独导入机器人模型.md) — 推荐的代码导入方式详解。