---
type: concept
area: rl
tags:
  - world-model
  - diffusion-model
  - generative-model
  - score-matching
  - EDM
sources:
  - raw/论文/World Models/2024-05-20_DIAMOND.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/PST3dEOXVor5DaxnLRLcV86pnrc
---

# Diffusion World Model (扩散世界模型)

## 定义

**Diffusion World Model** (扩散世界模型) 是一种将扩散模型 (Diffusion Model) 用作强化学习世界模型的方法。与传统的基于离散潜变量的世界模型不同，扩散世界模型直接在图像空间 (像素空间) 中建模环境动态，通过条件化扩散过程来预测未来的观测帧。

## 核心思想

传统世界模型将观测压缩为离散 token 序列，可能丢失视觉细节。扩散世界模型利用扩散模型的以下优势：

| 优势 | 说明 |
|------|------|
| **高保真生成** | 在图像空间操作，保留完整视觉信息 |
| **易条件化** | 可自然地条件化于过去观测和动作 |
| **多模态建模** | 灵活建模复杂多模态分布，无模式坍缩 |
| **视觉细节** | 保留对 RL 关键的小细节（如敌人、奖励） |

## 数学框架

### 前向扩散过程

通过随机微分方程 (SDE) 定义前向加噪过程：

```
dx = f(x, τ)dτ + g(τ)dw
```

其中 w 是 Wiener 过程（布朗运动），f 是漂移系数，g 是扩散系数。

### 反向去噪过程

生成过程通过反向 SDE 实现：

```
dx = [f(x, τ) - g(τ)²∇_x log p^τ(x)]dτ + g(τ)d w̄
```

其中 ∇_x log p^τ(x) 是 **分数函数 (Score Function)**，通过神经网络 S_θ(x, τ) 估计。

### 条件化世界建模

将无条件扩散扩展为条件生成模型 p(x_{t+1} | x_{≤t}, a_{≤t})：

```
L(θ) = E[‖D_θ(x_{t+1}^τ, τ, x_{≤t}^0, a_{≤t}) - x_{t+1}^0‖²]
```

- 条件化于过去 L 帧观测和动作
- 动作通过自适应组归一化 (AdaGN) 注入
- 过去帧通过通道级联注入

## EDM 框架 (Karras et al., 2022)

DIAMOND 选择 EDM 而非 DDPM 作为扩散框架：

| 参数 | EDM 设置 |
|------|----------|
| 漂移系数 f(x,τ) | 0 |
| 扩散系数 g(τ) | √(2σ̇(τ)σ(τ)) |
| 扰动核 | N(x^τ; x^0, σ²(τ)I) |

### 网络预条件化

```
D_θ(x^τ, y^τ) = c_skip^τ · x^τ + c_out^τ · F_θ(c_in^τ · x^τ, y^τ)
```

### 自适应训练目标

| 噪声水平 | 训练目标倾向 |
|----------|--------------|
| 高噪声 (σ ≫ σ_data) | 预测干净图像 x^0 |
| 低噪声 (σ → 0) | 预测添加的噪声 |

## 与其他世界模型的对比

| 特性 | Diffusion WM | 离散 Latent WM (DreamerV3) | 离散 Token WM (IRIS) |
|------|-------------|---------------------------|---------------------|
| **表示空间** | 图像空间 (像素) | 离散潜变量 | 离散 token 序列 |
| **信息保留** | 完整 | 有损压缩 | 有损压缩 |
| **视觉保真度** | 高 | 中 | 中 |
| **累积误差** | 低 (EDM) | 低 | 低 |
| **条件化** | 帧堆叠 + AdaGN | RSSM 循环状态 | 自回归 Transformer |

## 关键设计选择

| 设计维度 | DIAMOND 选择 | 原因 |
|----------|-------------|------|
| 扩散框架 | EDM | 低去噪步数下更稳定 |
| 去噪步数 | 3 | 质量与效率的最佳平衡 |
| 采样器 | Euler | 高效，无需额外 NFE |
| 网络架构 | U-Net 2D | 标准有效架构 |
| 噪声调度 | log-normal 分布采样 | 集中训练在中等噪声区域 |

## 应用

- **[[Atari 100k Benchmark]]**：1.46 平均 HNS，世界模型训练智能体 SOTA
- **交互式神经游戏引擎**：CS:GO Dust II 地图的实时交互模拟

## 相关概念

- [[Atari 100k Benchmark]]
- EDM (Elucidating the Design Space of Diffusion-based Generative Models)
- Score Matching (分数匹配)
- DDPM (Denoising Diffusion Probabilistic Models)
