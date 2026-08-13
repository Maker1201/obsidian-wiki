---
type: concept
area: robotics
tags:
  - VP-STO
  - CMA-ES
  - 轨迹优化
  - 无梯度优化
  - via-point
  - 进化策略
  - 运动规划
sources:
  - https://journals.sagepub.com/doi/10.1177/02783649261464639
created: 2026-07-20
updated: 2026-07-20
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/NJJsdjkZwocTsbxE5wwcUCFlnoe
---

# VP-STO 与 CMA-ES 轨迹优化 (Via-Point-Based Stochastic Trajectory Optimization)

> 基于 via-point 的低维轨迹表示 + 协方差矩阵自适应进化策略 (CMA-ES) 无梯度优化，构成 CC-VPSTO 的求解器底座。

[[论文/CC-VPSTO_Chance_Constrained_VPSTO/论文笔记]] | [[CC-VPSTO 框架]]

---

## 1. 动机

传统轨迹优化将**所有时间步的状态/控制**作为决策变量 → 维度灾难。

VP-STO (Jankowski et al., 2023) 的核心洞察：

> 用少量 **via-points**（路径点）参数化轨迹，通过样条插值生成完整连续轨迹，大幅降低优化维度。

---

## 2. 轨迹表示

### 2.1 Via-Point 参数化

决策变量:
$$x = q_{via} = (q_{via,1}, \ldots, q_{via,S})$$

其中 S 为 via-points 数量，每个 $q_{via,i} \in \mathbb{R}^D$（D 为机器人自由度）。

### 2.2 样条插值

给定 via-points + 边界条件（初始/终止位姿、速度），通过三次样条生成时间连续轨迹:

$$q(s) = \Phi(s) w, \quad s = t/T \in [0,1]$$

| 符号 | 含义 |
|------|------|
| $\Phi(s)$ | 基函数矩阵 |
| $w$ | 权重向量（由 via-points + 边界条件决定） |
| $T$ | 运动总时长 |

### 2.3 运动学量

- 速度: $\dot{q}(s) = \frac{1}{T}\Phi'(s)w$
- 加速度: $\ddot{q}(s) = \frac{1}{T^2}\Phi''(s)w$

**优化目标**（最小化控制力/加速度）:
$$\min \int_0^1 q''(s)^T q''(s) \, ds$$

---

## 3. CMA-ES 优化器

### 3.1 为什么用 CMA-ES？

| 特性 | 梯度下降 | CMA-ES |
|------|---------|--------|
| 需要梯度 | 是 | **否**（无梯度/零阶） |
| 非光滑约束 | 困难 | 自然处理（罚函数） |
| 局部极小 | 易陷入 | 全局搜索能力 |
| 噪声鲁棒性 | 差 | 好 |

> CC-VPSTO 的代理约束 $s_N(x;D) ≤ k_{thresh}$ 是**非光滑整数计数**，无法求梯度 → CMA-ES 是理想选择。

### 3.2 CMA-ES 迭代过程

```
初始化: μ_via⁰, Σ_via⁰
for j = 1, 2, ...:
  1. 采样候选: x_k ~ N(μ_via^j, Σ_via^j)
  2. 评估: 计算 J(x_k) + J_pen(x_k)
  3. 更新: 根据最优候选调整 μ 和 Σ
  4. 收敛: 协方差收缩 → 集中于最优解
```

### 3.3 罚函数集成

CC-VPSTO 将机会约束作为**硬罚函数**加入目标:

$$J_{pen} = \mathbb{1}[k > k_{thresh}] \cdot (J_{pen,min} + a \cdot (k - k_{thresh} - 1))$$

- $k$: 观测到的违反样本数
- $J_{pen,min}$: 远大于无违反时最大代价
- 线性增长项: 引导优化器向可行域移动

---

## 4. 与采样基 MPC 对比

VP-STO (Jankowski 2023) 已证明优于:
- **采样基 MPC** (如 MPPI): 低维 via-point 空间更高效
- **RRT***: 动态环境下更灵敏

CC-VPSTO 继承此优势并扩展至**随机不确定性**场景。

---

## 5. 计算复杂度分析

| 组件 | 复杂度 | 说明 |
|------|--------|------|
| 单次约束评估 | $O(N \cdot T_{rollout})$ | N 个样本 × 单次前向仿真 |
| CMA-ES 每代 | $O(\lambda \cdot N \cdot T_{rollout})$ | λ 个候选解 |
| 总优化 | $O(I \cdot \lambda \cdot N \cdot T_{rollout})$ | I 代迭代 |

**实测**: N=100, 3Hz 控制频率（Franka 机械臂）→ 单步优化约 33ms。

---

## 6. 局限性

| 局限 | 描述 | 未来方向 |
|------|------|---------|
| 非完整约束 | 不支持差速驱动等非完整机器人 | 扩展 via-point 表示 |
| 不确定性模型 | 需要已知/可采样分布 | 分布鲁棒/数据驱动 |
| 非凸问题 | CMA-ES 不保证全局最优 | 多起点策略 |

---

## 参见

- [[CC-VPSTO 框架]] — VP-STO 在 CC-VPSTO 中的角色
- [[Bernoulli 过程与二项置信界]] — 约束如何定义
- [[在线滚动时域 CC-VPSTO]] — 实时实现细节
