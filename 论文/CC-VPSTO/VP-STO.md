---
type: concept
area: robotics
tags:
  - trajectory-optimization
  - via-point
  - stochastic-optimization
  - CMA-ES
  - real-time
sources:
  - raw/CC-VPSTO Chance-Constrained Via-Point-Based Stochastic Trajectory Optimisation for Online Robot Motion Planning Under Uncertainty.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/DHY5djpAboAiajxlEloca4Zjnbn
---

# VP-STO (Via-Point-Based Stochastic Trajectory Optimisation)

## 定义

VP-STO 是一种**实时机器人轨迹优化框架**，通过优化少量**途经点（via-points）**来生成平滑、满足运动动力学约束的轨迹。它使用无梯度进化策略（CMA-ES）进行随机优化，适用于动态环境中的在线运动规划。

## 核心思想

### 轨迹参数化

不优化整个轨迹的所有时间步，而是优化低维的 via-points 集合：
$$x = q_{via} = (q_{via,1}, \ldots, q_{via,S})$$

然后通过**三次样条插值**合成满足边界条件的时间连续、平滑轨迹。

### 优势

| 优势 | 说明 |
|------|------|
| **低维表示** | 大幅降低优化变量维度 |
| **平滑性保证** | 样条插值天然平滑 |
| **边界条件满足** | 初始/终止位姿和速度固定 |
| **运动动力学可行** | 可施加速度和加速度限制 |

## 数学表示

### 三次样条表示

$$q(s) = \Phi(s) w \in \mathbb{R}^D$$

其中：
- $s = t/T \in [0, 1]$：相位变量
- $\Phi(s)$：基函数矩阵
- $w$：权重向量
- $D$：自由度

### 权重组成

$$w = (q_{via}^T, w_{bc}^T)^T$$

包含 via-points 和边界条件参数（初始/终止位姿和速度）。

### 速度和加速度

$$\dot{q}(s) = \frac{1}{T} \Phi'(s) w$$
$$\ddot{q}(s) = \frac{1}{T^2} \Phi''(s) w$$

## 优化算法：CMA-ES

### 算法概述

CMA-ES（协方差矩阵适应进化策略）是一种**无梯度（零阶）**进化算法：

1. 初始化高斯分布 $\mathcal{N}(\mu_{via}^0, \Sigma_{via}^0)$
2. 迭代 $j$：
   - 从 $\mathcal{N}(\mu_{via}^j, \Sigma_{via}^j)$ 采样候选解
   - 评估目标函数
   - 更新均值和协方差
3. 收敛到最优解

### 适用场景

| 场景 | 说明 |
|------|------|
| **非光滑目标** | 不要求梯度 |
| **不连续约束** | 可处理障碍式惩罚 |
| **多模态** | 全局搜索能力强 |
| **低维** | 适合 via-point 参数化 |

## CC-VPSTO 的扩展

### 从确定性到随机

| 方面 | VP-STO | CC-VPSTO |
|------|---------|----------|
| **环境** | 确定性 | 随机不确定性 |
| **约束** | 硬约束 | 机会约束 |
| **评估** | 单次 | N 次蒙特卡洛 |
| **优化目标** | $J(x)$ | $J(x) + J_{pen}(s_N(x; D))$ |

### 惩罚函数

CC-VPSTO 通过障碍式惩罚实施机会约束：
$$J_{pen} = 1[k > k_{thresh}] \cdot (J_{pen,min} + a \cdot (k - k_{thresh} - 1))$$

CMA-ES 可有效处理这种不连续惩罚。

## 在 MPC 中的集成

### 后退-视点方案

```
每个 MPC 步:
1. 获取当前状态和障碍物位置
2. 采样 N 个不确定性实现
3. 运行 CMA-ES 优化 via-points
4. 合成平滑轨迹
5. 执行第一个 Δ_MPC 时间步
6. 重复
```

### 实时性能

| 设置 | 频率 | 样本数 | 视距 |
|------|------|--------|------|
| 模拟 | 4 Hz | 100 | 5s |
| 真机 | 3 Hz | 100 | 3s |

## 关键优势

1. **低维优化**：via-points 远少于轨迹时间步
2. **平滑轨迹**：样条插值保证连续可微
3. **实时性**：CMA-ES 在几轮迭代内收敛
4. **灵活性**：可集成到各种 MPC 框架

## 局限性

| 局限 | 说明 |
|------|------|
| 非完整约束 | 不支持差速驱动等 |
| 计算瓶颈 | N 次蒙特卡洛评估 |
| 局部最优 | 可能收敛到次优解 |
| 固定 via-point 数 | S 需预先设定 |

## 相关概念

- [[CMA-ES]]：VP-STO 使用的优化算法
- [[后退-视点 MPC]]：在线控制集成
- [[机会约束优化]]：CC-VPSTO 解决的扩展问题
- [[样本平均近似]]：处理随机约束的方法
