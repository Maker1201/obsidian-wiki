---
type: concept
area: embodied
tags:
  - MBRL
  - 模型强化学习
  - Transformer
  - TransDreamer
  - 世界模型
  - 潜在想象
  - 共享表示
sources:
  - https://arxiv.org/abs/2202.09481
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/U044dV2h4ohUk7x5ArYcnHJcn1b
---

# Model-Based RL with Transformers

> 将 Transformer 架构引入基于模型的强化学习（Model-Based RL, MBRL），构建 Transformer 世界模型和 Transformer 策略网络，通过共享表示实现训练稳定性，是 TransDreamer 开创的技术范式。

## 定义

Model-Based RL with Transformers 是一种将 Transformer 架构全面引入 MBRL 框架的技术范式，包括：
- **Transformer 世界模型**：用 Transformer 替代 RNN 进行动力学预测
- **Transformer 策略**：策略网络同样基于 Transformer 架构
- **共享表示**：世界模型和策略网络共享 Transformer 主干和潜在空间

## 背景：Dreamer 范式

TransDreamer 建立在 Dreamer 的 MBRL 范式之上：

| 组件 | Dreamer 实现 | 功能 |
|------|-------------|------|
| **世界模型** | RSSM (GRU) | 编码世界动力学 |
| **策略** | MLP Actor-Critic | 在潜在空间中决策 |
| **训练** | 潜在想象 | 在想象轨迹上训练策略 |

Dreamer 的核心思想：在潜在空间（而非像素空间）中学习世界模型，再通过想象（imagination）训练策略，大幅提升样本效率。

## Transformer MBRL 的核心设计

### 1. Transformer 世界模型

用 Transformer 替代 RNN 进行时序预测：

```
传统 MBRL:  o_t → Encoder → e_t → RNN → h_t → Decoder → ô_{t+1}
Transformer MBRL:  o_t → Encoder → e_t → Transformer → z_t → Decoder → ô_{t+1}
```

关键区别：RNN 通过递归压缩历史，Transformer 通过自注意力直接访问历史。

### 2. Transformer 策略

策略网络同样基于 Transformer 架构：

```
传统:  h_t → MLP → a_t
Transformer:  z_{≤t} → Transformer → a_t
```

Transformer 策略能够利用完整的时序上下文进行决策，而非仅依赖当前压缩状态。

### 3. 共享表示机制

TransDreamer 的关键设计——世界模型和策略共享 Transformer 主干：

```
            ┌—— 世界模型任务（重构、预测）
共享 Transformer ———┤
            └—— 策略任务（动作选择、价值估计）
```

共享机制的好处：

| 好处 | 说明 |
|------|------|
| **表示一致性** | 世界模型和策略使用相同的特征空间 |
| **训练稳定性** | 避免表示漂移（representation drift） |
| **参数效率** | 减少总参数量 |
| **知识迁移** | 世界模型学到的时序特征直接服务于策略 |

## 训练流程

### 阶段一：世界模型训练

从真实观测序列学习 Transformer 世界模型：

$$\mathcal{L}_{world} = \mathcal{L}_{reconstruction} + \beta \cdot \mathcal{L}_{KL}$$

- 重构损失：确保潜在状态能重构原始观测
- KL 散度：正则化潜在状态分布

### 阶段二：潜在想象策略训练

从世界模型采样的潜在轨迹上训练策略：

1. 从当前真实状态 $z_t$ 开始
2. 使用世界模型预测下一潜在状态：$z_{t+1} \sim p(z_{t+1} | z_t, a_t)$
3. 策略选择动作：$a_t \sim \pi(a_t | z_{\leq t})$
4. 重复生成想象轨迹：$z_t, a_t, z_{t+1}, a_{t+1}, ...$
5. 在想象轨迹上优化 actor-critic

### 阶段三：联合微调（可选）

世界模型和策略网络联合微调，进一步优化性能。

## 与相关范式的对比

| 范式 | 世界模型 | 策略 | 代表工作 |
|------|----------|------|----------|
| **Dreamer** | RNN (GRU) | MLP | DreamerV1/V2/V3 |
| **TransDreamer** | Transformer | Transformer (共享) | TransDreamer |
| **IRIS** | 离散自编码器 + Transformer | 基于 token 的策略 | IRIS |
| **MuZero** | RNN | MCTS 规划 | MuZero |

## 优势与挑战

### 优势
- **长程记忆**：自注意力天然支持长程依赖建模
- **样本效率**：MBRL 的想象训练范式保持样本效率
- **训练稳定性**：共享表示减少模块间不一致
- **并行性**：Transformer 可并行处理序列

### 挑战
- **计算复杂度**：$O(n^2)$ 的注意力复杂度
- **超参数敏感**：Transformer 架构超参数（层数、头数、维度）需仔细调优
- **连续控制泛化**：在复杂连续控制任务上的表现仍需进一步验证

## 相关概念

- [[Transformer State Space Model]] — TSSM 架构详解
- [[论文/TransDreamer/论文笔记]] — TransDreamer 完整精读笔记
- [[论文/IRIS/Discrete Autoencoder World Models]] — IRIS 的离散自编码器世界模型
- [[论文/IRIS/Atari 100k Benchmark]] — Atari 100k 基准测试
