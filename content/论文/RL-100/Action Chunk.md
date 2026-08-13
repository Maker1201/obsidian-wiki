---
type: concept
area: rl
tags:
  - action-chunk
  - action-sequence
  - control-mode
  - precision-task
sources:
  - raw/Performant robotic manipulation with real-world reinforcement learning.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/IAZ0dMfLRoBtoPx7xNecCxxHnfh
---

# Action Chunk (动作分块)

## 定义

Action Chunk 是一种机器人控制模式，策略在每个决策步输出一个**动作序列**（chunk）而非单个动作。该序列在接下来的 $n_c$ 个时间步内依次执行，然后策略再次推理。

## 两种控制模式对比

| 模式 | 输出 | 执行方式 | 适用场景 |
|------|------|----------|----------|
| **单步控制** | $u_t \in \mathbb{R}^{d_a}$ | 立即执行 | 需要快速闭环反应的任务 |
| **Action Chunk** | $[u_t, \ldots, u_{t+n_c-1}] \in \mathbb{R}^{n_c d_a}$ | 依次执行 $n_c$ 步 | 协调/高精度任务 |

## 参数

- **Chunk 大小** $n_c$：通常 8-16 步
- **预测视界**：策略一次性预测未来 $n_c$ 个动作

## 在 RL-100 中的应用

### 任务特定选择

| 任务 | 控制模式 | 原因 |
|------|----------|------|
| Push-T | 单步 | 需要连续、高精确闭环反应 |
| Bowling | 单步 | 动态接触需要快速反应 |
| Unscrewing | Action Chunk | 减少抖动，限制误差累积 |
| Soft-towel folding | Action Chunk | 协调任务，平滑运动 |
| Box folding | Action Chunk | 长时域双臂协调，精度敏感 |

### 统一骨干

两种模式共享相同的扩散骨干，仅输出头不同：
- 单步：$\mathbb{R}^{d_a}$
- Chunk：$\mathbb{R}^{n_c d_a}$

## 优势与劣势

### 优势

| 优势 | 说明 |
|------|------|
| 减少抖动 | 平滑的动作序列 |
| 限制误差累积 | 避免单步误差的逐步放大 |
| 协调性 | 适合双臂协调任务 |
| 效率 | 减少推理频率（每 $n_c$ 步推理一次） |

### 劣势

| 劣势 | 说明 |
|------|------|
| 反应延迟 | 无法对突发干扰快速反应 |
| 固定视界 | chunk 内动作无法根据新观测调整 |

## 与扩散策略的整合

在 RL-100 中，action chunk 作为扩散目标的参数化：

$$a_t^{\tau_0} = [u_t, \ldots, u_{t+n_c-1}] \in \mathbb{R}^{n_c d_a}$$

去噪器预测整个 chunk 的噪声，DDIM 采样生成整个动作序列。

## 相关概念

- [[扩散策略]]：action chunk 是其输出参数化选项
- [[两级 MDP]]：RL 微调同样适用于 chunk 模式
- [[Consistency Model]]：蒸馏后 chunk 单步生成
