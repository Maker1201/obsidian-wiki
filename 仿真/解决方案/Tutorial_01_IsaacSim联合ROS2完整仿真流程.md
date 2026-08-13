---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/RIOGdlDnyouoN1xC8a2ckJNynEg
---
# 教程一：Isaac Sim 联合 ROS 2 机器人仿真的完整流程

> 本教程从全局视角梳理一个完整的 Isaac Sim + ROS 2 机器人仿真系统是如何从零搭建到跑起来的。它串起后面三篇教程的所有内容，帮你建立**端到端**的系统认知。
>
> 我们以项目 R1 Pro 为例，但流程对任何机器人都适用。
>
> **阅读建议**：先通读这篇建立全局认知，再根据自己的薄弱点跳转到后面三篇详细教程。

---

## 目录

1. [全局架构图](#1-全局架构图)
2. [阶段 0：模型准备](#2-阶段-0模型准备)
3. [阶段 1：Isaac 端搭建](#3-阶段-1isaac-端搭建)
4. [阶段 2：ROS 2 端搭建](#4-阶段-2ros-2-端搭建)
5. [阶段 3：Bridge 联通](#5-阶段-3bridge-联通)
6. [阶段 4：完整启动与验证](#6-阶段-4完整启动与验证)
7. [阶段 5：高级功能扩展](#7-阶段-5高级功能扩展)
8. [数据流全景图](#8-数据流全景图)
9. [关键设计约束](#9-关键设计约束)
10. [常见坑与最佳实践](#10-常见坑与最佳实践)

---

## 1. 全局架构图

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    Isaac Sim 5.1 / IsaacLab（Python 3.11）                   │
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                        isaac_sim_core.py                            │   │
│   │                                                                     │   │
│   │  open_world_stage()  ──→  打开场景 USD                              │   │
│   │  add_ground_plane()  ──→  添加物理地面                              │   │
│   │  create_robot()      ──→  导入机器人 + 配置驱动器                   │   │
│   │  create_camera()     ──→  创建 RGB-D 相机                           │   │
│   │  create_lidar()      ──→  创建激光雷达                              │   │
│   │  build_r1_pro_ros2_graph() ──→ 构建 Bridge OmniGraph                │   │
│   │                                                                     │   │
│   │  ┌───── 主循环 ────────────────────────────────────────────┐        │   │
│   │  │  sim.step()              推进物理                        │        │   │
│   │  │  robot.update(dt)        更新关节状态                    │        │   │
│   │  │  write_r1_pro_state()    写 Fabric 属性                  │        │   │
│   │  │  camera.update(dt)        更新相机                        │        │   │
│   │  └─────────────────────────────────────────────────────────┘        │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│   ┌───────────────────── /R1ProRos2Graph (Fabric OmniGraph) ─────────────┐  │
│   │                                                                       │  │
│   │  Isaac → ROS (发布):                                                  │  │
│   │    OnPlaybackTick → ROS2PublishClock        → /clock                  │  │
│   │    OnPlaybackTick → ROS2Publisher            → /joint_states          │  │
│   │    OnPlaybackTick → ROS2PublishOdometry      → /odom                  │  │
│   │                                                                       │  │
│   │  ROS → Isaac (订阅):                                                  │  │
│   │    ROS2SubscribeJointState → ArticulationController ← /r1_pro/joint_command      │  │
│   │    ROS2SubscribeSteeringJointState → SteeringController ← /r1_pro/steering_joint_command │  │
│   │    ROS2SubscribeWheelJointState → WheelController ← /r1_pro/wheel_joint_command       │  │
│   │                                                                       │  │
│   │  ※ Isaac Python 不导入 rclpy，不直接做 ROS 序列化                     │  │
│   │  ※ 官方 C++ Bridge 节点负责 ROS 消息序列化和 DDS 收发                 │  │
│   └───────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────── DDS (ROS_DOMAIN_ID=6) ─────────────────────┘

                                    DDS 通信
                              （ROS 2 去中心化发现）

┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                      ROS 2 Jazzy（Python 3.12 / C++）                        │
│                                                                             │
│   ┌──────────────────────── ros2_bridge ─────────────────────────────────┐  │
│   │  isaac_bridge_adapter (C++)                                          │  │
│   │    订阅 /r1_pro/control/* → 转发 → /r1_pro/joint_command 等          │  │
│   │    订阅 /clock, /joint_states, /odom → 健康监控                      │  │
│   │    50ms 看门狗：超时 → 发零 Twist                                    │  │
│   │    1s 健康发布：/r1_pro/bridge/health                                │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌──────────────────── r1_pro_control ─────────────────────────────────┐  │
│   │  r1_pro_control_node (C++) — 50Hz 控制周期                          │  │
│   │    订阅 /cmd_vel → 三舵轮运动学解算 →                               │  │
│   │    发布 /r1_pro/control/steering_joint_command (位置)                │  │
│   │    发布 /r1_pro/control/wheel_joint_command (速度)                   │  │
│   │    订阅 /joint_states → 舵向反馈 → 对齐闭锁                          │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌──────────────────── r1_bringup ──────────────────────────────────────┐  │
│   │  robot_state_publisher ← /joint_states → 发布 base_link 以下 TF      │  │
│   │  odom_tf_broadcaster   ← /odom → 发布 odom→base_link TF              │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌──────────────────── r1_navigation ───────────────────────────────────┐  │
│   │  named_place_server — 语义地点服务                                    │  │
│   │  Nav2 导航栈 — 路径规划、避障、跟随                                   │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌──────────────────── r1_perception ───────────────────────────────────┐  │
│   │  detection_server — RGB-D 目标检测 + 3D 定位                          │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌──────────────────── r1_manipulation ─────────────────────────────────┐  │
│   │  manipulation_server — IK/MoveIt 2 + 抓取/放置状态机                  │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│   ┌──────────────────── r1_task_manager ─────────────────────────────────┐  │
│   │  task_server — LLM 生成计划 + py_trees 执行                           │  │
│   └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 阶段 0：模型准备

这是所有工作的起点。你需要准备好两类 USD 文件：

```
simulated_world/
├── usd/
│   ├── warehouse.usd              # 场景 USD（只含环境）
│   └── world.usd                  # 或含机器人的完整 USD
└── robot/
    └── r1_pro/
        ├── r1_pro.usd             # 机器人 USD
        ├── r1_pro.urdf            # URDF 源文件
        └── config.yaml            # 转换配置
```

### 2.1 机器人模型制作流程

```
SolidWorks / Blender / Onshape
        │
        ▼ 导出
    r1_pro.urdf                ← 机器人描述（关节、连杆、惯性）
        │
        ▼ UrdfConverter
    r1_pro.usd                 ← Isaac Sim 可用的 USD（含物理、碰撞、视觉）
        │
        ▼ 可选：手动调整
    r1_pro.usd                 ← 修正碰撞体、调整材质
```

### 2.2 场景模型制作流程

```
NVIDIA Omniverse / Blender
        │
        ▼ 导出
    warehouse.usd              ← 纯环境（货架、墙壁、地面）
        │
        ▼ 代码中添加
    GroundPlane + 物理材质     ← 仿真地面
```

### 2.3 关键检查

| 检查项 | 方法 |
| --- | --- |
| USD 能在 Isaac Sim 中打开 | `omni.usd.get_context().open_stage()` |
| Articulation Root 正确 | 确保根 link 有 `ArticulationRootAPI` |
| 关节命名一致 | 打印 `robot.joint_names` 与 URDF 对比 |
| 碰撞体合理 | 凸包优于三角网格，轮子用圆柱近似 |

---

## 3. 阶段 1：Isaac 端搭建

Isaac 端负责**物理仿真**和**状态发布**。

### 3.1 启动顺序（必须遵守）

```python
from isaaclab.app import AppLauncher

# ① 先创建 AppLauncher
parser = argparse.ArgumentParser()
AppLauncher.add_app_launcher_args(parser)
args_cli = parser.parse_args()
app_launcher = AppLauncher(args_cli)
simulation_app = app_launcher.app

# ② simulation_app 创建后才能导入
import torch
import isaaclab.sim as sim_utils
from isaaclab.sim import SimulationContext
```

### 3.2 场景加载

```python
# 启用 ROS 2 Bridge 扩展
enable_extension("isaacsim.ros2.bridge")

# 打开场景
open_world_stage("usd/warehouse.usd")

# 添加物理地面
ground_cfg = sim_utils.GroundPlaneCfg(physics_material=...)
ground_cfg.func("/World/defaultGroundPlane", ground_cfg)
```

### 3.3 机器人导入（推荐代码导入方式）

```python
robot = Articulation(
    cfg=ArticulationCfg(
        prim_path="/World/Robot",
        spawn=sim_utils.UsdFileCfg(usd_path="robot/r1_pro/r1_pro.usd"),  # ★ 代码导入
        actuators={
            "steering": ImplicitActuatorCfg(joint_names_expr=["servo_joint.*"], ...),
            "wheels": ImplicitActuatorCfg(joint_names_expr=["wheel_joint.*"], ...),
            "torso": ImplicitActuatorCfg(joint_names_expr=["torso_joint.*"], ...),
            "arms": ImplicitActuatorCfg(joint_names_expr=["left_arm_joint.*", "right_arm_joint.*"], ...),
            "grippers": ImplicitActuatorCfg(joint_names_expr=["left_gripper.*", "right_gripper.*"], ...),
        },
    )
)
```

### 3.4 传感器创建

```python
# RGB-D 相机
camera = Camera(cfg=CameraCfg(
    prim_path="/World/Robot/torso_link4/ros_camera",
    data_types=["rgb", "distance_to_image_plane", "semantic_segmentation"],
    spawn=sim_utils.PinholeCameraCfg(focal_length=2.12, ...),
))

# 激光雷达
lidar = MultiMeshRayCaster(cfg=MultiMeshRayCasterCfg(
    pattern_cfg=patterns.LidarPatternCfg(
        channels=1, horizontal_fov_range=(-180, 180), horizontal_res=0.5
    ),
))
```

### 3.5 物理引擎配置

```python
sim = SimulationContext(
    sim_utils.SimulationCfg(
        device="cpu",  # 或 "cuda:0"
        physx=sim_utils.PhysxCfg(
            min_velocity_iteration_count=2,
            enable_external_forces_every_iteration=True,
        ),
    )
)
```

---

## 4. 阶段 2：ROS 2 端搭建

ROS 2 端负责**所有机器人逻辑**：控制、导航、感知、操作、任务编排。

### 4.1 功能包结构

```
src/
├── r1_interfaces/          # 自定义 msg/action 接口
│   ├── msg/Detection3D.msg
│   └── action/NavigateToNamedPlace.action
├── ros2_bridge/            # Isaac ↔ Jazzy 桥接
│   ├── src/isaac_bridge_adapter.cpp
│   └── config/bridge_topics.yaml
├── r1_pro_control/         # 底盘运动学
│   ├── src/r1_pro_control_node.cpp
│   ├── include/r1_pro_control/swerve_kinematics.hpp
│   └── config/control.yaml
├── r1_bringup/             # 启动和 TF
│   ├── launch/system.launch.py
│   ├── launch/autonomy.launch.py
│   └── config/bringup.yaml
├── r1_navigation/          # Nav2 导航
├── r1_perception/          # 目标检测
├── r1_manipulation/        # MoveIt 2 操作
├── r1_task_manager/        # LLM + py_trees 任务编排
└── bt_nodes/               # BT 执行节点
```

### 4.2 各模块职责

| 模块 | 语言 | 职责 | 运行频率 |
| --- | --- | --- | --- |
| `ros2_bridge` | C++ | 双向转发 + 看门狗 + 健康监控 | 事件驱动 |
| `r1_pro_control` | C++ | 三舵轮运动学 + 舵向闭锁 + 加速度限制 | 50Hz |
| `r1_bringup` | Python | TF 发布 + 系统启动 | 事件驱动 |
| `r1_navigation` | Python | Nav2 路径规划 + 语义地点 | 10Hz |
| `r1_perception` | Python | RGB-D 检测 + 3D 定位 | 10Hz |
| `r1_manipulation` | Python | IK + 抓取/放置状态机 | 事件驱动 |
| `r1_task_manager` | Python | LLM 计划 + py_trees 执行 | 事件驱动 |

### 4.3 构建

```bash
colcon build --base-paths src --symlink-install --packages-select \
  r1_interfaces ros2_bridge r1_pro_control r1_navigation \
  r1_perception r1_manipulation r1_task_manager r1_bringup
```

---

## 5. 阶段 3：Bridge 联通

Bridge 是整个系统的**中枢神经**，负责 Isaac 和 ROS 2 之间的数据交换。

### 5.1 双向数据流

```
Isaac 端 (Python 3.11)                      ROS 2 端 (Python 3.12 / C++)
─────────────────────                       ─────────────────────────────

  发布 (Publish):                            订阅 (Subscribe):
  /clock ────────────────────────────────→   /clock
  /joint_states ─────────────────────────→   /joint_states
  /odom ─────────────────────────────────→   /odom
  /scan ─────────────────────────────────→   /scan  (Phase 3+)
  /r1_pro/camera/color/image_raw ────────→   /r1_pro/camera/color/image_raw (Phase 3+)

  订阅 (Subscribe):                          发布 (Publish):
  /r1_pro/joint_command ←─────────────────   /r1_pro/control/joint_command
  /r1_pro/steering_joint_command ←───────   /r1_pro/control/steering_joint_command
  /r1_pro/wheel_joint_command ←──────────   /r1_pro/control/wheel_joint_command
```

### 5.2 三层转发链

ROS 2 端的命令经过**三层转发**到达 Isaac：

```
用户/Nav2 发布 /cmd_vel
    │
    ▼
r1_pro_control_node
    │  三舵轮运动学解算
    ▼
发布 /r1_pro/control/steering_joint_command
发布 /r1_pro/control/wheel_joint_command
    │
    ▼
isaac_bridge_adapter
    │  透传转发
    ▼
发布 /r1_pro/steering_joint_command
发布 /r1_pro/wheel_joint_command
    │
    ▼  DDS
Isaac Bridge (Fabric OmniGraph)
    │  ROS2SubscribeJointState → IsaacArticulationController
    ▼
PhysX 物理引擎执行
```

### 5.3 为什么需要三层？

| 层级 | 作用 | 为什么不能省 |
| --- | --- | --- |
| `r1_pro_control` | 运动学解算 + 安全限制 | `/cmd_vel` 是速度，Isaac 需要关节级指令 |
| `isaac_bridge_adapter` | 命名空间映射 + 看门狗 | Isaac 侧 topic 名与 ROS 2 侧不同；需要超时停车 |
| `Isaac Bridge` | ROS↔Fabric 转换 | Isaac Python 不能直接做 ROS 序列化 |

---

## 6. 阶段 4：完整启动与验证

### 6.1 启动步骤

```bash
# ══════════════════════════════════════════════════════════
# 终端 1：Isaac Sim（不要 source Jazzy！）
# ══════════════════════════════════════════════════════════
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh --headless --disable-rgbd --disable-lidar

# ══════════════════════════════════════════════════════════
# 终端 2：ROS 2 Jazzy
# ══════════════════════════════════════════════════════════
cd /home/robot/LLM-as-BT-Planner
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
source install/setup.bash

# 启动系统（TF + Bridge + 底盘控制）
ros2 launch r1_bringup system.launch.py publish_odom_tf:=true

# 或启动完整自主模式（+ 导航 + 感知 + 操作 + 任务）
ros2 launch r1_bringup autonomy.launch.py publish_odom_tf:=true
```

### 6.2 验证清单

```bash
# ── Topic 检查 ──
ros2 topic list -t
ros2 topic info -v /clock
ros2 topic info -v /joint_states
ros2 topic info -v /odom

# ── 数据检查 ──
ros2 topic echo --once /clock
ros2 topic echo --once /joint_states
ros2 topic echo --once /odom

# ── TF 检查 ──
ros2 run tf2_ros tf2_echo odom base_link

# ── 健康检查 ──
ros2 topic echo /r1_pro/bridge/health

# ── 单关节测试（安全） ──
ros2 topic pub --once /r1_pro/joint_command sensor_msgs/msg/JointState \
  "{name: [left_arm_joint1], position: [1.40]}"

# ── 底盘运动测试 ──
ros2 topic pub /r1_pro/navigation/cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.1}, angular: {z: 0.0}}"
```

### 6.3 一键检查脚本

```bash
./scripts/check_phase2_interfaces.sh
```

输出：
```
PASS /clock: rosgraph_msgs/msg/Clock
PASS /joint_states: sensor_msgs/msg/JointState
PASS /odom: nav_msgs/msg/Odometry
PASS /cmd_vel: geometry_msgs/msg/Twist
PASS /r1_pro/joint_command: sensor_msgs/msg/JointState
PASS /r1_pro/steering_joint_command: sensor_msgs/msg/JointState
PASS /r1_pro/wheel_joint_command: sensor_msgs/msg/JointState
PASS /clock: received a message
PASS /joint_states: received a message
PASS /odom: received a message
PASS TF: odom -> base_link is available
Phase 2 interface checks passed.
```

---

## 7. 阶段 5：高级功能扩展

### 7.1 Phase 3：传感器 + Nav2

```
Isaac 端新增：
  Camera → ROS2CameraHelper → /r1_pro/camera/color/image_raw
  Camera → ROS2CameraHelper → /r1_pro/camera/depth/image_raw
  RTX LiDAR → ROS2RtxLidarHelper → /scan

ROS 2 端新增：
  Nav2 导航栈 ← /scan + /odom + TF
  Nav2 → /cmd_vel → r1_pro_control
```

### 7.2 Phase 4：识别 + 抓取/放置

```
感知链路：
  /r1_pro/camera/color/image_raw ─┐
  /r1_pro/camera/depth/image_raw ─┼→ detection_server → Detection3DArray
  /r1_pro/camera/camera_info ─────┘

操作链路：
  manipulation_server ← Pick.action / Place.action
  manipulation_server → /r1_pro/manipulation/joint_command
  → isaac_bridge_adapter → /r1_pro/joint_command → Isaac
```

### 7.3 Phase 5：LLM 任务编排

```
用户自然语言指令："帮我把桌子上的苹果放到盘子里"
    │
    ▼
LLM (DeepSeek/Qwen/GPT)
    │  受 JSON Schema + 技能白名单约束
    ▼
JSON Behavior Tree:
  Sequence:
    - NavigateToNamedPlace("table")
    - DetectObjects("apple")
    - Pick(target=apple, arm="left")
    - NavigateToNamedPlace("plate")
    - Place(target=plate, arm="left")
    │
    ▼
py_trees 执行器
    │  调用已验收的 action
    ▼
  ┌──────────────────────────────────────────┐
  │ /r1/navigation/navigate_to_named_place   │ → Nav2 → /cmd_vel
  │ /r1/perception/detect_objects            │ → detection_server
  │ /r1/manipulation/pick                    │ → manipulation_server
  │ /r1/manipulation/place                   │ → manipulation_server
  └──────────────────────────────────────────┘
```

---

## 8. 数据流全景图

下面是一个**完整的抓取任务**中数据如何流转的示意：

```
┌─ Isaac 端 ───────────────────────────────────────────────────────────────┐
│                                                                           │
│  物理引擎 (PhysX)                                                         │
│    ├── 26 关节状态 ──→ robot.data.joint_pos/vel/torque                   │
│    ├── 根位姿速度 ──→ robot.data.root_pos_w/quat_w/lin_vel_w/ang_vel_w   │
│    ├── 相机图像 ──→ camera.data.output["rgb"]/["distance_to_image_plane"] │
│    └── 激光扫描 ──→ lidar.data.pos_w/ray_hit_w                           │
│                                                                           │
│  write_r1_pro_state()                                                     │
│    ├── joint_pos → Fabric → ROS2Publisher → /joint_states                │
│    ├── root_pose → Fabric → ROS2PublishOdometry → /odom                   │
│    └── sim_time → Fabric → ROS2PublishClock → /clock                      │
│                                                                           │
└─────────────────────────────── DDS ───────────────────────────────────────┘

┌─ ROS 2 端 ───────────────────────────────────────────────────────────────┐
│                                                                           │
│  robot_state_publisher ← /joint_states → TF (base_link 以下)              │
│  odom_tf_broadcaster   ← /odom → TF (odom→base_link)                      │
│                                                                           │
│  detection_server ← RGB-D + CameraInfo → Detection3DArray                 │
│                                                                           │
│  manipulation_server ← Pick.action                                        │
│    ├── 获取目标 3D 位姿 (来自 Detection3D)                                │
│    ├── TF 变换到 base_link 坐标系                                         │
│    ├── IK 求解关节目标                                                    │
│    └── 发布 /r1_pro/manipulation/joint_command                           │
│        │                                                                  │
│        ▼                                                                  │
│  isaac_bridge_adapter                                                     │
│    └── /r1_pro/control/joint_command → /r1_pro/joint_command              │
│                                                                           │
└─────────────────────────────── DDS ───────────────────────────────────────┘

┌─ Isaac 端 ───────────────────────────────────────────────────────────────┐
│                                                                           │
│  ROS2SubscribeJointState ← /r1_pro/joint_command                          │
│    └── IsaacArticulationController → PhysX 执行                            │
│        └── 机械臂运动 → 夹爪闭合 → 抓取成功                               │
│                                                                           │
│  write_r1_pro_state()                                                     │
│    └── 新关节状态 → /joint_states → ROS 2 回读 → 闭环                    │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 9. 关键设计约束

### 9.1 五条铁律

| # | 约束 | 违反后果 |
| --- | --- | --- |
| 1 | Isaac Python 3.11 **不得**导入 Jazzy `rclpy` | ABI 崩溃 |
| 2 | Isaac 内 ROS 序列化**只由 C++ Bridge 节点**完成 | 消息乱码/DDS 失败 |
| 3 | 导航/感知/操作**只在 Jazzy 端**运行 | 架构混乱 |
| 4 | 两侧**只通过 ROS topic/service/action**通信 | 紧耦合 |
| 5 | 同一 topic **只有一个权威发布者** | TF 抖动/数据竞争 |

### 9.2 环境隔离

```
Isaac 终端                              Jazzy 终端
──────────                              ──────────
unset PYTHONPATH                        source /opt/ros/jazzy/setup.bash
conda run -n env_isaaclab              系统 Python 3.12
     ↓                                       ↓
Python 3.11                             Python 3.12
(isaacsim, isaaclab, torch)             (rclpy, nav2, moveit)
     ↓                                       ↓
     └──────── ROS_DOMAIN_ID=6 ───────────────┘
                    ↓
              DDS 通信
```

### 9.3 命名空间约定

| 前缀 | 用途 | 示例 |
| --- | --- | --- |
| `/clock` | 仿真时间 | `/clock` |
| `/joint_states` | 关节状态 | `/joint_states` |
| `/odom` | 里程计 | `/odom` |
| `/r1_pro/` | R1 Pro 专用 | `/r1_pro/joint_command` |
| `/r1_pro/control/` | 发给 Isaac 的命令 | `/r1_pro/control/cmd_vel` |
| `/r1/` | 高层 action 接口 | `/r1/navigation/navigate_to_named_place` |

---

## 10. 常见坑与最佳实践

### 10.1 常见坑

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| `ros2 topic list` 看不到任何 topic | `ROS_DOMAIN_ID` 不一致 | 两端都设为 6 |
| Isaac 启动报错 `rclpy` | Isaac 终端 source 了 Jazzy | `unset PYTHONPATH` |
| TF 抖动 | 同一 TF 有多个发布者 | 确保 `publish_odom_tf=true` 且 Bridge 不发布 odom TF |
| 关节不响应命令 | 关节名不匹配 | 打印 `robot.joint_names` 核对 |
| 底盘不动 | 不在 navigation 模式 | 检查 `/r1_pro/control/status` |
| 相机无数据 | 未启用 `--enable_cameras` | 启动时加参数或 `args_cli.enable_cameras = True` |

### 10.2 最佳实践

| 实践 | 说明 |
| --- | --- |
| **先验证 Bridge 再开发上层** | Phase 1 通过后再做 Phase 2 |
| **每加一个 topic 就验证** | 用 `ros2 topic echo` 确认数据 |
| **用 `check_phase2_interfaces.sh` 做冒烟测试** | 一键检查所有必要 topic |
| **先单关节再多关节再底盘** | 渐进式验证 |
| **先 `--headless` 再开界面** | 调试时用 headless 更快 |
| **所有节点 `use_sim_time: true`** | 统一使用仿真时间 |
| **C++ 节点做实时控制，Python 节点做高层逻辑** | C++ 50Hz 控制，Python 10Hz 规划 |

### 10.3 调试工具

```bash
# Topic 调试
ros2 topic list -t                                    # 列出所有 topic + 类型
ros2 topic echo /joint_states                         # 实时查看数据
ros2 topic hz /joint_states                           # 查看发布频率
ros2 topic bw /r1_pro/camera/color/image_raw          # 查看带宽

# TF 调试
ros2 run tf2_ros tf2_echo odom base_link              # 查看坐标变换
ros2 run tf2_tools view_frames                        # 生成 TF 树 PDF

# Node 调试
ros2 node list                                        # 列出所有节点
ros2 node info /r1_pro_control                        # 查看节点详情

# RQT 可视化
rqt_graph                                             # 节点图
rqt_plot                                              # 数据曲线
rviz2                                                 # 3D 可视化
```

---

## 完整流程速查表

```
┌─────────────────────────────────────────────────────────────────────┐
│  准备阶段                                                           │
│    ① 制作/获取机器人 URDF → UrdfConverter → 机器人 USD              │
│    ② 制作/获取场景 USD（纯环境）                                     │
│    ③ 编写 isaac_sim_core.py（场景 + 机器人 + 传感器 + Bridge 图）    │
│    ④ 编写 ROS 2 功能包（bridge + control + bringup + ...）           │
├─────────────────────────────────────────────────────────────────────┤
│  启动阶段                                                           │
│    ⑤ 终端 1：./run_official_bridge.sh --headless                    │
│    ⑥ 终端 2：colcon build → ros2 launch r1_bringup system.launch.py │
├─────────────────────────────────────────────────────────────────────┤
│  验证阶段                                                           │
│    ⑦ ./scripts/check_phase2_interfaces.sh                          │
│    ⑧ ros2 topic echo --once /joint_states                          │
│    ⑨ ros2 run tf2_ros tf2_echo odom base_link                      │
│    ⑩ ros2 topic pub /r1_pro/navigation/cmd_vel ...                 │
├─────────────────────────────────────────────────────────────────────┤
│  扩展阶段                                                           │
│    ⑪ Phase 3：接入相机 + LiDAR + Nav2                              │
│    ⑫ Phase 4：接入检测 + MoveIt + 抓取/放置                         │
│    ⑬ Phase 5：接入 LLM + py_trees 任务编排                          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 关键文件索引

| 路径 | 作用 |
| --- | --- |
| `simulated_world/run_official_bridge.sh` | Isaac 启动入口 |
| `simulated_world/isaac_sim_core.py` | Isaac 主进程 |
| `simulated_world/r1_pro_bridge_config.py` | 关节/姿态/常量 |
| `src/ros2_bridge/isaac_graph.py` | Bridge Fabric 图 |
| `src/ros2_bridge/src/isaac_bridge_adapter.cpp` | Jazzy 适配节点 |
| `src/r1_pro_control/src/r1_pro_control_node.cpp` | 底盘控制节点 |
| `src/r1_bringup/launch/system.launch.py` | 系统启动 |
| `src/r1_bringup/launch/autonomy.launch.py` | 自主模式启动 |
| `scripts/check_phase2_interfaces.sh` | 接口检查脚本 |

---

> **深入阅读**（根据薄弱点选读）：
> - [教程二：导入 USD 场景与机器人模型](./Tutorial_02_导入USD场景与机器人模型.md) — 模型和场景导入的细节
> - [教程三：ROS Bridge 连接与控制](./Tutorial_03_ROS_Bridge连接与控制.md) — Bridge 联通和控制的细节
> - [教程四：通过代码单独导入机器人模型](./Tutorial_04_通过代码单独导入机器人模型.md) — 推荐的代码导入方式细节