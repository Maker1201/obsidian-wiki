---
type: concept
area: rl
tags:
  - policy-gradient
  - on-policy
  - continuous-control
  - foundational
sources:
  - PPO-Proximal-Policy-Optimization
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/CpUZdJZ4Qo6mbyx4HG4ctzgAnvg
---

# PPO — 近端策略优化

## 概述

PPO (Proximal Policy Optimization) 是目前**最广泛使用的在线策略梯度算法**，由 OpenAI 的 John Schulman 等人于 2017 年提出。它通过**裁剪代理目标函数**限制策略更新幅度，在保持 TRPO 稳定性的同时大幅简化实现。

## 核心思想

### 1. 概率比与策略更新

PPO 通过概率比衡量新旧策略的差异：

$$r_t(\theta) = \frac{\pi_\theta(a_t|s_t)}{\pi_{\theta_{old}}(a_t|s_t)}$$

### 2. 裁剪代理目标

$$L^{CLIP}(\theta) = \mathbb{E}\left[\min\left(r_t(\theta)\hat{A}_t,\ \text{clip}(r_t(\theta), 1-\varepsilon, 1+\varepsilon)\hat{A}_t\right)\right]$$

- 当概率比超出 $[1-\varepsilon, 1+\varepsilon]$ 范围时裁剪
- 防止策略更新过大导致性能崩溃

### 3. 多 Epoch 更新

- 同一批数据可复用多个 epoch
- 提高样本效率（相比单步更新的 REINFORCE）

## 算法流程

```
对于每次迭代：
  1. 使用 π_θ_old 收集一批轨迹
  2. 计算 GAE 优势估计 Â_t
  3. 对于 K 个 epoch：
     - 计算概率比 r_t(θ)
     - 计算裁剪代理目标 L^CLIP
     - 通过 Adam 更新 θ
  4. θ_old ← θ
```

## 关键超参数

| 参数 | 典型值 | 说明 |
|------|--------|------|
| ε (clip) | 0.2 | 裁剪范围，控制更新幅度 |
| γ | 0.99 | 折扣因子 |
| λ (GAE) | 0.95 | GAE 参数，平衡偏差-方差 |
| 学习率 | 3e-4 | Adam 优化器学习率 |
| Epochs | 10 | 每次数据复用次数 |
| Batch size | 64-2048 | 小批量大小 |
| 熵系数 | 0.0-0.01 | 可选，鼓励探索 |

## 在机器人中的应用

### 腿式机器人
- **Legged Gym**：默认训练算法
- **RMA**：基础策略训练
- **Extreme Parkour**：复杂技能学习

### 机械臂
- 连续动作空间操作任务
- 与域随机化结合实现 Sim-to-Real

### 无人机
- 飞行姿态控制
- 轨迹跟踪

## 优势与局限

### ✅ 优势
- 实现简单，易于调试
- 稳定性好，对超参数不敏感
- 支持并行采样，适合 GPU 仿真
- 社区支持广泛，实现成熟

### ❌ 局限
- 在线策略，样本效率不如离策略方法
- 需要大量环境交互
- 不适合样本极度受限的真实机器人场景

## 与其他算法的关系

| 算法 | 关系 |
|------|------|
| [[TRPO]] | PPO 的前身，PPO 是其简化版 |
| [[SAC]] | 离策略替代，样本效率更高 |
| [[A2C-A3C]] | 共享演员-评论家框架 |
| [[GAE]] | PPO 的标准优势估计方法 |

## 代码示例（伪代码）

```python
for iteration in range(num_iterations):
    # 1. 采样
    trajectories = collect_trajectories(env, policy)
    
    # 2. 计算 GAE
    advantages = compute_gae(trajectories, gamma, lam)
    
    # 3. 多 epoch 更新
    for epoch in range(K):
        for batch in mini_batches(trajectories, advantages):
            ratio = policy.prob_ratio(batch)
            surr1 = ratio * batch.advantages
            surr2 = clamp(ratio, 1-eps, 1+eps) * batch.advantages
            loss = -min(surr1, surr2).mean()
        
        optimizer.zero_grad()
        loss.backward()
        optimizer.step()
```

## 延伸阅读

- 原始论文：[arXiv:1707.06347](https://arxiv.org/abs/1707.06347)
- OpenAI Spinning Up 文档
- CleanRL 实现（开源）
