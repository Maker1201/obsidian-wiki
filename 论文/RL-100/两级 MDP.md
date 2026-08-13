---
type: concept
area: rl
tags:
  - MDP
  - hierarchical-decision
  - denoising
  - credit-assignment
sources:
  - raw/Performant robotic manipulation with real-world reinforcement learning.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/T390d9iOjo5Xe6xKDGDckW8JnNb
---

# 两级 MDP (Two-Level MDP)

## 定义

两级 MDP 是 RL-100 用于将强化学习信号注入扩散策略去噪过程的**核心建模框架**。它将决策问题分解为两个嵌套的时间尺度，解决在高度非线性、多步生成过程中应用 RL 时信用分配（credit assignment）稀疏的问题。

## 结构

```
┌─────────────────────────────────────────────────────┐
│  环境 MDP (Environment MDP)                         │
│  时间尺度：每个控制步 t                              │
│  状态 s_t, 动作 a_t, 奖励 R_t                       │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │  去噪 MDP (Denoising MDP)                   │   │
│  │  时间尺度：K 步去噪 (τ_K → τ_0)            │   │
│  │  去噪状态 s^k, 去噪动作 a^{τ_{k-1}}         │   │
│  │  共享环境级优势 A_t 跨所有 K 步             │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

### 环境 MDP

标准的机器人控制设置：
- **状态** $s_t$：机器人状态 + 环境观测
- **动作** $a_t$：执行的单步或 action chunk
- **奖励** $R_t$：任务成功信号（稀疏 + 效率奖励）

### 去噪 MDP

嵌入在每个环境时间步内的 K 步扩散过程：
- **去噪状态** $s^k$：第 k 步去噪时的中间表示
- **去噪动作** $a^{\tau_{k-1}}$：第 k 步的去噪输出
- **转移**：由扩散逆向过程定义

## 统一 PPO 目标

### 公式

$$J_i(\pi) = \mathbb{E}_{s_t \sim \rho_{\pi_i}, a_t \sim \pi_i}[\sum_{k=1}^{K} \min(r_k(\pi) A_t, \text{clip}(r_k(\pi), 1-\epsilon, 1+\epsilon) A_t)]$$

### 关键设计

| 要素 | 说明 |
|------|------|
| $r_k(\pi)$ | per-denoising-step importance ratio |
| $A_t$ | 环境级优势，**共享**跨所有 K 个去噪步 |
| $\epsilon$ | PPO 裁剪参数 |

### 核心洞见

**在全部 K 个去噪步骤上共享相同的环境级优势 $A_t$**：
- 提供**密集学习信号**贯穿整个去噪链
- 保持与**环境奖励结构一致**
- 避免仅在最终动作上应用奖励导致的信用分配稀疏

## 为什么需要两级建模

### 朴素方法的问题

如果仅在最终去噪输出 $a^{\tau_0}$ 上应用 RL：
- 奖励信号需要反向通过 K 步非线性去噪步骤
- 梯度消失/爆炸
- 难以学习哪些去噪步骤对最终成功贡献最大

### 两级建模的优势

| 优势 | 说明 |
|------|------|
| 密集信号 | 每个去噪步都接收学习信号 |
| 稳定更新 | 共享优势避免步间冲突 |
| 保持结构 | 不破坏扩散过程的生成结构 |
| 可解释性 | 可分析各去噪步的贡献 |

## 数学细节

### 环境级优势（离线）

$$A_t^{off} = Q_\psi(s_t, a_t) - V_\psi(s_t)$$

其中 critics 通过 IQL 在数据集 $\mathcal{D}_m$ 上预训练。

### 环境级优势（在线）

$$A_t^{on} = \text{GAE}(\lambda, \gamma; R_t, V_\psi)$$

使用广义优势估计，带 bootstrap。

### Per-step Importance Ratio

$$r_k(\pi) = \frac{\pi(a^{\tau_{k-1}} | s^k)}{\pi_{behavior}(a^{\tau_{k-1}} | s^k)}$$

使用 stochastic DDIM 子策略的对数似然计算。

## 与相关概念的关系

- [[扩散策略]]：两级 MDP 是其 RL 微调的基础
- [[PPO]]：在两级 MDP 上优化的算法
- [[OPE 门控]]：离线阶段保守更新的机制
- [[Consistency Model]]：蒸馏后不再需要多级去噪
