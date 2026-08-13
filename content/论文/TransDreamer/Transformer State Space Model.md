---
type: concept
area: embodied
tags:
  - TSSM
  - Transformer State Space Model
  - TransDreamer
  - 世界模型
  - 自注意力
  - 长程记忆
  - 动力学预测
sources:
  - https://arxiv.org/abs/2202.09481
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/LZwndOpjro03REx8Mwpc0Zb7nyc
---

# Transformer State Space Model (TSSM)

> TSSM（Transformer State Space Model，Transformer 状态空间模型）是 TransDreamer 论文提出的核心架构创新，用 Transformer 替代传统 RNN 进行基于模型强化学习中的动力学预测。

## 定义

TSSM 是一种将 Transformer 编码器作为世界模型核心的时序预测架构，用于替代 Dreamer 中的循环状态空间模型（RSSM）。其核心思想是利用自注意力机制使每个时间步的潜在状态能够直接访问序列中的任意历史位置，而非通过递归压缩历史。

## 动机：RNN 的长程记忆局限

| 问题 | RNN (GRU) 的表现 | 对 MBRL 的影响 |
|------|-------------------|----------------|
| **梯度消失** | 梯度随序列长度指数衰减 | 远距离事件无法影响当前策略 |
| **记忆遗忘** | 有限维度隐藏状态无法无损压缩长序列 | 关键历史信息丢失 |
| **顺序处理** | 必须按时间步顺序计算 | 训练无法并行，效率低 |
| **信用分配** | 远距离因果关系难以建立 | 需要长程记忆的任务性能差 |

在需要"记忆推理"的任务中（如 Crafter 中记住远处资源位置），RNN 的这些限制尤为突出。

## 架构对比

### RSSM (Dreamer)

```
e_1 → [GRU] → h_1 → [GRU] → h_2 → ... → h_t
         ↑           ↑                  ↑
       a_1         a_2                a_t
```

- 递归传递：$h_t = \text{GRU}(h_{t-1}, [e_t, a_t])$
- 信息需逐步通过隐藏状态传递
- $h_t$ 是 $h_{t-1}$ 的函数，远距离信息需多次压缩

### TSSM (TransDreamer)

```
[e_1,a_1] → [Transformer Encoder] → z_1
[e_2,a_2] → [Transformer Encoder] → z_2  (因果掩码)
   ...          ...                  ...
[e_t,a_t] → [Transformer Encoder] → z_t  (可直接关注任意历史)
```

- 自注意力：$z_t = \text{TransformerEncoder}([e_1, a_1, ..., e_t])$
- 直接访问：$z_t$ 通过注意力直接依赖所有历史
- 因果掩码确保 $z_t$ 仅依赖 $\leq t$ 的信息

## 核心机制

### 自注意力实现长程信用分配

```
注意力权重矩阵（因果掩码）:
        e_1  e_2  e_3  ...  e_t
   e_1 [ ✓    ✗    ✗   ...  ✗ ]
   e_2 [ ✓    ✓    ✗   ...  ✗ ]
   e_3 [ ✓    ✓    ✓   ...  ✗ ]
   ... [ ...  ...  ...  ... ...]
   e_t [ ✓    ✓    ✓   ...  ✓ ]  ← 可直接关注任意历史
```

每个 $z_t$ 通过注意力权重直接关注所有历史位置，权重由数据自动学习，无需人工指定。

### 关键设计选择

| 设计要素 | 选择 | 原因 |
|----------|------|------|
| **掩码类型** | 因果掩码（Causal Mask） | 保持时序因果性，确保 $z_t$ 不依赖未来 |
| **位置编码** | 正弦/学习位置编码 | 为 Transformer 提供时序信息 |
| **多头注意力** | 多头 | 允许同时关注不同位置的不同表示子空间 |
| **潜在状态** | 连续（高斯分布） | 与 Dreamer 保持一致，支持想象训练 |

## 与 RSSM 的详细对比

| 维度 | RSSM (GRU) | TSSM (Transformer) |
|------|------------|---------------------|
| **状态更新** | 递归：$h_t = f(h_{t-1}, x_t)$ | 全局：$z_t = \text{Attn}(x_{\leq t})$ |
| **长程访问** | 需通过递归压缩，信息衰减 | 直接关注任意历史位置 |
| **梯度传播** | 随距离指数衰减 | 通过注意力权重直接传播 |
| **并行训练** | 需按时间步顺序处理 | 可并行处理整个序列 |
| **计算复杂度** | $O(n \cdot d^2)$ | $O(n^2 \cdot d)$ |
| **记忆容量** | 受限于隐藏状态维度 | 理论上无限（受序列长度限制） |

## 在 TransDreamer 中的角色

TSSM 在 TransDreamer 中承担以下功能：

1. **观测编码**：接收 CNN 编码器的输出 $e_t$ 和历史动作 $a_t$
2. **潜在状态生成**：输出连续潜在状态 $z_t$ 的分布参数（均值、方差）
3. **下一帧预测**：从 $z_t$ 预测下一观测 $o_{t+1}$ 和奖励 $r_t$
4. **想象轨迹生成**：在策略训练时生成潜在想象轨迹

## 优势与局限

### 优势
- **长程记忆**：自注意力天然支持长程依赖，解决 RNN 的记忆瓶颈
- **并行训练**：Transformer 可并行处理整个序列，训练效率高
- **可解释性**：注意力权重可视化可揭示模型关注的历史时刻
- **信用分配**：远距离因果关系可直接建立

### 局限
- **计算复杂度**：$O(n^2)$ 的序列长度复杂度，对极长序列有挑战
- **参数量**：Transformer 参数量通常大于 GRU
- **位置编码**：需要额外的位置编码提供时序信息

## 相关概念

- [[Model-Based RL with Transformers]] — Transformer MBRL 整体范式
- [[论文/TransDreamer/论文笔记]] — TransDreamer 完整精读笔记
- [[论文/IRIS/Discrete Autoencoder World Models]] — IRIS 的离散自编码器世界模型（另一条技术路线）
