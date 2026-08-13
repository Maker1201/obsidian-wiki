---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/RU2adZD3so1hFixpo8kcp2PDn9b
---
# 教程四：通过代码单独导入机器人模型的完整流程

> 本教程承接[教程二](./Tutorial_02_导入USD场景与机器人模型.md)第 4 章的讨论，详细介绍**项目当前使用的标准做法**：把机器人 USD 与场景 USD 分离，通过 `spawn=UsdFileCfg(...)` 在代码中单独导入机器人模型。
>
> 这是 Isaac Lab 官方推荐的标准范式，具有更好的模块化、可复用性和可配置性。项目自 2026-07-28 起已从此方式切换到代码导入。

---

## 目录

1. [为什么要代码单独导入](#1-为什么要代码单独导入)
2. [整体流程概览](#2-整体流程概览)
3. [第一步：准备独立的机器人 USD 文件](#3-第一步准备独立的机器人-usd-文件)
4. [第二步：准备纯环境的场景 USD](#4-第二步准备纯环境的场景-usd)
5. [第三步：编写代码导入机器人](#5-第三步编写代码导入机器人)
6. [第四步：配置驱动器（Actuators）](#6-第四步配置驱动器actuators)
7. [第五步：配置碰撞体与物理材质](#7-第五步配置碰撞体与物理材质)
8. [第六步：配置根物理属性与初始化姿态](#8-第六步配置根物理属性与初始化姿态)
9. [第七步：完整的可运行示例](#9-第七步完整的可运行示例)
10. [与嵌入场景方式的对比](#10-与嵌入场景方式的对比)
11. [最佳实践与注意事项](#11-最佳实践与注意事项)

---

## 1. 为什么要代码单独导入

### 1.1 嵌入场景 USD 的问题

在旧方案中，`world.usd` 包含了机器人 prim（`/Environment/r1_pro/...`），代码用 `spawn=None` 告诉 IsaacLab"机器人已经在场景里了"。

```python
# 旧做法：spawn=None，因为机器人已在 world.usd 中
ArticulationCfg(
    prim_path="/Environment/r1_pro/base_link",
    spawn=None,
    actuators={...},
)
```

这带来一个直接后果：**导入的 USD 属性往往不符合仿真需要，代码不得不事后"打补丁"**：

| 补丁代码 | 原因 |
| --- | --- |
| `configure_wheel_ground_contact()` | 导入的三角形网格碰撞体不适合物理仿真，必须禁用并替换为圆柱碰撞体 |
| `configure_steering_drives()` | 导入的关节驱动属性（stiffness/damping）不符合实际控制需求，必须覆盖 |

这些补丁能用，但**脆弱**——每次重新导出 USD 都可能需要重新调试这些参数。

### 1.2 代码单独导入的优势

```
场景 USD（warehouse.usd）     机器人 USD（r1_pro.usd）
        │                            │
        └────────┬───────────────────┘
                 │
         代码中 spawn 合并
                 │
        ┌────────▼────────┐
        │  IsaacLab Stage  │
        │  /World/Scene    │
        │  /World/Robot    │  ← 代码控制位姿、朝向
        └──────────────────┘
```

| 优势 | 说明 |
| --- | --- |
| **模块化** | 场景和机器人各自独立制作、版本管理 |
| **可复用** | 同一份机器人 USD 可被多个场景引用 |
| **可配置** | 所有驱动器/碰撞体参数集中在 `ArticulationCfg` 中声明 |
| **可替换** | 换机器人只需改 `usd_path`，甚至可运行时动态选择 |
| **符合官方范式** | IsaacLab 教程和 `isaaclab_assets` 预置机器人均采用此方式 |

---

## 2. 整体流程概览

```
┌──────────────────────────────────────────────────────────────────┐
│  准备阶段                                                        │
│                                                                  │
│  1. 机器人 USD 文件（r1_pro.usd）                                │
│     ├── 从 URDF 通过 UrdfConverter 转换                          │
│     ├── 或从 SolidWorks/Blender 导出                             │
│     └── 确保关节命名、层级结构正确                                │
│                                                                  │
│  2. 场景 USD 文件（warehouse.usd）                               │
│     ├── 只含环境（货架、墙壁、地面等）                            │
│     └── 不含机器人                                                │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────┐
│  代码阶段                                                        │
│                                                                  │
│  3. open_world_stage("warehouse.usd")   → 打开纯环境场景         │
│  4. add_ground_plane()                  → 添加物理地面           │
│  5. create_robot()                      → spawn 机器人 USD       │
│     ├── spawn=UsdFileCfg(usd_path=...)                           │
│     ├── prim_path="/World/Robot"                                 │
│     ├── translation=(x, y, 0)                                    │
│     └── actuators={...}                                          │
│  6. sim.reset()                         → 初始化物理              │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. 第一步：准备独立的机器人 USD 文件

### 3.1 从 URDF 转换（推荐）

Isaac Sim 内置 `UrdfConverter` 扩展，可将 URDF 转为 USD。项目中 `robot/r1_pro/config.yaml` 就是转换配置：

```yaml
asset_path: /path/to/r1_pro.urdf        # URDF 源文件
usd_dir: /path/to/output                # 输出目录
usd_file_name: r1_pro.usd               # 输出文件名
force_usd_conversion: true              # 强制重新转换
make_instanceable: true                 # 支持实例化
fix_base: false                         # 不固定底座（移动机器人）
merge_fixed_joints: true                # 合并固定关节
joint_drive:
  drive_type: force                     # 力驱动模式
  target_type: position                 # 位置目标
  gains:
    stiffness: 100.0
    damping: 1.0
collider_type: convex_hull              # 碰撞体类型
self_collision: false                   # 禁用自碰撞
```

在 Isaac Sim 中执行转换：

```python
from isaacsim.asset.importer.urdf import UrdfConverter
from isaacsim.asset.importer.urdf._urdf import ImportConfig

config = ImportConfig.Create()
config.set_asset_path("/path/to/r1_pro.urdf")
config.set_usd_dir("/path/to/output")
config.set_usd_file_name("r1_pro.usd")
config.set_force_usd_conversion(True)
config.set_make_instanceable(True)
config.set_fix_base(False)
config.set_merge_fixed_joints(True)
config.set_drive_type("force")
config.set_target_type("position")
config.set_stiffness(100.0)
config.set_damping(1.0)
config.set_collider_type("convex_hull")
config.set_self_collision(False)

urdf = UrdfConverter(config)
urdf.import_asset()
```

### 3.2 机器人 USD 的内部结构

转换后的 `r1_pro.usd` 应包含：

```
r1_pro.usd
├── base_link                        # 根链接（Articulation Root）
│   ├── collisions/                  # 碰撞体
│   ├── visuals/                     # 视觉网格
│   ├── servo_link1/                 # 舵向模块 1
│   │   ├── collisions/
│   │   ├── wheel_link1/             # 轮子
│   │   │   ├── collisions/
│   │   │   └── visuals/
│   │   └── ...
│   ├── servo_link2/
│   ├── servo_link3/
│   ├── torso_link1/                 # 躯干
│   │   ├── torso_link2/
│   │   │   ├── torso_link3/
│   │   │   │   ├── torso_link4/
│   │   │   │   │   ├── ros_camera/  # 相机
│   │   │   │   │   ├── left_arm_link1/ ...
│   │   │   │   │   └── right_arm_link1/ ...
│   └── ...
└── joints/                          # 关节定义
    ├── servo_joint1/                # 舵向关节
    ├── wheel_joint1/                # 轮关节
    ├── torso_joint1/                # 躯干关节
    └── ...
```

### 3.3 关键检查清单

| 检查项 | 说明 |
| --- | --- |
| Articulation Root 正确 | `base_link` 必须有 `ArticulationRootAPI` |
| 关节命名一致 | 与 URDF 中的 `joint name` 完全匹配 |
| 关节类型正确 | revolute / continuous / prismatic 与 URDF 一致 |
| 层级结构完整 | 所有 link 通过 joint 正确连接 |
| 网格文件存在 | 引用的 STL/DAE 文件路径正确 |

---

## 4. 第二步：准备纯环境的场景 USD

### 4.1 场景 USD 的内容

场景 USD 只包含**环境物体**，不含机器人：

```
warehouse.usd
├── Environment/
│   ├── warehouse_multiple_shelves/   # 货架
│   ├── walls/                        # 墙壁
│   ├── floor/                        # 地板（视觉层）
│   └── objects/                      # 其他物体
└── World/                            # 世界设置
```

### 4.2 从现有场景中移除机器人

如果已有包含机器人的完整 USD，可以：

1. **在 Omniverse 中编辑**：打开 USD → 删除 `/Environment/r1_pro` prim → 另存为 `warehouse.usd`
2. **用 usdlib 脚本移除**：

```python
from pxr import Sdf, Usd

stage = Usd.Stage.Open("world_with_robot.usd")
prim = stage.GetPrimAtPath("/Environment/r1_pro")
if prim.IsValid():
    stage.RemovePrim("/Environment/r1_pro")
stage.Save()
stage.Export("warehouse.usd")
```

### 4.3 场景 USD 的注意事项

| 要点 | 说明 |
| --- | --- |
| 保留碰撞体 | 环境物体的碰撞体要保留，否则机器人会穿过 |
| 物理材质 | 地面摩擦系数建议在 USD 中预设，也可在代码中覆盖 |
| 灯光 | 场景 USD 中建议包含灯光设置，避免代码中重新配置 |
| 单位 | 确保使用米制单位，与机器人 USD 一致 |

---

## 5. 第三步：编写代码导入机器人

### 5.1 核心 API

IsaacLab 提供 `sim_utils.UsdFileCfg` 来引用外部 USD 文件：

```python
import isaaclab.sim as sim_utils

robot_usd_cfg = sim_utils.UsdFileCfg(
    usd_path="/path/to/r1_pro.usd",     # 机器人 USD 文件路径
)
```

然后在 `ArticulationCfg.spawn` 中使用它：

```python
from isaaclab.assets import Articulation, ArticulationCfg

robot_cfg = ArticulationCfg(
    prim_path="/World/Robot",            # 机器人在场景中的路径
    spawn=sim_utils.UsdFileCfg(
        usd_path="/path/to/r1_pro.usd",
    ),
    init_state=ArticulationCfg.InitialStateCfg(
        pos=(1.0, 2.0, 0.0),             # 初始位置（可选）
        rot=(1.0, 0.0, 0.0, 0.0),        # 初始朝向四元数（可选）
    ),
    actuators={...},
)
robot = Articulation(cfg=robot_cfg)
```

### 5.2 完整导入流程

```python
def main():
    # 1. 启用 Bridge 扩展
    enable_extension("isaacsim.ros2.bridge")

    # 2. 打开纯环境场景
    open_world_stage("usd/warehouse.usd")

    # 3. 添加物理地面
    ground_cfg = sim_utils.GroundPlaneCfg(
        physics_material=sim_utils.RigidBodyMaterialCfg(
            static_friction=0.2,
            dynamic_friction=0.2,
            friction_combine_mode="max",
        )
    )
    ground_cfg.func("/World/defaultGroundPlane", ground_cfg)

    # 4. 创建仿真上下文
    sim = SimulationContext(SimulationCfg(device="cpu"))
    sim.set_camera_view([2.5, -2.5, 2.0], [0.0, 0.0, 0.6])

    # 5. 通过代码导入机器人
    robot = create_robot()

    # 6. 重置仿真
    sim.reset()
    robot.reset()

    # 7. 初始化机器人姿态
    initialize_robot(robot)

    # 8. 主循环
    while simulation_app.is_running():
        sim.step()
        robot.update(dt)
```

---

## 6. 第四步：配置驱动器（Actuators）

### 6.1 驱动器类型选择

IsaacLab 提供两种主要驱动器：

| 类型 | 适用场景 | 说明 |
| --- | --- | --- |
| `ImplicitActuatorCfg` | 大多数情况 | 隐式力/速度控制，PhysX 内部求解理想驱动器 |
| `IdealPDActuatorCfg` | 需要精确 PD 控制 | 显式理想 PD 控制器 |

本项目使用 `ImplicitActuatorCfg`，这也是 Isaac Lab 官方推荐的方式。

### 6.2 按关节组配置驱动器

```python
from isaaclab.actuators import ImplicitActuatorCfg

robot_cfg = ArticulationCfg(
    prim_path="/World/Robot",
    spawn=sim_utils.UsdFileCfg(usd_path="/path/to/r1_pro.usd"),
    actuators={
        # 舵向关节 — 位置控制，高刚度
        "steering": ImplicitActuatorCfg(
            joint_names_expr=["servo_joint.*"],      # 正则匹配关节名
            effort_limit_sim=500.0,                   # 最大力 (N)
            velocity_limit_sim=3.1416,                # 最大速度 (rad/s)
            stiffness=1200.0,                         # 位置增益
            damping=80.0,                             # 速度增益
        ),
        # 轮关节 — 速度控制，零刚度
        "wheels": ImplicitActuatorCfg(
            joint_names_expr=["wheel_joint.*"],
            effort_limit_sim=80.0,
            velocity_limit_sim=20.0,
            stiffness=0.0,                            # 速度控制模式
            damping=20.0,                             # 速度增益
        ),
        # 躯干关节 — 位置控制，高刚度
        "torso": ImplicitActuatorCfg(
            joint_names_expr=["torso_joint.*"],
            effort_limit_sim=400.0,
            stiffness=3000.0,
            damping=200.0,
        ),
        # 手臂关节 — 位置控制，中等刚度
        "arms": ImplicitActuatorCfg(
            joint_names_expr=["left_arm_joint.*", "right_arm_joint.*"],
            effort_limit_sim=40.0,
            stiffness=400.0,
            damping=80.0,
        ),
        # 夹爪关节 — 位置控制
        "grippers": ImplicitActuatorCfg(
            joint_names_expr=["left_gripper.*", "right_gripper.*"],
            effort_limit_sim=100.0,
            stiffness=1000.0,
            damping=50.0,
        ),
    },
)
```

### 6.3 驱动器参数详解

```
位置控制模式（stiffness > 0）：
┌─────────────────────────────────────────────┐
│  target_position ──→[ stiffness ]──→ 力     │
│                         ↑                   │
│  current_position ──────┘                   │
│                                             │
│  F = stiffness × (target - current)         │
│      - damping × current_velocity           │
└─────────────────────────────────────────────┘

速度控制模式（stiffness = 0）：
┌─────────────────────────────────────────────┐
│  target_velocity ──→[ damping ]──→ 力       │
│                        ↑                    │
│  current_velocity ─────┘                    │
│                                             │
│  F = damping × (target - current_velocity)  │
└─────────────────────────────────────────────┘
```

### 6.4 参数选择指南

| 关节类型 | stiffness | damping | 说明 |
| --- | --- | --- | --- |
| 位置伺服（舵向） | 高（1000-3000） | 中（50-200） | 快速精确到达目标角度 |
| 速度伺服（轮子） | 0 | 低（10-30） | 纯速度控制，允许自由滚动 |
| 负载关节（躯干） | 高（2000-5000） | 高（100-300） | 支撑上身重量 |
| 精密关节（手臂） | 中（200-800） | 中（40-120） | 平衡精度和柔性 |
| 轻载关节（夹爪） | 中（500-1500） | 低（20-80） | 轻柔抓取 |

---

## 7. 第五步：配置碰撞体与物理材质

### 7.1 代码导入方式下的碰撞体处理

代码导入时，机器人 USD 中的碰撞体会被原样加载。如果导入的碰撞体不合适，有两种处理方式：

#### 方式 A：在 USD 预处理阶段解决（推荐）

在导出 USD 时就配置好正确的碰撞体：
- 使用凸包（convex hull）代替三角形网格
- 轮子使用圆柱近似
- 非必要碰撞体直接删除

#### 方式 B：代码中事后覆盖（与当前项目类似）

```python
def fix_robot_collisions(robot_prim_path: str) -> None:
    """在 spawn 后修正碰撞体（仅在 USD 预处理无法完成时使用）。"""
    import omni.usd
    from pxr import UsdPhysics

    stage = omni.usd.get_context().get_stage()

    # 禁用不合适的碰撞体
    for wheel_index in range(1, 4):
        collision_path = f"{robot_prim_path}/wheel_link{wheel_index}/collisions"
        stage.GetPrimAtPath(collision_path).SetActive(False)

        # 添加圆柱碰撞体
        cylinder_cfg = sim_utils.CylinderCfg(
            radius=0.07,
            height=0.0554,
            axis="Z",
            collision_props=sim_utils.CollisionPropertiesCfg(collision_enabled=True),
        )
        cylinder_cfg.func(
            f"{robot_prim_path}/wheel_link{wheel_index}/ros_collision",
            cylinder_cfg,
            translation=(0.0, 0.0, -0.0277),
        )
```

### 7.2 物理材质配置

```python
def configure_physics_materials():
    """创建并绑定物理材质。"""
    # 创建高摩擦材料
    wheel_material = sim_utils.RigidBodyMaterialCfg(
        static_friction=0.2,
        dynamic_friction=0.2,
        friction_combine_mode="max",          # 取两者摩擦系数的最大值
        restitution_combine_mode="max",
    )
    wheel_material.func("/World/PhysicsMaterials/r1_pro_high_grip", wheel_material)

    # 绑定到碰撞体
    sim_utils.bind_physics_material(
        "/World/Robot/wheel_link1/ros_collision/geometry/mesh",
        "/World/PhysicsMaterials/r1_pro_high_grip",
    )
```

### 7.3 摩擦组合模式

| 模式 | 说明 | 适用场景 |
| --- | --- | --- |
| `max` | 取两个接触物体摩擦系数的最大值 | 需要高摩擦（如轮地接触） |
| `min` | 取最小值 | 需要低摩擦（如滑动关节） |
| `average` | 取平均值 | 一般接触 |
| `multiply` | 相乘 | 特殊需求 |

---

## 8. 第六步：配置根物理属性与初始化姿态

### 8.1 Articulation Root 属性

> **注意**：使用 `spawn=UsdFileCfg` 时，`articulation_props` 直接在
> `UsdFileCfg` 中设置，不需要单独调用 `modify_articulation_root_properties`。
> 下面展示的是等效的 `UsdFileCfg` 配置。

```python
from isaaclab.sim import ArticulationRootPropertiesCfg

spawn_cfg = sim_utils.UsdFileCfg(
    usd_path="simulated_world/robot/r1_pro/r1_pro.usd",
    articulation_props=ArticulationRootPropertiesCfg(
        enabled_self_collisions=False,            # 禁用自碰撞（性能考虑）
        solver_position_iteration_count=32,       # 位置求解迭代次数（高摩擦下需要更多迭代）
        solver_velocity_iteration_count=8,        # 速度求解迭代次数
        sleep_threshold=0.0,                      # 休眠阈值（0=不休眠）
        stabilization_threshold=0.0,              # 稳定阈值
    ),
)
```

### 8.2 初始化姿态

```python
def initialize_robot(robot: Articulation) -> None:
    """设置机器人初始关节姿态。"""
    positions = robot.data.default_joint_pos.clone()
    velocities = torch.zeros_like(robot.data.default_joint_vel)

    # 建立关节名到索引的映射
    name_to_id = {name: idx for idx, name in enumerate(robot.joint_names)}

    # 定义初始姿态
    home_positions = {
        # 舵向和轮子归零
        "servo_joint1": 0.0, "servo_joint2": 0.0, "servo_joint3": 0.0,
        "wheel_joint1": 0.0, "wheel_joint2": 0.0, "wheel_joint3": 0.0,
        # 躯干 — 低重心导航姿态
        "torso_joint1": 1.74, "torso_joint2": -2.70,
        "torso_joint3": -0.96, "torso_joint4": 0.0,
        # 左臂中立
        "left_arm_joint1": 1.56, "left_arm_joint2": 2.94, "left_arm_joint3": -2.54,
        "left_arm_joint4": 0.0, "left_arm_joint5": 0.0, "left_arm_joint6": 0.0,
        # 右臂中立
        "right_arm_joint1": -1.56, "right_arm_joint2": 2.94, "right_arm_joint3": -2.54,
        "right_arm_joint4": 0.0, "right_arm_joint5": 0.0, "right_arm_joint6": 0.0,
        # 夹爪微张
        "left_gripper_axis1": 0.02, "left_gripper_axis2": 0.02,
        "right_gripper_axis1": 0.02, "right_gripper_axis2": 0.02,
    }

    for name, pos in home_positions.items():
        if name in name_to_id:
            positions[:, name_to_id[name]] = pos

    # 写入仿真
    robot.write_joint_state_to_sim(positions, velocities)
    robot.set_joint_position_target(positions)
    robot.set_joint_velocity_target(velocities)
    robot.write_data_to_sim()
```

### 8.3 初始位置和朝向

如果需要在 spawn 时指定机器人的初始位置和朝向：

```python
robot_cfg = ArticulationCfg(
    prim_path="/World/Robot",
    spawn=sim_utils.UsdFileCfg(
        usd_path="/path/to/r1_pro.usd",
    ),
    init_state=ArticulationCfg.InitialStateCfg(
        pos=(2.0, 1.0, 0.0),                      # 初始位置 (x, y, z)
        rot=(0.707, 0.0, 0.0, 0.707),             # 初始朝向（四元数 w,x,y,z）
        joint_pos={"servo_joint.*": 0.0, ...},     # 初始关节角度
        joint_vel={".*": 0.0},                     # 初始关节速度
    ),
    actuators={...},
)
```

---

## 9. 第七步：完整的可运行示例

以下是一个完整的、可直接运行的代码导入机器人示例，基于项目 R1 Pro 的实际参数：

```python
#!/usr/bin/env python3
"""通过代码单独导入 R1 Pro 机器人模型的完整示例。"""

from __future__ import annotations

import argparse
import math
from pathlib import Path

from isaaclab.app import AppLauncher

# ── 参数解析 ──────────────────────────────────────────────
parser = argparse.ArgumentParser(description="代码导入 R1 Pro 机器人示例")
parser.add_argument("--world-usd", default="simulated_world/usd/warehouse.usda")
parser.add_argument("--robot-usd", default="simulated_world/robot/r1_pro/r1_pro.usd")
# 机器人 USD 的默认 prim 是 /R1_Pro（ArticulationRootAPI 在 /R1_Pro/base_link 上）
parser.add_argument("--robot-prim-path", default="/R1_Pro")
AppLauncher.add_app_launcher_args(parser)
parser.set_defaults(device="cpu")
args_cli = parser.parse_args()

app_launcher = AppLauncher(args_cli)
simulation_app = app_launcher.app

# ── simulation_app 创建后才能导入 ────────────────────────
import torch
import isaaclab.sim as sim_utils
from isaaclab.actuators import ImplicitActuatorCfg
from isaaclab.assets import Articulation, ArticulationCfg
from isaaclab.sim import SimulationContext

# ── 关节名常量 ────────────────────────────────────────────
STEERING_JOINTS = ("servo_joint1", "servo_joint2", "servo_joint3")
WHEEL_JOINTS = ("wheel_joint1", "wheel_joint2", "wheel_joint3")
TORSO_JOINTS = ("torso_joint1", "torso_joint2", "torso_joint3", "torso_joint4")
LEFT_ARM_JOINTS = tuple(f"left_arm_joint{i}" for i in range(1, 7))
RIGHT_ARM_JOINTS = tuple(f"right_arm_joint{i}" for i in range(1, 7))
LEFT_GRIPPER_JOINTS = ("left_gripper_axis1", "left_gripper_axis2")
RIGHT_GRIPPER_JOINTS = ("right_gripper_axis1", "right_gripper_axis2")

WHEEL_RADIUS = 0.07
WHEEL_COLLISION_HEIGHT = 0.0554


# ── 场景加载 ──────────────────────────────────────────────
def open_world_stage(world_usd: str) -> None:
    usd_path = Path(world_usd).expanduser().resolve()
    if not usd_path.is_file():
        raise FileNotFoundError(f"World USD does not exist: {usd_path}")
    import omni.usd
    context = omni.usd.get_context()
    if context.open_stage(str(usd_path)) is False or context.get_stage() is None:
        raise RuntimeError(f"Failed to open USD stage: {usd_path}")
    print(f"[INFO] Opened USD stage: {usd_path}", flush=True)


# ── 机器人创建（核心：spawn=UsdFileCfg）────────────────────
def create_robot(robot_usd: str, robot_prim_path: str) -> Articulation:
    """通过代码 spawn 独立的机器人 USD 文件。"""
    spawn_cfg = sim_utils.UsdFileCfg(
        usd_path=robot_usd,
        rigid_props=sim_utils.RigidBodyPropertiesCfg(
            disable_gravity=False,
            max_depenetration_velocity=1.0,
        ),
        # ★ 核心区别：使用 spawn=UsdFileCfg 导入独立 USD
        # articulation_props 在这里设置，不需要单独调用 modify_articulation_root_properties
        articulation_props=sim_utils.ArticulationRootPropertiesCfg(
            enabled_self_collisions=False,
            solver_position_iteration_count=32,
            solver_velocity_iteration_count=8,
        ),
    )

    return Articulation(
        cfg=ArticulationCfg(
            prim_path=robot_prim_path,
            spawn=spawn_cfg,
            init_state=ArticulationCfg.InitialStateCfg(
                pos=(0.0, 0.0, 0.0),
                joint_pos={".*": 0.0},
                joint_vel={".*": 0.0},
            ),
            actuators={
                "steering": ImplicitActuatorCfg(
                    joint_names_expr=list(STEERING_JOINTS),
                    effort_limit_sim=500.0,
                    velocity_limit_sim=math.pi,
                    stiffness=1200.0,
                    damping=80.0,
                ),
                "wheels": ImplicitActuatorCfg(
                    joint_names_expr=list(WHEEL_JOINTS),
                    effort_limit_sim=120.0,
                    velocity_limit_sim=200.0,
                    stiffness=0.0,
                    damping=100.0,
                ),
                "torso": ImplicitActuatorCfg(
                    joint_names_expr=list(TORSO_JOINTS),
                    effort_limit_sim=400.0,
                    stiffness=3000.0,
                    damping=200.0,
                ),
                "arms": ImplicitActuatorCfg(
                    joint_names_expr=list(LEFT_ARM_JOINTS + RIGHT_ARM_JOINTS),
                    effort_limit_sim=40.0,
                    stiffness=400.0,
                    damping=80.0,
                ),
                "grippers": ImplicitActuatorCfg(
                    joint_names_expr=list(LEFT_GRIPPER_JOINTS + RIGHT_GRIPPER_JOINTS),
                    effort_limit_sim=100.0,
                    stiffness=1000.0,
                    damping=50.0,
                ),
            },
        )
    )


# ── 初始化姿态 ────────────────────────────────────────────
def initialize_robot(robot: Articulation) -> None:
    positions = robot.data.default_joint_pos.clone()
    velocities = torch.zeros_like(robot.data.default_joint_vel)
    name_to_id = {name: idx for idx, name in enumerate(robot.joint_names)}

    home_positions = {
        **{name: 0.0 for name in STEERING_JOINTS + WHEEL_JOINTS},
        **dict(zip(TORSO_JOINTS, (1.74, -2.70, -0.96, 0.0))),
        **dict(zip(LEFT_ARM_JOINTS, (1.56, 2.94, -2.54, 0.0, 0.0, 0.0))),
        **dict(zip(RIGHT_ARM_JOINTS, (-1.56, 2.94, -2.54, 0.0, 0.0, 0.0))),
        **{name: 0.02 for name in LEFT_GRIPPER_JOINTS + RIGHT_GRIPPER_JOINTS},
    }

    for name, pos in home_positions.items():
        if name in name_to_id:
            positions[:, name_to_id[name]] = pos

    robot.write_joint_state_to_sim(positions, velocities)
    robot.set_joint_position_target(positions)
    robot.set_joint_velocity_target(velocities)
    robot.write_data_to_sim()


# ── 主函数 ────────────────────────────────────────────────
def main() -> None:
    # 1. 打开纯环境场景
    open_world_stage(args_cli.world_usd)

    # 2. 配置轮地接触（禁用导入的三角形网格碰撞体，替换为解析圆柱碰撞体）
    configure_wheel_ground_contact(args_cli.robot_prim_path)

    # 3. 配置舵向关节驱动属性
    configure_steering_drives(args_cli.robot_prim_path)

    # 4. 添加物理地面（高摩擦，与轮胎材料匹配）
    ground_cfg = sim_utils.GroundPlaneCfg(
        physics_material=sim_utils.RigidBodyMaterialCfg(
            static_friction=1.0,
            dynamic_friction=0.95,
            friction_combine_mode="max",
            restitution=0.0,
        )
    )
    ground_cfg.func("/World/defaultGroundPlane", ground_cfg)

    # 5. 创建仿真上下文（增加求解器迭代次数以稳定高摩擦接触）
    sim = SimulationContext(
        sim_utils.SimulationCfg(
            device=args_cli.device,
            physx=sim_utils.PhysxCfg(
                min_position_iteration_count=8,
                min_velocity_iteration_count=4,
                enable_external_forces_every_iteration=True,
            ),
        )
    )
    sim.set_camera_view([2.5, -2.5, 2.0], [0.0, 0.0, 0.6])

    # 4. ★ 通过代码单独导入机器人
    robot = create_robot(args_cli.robot_usd, args_cli.robot_prim_path)

    # 5. 重置仿真
    sim.reset()
    robot.reset()

    # 6. 初始化姿态
    initialize_robot(robot)

    # 7. 主循环
    dt = sim.get_physics_dt()
    while simulation_app.is_running():
        sim.step()
        robot.update(dt)


if __name__ == "__main__":
    main()
```

### 运行方式

```bash
./isaaclab.sh -p spawn_robot_example.py --headless
```

---

## 10. 与嵌入场景方式的对比

### 10.1 代码结构对比

| 维度 | 嵌入场景 USD（旧方案） | 代码单独导入（项目当前方案） |
| --- | --- | --- |
| **场景 USD** | 含机器人 + 环境 | 只含环境（`warehouse.usda`） |
| **ArticulationCfg.spawn** | `None` | `UsdFileCfg(usd_path=...)` |
| **碰撞体修正** | 必须 `configure_wheel_ground_contact()` | 仍需要（导入的三角形网格碰撞体不适合物理仿真） |
| **驱动属性覆盖** | 必须 `configure_steering_drives()` | 仍需要（导入的默认增益不满足控制需求） |
| **切换机器人** | 重新导出整个场景 | 改一行 `usd_path` |
| **切换场景** | 重新导出整个场景 | 改一行 `world_usd` |

### 10.2 性能对比

| 维度 | 嵌入场景 USD | 代码单独导入 |
| --- | --- | --- |
| **加载速度** | 略快（一次加载） | 略慢（两次加载） |
| **内存占用** | 相同 | 相同 |
| **运行性能** | 相同 | 相同 |
| **实例化支持** | 复杂 | 天然支持（`make_instanceable=True`） |

### 10.3 何时使用嵌入场景 USD

| 场景 | 说明 |
| --- | --- |
| 快速原型验证 | 不想分离文件 |
| 强耦合设计 | 机器人与环境精确对齐且永不更换 |
| 美术交付 | 美术直接交付打包好的完整 USD |

---

## 11. 最佳实践与注意事项

### 11.1 USD 文件组织

```
simulated_world/
├── usd/
│   ├── warehouse.usd              # 纯环境场景
│   ├── lab.usd                    # 另一个环境场景
│   └── outdoor.usd                # 又一个环境场景
└── robot/
    ├── r1_pro/
    │   └── r1_pro.usd             # R1 Pro 机器人（可被多个场景复用）
    └── another_robot/
        └── another_robot.usd      # 另一个机器人
```

### 11.2 命名约定

| 元素 | 约定 | 示例 |
| --- | --- | --- |
| 机器人 prim 路径 | USD 默认 prim（`ROBOT_PRIM_PATH`） | `/R1_Pro` |
| 关节名 | `{type}_joint{index}` | `servo_joint1` |
| 链接名 | `{type}_link{index}` | `wheel_link1` |
| 驱动器组 | 描述性名称 | `steering`, `wheels`, `arms` |

### 11.3 调试技巧

```python
# 打印所有关节名，确认 USD 结构正确
robot = create_robot(robot_usd, robot_prim_path)
print("Joint names:", robot.joint_names)
print("Number of joints:", len(robot.joint_names))

# 打印驱动器信息
for name, actuator in robot.actuators.items():
    print(f"Actuator '{name}': joints={actuator.joint_indices}")

# 确认 Articulation root 正确
print("Root prim path:", robot.cfg.prim_path)
```

### 11.4 常见错误

| 错误 | 原因 | 解决 |
| --- | --- | --- |
| `Prim path does not exist` | `prim_path` 与 USD 中实际路径不匹配 | 检查 USD 层级结构 |
| `No articulation root found` | USD 缺少 `ArticulationRootAPI` | 确保 URDF 转换正确 |
| `Joint not found` | 关节名不匹配（大小写、拼写） | 打印 `robot.joint_names` 核对 |
| `Actuator joint_names_expr` 匹配不到 | 正则表达式错误 | 用 `.*` 通配符测试 |
| 机器人位置偏移 | `init_state.pos` 未设置 | 在 `InitialStateCfg` 中指定 |

### 11.5 与 ROS Bridge 的配合

代码导入方式与 ROS Bridge 完全兼容，无需任何修改：

```python
# 创建机器人
robot = create_robot(robot_usd, robot_prim_path)

# 构建 Bridge 图（与嵌入方式完全相同）
build_r1_pro_ros2_graph(robot_prim_path)

# 主循环中写入状态
while simulation_app.is_running():
    sim.step()
    robot.update(dt)
    write_r1_pro_state(robot)  # 完全相同
```

---

## 关键文件索引

| 路径 | 作用 |
| --- | --- |
| `simulated_world/usd/warehouse.usda` | 纯环境场景（不含机器人） |
| `simulated_world/robot/r1_pro/r1_pro.usd` | 独立的机器人 USD 文件 |
| `simulated_world/robot/r1_pro/r1_pro.urdf` | 机器人 URDF 源文件 |
| `simulated_world/robot/r1_pro/config.yaml` | UrdfConverter 转换配置 |
| `simulated_world/isaac_sim_core.py` | 代码导入方式的实现 |
| `simulated_world/r1_pro_bridge_config.py` | prim 路径、关节名、姿态、常量定义 |
| `docs/IsaacLab_Interface_Guide.md` | IsaacLab 接口约束指南 |

---

> **返回总览**：[教程一：Isaac Sim 联合 ROS 2 完整仿真流程](./Tutorial_01_IsaacSim联合ROS2完整仿真流程.md)
>
> **上一步**：[教程三：通过 ROS Bridge 连接 ROS 2 Jazzy 并实现控制](./Tutorial_03_ROS_Bridge连接与控制.md)