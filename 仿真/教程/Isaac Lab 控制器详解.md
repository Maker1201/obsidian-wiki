---
type: tutorial
area: simulation
tags:
  - isaac-lab
  - controller
  - differential-ik
  - osc
  - operational-space
  - force-control
sources:
  - raw/isaaclab/tutorials/05_controllers/run_diff_ik.html
  - raw/isaaclab/tutorials/05_controllers/run_osc.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/RgOpdTWNho6eFIxeiDWcpbnDnXe
---

# Isaac Lab 控制器详解

> 本教程深入讲解 Isaac Lab 提供的原生控制器：差分逆运动学控制器（Differential IK）和操作空间控制器（OSC），包括原理、配置、使用和与 ros2_control 的集成策略。

## 前置知识

- 已完成 [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
- 了解 ROS2 基础概念（Topic、Node、Launch）
- 了解机器人运动学基础（正运动学、逆运动学、雅可比矩阵）

## 控制器概览

| 控制器 | 类名 | 控制空间 | 输出 | 力控制 |
|--------|------|---------|------|--------|
| 关节空间 | `ImplicitActuator` | 关节 | 位置/速度/力矩 | ✅ |
| 差分 IK | `DifferentialIKController` | 任务空间 | 关节位置 | ❌ |
| 操作空间 | `OperationalSpaceController` | 任务空间 | 关节力/力矩 | ✅ |

## 第一部分：差分逆运动学控制器

### 1.1 原理

差分逆运动学通过微分关系将任务空间速度映射到关节空间速度：

```
ẋ = J · q̇    →    q̇ = J⁺ · ẋ
```

其中 `J⁺` 是雅可比矩阵的伪逆（或阻尼伪逆）。

### 1.2 完整使用示例

```python
import torch
import isaaclab.sim as sim_utils
from isaaclab.app import AppLauncher
from isaaclab.assets import ArticulationCfg, AssetBaseCfg
from isaaclab.controllers import DifferentialIKController, DifferentialIKControllerCfg
from isaaclab.managers import SceneEntityCfg
from isaaclab.scene import InteractiveScene, InteractiveSceneCfg
from isaaclab.utils import configclass
from isaaclab.utils.math import subtract_frame_transforms
from isaaclab_assets import FRANKA_PANDA_HIGH_PD_CFG


@configclass
class IKControllerSceneCfg(InteractiveSceneCfg):
    """场景配置"""
    ground = AssetBaseCfg(prim_path="/World/defaultGroundPlane")
    light = AssetBaseCfg(
        prim_path="/World/Light",
        spawn=sim_utils.DomeLightCfg(intensity=3000.0)
    )
    robot = FRANKA_PANDA_HIGH_PD_CFG.replace(prim_path="{ENV_REGEX_NS}/Robot")


def main():
    # 1. 启动仿真
    app_launcher = AppLauncher()
    simulation_app = app_launcher.app

    # 2. 创建仿真上下文
    sim_cfg = sim_utils.SimulationCfg(dt=0.01, device="cuda")
    sim = sim_utils.SimulationContext(sim_cfg)

    # 3. 创建场景
    scene_cfg = IKControllerSceneCfg(num_envs=128, env_spacing=2.0)
    scene = InteractiveScene(scene_cfg)
    sim.reset()

    # 4. 创建 IK 控制器
    diff_ik_cfg = DifferentialIKControllerCfg(
        command_type="pose",
        use_relative_mode=False,
        ik_method="dls"
    )
    diff_ik_controller = DifferentialIKController(
        diff_ik_cfg,
        num_envs=scene.num_envs,
        device=sim.device
    )

    # 5. 解析场景实体
    robot_entity_cfg = SceneEntityCfg(
        "robot",
        joint_names=["panda_joint.*"],
        body_names=["panda_hand"]
    )
    robot_entity_cfg.resolve(scene)

    # 雅可比索引
    robot = scene["robot"]
    ee_jacobi_idx = robot_entity_cfg.body_ids[0] - 1  # 固定基座

    # 6. 定义目标位姿
    ee_goals = torch.tensor([
        [0.5, 0.5, 0.7, 0.707, 0, 0.707, 0],
        [0.5, -0.4, 0.6, 0.707, 0.707, 0, 0],
    ], device=sim.device)

    # 7. 仿真循环
    sim_dt = sim.get_physics_dt()
    count = 0
    current_goal_idx = 0

    while simulation_app.is_running():
        if count % 150 == 0:
            # 重置
            count = 0
            joint_pos = robot.data.default_joint_pos.clone()
            joint_vel = robot.data.default_joint_vel.clone()
            robot.write_joint_state_to_sim(joint_pos, joint_vel)
            robot.reset()

            # 设置新目标
            ik_commands = ee_goals[current_goal_idx].unsqueeze(0).repeat(scene.num_envs, 1)
            diff_ik_controller.reset()
            diff_ik_controller.set_command(ik_commands)
            current_goal_idx = (current_goal_idx + 1) % len(ee_goals)
        else:
            # 获取状态
            jacobian = robot.root_physx_view.get_jacobians()[
                :, ee_jacobi_idx, :, robot_entity_cfg.joint_ids
            ]
            ee_pose_w = robot.data.body_pose_w[:, robot_entity_cfg.body_ids[0]]
            root_pose_w = robot.data.root_pose_w
            joint_pos = robot.data.joint_pos[:, robot_entity_cfg.joint_ids]

            # 转换到基坐标系
            ee_pos_b, ee_quat_b = subtract_frame_transforms(
                root_pose_w[:, 0:3], root_pose_w[:, 3:7],
                ee_pose_w[:, 0:3], ee_pose_w[:, 3:7]
            )

            # 计算关节位置
            joint_pos_des = diff_ik_controller.compute(
                ee_pos_b, ee_quat_b, jacobian, joint_pos
            )

            # 应用
            robot.set_joint_position_target(
                joint_pos_des,
                joint_ids=robot_entity_cfg.joint_ids
            )
            scene.write_data_to_sim()

        sim.step()
        count += 1
        scene.update(sim_dt)

    simulation_app.close()
```

### 1.3 与 ros2_control 集成

要将 Differential IK 控制器与 MoveIt 集成：

```
┌─────────────────────────────────────────────────────────────┐
│          Differential IK + ros2_control 集成架构             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  MoveIt                                                      │
│  └── 发布目标位姿 (PoseStamped)                              │
│       │                                                      │
│       ▼                                                      │
│  Python Bridge 节点                                          │
│  ├── 订阅 /target_pose                                      │
│  ├── 使用 DifferentialIKController 计算关节位置               │
│  └── 发布 /joint_commands (JointTrajectory)                  │
│       │                                                      │
│       ▼                                                      │
│  Isaac Sim ROS2 Bridge                                       │
│  └── 订阅 /joint_commands → 应用到关节执行器                  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## 第二部分：操作空间控制器

### 2.1 原理

OSC 基于 Khatib 的操作空间公式化，直接在任务空间中计算力/力矩：

```
τ = J^T · F_task + N^T · τ_nullspace

其中:
F_task = M_task · ẍ_desired + C_task + g_task + F_contact
```

### 2.2 完整使用示例

```python
from isaaclab.controllers import OperationalSpaceController, OperationalSpaceControllerCfg
from isaaclab.sensors import ContactSensorCfg
from isaaclab.utils.math import (
    subtract_frame_transforms, combine_frame_transforms,
    matrix_from_quat, quat_inv, quat_apply_inverse
)


@configclass
class OSCSceneCfg(InteractiveSceneCfg):
    """带倾斜墙的场景"""
    ground = AssetBaseCfg(prim_path="/World/defaultGroundPlane")
    light = AssetBaseCfg(
        prim_path="/World/Light",
        spawn=sim_utils.DomeLightCfg(intensity=3000.0)
    )

    # 倾斜墙面（用于接触力控制演示）
    tilted_wall = AssetBaseCfg(
        prim_path="{ENV_REGEX_NS}/TiltedWall",
        spawn=sim_utils.CuboidCfg(
            size=(2.0, 1.5, 0.01),
            collision_props=sim_utils.CollisionPropertiesCfg(),
            rigid_props=sim_utils.RigidBodyPropertiesCfg(kinematic_enabled=True),
            activate_contact_sensors=True,
        ),
        init_state=AssetBaseCfg.InitialStateCfg(
            pos=(0.6 + 0.085, 0.0, 0.3),
            rot=(0.9238795325, 0.0, -0.3826834324, 0.0)
        ),
    )

    # 接触传感器
    contact_forces = ContactSensorCfg(
        prim_path="/World/envs/env_.*/TiltedWall",
        update_period=0.0,
        history_length=2,
    )

    # 机器人（关闭关节 PD，由 OSC 控制）
    robot = FRANKA_PANDA_HIGH_PD_CFG.replace(prim_path="{ENV_REGEX_NS}/Robot")


def run_osc_controller(sim, scene):
    """OSC 控制循环"""
    robot = scene["robot"]
    contact_forces = scene["contact_forces"]

    # 1. 创建 OSC
    osc_cfg = OperationalSpaceControllerCfg(
        target_types=["pose_abs", "wrench_abs"],
        impedance_mode="variable_kp",
        inertial_dynamics_decoupling=True,
        partial_inertial_dynamics_decoupling=False,
        gravity_compensation=False,
        motion_damping_ratio_task=1.0,
        contact_wrench_stiffness_task=[0.0, 0.0, 0.1, 0.0, 0.0, 0.0],
        motion_control_axes_task=[1, 1, 0, 1, 1, 1],
        contact_wrench_control_axes_task=[0, 0, 1, 0, 0, 0],
        nullspace_control="position",
    )
    osc = OperationalSpaceController(osc_cfg, num_envs=scene.num_envs, device=sim.device)

    # 2. 获取关节和末端执行器索引
    ee_frame_name = "panda_leftfinger"
    arm_joint_names = ["panda_joint.*"]
    ee_frame_idx = robot.find_bodies(ee_frame_name)[0][0]
    arm_joint_ids = robot.find_joints(arm_joint_names)[0]

    # 3. 定义目标集
    ee_goals = torch.tensor([
        [0.6, 0.15, 0.3, 0.0, 0.92387953, 0.0, 0.38268343],
        [0.6, -0.3, 0.3, 0.0, 0.92387953, 0.0, 0.38268343],
    ], device=sim.device)

    wrenches = torch.tensor([
        [0.0, 0.0, 10.0, 0.0, 0.0, 0.0],  # Z 方向 10N 力
        [0.0, 0.0, 10.0, 0.0, 0.0, 0.0],
    ], device=sim.device)

    kps = torch.tensor([
        [360.0, 360.0, 360.0, 360.0, 360.0, 360.0],
        [420.0, 420.0, 420.0, 420.0, 420.0, 420.0],
    ], device=sim.device)

    ee_target_set = torch.cat([ee_goals, wrenches, kps], dim=-1)

    # 4. 仿真循环
    sim_dt = sim.get_physics_dt()
    count = 0
    current_goal_idx = 0

    while simulation_app.is_running():
        if count % 500 == 0:
            # 重置
            robot.reset()
            contact_forces.reset()
            robot.update(sim_dt)

            # 获取当前状态
            _, _, _, ee_pose_b, _, _, _, _, _, _ = update_states(
                sim, scene, robot, ee_frame_idx, arm_joint_ids, contact_forces
            )

            # 设置目标
            osc.reset()
            command = ee_target_set[current_goal_idx].unsqueeze(0).repeat(scene.num_envs, 1)
            ee_target_pose_b = command[:, :7]
            command, task_frame_pose_b = convert_to_task_frame(osc, command, ee_target_pose_b)

            osc.set_command(
                command=command,
                current_ee_pose_b=ee_pose_b,
                current_task_frame_pose_b=task_frame_pose_b
            )

            current_goal_idx = (current_goal_idx + 1) % len(ee_target_set)
        else:
            # 更新状态
            jacobian_b, mass_matrix, gravity, ee_pose_b, ee_vel_b, \
                root_pose_w, ee_pose_w, ee_force_b, joint_pos, joint_vel = \
                update_states(sim, scene, robot, ee_frame_idx, arm_joint_ids, contact_forces)

            # 计算关节力
            joint_centers = torch.mean(robot.data.soft_joint_pos_limits[:, arm_joint_ids, :], dim=-1)

            joint_efforts = osc.compute(
                jacobian_b=jacobian_b,
                current_ee_pose_b=ee_pose_b,
                current_ee_vel_b=ee_vel_b,
                current_ee_force_b=ee_force_b,
                mass_matrix=mass_matrix,
                gravity=gravity,
                current_joint_pos=joint_pos,
                current_joint_vel=joint_vel,
                nullspace_joint_pos_target=joint_centers,
            )

            robot.set_joint_effort_target(joint_efforts, joint_ids=arm_joint_ids)
            robot.write_data_to_sim()

        sim.step()
        robot.update(sim_dt)
        scene.update(sim_dt)
        count += 1
```

### 2.3 关键区别：IK vs OSC

| 特性 | Differential IK | OSC |
|------|----------------|-----|
| 输出类型 | 关节位置 | 关节力/力矩 |
| 力控制 | ❌ | ✅ |
| 惯性解耦 | ❌ | ✅ |
| 零空间控制 | ❌ | ✅ |
| 计算复杂度 | 低 | 高 |
| 适用场景 | 点到点运动 | 接触作业 |

## 第三部分：控制器选择指南

```
┌─────────────────────────────────────────────────────────────┐
│                    控制器选择决策树                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  需要力控制?                                                 │
│  ├── 是 → OperationalSpaceController                        │
│  └── 否 → 需要与 MoveIt/Nav2 集成?                          │
│           ├── 是 → ros2_control + JointTrajectoryController  │
│           └── 否 → 需要末端位姿控制?                         │
│                  ├── 是 → DifferentialIKController          │
│                  └── 否 → ImplicitActuator (关节空间)        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## 性能优化建议

| 优化方法 | 效果 |
|---------|------|
| 降低 `num_envs` | 减少并行计算量 |
| 使用 GPU 设备 | `device="cuda"` |
| 减少控制器更新频率 | 控制频率 < 仿真频率 |
| 简化机器人模型 | 减少关节数量 |
| 关闭 `debug_vis` | 减少渲染开销 |

## 相关页面

- [[仿真/概念/差分逆运动学控制器]] — 概念详解
- [[仿真/概念/操作空间控制器]] — 概念详解
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]] — 使用 ros2_control 的完整教程
- [[仿真/概念/执行器模型]] — 关节空间执行器
