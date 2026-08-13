---
type: concept
area: embodied
tags: [video-prediction, occupancy-model, diffusion-model, latent-space, discounted-distribution, world-model]
sources: [raw/论文/World Models/2024-07-12_Video_Occupancy_Models.md]
created: 2026-07-29
updated: 2026-07-29
---

# Video Occupancy Models (VOCs)

## 定义

**Video Occupancy Models (VOCs)** 是一种专为下游控制任务设计的视频预测模型家族。其核心思想是在紧凑的潜在空间（compact latent space）中直接预测未来状态的折扣分布（discounted distribution of future states），从而避免在像素空间中逐帧预测以及多步 rollout 展开带来的累积误差。VOCs 基于扩散模型（diffusion models）框架构建，是"占用模型"（occupancy model）思想在视频预测领域的扩展。

## 核心设计理念

| 设计维度 | 传统视频模型 | VOCs |
|---|---|---|
| 预测空间 | 像素空间（pixel space） | 潜在空间（latent space） |
| 预测方式 | 逐帧多步 rollout | 单步折扣分布预测 |
| 训练目标 | 重建/生成质量 | 下游控制性能 |
| 误差传播 | 多步累积 | 单步无累积 |

### 1. 潜在空间表征（Latent Space Representation）

- 使用编码器将高维视频帧压缩为低维潜在向量 $z_t$
- 在潜在空间中进行预测，避免像素级冗余
- 优势：计算效率更高、表征更紧凑、对控制任务更相关

### 2. 单步折扣分布预测（Single-Step Discounted Distribution）

- 预测目标：$p(z_{t+1:T} \mid z_{\leq t})$ 的折扣形式
- 折扣因子 $\gamma$ 控制对未来不同时间步的关注程度
- 一次性输出整个未来分布的近似，无需逐步展开
- 关键优势：**消除多步 rollout 的累积误差**，这对控制任务至关重要

### 3. 扩散模型基础

- 使用去噪扩散概率模型（DDPM）框架
- 支持对多模态未来分布的建模（一个过去可能对应多种未来）
- 通过条件扩散过程实现从历史到未来的映射

## 与传统世界模型的对比

| 对比维度 | PlaNet/Dreamer 系列 | GAIA-1/DriveDreamer | VOCs |
|---|---|---|---|
| 预测粒度 | 潜在状态序列 | 像素视频帧 | 潜在空间占用分布 |
| 预测方式 | 循环 rollout | 自回归生成 | 单步折扣分布 |
| 主要用途 | 策略学习（RL） | 视频生成质量 | 下游控制任务 |
| 多步误差 | 严重 | 中等 | 无（单步） |
| 是否像素级 | 否（latent） | 是（pixel） | 否（latent） |

## 与控制任务的关系

VOCs 的设计直接服务于下游控制：

1. **紧凑表征**：潜在空间过滤掉与任务无关的视觉细节
2. **长期预测**：折扣分布天然编码了"什么未来状态更重要"
3. **规划友好**：单步预测支持快速模型预测控制（MPC）
4. **避免 hallucination**：latent 空间约束比像素生成更稳定

## 相关概念

- [[具身智能/概念/世界模型]] — 世界模型的通用框架
- [[强化学习/概念/世界模型]] — Dreamer 系列的潜在空间世界模型
- [[论文/OccSora/OccSora]] — 4D 占用世界模型（同领域相关方法）
- [[论文/DOME/DOME]] — 扩散占用世界模型
- [[论文/DreamerV3/论文笔记|DreamerV3]] — 潜在空间世界模型基线（系列最新进展）
