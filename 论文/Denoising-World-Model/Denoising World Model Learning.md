---
type: concept
area: embodied
tags:
  - world-model
  - denoising
  - diffusion
  - reinforcement-learning
  - dynamics-modeling
sources:
  - raw/论文/World Models/2024-08-26_Denoising-World-Model-Learning-Humanoid.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JkO1dt8kSom9PjxxHdjcoQk1ntb
---

# Denoising World Model Learning

## 定义

**Denoising World Model Learning (DWL)** 是一种将去噪扩散（denoising diffusion）机制引入世界模型（world model）学习的框架。其核心思想是通过去噪过程学习环境的状态转移动态（state transition dynamics），而非传统的确定性单步预测，从而增强世界模型对复杂、不确定动态的建模能力。

## 核心机制

### 去噪扩散与动态建模的联系

| 方面 | 传统世界模型 | DWL 去噪式世界模型 |
|---|---|---|
| 建模方式 | 确定性单步预测 | 概率化多步去噪 |
| 不确定性捕捉 | 有限 | 强 |
| 训练目标 | 最小化预测误差 | 学习去噪分布 |
| 动态表示 | 点估计 | 分布估计 |

### 技术要点

- **去噪过程**：世界模型通过逐步去噪（iterative denoising）生成未来状态的分布，能够更好地建模复杂地形下的多模态动态。
- **端到端 RL**：在世界模型内部直接进行策略优化，避免真实世界试错。
- **统一网络**：单一神经网络通过条件化或编码机制处理多种地形。

## 与相关方法的对比

| 方法 | 动态建模 | Sim2Real | 多地形泛化 |
|---|---|---|---|
| 传统 RL | 无显式模型 | 需大量微调 | 差 |
| DreamerV3 | 循环状态空间模型 | 部分泛化 | 中等 |
| **DWL** | **去噪扩散模型** | **零样本** | **强** |

## 相关概念

- [[零样本 Sim2Real 迁移]]
- [[具身智能/概念/世界模型]]
- [[强化学习/概念/世界模型]]
