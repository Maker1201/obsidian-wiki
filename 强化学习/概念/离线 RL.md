---
type: concept
area: rl
tags: [offline-reinforcement-learning, batch-rl, imitation-learning, data-driven]
sources: [Offline-RL-Manipulation, Sim2Real-Offline-RL]
created: 2026-07-28
updated: 2026-07-28
---

# 离线 RL (Offline Reinforcement Learning)

## 概述

**离线 RL (Offline RL)**，又称**批量 RL (Batch RL)**，是指从**预先收集的固定数据集**中学习策略，而无需与环境进行在线交互。这对于**真实机器人**场景尤为重要，因为在线交互成本高、风险大。

## 核心挑战

### 分布偏移 (Distribution Shift)

在线 RL：数据来自当前策略
离线 RL：数据来自未知行为策略

$$Q(s,a) \text{ 估计误差} \propto \text{数据分布与目标策略分布的距离}$$

## 主要算法

### 1. BCQ (Batch-Constrained Q-learning)

**思想**：限制策略接近数据分布

$$\pi(s) = \arg\max_{a \in \text{Data}} Q(s,a)$$

### 2. CQL (Conservative Q-Learning)

**思想**：保守估计 Q 值，惩罚 OOD 动作

$$\mathcal{L}_{CQL} = \alpha \cdot (\mathbb{E}_{s \sim \mathcal{D}}[\log \sum_a e^{Q(s,a)}] - \mathbb{E}_{s,a \sim \mathcal{D}}[Q(s,a)])$$

### 3. IQL (Implicit Q-Learning)

**思想**：隐式 Q 学习，无需显式策略约束

### 4. TD3+BC

**思想**：TD3 + 行为克隆正则化

## 在机器人操作中的应用

### 优势
- **安全**：无需真实世界探索
- **数据复用**：利用历史数据
- **预训练**：仿真中预训练，真实世界部署

### 应用场景
- 仿真到真实迁移
- 多任务学习
- 数据稀缺任务

## 与在线 RL 的对比

| 特性 | 在线 RL | 离线 RL |
|------|---------|---------|
| **数据收集** | 在线交互 | 固定数据集 |
| **探索** | 可以探索 | 无法探索 |
| **分布偏移** | 无 | 有 |
| **安全性** | 可能不安全 | 安全 |
| **样本效率** | 低 | 高 |
| **渐近性能** | 高 | 可能受限 |

## 混合方法：离线 → 在线

```
1. 离线预训练：从历史数据学习
2. 在线微调：少量真实交互优化
3. 部署：最终策略
```

这种方法结合了两者的优势。

## 相关概念

- [[强化学习/概念/Sim-to-Real 迁移]]
- [[强化学习/概念/模仿学习]]
- [[强化学习/概念/BCQ]]
- [[强化学习/概念/CQL]]
