---
type: concept
area: robotics
tags:
  - evolutionary-strategy
  - gradient-free
  - optimization
  - covariance-matrix
  - black-box
sources:
  - raw/CC-VPSTO Chance-Constrained Via-Point-Based Stochastic Trajectory Optimisation for Online Robot Motion Planning Under Uncertainty.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/FAh2dGN1LoO4fAxWPI9cK2YbnHc
---

# CMA-ES (Covariance Matrix Adaptation Evolution Strategy)

## 定义

CMA-ES（协方差矩阵适应进化策略）是一种**无梯度（零阶）进化算法**，用于解决连续域上的非线性、非凸优化问题。在 CC-VPSTO 中，CMA-ES 用于优化 via-points 生成满足机会约束的轨迹。

## 核心机制

### 算法流程

```
初始化: μ, Σ, σ
for each generation:
    1. 采样: x_i ~ N(μ, σ²Σ), i = 1...λ
    2. 评估: f(x_i)
    3. 选择: 保留 top μ 个
    4. 更新均值: μ_new = 加权平均
    5. 更新协方差: Σ_new 适应成功搜索方向
    6. 更新步长: σ 自适应调整
```

### 关键特征

| 特征 | 说明 |
|------|------|
| **无梯度** | 仅需函数评估 |
| **自适应** | 协方差矩阵自动适应问题结构 |
| **全局搜索** | 早期大步长探索，后期收敛 |
| **不变性** | 对单调变换不变 |

## 为什么 CC-VPSTO 使用 CMA-ES

### 非光滑、不连续目标

CC-VPSTO 的目标函数包含障碍式惩罚：
$$J_{pen} = 1[k > k_{thresh}] \cdot (J_{pen,min} + a \cdot (k - k_{thresh} - 1))$$

这种不连续惩罚无法使用基于梯度的方法（如 SCP）有效优化。

### 低维优化

Via-point 参数化将轨迹优化降为低维问题，CMA-ES 在低维空间表现优异。

### 实时光滑收敛

CMA-ES 通常在几轮迭代内收敛，满足在线控制的实时要求。

## 与其他优化方法的对比

| 方法 | 梯度要求 | 非光滑处理 | 全局性 | 收敛速度 |
|------|----------|------------|--------|----------|
| **CMA-ES** | 不需要 | 优秀 | 好 | 中 |
| **SCP** | 需要 | 差 | 局部 | 快 |
| **SQP** | 需要 | 差 | 局部 | 快 |
| **梯度下降** | 需要 | 差 | 局部 | 快 |
| **随机搜索** | 不需要 | 好 | 好 | 慢 |

## 在 CC-VPSTO 中的应用

### 优化变量

$$x = q_{via} = (q_{via,1}, \ldots, q_{via,S}) \in \mathbb{R}^{D \times S}$$

### 目标函数

$$J(x) = J_{task}(x) + J_{pen}(s_N(x; D))$$

### 约束处理

CMA-ES 本身处理无约束优化，CC-VPSTO 通过惩罚函数隐式实施约束。

## 关键优势

1. **无需梯度**：可处理任意形式的目标和约束
2. **鲁棒性**：对噪声和不连续不敏感
3. **自适应**：协方差自动调整搜索方向
4. **并行**：每代候选解可并行评估

## 局限性

| 局限 | 说明 |
|------|------|
| 高维性能 | 维度 > 100 时效率下降 |
| 局部最优 | 非凸问题可能收敛到次优 |
| 计算成本 | 每代需 λ 次函数评估 |

## 相关概念

- [[VP-STO]]：使用 CMA-ES 的轨迹优化框架
- [[机会约束优化]]：CMA-ES 解决的优化问题
- [[样本平均近似]]：目标函数中的蒙特卡洛评估
