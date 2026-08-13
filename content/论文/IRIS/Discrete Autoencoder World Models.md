---
type: concept
area: embodied
tags:
  - 离散自编码器
  - VQ-VAE
  - 世界模型
  - IRIS
  - 离散表示
  - 自回归
  - 图像编码
sources:
  - https://arxiv.org/abs/2209.00588
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/AH2mdCQWoomsKAxgfTvcsZVqnVb
---

# Discrete Autoencoder World Models

> 离散自编码器世界模型是一种将图像编码为离散 token 序列，并使用自回归 Transformer 预测未来 token 序列的世界模型架构，是 IRIS 论文的核心技术。

## 定义

离散自编码器世界模型由两个核心组件组成：
1. **离散自编码器**（Discrete Autoencoder）：将连续图像压缩为离散 token 序列
2. **自回归 Transformer**（Autoregressive Transformer）：预测未来 token 序列的分布

这种架构的核心思想是：将连续视觉输入转化为离散符号序列，利用 Transformer 在序列建模上的优势进行动力学预测。

## 动机：连续潜在空间的局限

| 问题 | 连续潜在空间 (Dreamer) | 离散 token 空间 (IRIS) |
|------|----------------------|----------------------|
| **训练稳定性** | 需要复杂的 RSSM（GRU + 高斯分布） | 简单的离散分类问题 |
| **表示能力** | 连续向量，维度受限 | 离散 token，codebook 可学习 |
| **长程建模** | RNN 存在记忆瓶颈 | Transformer 直接访问任意位置 |
| **可解释性** | 连续向量难以解释 | 离散 token 可对应语义概念 |

## 架构详解

### 离散自编码器

```
图像 o_t → [CNN 编码器] → 连续嵌入 z_e → [量化器] → 离散 token s_t → [解码器] → 重构 ô_t
```

**编码器**：
- 输入：$210 \times 160$ RGB 图像
- 输出：$H \times W \times d$ 的连续嵌入网格
- 通常使用 CNN 或 ResNet 架构

**量化器（Quantizer）**：
- Codebook：$\mathcal{E} = \{e_1, e_2, ..., e_K\}$，$K$ 个 $d$ 维嵌入向量
- 量化：$s^{i,j} = \arg\min_k \|z_e^{i,j} - e_k\|_2$
- 输出：$H \times W$ 的离散 token 矩阵，每个 token $\in \{1, 2, ..., K\}$

**解码器**：
- 输入：量化后的 token（通过 codebook 查表）
- 输出：重构图像 $\hat{o}_t$
- 通常使用转置 CNN 架构

### 自回归 Transformer

```
历史 token 序列: s_1, a_1, s_2, a_2, ..., s_t, a_t
                    ↓
            [自回归 Transformer]
                    ↓
未来 token 分布: p(s_{t+1} | s_{≤t}, a_{≤t})
```

**输入处理**：
1. 将每个时间步的 token 矩阵 $s_t$ 展平为一维序列
2. 与对应的动作 $a_t$ 拼接
3. 添加位置编码提供时序信息

**自回归预测**：
- 使用因果掩码确保 $s_{t+1}$ 仅依赖 $\leq t$ 的信息
- 每个 token 位置输出 codebook 上的概率分布
- 训练目标：最大化未来 token 的似然

### 训练目标

**自编码器损失**：
$$\mathcal{L}_{AE} = \underbrace{\|o_t - \hat{o}_t\|^2}_{\text{重构}} + \beta \underbrace{\|sg[z_e] - e_s\|^2}_{\text{codebook}} + \gamma \underbrace{\|z_e - sg[e_s]\|^2}_{\text{commitment}}$$

**Transformer 损失**：
$$\mathcal{L}_{Transformer} = -\sum_t \log p(s_{t+1} | s_{\leq t}, a_{\leq t})$$

**总损失**：
$$\mathcal{L} = \mathcal{L}_{AE} + \mathcal{L}_{Transformer}$$

## 与 Dreamer 的对比

| 维度 | Dreamer (RSSM) | IRIS (离散自编码器) |
|------|----------------|---------------------|
| **潜在表示** | 连续高斯分布 | 离散 token |
| **编码器** | CNN | CNN + 量化器 |
| **动力学模型** | GRU (递归) | Transformer (自回归) |
| **训练稳定性** | 需仔细调参 | 更稳定 |
| **长程建模** | RNN 记忆瓶颈 | 自注意力直接访问 |
| **重构质量** | 连续解码 | 离散解码 |

## 优势与局限

### 优势
- **训练稳定**：离散分类问题比连续高斯建模更稳定
- **长程依赖**：Transformer 自注意力天然支持长程建模
- **可解释性**：离散 token 可对应语义概念（如"球拍"、"球"）
- **并行训练**：Transformer 可并行处理整个序列
- **简洁性**：无需复杂的 RSSM 架构

### 局限
- **量化误差**：离散化引入信息损失
- **codebook 大小**：需要仔细选择 codebook 大小 $K$
- **序列长度**：图像 token 数量多，增加 Transformer 序列长度
- **连续控制**：离散表示在连续动作任务中的泛化性未知

## 相关概念

- [[Atari 100k Benchmark]] — IRIS 的评估基准
- [[论文/IRIS/论文笔记]] — IRIS 完整精读笔记
- [[论文/TransDreamer/Transformer State Space Model]] — TransDreamer 的连续潜在空间方案（另一条技术路线）
- [[论文/TransDreamer/Model-Based RL with Transformers]] — Transformer MBRL 整体范式
