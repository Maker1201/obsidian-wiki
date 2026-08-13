---
type: concept
area: rl
tags:
  - offline-rl
  - policy-evaluation
  - conservative-update
  - AM-Q
  - monotonic-improvement
sources:
  - raw/Performant robotic manipulation with real-world reinforcement learning.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Ard4dQOGmoB39qx4xBKcHhlhnVf
---

# OPE 门控 (Offline Policy Evaluation Gate)

## 定义

OPE 门控是 RL-100 离线 RL 阶段用于确保策略**保守、单调改进**的机制。它使用 approximate model-Q function (AM-Q) 作为离线策略评估器，仅在候选策略被保守预测为改进时才推进行为策略。

## 动机

### 问题：离线 RL 的过度乐观

在固定数据集 $\mathcal{D}_m$ 上进行多次 PPO 更新时：
- 策略可能推向数据集**低支撑区域**
- 价值/优势估计在这些区域**不可靠**
- 过度乐观的更新导致**性能崩溃**

### 解决方案

引入 OPE 门控，在每次内层更新前评估候选策略，仅接受保守改进。

## AM-Q 评估器

### 公式

$$(\hat{J})^{AM-Q}(\pi) = \mathbb{E}_{(s,a) \sim (\hat{T}, \pi)}[\sum_{t=0}^{H-1} Q_\psi(s_t, a_t)]$$

### 组件

| 组件 | 说明 |
|------|------|
| $\hat{T}$ | 学习的环境转移模型 |
| $Q_\psi$ | 在 $\mathcal{D}_m$ 上预训练的价值函数（IQL） |
| $\pi$ | 候选策略 |

## 门控条件

### 接受条件

$$(\hat{J})^{AM-Q}(\pi) - (\hat{J})^{AM-Q}(\pi_{m,i}) \geq \delta$$

### 自适应阈值

$$\delta = 0.05 \cdot |(\hat{J})^{AM-Q}(\pi_{m,i})|$$

### 更新规则

- **接受**：$\pi_{m,i+1} := \pi$（推进行为策略）
- **拒绝**：$\pi_{m,i+1} := \pi_{m,i}$（保持当前行为策略）

## 在 RL-100 流水线中的位置

```
迭代 m
├── 在 D_m 上预训练 critics (Q_ψ, V_ψ)
├── 在 D_m 上预训练转移模型 T_θ
├── 内层迭代 i:
│   ├── 通过 PPO 更新得到候选 π
│   ├── OPE 评估: (Ĵ)^{AM-Q}(π) vs (Ĵ)^{AM-Q}(π_{m,i})
│   ├── 若改进 ≥ δ: 接受 π_{m,i+1} = π
│   └── 否则: 拒绝 π_{m,i+1} = π_{m,i}
├── 收集新 rollout D_new
├── 合并 D_{m+1} = D_m ∪ D_new
└── IL 再训练 π_{m+1}^IL
```

## 与其他方法对比

| 方法 | 保守机制 | 特点 |
|------|----------|------|
| **RL-100 OPE** | AM-Q 门控 | 自适应阈值，单调改进 |
| BPPO | Clipped surrogate | 行为正则化，无显式 OPE |
| CQL | 价值下推 | 保守价值估计 |
| IQL | 期望回归 | 避免 OOD 查询 |

## 关键性质

1. **单调性**：行为策略的性能单调不减
2. **保守性**：通过自适应阈值控制改进幅度
3. **无需环境交互**：纯模型-based 评估，节省真实硬件时间
4. **与 IL 再训练协同**：IL 保持多模态性，OPE 保证改进方向

## 相关概念

- [[两级 MDP]]：OPE 门控保护的对象
- [[PPO]]：被门控的优化算法
- [[IQL]]：训练 critics 的方法
- [[迭代离线 RL]]：OPE 门控所在的流水线
