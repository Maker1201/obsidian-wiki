---
type: entity
area: simulation
tags:
  - physics-engine
  - nvidia
  - rigid-body
  - contact-dynamics
sources:
  - raw/isaaclab/experimental-features/newton-physics-integration/comparing_simulation_isaacgym.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/XUs9daD1Ooz0RNxAcn5cMbMNnJd
---

# PhysX

> PhysX 是 NVIDIA 的物理引擎，作为 Isaac Lab 默认的物理仿真后端，提供刚体动力学和接触仿真。

## 基本信息

| 属性 | 值 |
|------|-----|
| **开发者** | NVIDIA |
| **平台** | CPU + GPU |
| **许可证** | BSD-3-Clause（开源） |
| **文档** | https://nvidia-omniverse.github.io/PhysX/physx/5.4.1/ |

## 核心能力

| 能力 | 说明 |
|------|------|
| **刚体动力学** | 质量、惯性、关节、约束 |
| **接触动力学** | 碰撞检测、摩擦、恢复 |
| **关节类型** | 旋转、棱柱、球形、固定 |
| **执行器模型** | 位置、速度、力矩控制 |
| **GPU 加速** | 部分计算可在 GPU 上执行 |

## 在 Isaac Lab 中的角色

PhysX 是 Isaac Lab 的默认物理引擎，负责：
- 机器人关节动力学
- 物体碰撞和接触
- 重力、摩擦等物理效应

## 与 Newton 的对比

| 维度 | PhysX | Newton |
|------|-------|--------|
| **成熟度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **稳定性** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **GPU 加速** | 部分 | 完全 |
| **开源** | ✅ | ✅ |
| **可扩展性** | 有限 | 高 |

## 相关实体

- [[仿真/实体/Isaac Lab]] — 使用 PhysX 的框架
- [[仿真/实体/Isaac Sim]] — 集成 PhysX 的仿真平台
- [[仿真/实体/Newton 物理引擎]] — 替代物理引擎（实验性）
