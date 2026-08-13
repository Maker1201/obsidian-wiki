---
type: concept
area: embodied
tags: [时空视频tokenizer, 3D patchification, 向量量化, VQ, Genie, 视频编码, 离散token]
sources: [https://arxiv.org/abs/2402.15391]
created: 2026-07-29
updated: 2026-07-29
---

# Spatiotemporal Video Tokenizer（时空视频 tokenizer）

> 时空视频 tokenizer 是 Genie 论文的核心架构组件，通过 3D patchification（三维分块）+ VQ（向量量化）将视频编码为离散 token 序列，使视频能像文本一样被自回归模型处理。

## 定义

时空视频 tokenizer 是一种将视频从像素空间（$\mathbb{R}^{T \times H \times W \times 3}$）映射到离散 token 空间（$\mathbb{Z}^{T' \times H' \times W'}$）的编码器-解码器结构。与传统的 2D 图像 tokenizer 不同，它在时间维度上也进行分块，捕捉时空关联。

## 核心思想

```
传统方法：视频 → 逐帧 2D 编码 → 帧间独立 token → 时序建模困难
Genie 方法：视频 → 3D 时空分块 → 时空关联 token → 自然支持时序建模
```

**关键洞察**：视频的本质是时空连续的，在 3D（时间×高度×宽度）上同时分块能更好地捕捉运动模式和时序依赖。

## 技术实现

### 编码流程

| 步骤 | 操作 | 输入 → 输出 |
|------|------|-------------|
| **1. 3D Patchification** | 将视频划分为时空 3D patch | $V \in \mathbb{R}^{T \times H \times W \times 3}$ → patch 序列 |
| **2. 线性投影** | 将每个 patch 投影到嵌入维度 $d$ | patch 向量 → 嵌入向量 |
| **3. 向量量化（VQ）** | 通过可学习码本映射为最近邻索引 | 连续嵌入 → 离散 token |
| **4. 序列化** | 按扫描顺序排列 token | 3D token 网格 → 1D token 序列 |

### 解码流程

| 步骤 | 操作 |
|------|------|
| **1. 反序列化** | 1D token 序列 → 3D token 网格 |
| **2. 码本查找** | 通过码本将 token 索引还原为嵌入向量 |
| **3. 反投影** | 嵌入向量 → patch 像素值 |
| **4. 重组** | patch → 完整视频帧 |

### 向量量化（VQ）细节

给定码本 $\mathcal{C} = \{c_1, c_2, \ldots, c_K\}$，其中 $c_i \in \mathbb{R}^d$：

**量化**：
$$q(z) = c_k, \quad k = \arg\min_j \|z - c_j\|_2$$

**训练损失**：
$$\mathcal{L}_{VQ} = \|\text{sg}[z_e] - z_q\|_2^2 + \beta\|z_e - \text{sg}[z_q]\|_2^2$$

其中 $z_e$ 是编码器输出，$z_q$ 是量化结果，sg 表示停止梯度，$\beta$ 是 commitment loss 权重。

## 与相关技术的对比

| 特性 | 2D 帧级 tokenizer | 时空视频 tokenizer（Genie） |
|------|-------------------|---------------------------|
| **分块维度** | 2D（H×W） | 3D（T×H×W） |
| **时序建模** | 帧间独立，需额外建模 | 内嵌时空关联 |
| **运动捕捉** | 弱 | 强 |
| **压缩率** | 较低 | 较高 |
| **计算复杂度** | 较低 | 较高 |

## 在 Genie 中的作用

| 角色 | 说明 |
|------|------|
| **降维** | 将高维像素空间压缩为低维离散空间 |
| **统一表示** | 使视频能像文本一样被 Transformer 处理 |
| **解耦** | 将视觉生成问题转化为 token 预测问题 |
| **效率** | 在低维 token 空间进行自回归生成，大幅降低计算量 |

## 相关概念

- [[Latent Action Model]] — Genie 的另一个核心组件，与 tokenizer 配合实现无监督训练
- [[具身智能/概念/世界模型]] — 世界模型通用概念
- [[论文/Genie/论文笔记]] — Genie 完整论文精读笔记
- [[论文/Genie/来源]] — Genie 来源信息
