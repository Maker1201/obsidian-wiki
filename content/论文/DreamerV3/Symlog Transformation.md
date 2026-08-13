---
type: concept
area: rl
tags: [symlog, transformation, normalization, robust-learning, world-models]
sources: [raw/论文/World Models/2023-01-10_DreamerV3.md]
created: 2026-07-29
updated: 2026-07-29
---

# Symlog Transformation（对称对数变换）

## 定义

**Symlog 变换**（Symmetric Log Transformation）是 DreamerV3 引入的核心数值变换技术，用于压缩大尺度数值的范围，同时保持小尺度数值基本不变，从而稳定跨域学习。

## 数学公式

```
symlog(x) = sign(x) · ln(|x| + 1)
symexp(x) = sign(x) · (exp(|x|) - 1)
```

其中 `symexp` 是 `symlog` 的逆变换。

## 核心性质

| 性质 | 说明 |
|------|------|
| **对称性** | 关于原点对称，保留正负号信息 |
| **大值压缩** | 对大正值和大幅值均压缩量级 |
| **小值恒等** | 在 x ≈ 0 附近近似恒等变换，不影响小目标学习 |
| **连续可微** | 处处可导，适合梯度优化 |

## 为什么需要 Symlog

在通用 RL 中，不同环境的 reward/return 尺度差异巨大：

| 问题 | 传统方法的缺陷 |
|------|---------------|
| 预测大目标时使用平方损失 | 梯度爆炸，训练发散 |
| 使用绝对值/Huber 损失 | 学习停滞 |
| 基于运行统计归一化 | 引入非平稳性 |
| 使用对数变换 | 无法处理负值 |

Symlog 完美解决了以上所有问题。

## 在 DreamerV3 中的应用

| 应用位置 | 具体用法 |
|----------|----------|
| **编码器输入** | 对向量观测进行 symlog 变换后再编码 |
| **解码器目标** | 重建目标使用 symlog 平方误差 |
| **奖励预测器** | 使用 symexp twohot 损失 |
| **Critic** | 使用 symexp twohot 损失预测 return 分布 |

## Symexp Twohot 损失

对于随机目标（reward/return），DreamerV3 引入了 **symexp twohot 损失**：

1. 网络输出 softmax 分布的 logits，对应指数间隔的 bin `b_i ∈ B = symexp(-20 ... +20)`
2. 预测值读取为加权平均：`ŷ = softmax(f(x))^T · B`
3. 训练目标为 twohot 编码（连续值的双线性插值 onehot）
4. 最小化分类交叉熵损失

**关键优势**：梯度大小与目标值大小解耦——bin 的概率分布决定梯度，而非 bin 的绝对位置。

## 与其他变换的对比

| 方法 | 处理负值 | 大值处理 | 小值保持 | 非平稳性 |
|------|----------|----------|----------|----------|
| 对数变换 | ✗ | 好 | 好 | 无 |
| 运行统计归一化 | ✓ | 好 | 好 | **有** |
| PopArt | ✓ | 好 | 好 | 有 |
| Huber 损失 | ✓ | 一般 | 好 | 无 |
| **Symlog** | **✓** | **好** | **好** | **无** |

## 直觉理解

想象你在训练一个智能体玩各种游戏：
- 游戏 A 的得分范围是 [0, 1]
- 游戏 B 的得分范围是 [0, 1000000]

Symlog 就像是一个"自动变焦镜头"——小数值时保持原始精度（看清细节），大数值时自动缩小视野（把握全局）。

## 相关概念

- [[Return Normalization]] — 与 Symlog 配合使用的 Return 归一化
- [[Free Bits]] — 另一项鲁棒性技术，防止 KL 坍缩
- [[论文笔记]] — DreamerV3 完整精读
