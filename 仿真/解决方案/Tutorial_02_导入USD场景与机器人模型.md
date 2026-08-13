---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JyqhdZoZuorMwCxAJcZcJQaVnQc
---
# 教程二：往 Isaac Sim / Isaac Lab 导入 USD 场景模型与机器人模型

> 本教程基于项目 `R1 Pro：Isaac Sim 5.1 / ROS 2 Jazzy 智能移动操作系统` 的实际代码，介绍如何把 USD 场景和机器人模型加载进 Isaac Sim / Isaac Lab，需要配置哪些东西，以及仿真器提供了哪些接口。

---

## 目录

1. [项目架构总览](#1-项目架构总览)
2. [环境准备与版本要求](#2-环境准备与版本要求)
3. [USD 场景模型的导入](#3-usd-场景模型的导入)
4. [机器人模型的导入](#4-机器人模型的导入)
5. [物理与渲染配置](#5-物理与渲染配置)
6. [仿真器提供的接口清单](#6-仿真器提供的接口清单)
7. [启动仿真器](#7-启动仿真器)
8. [常见问题与排错](#8-常见问题与排错)

> **进阶阅读**：[教程四：通过代码单独导入机器人模型](./Tutorial_04_通过代码单独导入机器人模型.md) — 推荐的机器人导入方式，比嵌入场景 USD 更灵活、更符合 Isaac Lab 官方范式。

---

## 1. 项目架构总览

本系统采用**双进程边界**设计，通过 DDS（ROS_DOMAIN_ID=6）分隔为两个独立进程：

```
┌──────────── Isaac Sim 5.1 / IsaacLab（Python 3.11）─────────────┐
│ R1 Pro USD、PhysX、IsaacLab Articulation                        │
│                                                                  │
│ Isaac Python 仅读取仿真张量并写入 Fabric 图输入                  │
│   不导入 rclpy，不负责 ROS 序列化或 DDS                           │
│                                                                  │
│ 官方 isaacsim.ros2.bridge（C++）                                 │
│   发布 /clock、/joint_states、/odom                              │
│   订阅 /r1_pro/joint_command                                     │
└──────────────────────── DDS ────────────────────────────────────┘
                              ROS_DOMAIN_ID=6
┌──────────────── ROS 2 Jazzy（Python 3.12 / C++）────────────────┐
│ ros2_bridge       rclcpp 适配、健康状态和命令转发                │
│ r1_pro_control    /cmd_vel、底盘运动学、超时停车                 │
│ r1_bringup        robot_state_publisher、odom TF、统一启动       │
│ r1_navigation     Nav2 和语义地点                                │
│ r1_perception     RGB-D 检测与 3-D 定位                          │
│ r1_manipulation   IK/MoveIt 2、抓取和放置                        │
│ r1_task_manager   py_trees、受约束 LLM 计划                      │
└──────────────────────────────────────────────────────────────────┘
```

**核心设计原则：**

| 编号 | 原则 | 说明 |
| --- | --- | --- |
| 1 | Isaac Python 3.11 不得导入 Jazzy `rclpy` | 避免 Python 3.11 与 3.12 的 ABI 冲突 |
| 2 | ROS 序列化仅由官方 C++ Bridge 完成 | Isaac 进程只写 Fabric 属性，不直接发 ROS |
| 3 | 导航/感知/操作只在 Jazzy 端运行 | 两侧通过 ROS topic/service/action 通信 |
| 4 | 同一 topic 只有一个权威发布者 | 防止 TF 冲突和数据竞争 |

---

## 2. 环境准备与版本要求

### 2.1 软件版本

| 组件 | 版本 | 说明 |
| --- | --- | --- |
| Isaac Sim | 5.1 | NVIDIA 官方仿真平台 |
| Isaac Lab | 配套 Isaac Sim 5.1 | 基于 Isaac Sim 的机器人学习框架 |
| ROS 2 | Jazzy | LTS 版本，Python 3.12 |
| Python（Isaac 端） | 3.11 | conda 环境 `env_isaaclab` |
| Python（Jazzy 端） | 3.12 | 系统 Python |
| RMW | rmw_fastrtps_cpp | DDS 中间件实现 |

### 2.2 环境变量

Isaac 终端的环境变量（由 `run_official_bridge.sh` 自动设置）：

```bash
export ROS_DISTRO=jazzy
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
export LD_LIBRARY_PATH=<Isaac Sim ros2 bridge>/jazzy/lib
unset PYTHONPATH    # 关键！隔离 Python 3.11 与 Jazzy
```

Jazzy 终端的环境变量：

```bash
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

### 2.3 Isaac Sim 官方 Bridge 扩展启用

在 Python 脚本中启用官方 ROS 2 Bridge：

```python
from isaacsim.core.utils.extensions import enable_extension
enable_extension("isaacsim.ros2.bridge")
```

如果本机 Isaac Sim 使用旧扩展名，可 fallback：

```python
try:
    enable_extension("isaacsim.ros2.bridge")
except Exception:
    enable_extension("omni.isaac.ros2_bridge")
```

### 2.4 IsaacLab 启动顺序（必须遵守）

IsaacLab standalone 脚本必须按以下顺序初始化，否则 Kit/扩展初始化会出错：

```python
from isaaclab.app import AppLauncher

# 1. 先创建 AppLauncher
parser = argparse.ArgumentParser()
AppLauncher.add_app_launcher_args(parser)
args_cli = parser.parse_args()
app_launcher = AppLauncher(args_cli)
simulation_app = app_launcher.app

# 2. simulation_app 创建后才能导入 omni.* / isaaclab.*
import torch
import isaaclab.sim as sim_utils
from isaaclab.sim import SimulationContext
```

**禁止**在 `simulation_app` 创建前导入 `omni.*`、`isaaclab.sim`、`isaaclab.assets`。

---

## 3. USD 场景模型的导入

### 3.1 场景 USD 文件

项目中的场景 USD 文件位于 `simulated_world/usd/warehouse.usda`，是一个纯环境场景，包含：

- `/Environment/warehouse_multiple_shelves` — 仓库货架环境
- `/Environment/defaultLight` — 场景灯光

> **重要**：场景 USD **不包含**机器人模型。机器人 USD 位于 `simulated_world/robot/r1_pro/r1_pro.usd`，通过代码在运行时导入（详见[教程四](./Tutorial_04_通过代码单独导入机器人模型.md)）。这种分离方式更符合 Isaac Lab 官方范式，也更容易调试物理配置。

### 3.2 加载世界场景

使用 `omni.usd` 打开 USD 场景：

```python
def open_world_stage(world_usd: str) -> None:
    usd_path = Path(world_usd).expanduser().resolve()
    if not usd_path.is_file():
        raise FileNotFoundError(f"World USD does not exist: {usd_path}")
    import omni.usd
    context = omni.usd.get_context()
    if context.open_stage(str(usd_path)) is False or context.get_stage() is None:
        raise RuntimeError(f"Failed to open USD stage: {usd_path}")
```

**关键参数：**
- `--world-usd`：场景 USD 路径，默认 `simulated_world/usd/world.usd`

### 3.3 添加地面

场景加载后，需要添加物理地面：

```python
ground_cfg = sim_utils.GroundPlaneCfg(
    physics_material=sim_utils.RigidBodyMaterialCfg(
        static_friction=0.2,
        dynamic_friction=0.2,
        friction_combine_mode="max",
    )
)
ground_cfg.func("/World/defaultGroundPlane", ground_cfg)
```

### 3.4 自定义 USD 场景的制作要点

如果要制作自己的 USD 场景：

1. **使用 NVIDIA Omniverse / USD 编辑器**创建 `.usd` 或 `.usda` 文件
2. **Prim 路径命名规范**：建议使用 `/Environment/` 作为根路径，如 `/Environment/warehouse`、`/Environment/objects/table`
3. **碰撞体**：为需要物理交互的物体添加 `UsdPhysics.CollisionAPI`
4. **材质**：可绑定物理材质控制摩擦系数
5. **参考**：可使用 `sim_utils.UsdFileCfg` 引用外部 USD：

```python
sim_utils.UsdFileCfg(usd_path="/path/to/scene.usd").func("/World/Scene", cfg, translation=(0, 0, 0))
```

---

## 4. 机器人模型的导入

> **两种方式的选择**：机器人模型可以通过两种方式进入仿真：
> - **方式 A：嵌入场景 USD** — 机器人 prim 已在 `world.usd` 中，代码用 `spawn=None`
> - **方式 B：代码单独导入** — 机器人 USD 独立存放，代码用 `spawn=UsdFileCfg(...)` 加载
>
> **项目当前使用方式 B**（代码单独导入），原因见[教程四](./Tutorial_04_通过代码单独导入机器人模型.md)的详细分析。

### 4.1 机器人模型文件结构

项目中 R1 Pro 机器人的文件位于 `simulated_world/robot/r1_pro/`：

```
robot/r1_pro/
├── r1_pro.usd                    # 顶层 USD（二进制）
├── r1_pro.urdf                   # URDF 源文件（SolidWorks 导出）
├── config.yaml                   # UrdfConverter 配置
├── configuration/
│   ├── r1_pro_base.usd           # 基础配置层
│   ├── r1_pro_robot.usd          # 机器人结构层
│   ├── r1_pro_physics.usd        # 物理属性层
│   └── r1_pro_sensor.usd         # 传感器层
└── meshes/                       # STL 网格文件（~34 个）
```

### 4.2 URDF → USD 转换

R1 Pro 的 USD 是通过 Isaac Sim 内置的 `UrdfConverter` 从 URDF 生成的（2026-07-23）。转换配置 `config.yaml`：

```yaml
asset_path: /home/robot/LLM-as-BT-Planner/simulated_world/robot/r1_pro/r1_pro.urdf
usd_dir: /home/robot/LLM-as-BT-Planner/simulated_world/robot/r1_pro
usd_file_name: r1_pro.usd
force_usd_conversion: true
make_instanceable: true
fix_base: false
merge_fixed_joints: true
joint_drive:
  drive_type: force
  target_type: position
  gains:
    stiffness: 100.0
    damping: 1.0
collider_type: convex_hull
self_collision: false
```

### 4.3 机器人 Prim 路径

机器人 USD 的默认 prim 为 **`/R1_Pro`**（在 `r1_pro.usd` 中设置），`ArticulationRootAPI` 在其子 prim `/R1_Pro/base_link` 上。在 `r1_pro_bridge_config.py` 中：

```python
ROBOT_PRIM_PATH = "/R1_Pro"  # USD 默认 prim，ArticulationCfg.spawn 会在这里创建引用
```

IsaacLab 的 `ArticulationCfg` 在 `spawn` 解析后，会用 `prim_path` 找到第一个匹配的 prim，然后搜索其子 prim 中带有 `ArticulationRootAPI` 的作为 articulation root。所以 `ROBOT_PRIM_PATH` 必须指向 USD 的默认 prim（`/R1_Pro`），而不是 articulation root 本身（`/R1_Pro/base_link`）。

### 4.4 创建 Articulation（代码导入方式）

```python
from isaaclab.assets import Articulation, ArticulationCfg
from isaaclab.actuators import ImplicitActuatorCfg

# 通过代码导入独立的机器人 USD 文件
spawn_cfg = sim_utils.UsdFileCfg(
    usd_path="simulated_world/robot/r1_pro/r1_pro.usd",
    rigid_props=sim_utils.RigidBodyPropertiesCfg(
        disable_gravity=False,
        max_depenetration_velocity=1.0,
    ),
    articulation_props=sim_utils.ArticulationRootPropertiesCfg(
        enabled_self_collisions=False,
        solver_position_iteration_count=32,
        solver_velocity_iteration_count=8,
    ),
)

robot = Articulation(
    cfg=ArticulationCfg(
        prim_path="/R1_Pro",  # USD 默认 prim
        spawn=spawn_cfg,
        init_state=ArticulationCfg.InitialStateCfg(
            pos=(0.0, 0.0, 0.0),
            joint_pos={".*": 0.0},
            joint_vel={".*": 0.0},
        ),
        actuators={
            "steering": ImplicitActuatorCfg(...),
            "wheels": ImplicitActuatorCfg(...),
            "torso": ImplicitActuatorCfg(...),
            "arms": ImplicitActuatorCfg(...),
            "grippers": ImplicitActuatorCfg(...),
        },
    )
)
```

### 4.5 关节清单（26 个关节）

| 类别 | 关节名称 | 类型 | 参数 |
| --- | --- | --- | --- |
| 3 舵向关节 | `servo_joint1/2/3` | revolute | ±π/2, effort 44, vel 3.1416 |
| 3 轮关节 | `wheel_joint1/2/3` | continuous | — |
| 4 躯干关节 | `torso_joint1/2/3/4` | revolute | — |
| 6 左臂关节 | `left_arm_joint1-6` | revolute | — |
| 6 右臂关节 | `right_arm_joint1-6` | revolute | — |
| 2 左夹爪 | `left_gripper_axis1/2` | prismatic | 0–0.05 |
| 2 右夹爪 | `right_gripper_axis1/2` | prismatic | 0–0.05 |

### 4.6 驱动器（Actuator）配置

| 驱动器组 | 关节 | stiffness | damping | effort_limit | velocity_limit |
| --- | --- | --- | --- | --- | --- |
| steering | servo_joint1-3 | 1200 | 80 | 500 | π |
| wheels | wheel_joint1-3 | 0 | 100 | 120 | 200 |
| torso | torso_joint1-4 | 3000 | 200 | 400 | — |
| arms | left/right_arm_joint1-6 | 400 | 80 | 40 | — |
| grippers | L/R gripper_axis1-2 | 1000 | 50 | 100 | — |

### 4.7 轮地接触配置

这是一个关键步骤！导入的三角形网格碰撞体难以被覆盖，因此**禁用导入的碰撞体**，替换为解析圆柱碰撞体：

```python
def configure_wheel_ground_contact(robot_prim_path: str) -> None:
    # 1. 创建高摩擦材料（摩擦系数必须足够高，否则 80 kg 机器人无法产生足够的偏航力矩）
    material_path = "/World/PhysicsMaterials/r1_pro_high_grip"
    wheel_ground_material = sim_utils.RigidBodyMaterialCfg(
        static_friction=1.0,
        dynamic_friction=0.95,
        friction_combine_mode="max",
        restitution=0.0,
    )
    wheel_ground_material.func(material_path, wheel_ground_material)

    # 2. 禁用导入的三角形网格碰撞体（需要递归禁用所有后代）
    collision_paths = [
        f"{robot_path}/base_link/collisions",
        *[f"{robot_path}/servo_link{i}/collisions" for i in range(1, 4)],
        *[f"{robot_path}/wheel_link{i}/collisions" for i in range(1, 4)],
    ]
    for collision_path in collision_paths:
        prim = stage.GetPrimAtPath(collision_path)
        if not prim.IsValid():
            continue
        prim.SetActive(False)
        for descendant in stage.TraverseAtPath(collision_path):
            if descendant.HasAPI(UsdPhysics.CollisionAPI):
                UsdPhysics.CollisionAPI(descendant).GetCollisionEnabledAttr().Set(False)
                descendant.SetActive(False)

    # 3. 添加圆柱碰撞体（中心在 wheel_link 原点，z=0）
    for wheel_index in range(1, 4):
        cylinder_cfg = sim_utils.CylinderCfg(
            radius=0.07,          # WHEEL_RADIUS
            height=0.0554,        # WHEEL_COLLISION_HEIGHT
            axis="Z",
            collision_props=sim_utils.CollisionPropertiesCfg(collision_enabled=True),
        )
        # 关键：圆柱中心必须在 wheel_link 原点（z=0），与视觉网格对齐
        cylinder_cfg.func(cylinder_path, cylinder_cfg, translation=(0, 0, 0))

        # 4. 绑定物理材料
        sim_utils.bind_physics_material(cylinder_mesh_path, material_path)
```

> **物理参数调试经验**：
>
> | 问题现象 | 根因 | 修复 |
> | --- | --- | --- |
> | 原地旋转时 `/odom.angular.z` 只有目标值的 1/10，车体侧倾（quaternion x 持续变大） | 摩擦系数过低（0.2），轮地接触力不足 | 摩擦系数提升到 0.95/1.0 |
> | 圆柱碰撞体偏移导致轮子悬空或穿地 | 圆柱中心错误地放在 `z=-H/2` | 圆柱中心放在 `z=0`（wheel_link 原点） |
> | 车体在高摩擦下晃动/不稳定 | 求解器迭代次数不足 | 位置迭代 32 次，速度迭代 8 次 |
> | 轮速执行器无法跟踪目标速度 | 速度环增益（damping）过低 | wheel actuator damping 提升到 100 |

### 4.8 舵向关节驱动属性覆盖

```python
def configure_steering_drives(robot_prim_path: str) -> None:
    drive_cfg = sim_utils.JointDrivePropertiesCfg(
        drive_type="force",
        max_effort=STEERING_MAX_EFFORT,     # 500
        max_velocity=STEERING_MAX_VELOCITY,  # π
        stiffness=STEERING_STIFFNESS,        # 1200
        damping=STEERING_DAMPING,            # 80
    )
    for joint_name in STEERING_JOINTS:
        joint_path = f"{robot_path}/joints/{joint_name}"
        sim_utils.modify_joint_drive_properties(joint_path, drive_cfg)
```

### 4.9 机器人初始化姿态

```python
def initialize_robot(robot: Articulation) -> None:
    positions = robot.data.default_joint_pos.clone()
    velocities = torch.zeros_like(robot.data.default_joint_vel)
    name_to_id = {name: index for index, name in enumerate(robot.joint_names)}
    for name, position in HOME_JOINT_POSITIONS.items():
        positions[:, name_to_id[name]] = position
    robot.write_joint_state_to_sim(positions, velocities)
    robot.set_joint_position_target(positions)
    robot.set_joint_velocity_target(velocities)
    robot.write_data_to_sim()
```

HOME_JOINT_POSITIONS 定义了初始姿态：舵向/轮关节归零，躯干进入低重心导航姿态 `(1.74, -2.70, -0.96, 0.0)`，双臂保持中立 `(±1.56, 2.94, -2.54, 0, 0, 0)`，夹爪微张 `0.02`。

---

## 5. 物理与渲染配置

### 5.1 仿真上下文配置

```python
sim = SimulationContext(
    sim_utils.SimulationCfg(
        device=args_cli.device,  # 默认 "cpu"，可用 --device 覆盖
        physx=sim_utils.PhysxCfg(
            min_velocity_iteration_count=2,
            enable_external_forces_every_iteration=True,
        ),
    )
)
sim.set_camera_view([2.5, -2.5, 2.0], [0.0, 0.0, 0.6])
```

### 5.2 相机传感器（RGB-D）

```python
camera = Camera(
    cfg=CameraCfg(
        prim_path="/Environment/r1_pro/torso_link4/ros_camera",
        update_period=1.0 / args.cli.sensor_rate,  # 默认 10Hz
        height=480,
        width=640,
        data_types=["rgb", "distance_to_image_plane", "semantic_segmentation"],
        spawn=sim_utils.PinholeCameraCfg(
            focal_length=2.12,
            horizontal_aperture=3.8,
            focus_distance=4.0,
            clipping_range=(0.1, 20.0),
        ),
        offset=CameraCfg.OffsetCfg(
            pos=(0.042393, 0.06, 0.4753),
            rot=(...),  # 20° pitch 四元数
            convention="ros",
        ),
    )
)
```

> **注意**：当前相机已创建并通过 `camera.update(dt)` 更新，但尚未接入官方 `ROS2CameraHelper` 进行 DDS 发布（Phase 3 工作）。

### 5.3 激光雷达

```python
lidar = MultiMeshRayCaster(
    cfg=MultiMeshRayCasterCfg(
        prim_path=args_cli.robot_prim_path,
        update_period=1.0 / args.cli.sensor_rate,
        offset=MultiMeshRayCasterCfg.OffsetCfg(pos=(0.0, 0.0, 0.35)),
        mesh_prim_paths=[...],
        ray_alignment="base",
        pattern_cfg=patterns.LidarPatternCfg(
            channels=1,
            vertical_fov_range=(0.0, 0.0),
            horizontal_fov_range=(-180.0, 180.0),
            horizontal_res=0.5,
        ),
        max_distance=20.0,
    )
)
```

> **重要**：此 `MultiMeshRayCaster` **不是 RTX LiDAR**，不能直接接入官方 `ROS2RtxLidarHelper`。Phase 3 需要建立真正的 RTX LiDAR。

### 5.4 命令行参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `--world-usd` | `simulated_world/usd/world.usd` | 场景 USD 路径 |
| `--robot-prim-path` | `/Environment/r1_pro/base_link` | 机器人 prim 路径 |
| `--sensor-rate` | `10.0` | 传感器更新频率 (Hz) |
| `--exit-after-steps` | `0` | 运行指定步数后退出（0=持续运行） |
| `--camera-width/height` | `640/480` | 相机分辨率 |
| `--disable-rgbd` | `False` | 禁用 RGB-D 相机 |
| `--disable-lidar` | `False` | 禁用 LiDAR |
| `--lidar-mesh-prim` | `/Environment/warehouse_multiple_shelves` | LiDAR 射线投射目标 |
| `--headless` | `False` | 无头模式运行 |
| `--device` | `cpu` | 仿真设备 |

---

## 6. 仿真器提供的接口清单

### 6.1 已验收的 Bridge 接口（Phase 1）

| 方向 | Topic | 类型 | 官方节点 | 说明 |
| --- | --- | --- | --- | --- |
| Isaac → ROS | `/clock` | `rosgraph_msgs/msg/Clock` | `ROS2PublishClock` | 仿真时间源 |
| Isaac → ROS | `/joint_states` | `sensor_msgs/msg/JointState` | generic `ROS2Publisher` | 26 关节状态 + 仿真时间戳 |
| Isaac → ROS | `/odom` | `nav_msgs/msg/Odometry` | `ROS2PublishOdometry` | 根位姿 + 线/角速度 |
| ROS → Isaac | `/r1_pro/joint_command` | `sensor_msgs/msg/JointState` | `ROS2SubscribeJointState` → `IsaacArticulationController` | 底层关节命令 |

### 6.2 Phase 2 实现的接口

| 方向 | Topic | 类型 | 说明 |
| --- | --- | --- | --- |
| ROS → Isaac | `/cmd_vel` | `geometry_msgs/msg/Twist` | Nav2 标准底盘命令 |
| ROS → Isaac | `/r1_pro/steering_joint_command` | `sensor_msgs/msg/JointState` | 舵向位置命令 |
| ROS → Isaac | `/r1_pro/wheel_joint_command` | `sensor_msgs/msg/JointState` | 轮速命令 |
| ROS → Isaac | `/r1_pro/joint_command` | `sensor_msgs/msg/JointState` | 基础关节命令 |
| ROS → Isaac | `/r1_pro/posture/command` | `std_msgs/msg/String` | 姿态选择 |
| ROS → Isaac | `/r1_pro/joint_trajectory` | `trajectory_msgs/msg/JointTrajectory` | 关节轨迹 |
| Isaac → ROS | `/r1_pro/bridge/health` | `std_msgs/msg/String` | 健康状态 JSON |
| Isaac → ROS | `/tf`, `/tf_static` | `tf2_msgs/msg/TFMessage` | 坐标变换 |

### 6.3 Phase 3+ 规划接口（骨架已实现，未运行时验证）

| 方向 | Topic | 类型 | 说明 |
| --- | --- | --- | --- |
| Isaac → ROS | `/scan` | `sensor_msgs/msg/LaserScan` | Nav2 costmap 和避障 |
| Isaac → ROS | `/r1_pro/camera/color/image_raw` | `sensor_msgs/msg/Image` | 目标识别 |
| Isaac → ROS | `/r1_pro/camera/depth/image_raw` | `sensor_msgs/msg/Image` | 3-D 定位 |
| Isaac → ROS | `/r1_pro/camera/color/camera_info` | `sensor_msgs/msg/CameraInfo` | 深度反投影 |
| ROS → Isaac | `FollowJointTrajectory` | `control_msgs/action/FollowJointTrajectory` | 机械臂轨迹控制 |

### 6.4 TF 坐标变换约定

```
odom → base_link → robot links → camera/laser
```

- `odom → base_link`：由 `odom_tf_broadcaster.py` 发布（因为 Bridge 不直接发布此 TF）
- `base_link → robot links`：由 `robot_state_publisher` 根据 `/joint_states` 发布

### 6.5 自定义 Action 接口（`r1_interfaces`）

| Action | 说明 |
| --- | --- |
| `NavigateToNamedPlace` | 导航到语义地点 |
| `Pick` | 抓取目标 |
| `Place` | 放置到目标位姿 |
| `DetectObjects` | 目标检测 |
| `ExecuteTask` | 执行 LLM 计划 |

### 6.6 Fabric OmniGraph 节点

仿真器通过 `/R1ProRos2Graph` Fabric 图创建以下官方节点：

| 节点名 | 类型 | 功能 |
| --- | --- | --- |
| `OnPlaybackTick` | `omni.graph.action.OnPlaybackTick` | 每帧触发 |
| `ReadSimTime` | `isaacsim.core.nodes.IsaacReadSimulationTime` | 读取仿真时间 |
| `PublishClock` | `isaacsim.ros2.bridge.ROS2PublishClock` | 发布 `/clock` |
| `SubscribeJointState` | `isaacsim.ros2.bridge.ROS2SubscribeJointState` | 订阅关节命令 |
| `ArticulationController` | `isaacsim.core.nodes.IsaacArticulationController` | 执行关节控制 |
| `SubscribeSteeringJointState` | `isaacsim.ros2.bridge.ROS2SubscribeJointState` | 订阅舵向命令 |
| `SteeringController` | `isaacsim.core.nodes.IsaacArticulationController` | 执行舵向控制 |
| `SubscribeWheelJointState` | `isaacsim.ros2.bridge.ROS2SubscribeJointState` | 订阅轮速命令 |
| `WheelController` | `isaacsim.core.nodes.IsaacArticulationController` | 执行轮速控制 |
| `PublishJointState` | `isaacsim.ros2.bridge.ROS2Publisher` | 发布 `/joint_states` |
| `PublishOdometry` | `isaacsim.ros2.bridge.ROS2PublishOdometry` | 发布 `/odom` |

**重要**：Isaac Python 只写 Fabric 属性（`update_usd=False`），实际的 ROS 序列化和 DDS 发布由官方 C++ 节点完成。

---

## 7. 启动仿真器

### 7.1 Isaac 终端（不要 source 系统 Jazzy！）

```bash
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh --headless --disable-rgbd --disable-lidar
```

需要界面时去掉 `--headless`。

### 7.2 Jazzy 终端

```bash
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp

# 检查端点和数据
ros2 topic list -t
ros2 topic info -v /clock
ros2 topic info -v /joint_states
ros2 topic info -v /odom
ros2 topic echo --once /joint_states
ros2 topic echo --once /odom
```

### 7.3 安全的单关节闭环测试

```bash
ros2 topic pub --once /r1_pro/joint_command sensor_msgs/msg/JointState \
  "{name: [left_arm_joint1], position: [1.40]}"
ros2 topic echo --once /joint_states --field position
```

### 7.4 构建和启动外部 ROS 包

```bash
cd /home/robot/LLM-as-BT-Planner
source /opt/ros/jazzy/setup.bash
colcon build --base-paths src --symlink-install --packages-select \
  r1_interfaces ros2_bridge r1_pro_control r1_navigation \
  r1_perception r1_manipulation r1_task_manager r1_bringup
source install/setup.bash
ros2 launch r1_bringup system.launch.py publish_odom_tf:=true
```

---

## 8. 常见问题与排错

### 8.1 Python ABI 冲突

**症状**：`ImportError` 或 `rclpy` 导入失败

**原因**：Isaac Python 3.11 与 Jazzy `rclpy` Python 3.12 冲突

**解决**：确保 Isaac 终端 `unset PYTHONPATH`，不要 source `/opt/ros/jazzy/setup.bash`

### 8.2 OmniGraph 节点端口名错误

**症状**：`RuntimeError` 或节点创建失败

**原因**：Isaac Sim 版本升级导致节点属性名变化

**解决**：不要臆造 OmniGraph 节点属性，必须从当前安装的节点 schema 或官方示例确认端口名

### 8.3 TF 冲突

**症状**：RViz 中 TF 抖动或多个发布者

**原因**：同一 TF 有多个发布者

**解决**：确保 `publish_odom_tf=true`（因为 Bridge 不直接发布 `odom → base_link`），`robot_state_publisher` 只发布 `base_link` 以下的关节 TF

### 8.4 轮地接触失效

**症状**：机器人穿地或轮子打滑

**原因**：导入的三角形网格碰撞体未被正确禁用

**解决**：检查 `configure_wheel_ground_contact()` 是否正确替换为圆柱碰撞体

### 8.6 原地旋转时车体侧倾 / 偏航力矩不足

**症状**：原地旋转时 `/odom.angular.z` 远低于目标值，车体 quaternion x 分量持续变大

**原因**：三个独立的物理问题叠加：
1. 摩擦系数过低（默认 0.2），轮胎无法产生足够的地面作用力
2. 圆柱碰撞体中心偏移（`z=-H/2` 而非 `z=0`），导致接触面与视觉不一致
3. 求解器迭代次数不足（默认 4/0），高摩擦下接触不稳定

**解决**：
- 摩擦系数提升到 `static=1.0 / dynamic=0.95`
- 圆柱碰撞体中心放在 `z=0`（wheel_link 原点）
- 求解器迭代次数：`position=32, velocity=8`
- PhysX `min_position_iteration_count=8, min_velocity_iteration_count=4`
- 轮速执行器 `damping=100`（速度环增益）

### 8.5 仿真器启动顺序错误

**症状**：Kit/扩展初始化错误

**原因**：在 `simulation_app` 创建前导入了 `omni.*` 等模块

**解决**：严格遵守 2.4 节的启动顺序

### 8.6 常见错误接口黑名单

| 错误做法 | 正确做法 |
| --- | --- |
| `from omni.isaac.core import World` | 使用 `isaaclab.sim.SimulationContext` |
| `from omni.isaac.core.robots import Robot` | 使用 `isaaclab.assets.Articulation` |
| `robot.get_joint_velocities()` | `robot.data.joint_vel` |
| `robot.set_joint_velocities(...)` | `robot.set_joint_velocity_target(...)` |
| `rclpy.spin_some(node)` | `rclpy.spin_once(node, timeout_sec=0.0)` |
| `omni.isaac.core.objects.DynamicCuboid` | `sim_utils.CuboidCfg` |

---

## 关键文件索引

| 路径 | 作用 |
| --- | --- |
| `simulated_world/run_official_bridge.sh` | Isaac Bridge 启动入口（环境隔离） |
| `simulated_world/isaac_sim_core.py` | 场景、Articulation、传感器和主循环（代码导入机器人） |
| `simulated_world/r1_pro_bridge_config.py` | prim 路径、关节名、初始姿态和底盘常量 |
| `simulated_world/usd/warehouse.usda` | 纯环境场景资产（不含机器人） |
| `simulated_world/robot/r1_pro/r1_pro.urdf` | 机器人 URDF 源文件 |
| `simulated_world/robot/r1_pro/r1_pro.usd` | 独立的机器人 USD 模型 |
| `src/ros2_bridge/isaac_graph.py` | 官方 C++ Bridge Fabric 图与状态注入 |
| `src/ros2_bridge/src/isaac_bridge_adapter.cpp` | Jazzy rclcpp 健康检查和命令适配 |
| `src/r1_bringup/launch/system.launch.py` | 系统启动文件 |
| `docs/IsaacLab_Interface_Guide.md` | IsaacLab 接口约束指南 |

---

> **返回总览**：[教程一：Isaac Sim 联合 ROS 2 完整仿真流程](./Tutorial_01_IsaacSim联合ROS2完整仿真流程.md)
>
> **下一步**：阅读[教程三：通过 ROS Bridge 连接 ROS 2 Jazzy 并实现控制](./Tutorial_03_ROS_Bridge连接与控制.md)，了解导入机器人后如何联通 ROS 2 系统并实现实际控制。