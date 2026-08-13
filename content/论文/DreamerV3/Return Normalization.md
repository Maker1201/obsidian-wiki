---
type: concept
area: rl
tags:
  - return-normalization
  - actor-learning
  - entropy-regularization
  - robust-learning
sources:
  - raw/论文/World Models/2023-01-10_DreamerV3.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/U7dUdADtJogxjExv0SycBdnInTd
---

# Return Normalization（回报归一化）

## 定义

**Return Normalization**（回报归一化）是 DreamerV3 中用于 Actor 学习的核心技术，通过自适应缩放 return 到近似 [0, 1] 区间，使得固定熵正则化系数能跨域工作。

## 为什么需要 Return Normalization

Actor 的目标是最大化 return，同时通过熵正则化保持探索：

```
L(θ) = -E[R_t - v(s_t)] · log π(a_t|s_t) + η·H[π]
```

**核心矛盾**：
- 熵正则化系数 η 的合理尺度取决于 reward 的尺度和频率
- 稀疏奖励时应多探索，密集奖励时应多利用
- 但 reward 的任意缩放不应影响探索程度

| 环境类型 | 理想行为 | 固定 η 的问题 |
|----------|----------|---------------|
| 稀疏奖励 | 大量探索 | 探索不足 |
| 密集奖励 | 少量探索 | 过度随机 |
| 大奖励尺度 | 正常探索 | 梯度淹没熵项 |
| 小奖励尺度 | 正常探索 | 熵项主导 |

## 数学公式

### 归一化范围估计

```
S = EMA(Per(R_t^λ, 95) - Per(R_t^λ, 5), decay=0.99)
```

- 使用 5% 到 95% 分位数差作为范围估计（抗异常值）
- 指数移动平均（EMA）平滑估计

### 带下限的归一化

```
scaled_return = (R_t - v(s_t)) / max(1, S)
```

- 当 S < 1 时不放大（避免稀疏奖励下噪声放大）
- 只缩小大的 return，不放大小的 return

### Actor 损失函数

```
L(θ) = -Σ_t sg(R_t^λ - v_ψ(s_t)) / max(1, S) · log π_θ(a_t|s_t) + η·H[π_θ(·|s_t)]
```

其中 η = 3×10⁻⁴ 为固定值。

## 与其他归一化方法的对比

| 方法 | 原理 | 稀疏奖励下 | 密集奖励下 | 跨域稳定性 |
|------|------|------------|------------|------------|
| **Advantage 归一化** | `(A-μ)/σ` | 噪声放大 | 一般 | 差 |
| **标准差归一化** | `R/σ` | σ→0 时爆炸 | 一般 | 差 |
| **约束优化** | 固定平均熵 | 探索慢 | 收敛低 | 一般 |
| **Return Normalization** | 分位数范围 + 下限 | **快速探索** | **高性能** | **好** |

## 关键设计选择

| 设计决策 | 理由 |
|----------|------|
| 使用分位数而非 min/max | 抗异常值（随机环境中某些 episode return 特别高） |
| 使用 EMA 而非当前 batch | 避免非平稳性 |
| 下限 L = 1 | 避免稀疏奖励下放大噪声 |
| 不归一化偏移（减去 v） | 减去偏移不影响梯度方向 |

## 与 Symlog 的配合

Return Normalization 与 [[Symlog Transformation]] 互补：

| 技术 | 作用对象 | 解决的问题 |
|------|----------|------------|
| Symlog | 网络输入/输出 | 大尺度数值的梯度稳定 |
| Return Normalization | Actor 损失 | 跨环境探索-利用平衡 |

## 直觉理解

想象你在训练一个通用游戏 AI：
- 吃豆人得分 ~1000，俄罗斯方块得分 ~100000
- 如果熵权重固定，大得分游戏的策略会过于随机
- Return Normalization 就像"自适应难度调节器"——自动将不同游戏的得分映射到同一尺度

## 相关概念

- [[Symlog Transformation]] — 配合使用的数值变换
- [[Free Bits]] — 另一项鲁棒性技术
- [[论文笔记]] — DreamerV3 完整精读
