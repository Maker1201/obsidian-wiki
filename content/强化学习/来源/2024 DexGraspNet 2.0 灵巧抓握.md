---
type: source
area: rl
tags:
  - dexterous-manipulation
  - reinforcement-learning
  - sim-to-real
  - reward-shaping
sources:
  - DexGraspNet-2.0
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Fj7SdGrVBobE4XxXfNlcYzrbnWg
---

# DexGraspNet 2.0 — 野外学习灵巧抓握

> **arXiv**: [2409.15552](https://arxiv.org/abs/2409.15552)
> **日期**: 2024-09-24

## 一句话简介

大规模 RL 框架，在仿真中训练灵巧抓握策略，通过**新型奖励塑形**实现零样本真实世界部署。

## 核心贡献

1. **大规模仿真训练**：多样化物体 + 域随机化
2. **新型奖励塑形**：接触感知 + 多目标优化
3. **零样本真实部署**：直接转移到 Shadow Hand
4. **基准测试**：50+ 物体评估

## 实验结果

- 抓握成功率：>90%（未见物体）
- 泛化性：对光照、遮挡、形状鲁棒

## 相关概念

- [[强化学习/概念/灵巧操作]]
- [[强化学习/概念/奖励函数设计]]
- [[强化学习/概念/Sim-to-Real 迁移]]
