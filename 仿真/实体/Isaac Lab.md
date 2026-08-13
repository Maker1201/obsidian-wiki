---
type: entity
area: simulation
tags:
  - framework
  - nvidia
  - robot-learning
  - reinforcement-learning
  - simulation
sources:
  - raw/isaaclab/setup/quickstart.html
  - raw/isaaclab/setup/ecosystem.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Wix7dhAp5o8LbexmqFNcZNZRnOd
---

# Isaac Lab

> Isaac Lab 是 NVIDIA 推出的统一、模块化机器人学习框架，用于简化强化学习、模仿学习和运动规划等机器人研究工作流。

## 基本信息

| 属性 | 值 |
|------|-----|
| **开发者** | NVIDIA |
| **首次发布** | 2022（起源于 Orbit 框架） |
| **当前版本** | 2.x（main 分支） |
| **许可证** | BSD-3-Clause（部分 Apache-2.0） |
| **仓库** | https://github.com/isaac-sim/IsaacLab |
| **文档** | https://docs.robotsfan.com/isaaclab/（中文翻译） |
| **底层引擎** | [[仿真/实体/Isaac Sim]] |
| **物理引擎** | [[仿真/实体/PhysX]]（默认）/ [[仿真/概念/Newton 物理引擎]]（实验性） |
| **Python 版本** | 3.11 |
| **PyTorch 版本** | 2.7.0+ |

## 架构

```
Isaac Lab
├── isaaclab/           # 核心框架
│   ├── app/            # 应用启动器 (AppLauncher)
│   ├── actuators/      # 执行器模型
│   ├── assets/         # 资产（机器人、物体）
│   ├── controllers/    # 控制器（Diff IK、OSC）
│   ├── devices/        # 输入设备（键盘、遥操作）
│   ├── envs/           # 环境定义
│   ├── managers/       # 管理器（Manager-based 工作流）
│   ├── markers/        # 可视化标记
│   ├── scene/          # 场景管理
│   ├── sensors/        # 传感器（相机、IMU等）
│   ├── sim/            # 仿真接口
│   ├── terrains/       # 地形生成
│   └── utils/          # 工具函数
├── isaaclab_rl/        # RL 框架集成
├── isaaclab_mimic/     # 模仿学习模块
├── isaaclab_tasks/     # 预定义任务
└── isaaclab_contrib/   # 社区贡献
```

## 依赖生态

| 依赖 | 用途 |
|------|------|
| **[[仿真/实体/Isaac Sim]]** | 底层仿真引擎 |
| **[[仿真/实体/PhysX]]** | 物理仿真 |
| **[[仿真/实体/Omniverse]]** | 3D 内容平台 |
| **[[仿真/概念/Hydra 配置系统]]** | 配置管理 |
| **[[仿真/概念/强化学习框架比较\|RL 框架]]** | RSL-RL、RL-Games、SKRL、SB3 |

## 内置机器人

详见 [[仿真/来源/2026-07-28 Isaac Lab 官方文档]] 中的"内置机器人资产"部分。

## 学术引用

```bibtex
@article{mittal2025isaaclab,
   title={Isaac Lab: A GPU-Accelerated Simulation Framework for Multi-Modal Robot Learning},
   author={Mayank Mittal 等},
   journal={arXiv preprint arXiv:2511.04831},
   year={2025}
}
```

## 相关实体

- [[仿真/实体/Isaac Sim]] — 底层仿真引擎
- [[仿真/实体/PhysX]] — 物理引擎
- [[仿真/实体/Omniverse]] — 3D 平台
- [[仿真/实体/Newton 物理引擎]] — 实验性物理引擎
- [[仿真/实体/Franka]] — 内置机械臂
- [[仿真/实体/Unitree]] — 内置机器人厂商

## 相关概念（工作流）

- [[仿真/概念/任务设计工作流]] — 核心工作流
- [[仿真/概念/向量化环境]] — 训练加速
- [[仿真/概念/域随机化]] — Sim-to-Real 技术
- [[仿真/概念/Sim-to-Real 迁移]] — 部署目标

## 相关教程

- [[仿真/教程/00 - 仿真基础]]
- [[仿真/教程/01 - 资产与机器人]]
- [[仿真/教程/02 - 场景设计]]
- [[仿真/教程/03 - 环境与RL训练]]
- [[仿真/教程/04 - 传感器]]
- [[仿真/教程/05 - 控制器]]
- [[仿真/教程/Isaac Lab 控制器详解]] — Diff IK 和 OSC 深入教程
- [[仿真/教程/传感器 ROS2 集成教程]] — 传感器 ROS2 集成
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]] — 完整系统教程

## 相关概念

- [[仿真/概念/差分逆运动学控制器]] — 任务空间 IK 控制器
- [[仿真/概念/操作空间控制器]] — 力位混合控制器
- [[仿真/概念/ROS2 Bridge 内部机制]] — ROS2 桥接原理
- [[仿真/概念/相机传感器]] — 相机配置详解
- [[仿真/概念/激光雷达与高度扫描]] — 激光雷达配置
- [[仿真/概念/IMU与接触传感器]] — IMU 和接触传感器
