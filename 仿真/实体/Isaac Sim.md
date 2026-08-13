---
type: entity
area: simulation
tags:
  - simulation-engine
  - nvidia
  - omniverse
  - gpu-simulation
  - real-time
sources:
  - raw/robotsfan.com/isaaclab/setup/ecosystem.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/I96zdh4IIoiakBxLyGucW2SKnyW
---

# Isaac Sim

> Isaac Sim 是 NVIDIA 开发的机器人仿真平台，基于 Omniverse 构建，为 Isaac Lab 提供底层 GPU 加速的仿真能力。

## 基本信息

| 属性 | 值 |
|------|-----|
| **开发者** | NVIDIA |
| **平台** | Omniverse |
| **许可证** | NVIDIA 专有（免费用于研究） |
| **文档** | https://docs.isaacsim.omniverse.nvidia.com/ |
| **Python 版本** | 3.11 |
| **核心语言** | C++ / Python |

## 核心能力

| 能力 | 说明 |
|------|------|
| **物理仿真** | PhysX / Newton 引擎 |
| **渲染** | Omniverse RTX 实时光线追踪 |
| **传感器** | [[仿真/概念/相机传感器\|相机]]、[[仿真/概念/激光雷达与高度扫描\|激光雷达]]、[[仿真/概念/IMU与接触传感器\|IMU]]、[[仿真/概念/IMU与接触传感器\|接触传感器]] |
| **GPU 加速** | 物理和渲染均在 GPU 上并行 |
| **USD 格式** | 通用场景描述（Universal Scene Description） |
| **ROS2 桥接** | [[仿真/概念/ROS2 Bridge 内部机制\|ROS2 Bridge]] 扩展，支持 Topic 双向映射 |
| **控制器** | [[仿真/概念/差分逆运动学控制器\|差分 IK]]、[[仿真/概念/操作空间控制器\|操作空间控制]] |

## 与 Isaac Lab 的关系

```
Isaac Lab (上层框架)
    │
    ├── 环境定义 (Manager/Direct)
    ├── RL/IL 集成
    ├── 任务管理
    │
    ▼
Isaac Sim (底层引擎)
    │
    ├── 物理仿真 (PhysX/Newton)
    ├── 渲染 (RTX)
    ├── 传感器模拟
    └── 场景管理
```

Isaac Lab 的所有仿真都运行在 Isaac Sim 之上，通过 `AppLauncher` 和 `SimulationContext` 接口与 Isaac Sim 交互。

## 关键概念

- **USD (Universal Scene Description)** — 场景描述格式
- **Omniverse Nucleus** — 资产服务器
- **RTX Rendering** — 实时光线追踪
- **PhysX** — 物理引擎
- **Flatcache** — 优化的场景加载
- **ROS2 Bridge** — Isaac Sim 与 ROS2 的桥接扩展，详见 [[仿真/概念/ROS2 Bridge 内部机制]]

## 版本对应

| Isaac Lab | Isaac Sim |
|-----------|-----------|
| 2.x | 5.1.0 |
| 3.0 Beta | 5.1.0+ (Newton 支持) |

## 相关实体

- [[仿真/实体/Isaac Lab]] — 上层框架
- [[仿真/实体/Omniverse]] — 3D 平台
- [[仿真/实体/PhysX]] — 物理引擎
- [[仿真/实体/Newton 物理引擎]] — 实验性物理引擎

## 相关概念

- [[仿真/概念/向量化环境]] — Isaac Sim 提供向量化仿真能力
- [[仿真/概念/分块渲染]] — Isaac Sim 的渲染优化
- [[仿真/概念/任务设计工作流]] — Isaac Lab 的工作流建立在 Isaac Sim 之上
- [[仿真/概念/ROS2 Bridge 内部机制]] — ROS2 桥接原理
- [[仿真/概念/差分逆运动学控制器]] — 任务空间控制器
- [[仿真/概念/操作空间控制器]] — 力位混合控制器

## 相关教程

- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]] — 完整系统教程
- [[仿真/教程/Isaac Lab 控制器详解]] — 控制器使用教程
- [[仿真/教程/传感器 ROS2 集成教程]] — 传感器配置教程
