---
type: concept
area: simulation
tags:
  - newton
  - physics-engine
  - gpu-physics
  - experimental
sources:
  - raw/isaaclab/experimental-features/newton-physics-integration/index.html
  - raw/isaaclab/experimental-features/newton-physics-integration/installation.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/SzjvdIEKqoW3v6xi79hcLdREnJb
---

# Newton 物理引擎

> Newton 是 NVIDIA 开发的 GPU 加速物理引擎，作为 Isaac Lab 的实验性功能集成，旨在替代 PhysX 提供更灵活、更高效的物理仿真。

## 概述

**Newton** 是 NVIDIA 的新一代物理引擎：
- **GPU 加速** — 完全在 GPU 上运行物理计算
- **开源** — 社区可贡献和扩展
- **模块化** — 易于集成到不同仿真框架
- **高性能** — 针对大规模并行仿真优化

## 与 PhysX 的对比

| 维度 | PhysX | Newton |
|------|-------|--------|
| **平台** | CPU + GPU | 纯 GPU |
| **开源** | ❌ 闭源 | ✅ 开源 |
| **可扩展性** | 有限 | ✅ 高 |
| **接触动力学** | 成熟 | 发展中 |
| **稳定性** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **成熟度** | 生产可用 | 实验性 |

## 安装

### 前置条件

- Isaac Lab 3.0 Beta 或更高版本
- CUDA 12.0+
- NVIDIA GPU (Ampere 或更新)

### 安装步骤

```bash
# 安装 Newton 物理引擎
pip install newton-physics

# 安装 Isaac Lab Newton 扩展
cd IsaacLab
pip install -e source/isaaclab_newton
```

## Isaac Lab 3.0 Beta

Isaac Lab 3.0 是集成 Newton 的主要版本：

**新特性**：
- Newton 物理引擎支持
- 改进的求解器稳定性
- 新的训练环境

**限制**：
- 部分环境尚未迁移
- 接触动力学仍在优化
- 不建议生产使用

## 求解器类型

Newton 提供多种求解器：

| 求解器 | 特点 | 适用场景 |
|--------|------|---------|
| **MuJoCo** | 稳定、成熟 | 标准 RL 任务 |
| **SGD** | 随机梯度下降 | 大规模并行 |
| **XPBD** | 扩展位置动力学 | 可变形体 |

## 已知限制

| 限制 | 说明 |
|------|------|
| **接触稳定性** | 高速碰撞可能不稳定 |
| **软体支持** | 有限 |
| **多物理场** | 流体、布料等尚未支持 |
| **文档** | 仍在完善 |

## 相关概念

- [[仿真/实体/PhysX]] — 当前默认物理引擎
- [[仿真/概念/任务设计工作流]] — Newton 支持两种工作流
- [[仿真/概念/向量化环境]] — Newton 针对 GPU 并行优化

## 教程参考

- [[仿真/教程/00 - 仿真基础]] — 使用 Newton 创建场景
