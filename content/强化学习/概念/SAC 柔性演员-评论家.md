---
type: concept
area: rl
tags:
  - off-policy
  - maximum-entropy
  - continuous-control
  - sample-efficient
sources:
  - SAC-Soft-Actor-Critic
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/HIXDd2MZuoXgLRxgdF0cUCDLn8f
---

# SAC — 柔性演员-评论家

## 概述

SAC (Soft Actor-Critic) 是基于**最大熵强化学习框架**的离策略演员-评论家算法，由 Tuomas Haarnoja 等人（Sergey Levine 组）于 2018 年提出。它在连续控制任务上实现了**样本效率和稳定性的最佳平衡**。

## 核心思想

### 1. 最大熵框架

传统 RL 只最大化期望回报，SAC 同时最大化**熵**：

$$J(\pi) = \sum_{t=0}^{T} \mathbb{E}\left[r_t + \alpha \mathcal{H}(\pi(\cdot|s_t))\right]$$

- **熵正则化**鼓励探索
- 避免策略过早收敛到次优解
- 提高对干扰的鲁棒性

### 2. 演员-评论家架构

- **演员（Actor）**：输出动作分布，最大化 Q 值 + 熵
- **评论家（Critic）**：双 Q 网络，减少过估计
- **目标网络**：软更新，提高稳定性

### 3. 离策略学习

- 使用经验回放缓冲区
- 可复用历史数据
- 样本效率显著高于在线策略方法

## 算法核心

### 评论家损失

$$J_Q = \mathbb{E}\left[\left(Q(s,a) - \left(r + \gamma \mathbb{E}_{a'\sim\pi}[Q(s',a') - \alpha\log\pi(a'|s')]\right)\right)^2\right]$$

### 演员损失

$$J_\pi = \mathbb{E}_{a\sim\pi}\left[\alpha\log\pi(a|s) - Q(s,a)\right]$$

### 自动温度调节（SAC-v1.5+）

自动调整熵系数 α，无需手动调参：

$$J(\alpha) = \mathbb{E}\left[-\alpha\log\pi(a|s) - \alpha\bar{\mathcal{H}}\right]$$

## 关键超参数

| 参数 | 典型值 | 说明 |
|------|--------|------|
| γ | 0.99 | 折扣因子 |
| τ | 0.005 | 目标网络软更新系数 |
| 学习率 | 3e-4 | Adam 优化器 |
| 缓冲区大小 | 1M-10M | 经验回放缓冲区 |
| Batch size | 256 | 小批量大小 |
| α | 自动/0.2 | 熵正则化系数 |

## 在机器人中的应用

### 样本受限场景
- 真实机器人训练（减少交互次数）
- 数据采集成本高的任务

### 连续控制
- 机械臂操作
- 腿式机器人运动
- 无人机控制

### 多模态行为
- 需要多样化探索的任务
- 避免局部最优

## 与 PPO 的对比

| 特性 | PPO | SAC |
|------|-----|-----|
| **策略类型** | 在线 | 离策略 |
| **样本效率** | 中等 | 高 |
| **探索机制** | 策略随机性 | 最大熵 |
| **稳定性** | 好 | 非常好 |
| **实现复杂度** | 低 | 中 |
| **适用场景** | 仿真大规模训练 | 真实机器人/样本受限 |
| **并行采样** | 支持 | 有限 |

## 优势与局限

### ✅ 优势
- 样本效率极高
- 稳定性最好（跨随机种子）
- 自动温度调节简化调参
- 适合真实机器人

### ❌ 局限
- 实现比 PPO 复杂
- 超参数（如 α）仍需调整
- 并行采样不如 PPO 灵活

## 代码示例（伪代码）

```python
# 初始化
actor = GaussianActor(state_dim, action_dim)
critic1, critic2 = QNetwork(...), QNetwork(...)
target_critic1, target_critic2 = copy(critic1), copy(critic2)
replay_buffer = ReplayBuffer(capacity=1_000_000)

for step in range(total_steps):
    # 采样
    action = actor.sample(state)
    next_state, reward, done = env.step(action)
    replay_buffer.push(state, action, reward, next_state, done)
    
    # 更新
    batch = replay_buffer.sample(256)
    
    # 评论家更新
    with torch.no_grad():
        next_action, next_log_prob = actor.sample(next_state)
        target_q = reward + gamma * (min(target_critic1, target_critic2) - alpha * next_log_prob)
    critic_loss = F.mse_loss(critic1(state, action), target_q) + F.mse_loss(critic2(state, action), target_q)
    
    # 演员更新
    action, log_prob = actor.sample(state)
    actor_loss = (alpha * log_prob - min(critic1, critic2)).mean()
    
    # 软更新目标网络
    soft_update(target_critic1, critic1, tau)
    soft_update(target_critic2, critic2, tau)
```

## 延伸阅读

- 原始论文：[arXiv:1801.01290](https://arxiv.org/abs/1801.01290)
- 自动温度调节版本：Haarnoja et al. 2019
- Stable-Baselines3 实现
