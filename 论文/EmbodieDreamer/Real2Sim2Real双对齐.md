---
type: concept
area: embodied
tags:
  - world-model
  - real2sim2real
  - physaligner
  - visaligner
  - video-diffusion
  - differentiable-physics
  - sim2real
sources:
  - 2025-07-07_EmbodieDreamer-Real2Sim2Real.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/PwVzdS6qZo95xKxug1kcSPWZnXc
---

# Real2Sim2Real 双对齐（PhysAligner + VisAligner）

## 概述

Real2Sim2Real 双对齐是论文 "EmbodieDreamer: Advancing Real2Sim2Real Transfer for Policy Training via Embodied World Modeling" 提出的核心框架，从物理和外观两个角度同时减少 Real2Sim2Real 差距。

## 背景问题

| 问题 | 说明 |
|------|------|
| **数据获取困难** | 收集大规模高质量真实世界具身 AI 数据成本高昂且效率低下 |
| **物理差距** | 仿真器与真实世界在动力学上存在差异 |
| **外观差距** | 仿真渲染与真实视觉外观存在差异 |

## 核心组件

### 1. PhysAligner（物理对齐器）

| 方面 | 说明 |
|------|------|
| **机制** | 可微分物理模块 |
| **优化参数** | 控制增益、摩擦系数等机器人特定参数 |
| **效果** | 与模拟退火方法相比，物理参数估计误差减少 3.74%，优化速度提高 89.91% |

### 2. VisAligner（视觉对齐器）

| 方面 | 说明 |
|------|------|
| **机制** | 条件视频扩散模型（Conditional Video Diffusion Model） |
| **功能** | 将低保真模拟渲染转化为照片级真实视频 |
| **效果** | 生成照片级真实环境用于策略训练 |

## 核心思想

```
真实世界参考 → PhysAligner（物理对齐）+ VisAligner（外观对齐）
                                        ↓
                              照片级真实环境 → 策略训练 → 真实世界部署
```

## 实验验证

| 指标 | 结果 |
|------|------|
| **物理参数估计误差** | 减少 3.74%（vs 模拟退火） |
| **优化速度** | 提高 89.91% |
| **真实世界任务成功率** | 提高 29.17% |

## 与其他方法的对比

| 特性 | 传统 Sim2Real | Real2Sim2Real 双对齐 |
|------|---------------|----------------------|
| **物理对齐** | 无/手动 | PhysAligner 自动优化 |
| **外观对齐** | 无 | VisAligner 视频扩散 |
| **任务成功率** | 基线 | +29.17% |

## 适用场景

| 场景 | 说明 |
|------|------|
| **具身 AI 策略训练** | 在照片级真实环境中训练机器人策略 |
| **数据增强** | 生成多样化训练数据 |
| **Sim2Real 迁移** | 减少仿真到真实的差距 |

## 延伸阅读

- [[具身智能/概念/世界模型]] — 预测未来世界状态的模型
- [[具身智能/概念/Sim-to-Real Gap]] — 仿真到真实差距
- [[Sim-to-Real 迁移]] — 仿真到真实机器人部署的方法论
