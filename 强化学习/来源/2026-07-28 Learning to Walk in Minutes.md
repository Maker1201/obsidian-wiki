---
type: source
area: rl
tags:
  - legged-robot
  - fast-simulation
  - Isaac-Gym
  - PPO
sources:
  - Learning-to-Walk-in-Minutes
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/DCcbdGeyroiroUxlpGlcyE2fnbb
---

# Learning to Walk in Minutes

> **arXiv**: [2208.07860](https://arxiv.org/abs/2208.07860)
> **作者**: Nikita Rudin, David Hoeller, Philipp Reist, Marco Hutter (ETH Zurich)
> **日期**: 2022-08-16 | **会议**: CoRL 2022

## 一句话简介

利用 **Isaac Gym** 的 GPU 并行仿真，在**几分钟内**训练四足机器人行走策略。

## 核心贡献

1. **极快训练**：单 GPU 5 分钟训练
2. **Legged Gym 框架**：腿式 RL 标准框架
3. **简洁奖励**：速度跟踪 + 惩罚项

## 训练配置

| 参数 | 值 |
|------|-----|
| 并行环境 | 4096 |
| 算法 | PPO |
| 训练时间 | ~5 分钟 |
| GPU | RTX 3090 |

## 相关概念

- [[强化学习/概念/Isaac Gym]]
- [[强化学习/概念/腿式机器人运动控制]]
- [[强化学习/概念/PPO 近端策略优化]]
