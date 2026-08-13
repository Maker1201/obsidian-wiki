---
type: entity
area: simulation
tags:
  - 3d-platform
  - nvidia
  - usd
  - rtx
  - collaboration
sources:
  - raw/isaaclab/setup/ecosystem.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/W7mTdxhW7osr5VxcmxncopMmn7d
---

# Omniverse

> Omniverse 是 NVIDIA 开发的 3D 内容创作和仿真平台，基于 USD (Universal Scene Description) 格式，为 Isaac Sim 提供底层基础设施。

## 基本信息

| 属性 | 值 |
|------|-----|
| **开发者** | NVIDIA |
| **核心格式** | USD (Universal Scene Description) |
| **渲染** | RTX 实时光线追踪 |
| **许可证** | 多种（部分开源） |

## 核心组件

| 组件 | 用途 |
|------|------|
| **USD** | 场景描述格式 |
| **Omniverse Nucleus** | 资产服务器 |
| **Omniverse Kit** | 应用框架 |
| **RTX Renderer** | 实时光线追踪 |
| **Physics** | PhysX 集成 |

## 在 Isaac 生态中的角色

```
Omniverse (3D 平台)
    │
    ├── Isaac Sim (仿真引擎)
    │       │
    │       └── Isaac Lab (机器人学习框架)
    │
    ├── Isaac ROS (机器人操作系统)
    ├── Isaac Manipulator (机械臂)
    └── Isaac Perception (感知)
```

## USD (Universal Scene Description)

USD 是 Omniverse 的核心场景描述格式：
- **层级结构** — 场景图层级组织
- **引用机制** — 可引用外部资产
- **变体** — 同一资产的不同变体
- **实时协作** — 多人同时编辑

## 相关实体

- [[仿真/实体/Isaac Sim]] — 基于 Omniverse 的仿真引擎
- [[仿真/实体/Isaac Lab]] — 基于 Isaac Sim 的框架
