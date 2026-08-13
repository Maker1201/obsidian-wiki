---
type: source
area: rl
tags:
  - diffusion-model
  - visuomotor-policy
  - imitation-learning
  - manipulation
sources:
  - Diffusion-Policy
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/HS0ydcQWBoEmsUxY6CEcVy2bnWc
---

# Diffusion Policy — 基于扩散的视运动策略

> **arXiv**: [2303.04137](https://arxiv.org/abs/2303.04137)
> **作者**: Cheng Chi, Zhenjia Xu, Siyuan Feng 等 (Columbia University)
> **日期**: 2023-03-07

## 一句话简介

将机器人视运动策略建模为**条件扩散过程**，从噪声中"生长"出动作序列，有效捕捉多模态动作分布。

## 核心贡献

1. **扩散策略表示**：策略 = 条件扩散模型
2. **多模态能力**：处理多个有效动作（如不同角度的抓握）
3. **样本高效**：从少量演示学习
4. **视觉输入**：直接从图像学习

## 关键优势

- 能表示多模态分布（传统高斯策略做不到）
- 对不确定性鲁棒
- 在多个操作基准上 SOTA

## 相关概念

- [[强化学习/概念/扩散策略]]
- [[强化学习/概念/模仿学习]]
- [[强化学习/概念/多模态策略]]
