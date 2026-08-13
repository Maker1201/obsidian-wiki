---
type: concept
area: rl
tags:
  - benchmark
  - Atari
  - sample-efficiency
  - model-based-RL
  - evaluation
sources:
  - raw/论文/World Models/2024-05-20_DIAMOND.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/PBz4dA7tcohsF4xX02NcvPVbnFg
---

# Atari 100k Benchmark

## 定义

**Atari 100k Benchmark** 是强化学习领域用于评估样本效率的标准基准测试，由 Kaiser et al. (2019) 引入。它限制智能体仅能与环境交互 100k 步（约 2 小时人类游戏时间），在此约束下评估智能体学习玩游戏的能力。

## 核心参数

| 参数 | 值 |
|------|-----|
| **游戏数量** | 26 款 Atari 游戏 |
| **每游戏交互步数** | 100,000 步 |
| **等效人类时间** | ~2 小时 |
| **对比：无约束训练** | 通常 50M 步 (500 倍差距) |
| **观测分辨率** | 64×64 或类似 |
| **动作空间** | 离散 |

## 评估指标

| 指标 | 定义 | 说明 |
|------|------|------|
| **HNS (Human Normalized Score)** | (agent - random) / (human - random) | 单游戏标准化得分 |
| **Mean HNS** | 所有游戏 HNS 均值 | 主要汇总指标 |
| **IQM (Interquartile Mean)** | 去掉最高最低 25% 后的均值 | 更稳健的汇总指标 |
| **#Superhuman** | 超过人类得分的游戏数 | 超越人类的广度 |
| **Performance Profile** | 得分分布曲线 | 全面性能可视化 |

## 历史方法演进

| 方法 | 类型 | Mean HNS | 年份 |
|------|------|----------|------|
| SimPLe | 世界模型 | 0.332 | 2019 |
| DreamerV3 | 世界模型 | 1.097 | 2023 |
| TWM | 世界模型 | 0.956 | 2023 |
| IRIS | 世界模型 | 1.046 | 2023 |
| STORM | 世界模型 | 1.266 | 2023 |
| **DIAMOND** | **扩散世界模型** | **1.459** | **2024** |
| EfficientZero | Model-free + MCTS | 高 | 2021 |
| bbf | Model-free | 高 | 2023 |

## 方法分类

### 世界模型方法 (World Model Based)

| 方法 | 世界模型类型 | 潜空间 |
|------|-------------|--------|
| SimPLe | CNN + LSTM | 连续 |
| DreamerV2/V3 | RSSM | 离散 latents |
| TWM | Transformer RSSM | 离散 latents |
| IRIS | 离散 Autoencoder + Transformer | 离散 tokens |
| STORM | Transformer | 离散 tokens |
| **DIAMOND** | **扩散模型** | **图像空间** |

### 非世界模型方法

| 方法 | 技术 | 说明 |
|------|------|------|
| EfficientZero | Lookahead MCTS | 计算昂贵 |
| bbf | 周期性网络重置 + 超参调度 | 正交技术 |

## 关键挑战

| 挑战 | 说明 |
|------|------|
| **样本效率** | 仅 100k 步学会玩游戏 |
| **泛化能力** | 26 款不同游戏 |
| **视觉细节** | 小细节可能影响策略 |
| **长期规划** | 部分游戏需要长期推理 |
| **多模态动态** | 部分游戏观测分布多模态 |

## 意义

Atari 100k 是评估世界模型方法样本效率的**金标准**：

- 直接衡量世界模型的模拟质量
- 100k 步的限制迫使方法学习高效的世界模型
- 26 款游戏提供全面的性能评估
- HNS 标准化使跨游戏比较有意义

## 相关概念

- [[Diffusion World Model]]
- World Models (Ha & Schmidhuber, 2018)
- Dreamer 系列 (Hafner et al.)
- IRIS (Micheli et al., 2023)
