---
type: concept
area: embodied
tags:
  - diffusion-transformer
  - DiT
  - transformer
  - generative-model
  - robotics
  - denoising
sources:
  - raw/论文/World Action Models/2026-07-27_WorldDiT.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/HkOmdJATToxfOJxXnlRccyUMnnb
---

# 扩散 Transformer（Diffusion Transformer, DiT）

## 定义

扩散 Transformer（Diffusion Transformer, DiT）是一种将**Transformer 架构**与**扩散模型**相结合的生成模型。与基于 U-Net 的传统扩散模型不同，DiT 使用标准 Transformer 块作为去噪网络，通过自注意力机制处理潜在空间中的噪声 token，实现高质量的生成。在机器人领域，DiT 被广泛用于动作生成（扩散策略）和世界建模。

## 核心思想

| 传统扩散模型（U-Net） | 扩散 Transformer（DiT） |
|----------------------|------------------------|
| 基于卷积的去噪网络 | 基于 Transformer 的去噪网络 |
| 局部感受野 | 全局自注意力 |
| 难以扩展 | 随参数增长持续提升质量 |
| 固定架构 | 灵活的 token 化处理 |

## 技术实现

### 架构组件

| 组件 | 功能 | 说明 |
|------|------|------|
| **Patchify 层** | 输入分块 | 将输入分割为 patch token |
| **Transformer 块** | 特征变换 | 多层自注意力 + FFN |
| **条件注入** | 上下文整合 | adaLN / cross-attention |
| **解 Patchify 层** | 输出生成 | 将 token 还原为输出 |

### 扩散过程

**前向扩散（加噪）**：

$$x_t = \sqrt{\bar{\alpha}_t} \cdot x_0 + \sqrt{1 - \bar{\alpha}_t} \cdot \epsilon, \quad \epsilon \sim \mathcal{N}(0, I)$$

**反向去噪（生成）**：

| 步骤 | 操作 |
|------|------|
| 1 | 从高斯噪声采样 $x_T \sim \mathcal{N}(0, I)$ |
| 2 | 对每个时间步 $t$，Transformer 预测噪声 $\epsilon_\theta(x_t, t, c)$ |
| 3 | 根据预测噪声更新 $x_{t-1}$ |
| 4 | 重复直到 $t=0$，得到生成结果 $x_0$ |

### 条件注入方式

| 方式 | 机制 | 适用场景 |
|------|------|----------|
| **adaLN** | 自适应层归一化 | 计算高效 |
| **Cross-Attention** | 条件作为 Key/Value | 复杂条件 |
| **In-Context** | 条件作为额外 token | 简单条件 |

### 关键设计选择

| 设计维度 | 选项 | 影响 |
|----------|------|------|
| **Patch 大小** | 小 patch（2×2）/ 大 patch（16×16） | 分辨率 vs. 计算量 |
| **Transformer 深度** | 层数 | 模型容量 |
| **隐藏维度** | $d_{model}$ | 表征能力 |
| **注意力头数** | $n_{head}$ | 并行注意力 |

## 在 WorldDiT 中的角色

WorldDiT 以 DiT 作为统一骨干，同时处理动作生成和视觉预测：

| 方面 | WorldDiT 中的 DiT 实现 |
|------|------------------------|
| **骨干角色** | 共享的去噪 Transformer |
| **输入 token** | 动作 token + 视觉 patch token |
| **条件** | 观测 + 语言指令编码 |
| **输出** | Action Head 和 Visual Head 分别解码 |

**WorldDiT 对 DiT 的扩展**：

| 标准 DiT | WorldDiT 的 DiT |
|----------|-----------------|
| 单模态生成 | 多模态联合生成 |
| 单一输出头 | 动作头 + 视觉头 |
| 单一任务 | 动作-视觉联合建模 |

## 与其他概念的关系

| 概念 | 关系 |
|------|------|
| [[统一扩散架构]] | DiT 是统一扩散架构的骨干实现 |
| [[论文/WorldDiT/论文笔记]] | WorldDiT 是 DiT 在具身智能中的应用实例 |

## 在机器人领域的应用

| 应用方向 | 代表工作 | 说明 |
|----------|----------|------|
| **扩散策略** | Diffusion Policy | 基于 DiT 的动作生成 |
| **世界模型** | DIAMOND | 基于扩散的未来帧预测 |
| **世界动作模型** | WorldDiT | 统一 DiT 同时处理动作和视觉 |
| **VLA 动作头** | π0, π0.5 | DiT 作为 VLA 的动作解码器 |

## 优势与挑战

### 优势

| 优势 | 说明 |
|------|------|
| **可扩展性** | 随参数增长持续提升质量 |
| **灵活性** | 易于处理多模态输入/输出 |
| **全局建模** | 自注意力捕获长程依赖 |
| **训练稳定** | Transformer 训练相对稳定 |

### 挑战

| 挑战 | 说明 |
|------|------|
| **计算成本** | 自注意力随序列长度二次增长 |
| **推理延迟** | 多步去噪导致推理较慢 |
| **实时性** | 机器人实时控制需要加速技术 |

## 加速技术

| 技术 | 原理 | 效果 |
|------|------|------|
| **DDIM** | 非马尔可夫去噪 | 减少步数 |
| **Consistency Model** | 一致性约束 | 单步生成 |
| **蒸馏** | 知识蒸馏 | 减少去噪步 |
| **Token 压缩** | 减少序列长度 | 降低注意力成本 |

## 参考文献

- Peebles & Xie, 2023. "Scalable Diffusion Models with Transformers"（DiT 原始论文）
- Chi et al., 2023. "Diffusion Policy: Visuomotor Policy Learning via Action Diffusion"
- WorldDiT 论文（arXiv:2607.23909）

## 相关页面

- [[论文/WorldDiT/论文笔记]] — WorldDiT 完整精读笔记
- [[论文/WorldDiT/翻译]] — 全文翻译
- [[论文/WorldDiT/来源]] — 论文来源信息
- [[统一扩散架构]] — 统一扩散架构概念详解
