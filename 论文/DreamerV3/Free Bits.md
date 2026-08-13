---
type: concept
area: rl
tags:
  - free-bits
  - KL-divergence
  - variational-inference
  - world-models
  - RSSM
sources:
  - raw/论文/World Models/2023-01-10_DreamerV3.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/QoPPdC7I2o5IgpxYGeTcCtQknkb
---

# Free Bits（自由比特）

## 定义

**Free Bits**（自由比特）是 DreamerV3 中用于防止 KL 散度坍缩（posterior collapse）的鲁棒性技术。通过将 KL 损失裁剪在下限 ε = 1 nat ≈ 1.44 bits，确保世界模型的表征包含足够的环境信息。

## 背景：KL 坍缩问题

在变分自编码器（VAE）和 RSSM 中，存在两个竞争损失：

| 损失 | 作用 | 优化方向 |
|------|------|----------|
| **预测损失** L_pred | 重建输入、预测 reward | 使表征 z_t 包含信息 |
| **动力学损失** L_dyn | 使后验 q(z_t\|h_t,x_t) 接近先验 p(z_t\|h_t) | 使 z_t 更可预测 |
| **表征损失** L_rep | 使先验接近后验 | 使 z_t 更可预测 |

**KL 坍缩**：当动力学损失过小时，后验与先验几乎相同，z_t 不包含来自输入 x_t 的有用信息——表征崩塌为与输入无关的常数。

## 数学公式

### 标准 KL 损失

```
L_dyn = KL[sg(q(z_t|h_t,x_t)) || p(z_t|h_t)]
L_rep = KL[q(z_t|h_t,x_t) || sg(p(z_t|h_t))]
```

### Free Bits 裁剪

```
L_dyn = max(1, KL[sg(q(z_t|h_t,x_t)) || p(z_t|h_t)])
L_rep = max(1, KL[q(z_t|h_t,x_t) || sg(p(z_t|h_t))])
```

- 当 KL < 1 nat 时，损失被裁剪为常数 1，梯度为零
- 此时该损失不再主导优化，学习聚焦于预测损失

## 为什么 1 nat

| 单位 | 值 | 含义 |
|------|-----|------|
| 1 nat | 1.44 bits | 自然对数单位的信息量 |
| 选择理由 | 经验阈值 | 确保后验与先验有足够差异 |

## 与表征损失尺度的配合

DreamerV3 的关键发现：**Free Bits + 小表征损失 β_rep = 0.1** 的组合解决了跨域正则化难题：

| 环境类型 | 传统方法 | DreamerV3 |
|----------|----------|-----------|
| 复杂 3D 环境 | 需要强正则化（大 β_rep） | Free Bits 自动调节 |
| 简单 2D 游戏 | 需要弱正则化（小 β_rep） | Free Bits 自动调节 |

**原理**：Free Bits 允许 KL 在 1 nat 以内自由变化——当环境简单时 KL 自然小（强正则化效果），当环境复杂时 KL 增大（弱正则化效果）。

## 1% Uniform 混合

DreamerV3 还引入了 **1% uniform 混合**防止 KL 爆炸：

```
q(z_t|h_t,x_t) = 0.99 · NN_output + 0.1 · Uniform
p(z_t|h_t) = 0.99 · NN_output + 0.1 · Uniform
```

- 防止分布变为确定性（zero probability）
- 确保 KL 损失始终 well-behaved

## 完整的世界模型损失

```
L(φ) = E[β_pred·L_pred + β_dyn·L_dyn + β_rep·L_rep]

其中：
L_pred = -ln p(x_t|z_t,h_t) - ln p(r_t|z_t,h_t) - ln p(c_t|z_t,h_t)
L_dyn = max(1, KL[sg(q(z_t|h_t,x_t)) || p(z_t|h_t)])
L_rep = max(1, KL[q(z_t|h_t,x_t) || sg(p(z_t|h_t))])
```

## 与其他方法的对比

| 方法 | 机制 | 跨域稳定性 |
|------|------|------------|
| 固定 β_rep | 手动调节正则化强度 | 差（需针对环境调整） |
| KL 退火 | 逐渐增大 β_rep | 中等（需调度的调度） |
| Free Bits | 自适应正则化强度 | **好**（固定阈值） |

## 直觉理解

想象你在学习一门外语：
- **预测损失** = 理解课文内容（需要记住细节）
- **动力学损失** = 让语言更"通用"（忽略细节）
- **Free Bits** = 允许你保留至少一定量的细节——当已经记得够多时，不再强迫你继续简化

## 相关概念

- [[Symlog Transformation]] — 另一项鲁棒性技术
- [[Return Normalization]] — Actor 侧的归一化技术
- [[论文笔记]] — DreamerV3 完整精读
