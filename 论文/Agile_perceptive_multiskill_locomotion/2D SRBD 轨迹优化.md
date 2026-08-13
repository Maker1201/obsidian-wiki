---
type: concept
area: embodied
tags:
  - 轨迹优化
  - 单刚体动力学
  - 步态生成
  - Bezier曲线
  - 脉冲规划
  - MIT Cheetah
sources:
  - https://www.science.org/doi/10.1126/scirobotics.adz7397
created: 2026-07-20
updated: 2026-07-20
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/W6Lhdeiz8oPJvUxa0ZKc4FkWnG6
---

# 2D SRBD 轨迹优化 (Single Rigid Body Dynamics Trajectory Optimization)

> 基于脉冲尺度的 2D 单刚体动力学轨迹优化，用于生成大规模四足运动数据集，作为 APT-RL 的动作先验。

[[论文/Agile_perceptive_multiskill_locomotion/论文笔记]] | [[APT-RL]]

---

## 1. 核心思想

MIT Cheetah 团队提出的**脉冲尺度法 (Impulse-based Scaling)**：在 2D 矢状平面内，通过守恒定律约束地面反作用力 (GRF) 的 Bézier 曲线参数化，生成周期性步态轨迹。

**为什么有效？**
- 四足高速运动的**主要物理现象**（质心动力学、角动量交换、接触时序）在 2D 中捕获了 80% 以上信息
- Bézier 参数化 → 轨迹**解析可微** → Jacobian/Hessian 直接计算 → 牛顿法高效求解
- 离线生成成本极低 (单轨迹 ~22 μs)

---

## 2. 动力学简化

### 2.1 广义坐标

$$q := (x, z, \theta)$$

- $x$：水平位移
- $z$：机体高度
- $\theta$：俯仰角

**对比全模型**：完整模型需 12+ 关节坐标 + 接触约束 → 维度灾难

### 2.2 动量守恒方程

一个步态周期 $[0, T]$ 内的动量守恒：

$$m(\dot{x}_T - \dot{x}_0) = \int_0^T (F_F^x + F_H^x) \, dt$$
$$m(\dot{z}_T - \dot{z}_0) = -\int_0^T mg \, dt + \int_0^T (F_F^z + F_H^z) \, dt$$

其中 $F_F, F_H$ 分别为前腿与后腿的地面反作用力。

**关键洞察**：将 GRF 参数化为满足上式的 Bézier 曲线 → 自动保证 $\dot{x}, \dot{z}$ 周期性。

### 2.3 只需优化 3 个量

由于平移动量自动守恒，仅姿态相关量需强制周期：

$$q_{opt,0} := (z_0, \theta_0, \dot{\theta}_0)$$

---

## 3. 优化目标

诱导周期性轨道的初始条件通过最小化以下代价获得：

$$f(q_{opt,0}) := (z_T - z_0)^2 + (\theta_T - \theta_0)^2 + \lambda_1(\dot{\theta}_T - \dot{\theta}_0)^2 + \lambda_2 \theta_{max}^2$$

| 项 | 作用 |
|----|------|
| $(z_T - z_0)^2$ | 高度周期性 |
| $(\theta_T - \theta_0)^2$ | 角度周期性 |
| $\lambda_1(\dot{\theta}_T - \dot{\theta}_0)^2$ | 角速度周期性 |
| $\lambda_2 \theta_{max}^2$ | 抑制过大俯仰摆动（仅 $\lambda_2 > 0$） |

### 3.1 参数选择

| 步态 | $\lambda_1$ | $\lambda_2$ | 理由 |
|------|-----------|-----------|------|
| **Trot** | 0.5 | 0.0 | 小跑俯仰振荡小，无需额外惩罚 |
| **Bound** | 0.5 | 1.0 | 跳跃跑俯仰幅度大，需正则化 |

### 3.2 牛顿法求解

$$q_{opt,0}^{new} := q_{opt,0} - \alpha H^{-1} J^T$$

- $J = \nabla f$：梯度
- $H = \nabla^2 f$：Hessian
- $\alpha = 1$：步长

**全解析计算**：所有代价项均从 Bézier 曲线解析提取，无需数值差分。

---

## 4. 数据集统计

| 参数 | 数值 |
|------|------|
| 步态类型 | Trot + Bound |
| 每步态轨迹数 | 90,000 |
| 总轨迹数 | 180,000 |
| 总时长 | 15.5 小时 |
| 时间步长 | 100 Hz |
| 速度范围 | -2 ~ 7 m/s |
| 机体高度 | 0.45 ~ 0.5 m |
| 支撑相时间 | 0.13 ~ 0.2 s |
| 摆动相时间 | 0.15 ~ 0.21 s |
| 单轨迹平均时长 | 0.31 s |
| 单轨迹求解时间 | 21.582 μs |
| 全流程生成时间 | ~8 分钟 |

---

## 5. 生成的数据内容

每条轨迹包含**状态-动作对** $(s_t, \tau_t)$：

| 数据 | 维度 | 说明 |
|------|------|------|
| 状态 $s_t$ | $\mathbb{R}^{69 \times 3}$ | 三帧本体感知历史（体线性/角速度、体高、足高、接触信息、重力向量、关节位置/速度） |
| 力矩 $\tau_t$ | $\mathbb{R}^{12}$ | 12 个关节电机力矩（每条腿 3 自由度） |

**关键优势**：相比仅提供运动轨迹的方法，TO **同时输出运动序列和对应力矩**，可直接用于监督学习训练力矩解码器。

---

## 6. 历史背景

| 年份 | 工作 | 贡献 |
|------|------|------|
| 2015 | Park et al. (MIT Cheetah 2) | 提出 impulse-based bounding 控制 |
| 2017 | Park et al. (IJRR) | 完整 high-speed bounding 设计与实验 |
| 2022 | Jin et al. (Nature MI) | 模仿-松弛 RL 用于四足高速运动 |
| 2024 | Han et al. (Nature MI) | 生成预训练模型 + RL 再现动物运动 |
| 2026 | APT-RL (本文) | **TO + TVAE + 辅助动作**统一架构 |

---

## 局限性

1. **平面限制**：无偏航/侧向运动 → 需辅助动作补偿
2. **无力矩先验的关节**：HAA (髋内收外展) 无 decoder torque → 依赖辅助动作
3. **步态多样性**：仅 trot + bound → gallop/pronk 未被纳入主策略

---

## 参见

- [[APT-RL]] — 整体架构
- [[TVAE 力矩解码器]] — 数据如何被用于训练解码器
- [[辅助动作与混合控制]] — 如何弥补 2D→3D 差距
