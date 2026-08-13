---
type: concept
area: embodied
tags:
  - MPM
  - physics-simulation
  - deformable-dynamics
  - particle-method
  - continuum-mechanics
sources:
  - raw/论文/World Action Models/2026-07-22_PhysCoRe.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/MEt2dDnAeoEe0Rxr3vTcp6Zon7b
---

# 物质点法 (Material Point Method, MPM)

> 物质点法（MPM）是一种混合拉格朗日-欧拉方法，用于模拟可变形物体、流体和颗粒介质的连续介质力学行为。

## 定义

**物质点法（Material Point Method, MPM）** 是一种用于求解连续介质力学问题的无网格数值方法。它将材料离散为携带物理量（质量、动量、应力）的**物质点（material particles/lagrangian particles）**，同时在背景上建立固定的**欧拉网格（eulerian grid）** 用于求解动量方程。MPM 结合了拉格朗日法（跟踪物质点运动）和欧拉法（固定网格求解）的优势。

## 核心机制

### 算法流程（单步）

| 步骤 | 名称 | 操作 |
|------|------|------|
| 1 | **P2G** (Particle-to-Grid) | 将物质点的质量和动量插值到网格节点 |
| 2 | **网格求解** (Grid Solve) | 在网格节点上求解动量方程，更新节点速度 |
| 3 | **G2P** (Grid-to-Particle) | 将网格节点速度插值回物质点，更新粒子状态 |
| 4 | **网格重置** (Grid Reset) | 清空网格，准备下一步 |

### 关键公式

**P2G 插值**：

$$m_n = \sum_p N(\mathbf{x}_p - \mathbf{x}_n) \, m_p$$

其中 $N(\cdot)$ 为插值核函数（shape function），$m_p$ 为粒子质量，$m_n$ 为节点质量。

**动量方程（网格上）**：

$$\frac{d(m_n \mathbf{v}_n)}{dt} = \mathbf{f}_n^{\text{int}} + \mathbf{f}_n^{\text{ext}}$$

其中 $\mathbf{f}_n^{\text{int}}$ 为内力（由应力计算），$\mathbf{f}_n^{\text{ext}}$ 为外力（重力、接触力等）。

**G2P 更新**：

$$\mathbf{v}_p^{new} = \mathbf{v}_p + \Delta t \sum_n N(\mathbf{x}_p - \mathbf{x}_n) \, \mathbf{a}_n$$

### 材料模型（本构关系）

MPM 需要本构模型描述应力-应变关系：

| 材料模型 | 适用场景 | 特点 |
|---------|---------|------|
| **Neo-Hookean** | 橡胶、软体 | 超弹性，大变形适用 |
| **Linear Elastic** | 小变形固体 | 简单，计算高效 |
| **Sand/Drucker-Prager** | 颗粒介质 | 考虑屈服和塑性流动 |
| **Fluid (Newtonian)** | 液体 | 粘性应力与应变率成正比 |

### 与其他仿真方法的对比

| 方法 | 类型 | 优势 | 劣势 |
|------|------|------|------|
| **MPM** | 混合拉格朗日-欧拉 | 大变形、多材料、断裂 | 计算成本较高 |
| **FEM** (有限元) | 拉格朗日 | 精度高，成熟 | 大变形需重网格化 |
| **SPH** (光滑粒子) | 拉格朗日 | 自由表面流动 | 拉伸不稳定 |
| **Position-Based** | 几何约束 | 实时，稳定 | 物理精度较低 |

## 在 PhysCoRe 中的角色

### 物理先验提供者

PhysCoRe 使用可微 MPM 作为世界模型的物理引擎：

| 角色 | 说明 |
|------|------|
| **基础动力学** | MPM 提供基于物理的状态转移预测 |
| **物理约束** | 保证预测满足动量守恒等物理规律 |
| **可微性** | 支持梯度传播，与神经网络联合训练 |

### 材料参数依赖

MPM 的预测精度强烈依赖于材料参数（弹性模量 E、泊松比 ν）：
- 参数不准确时，模拟结果与真实物理偏差大
- PhysCoRe 通过 MfM 在线估计这些参数

### 残差来源

MPM 的建模局限性（也是 RfD 需要补偿的）：
- 简化本构模型无法精确描述真实材料
- 数值离散化引入误差
- 接触和摩擦模型不精确

## 可微 MPM

传统 MPM 的前向模拟不可微或梯度不稳定。PhysCoRe 使用**可微 MPM**（Differentiable MPM）：
- 所有操作（P2G、G2P、应力计算）均为可微函数
- 支持自动微分（autodiff）计算梯度
- 使 MfM 的梯度可通过 MPM 反向传播

## 相关概念

- [[残差世界模型]] — RfD 模块补偿 MPM 的建模误差
- [[论文/PhysCoRe/论文笔记]] — PhysCoRe 中 MPM 的具体应用
- [[具身智能/概念/世界模型]] — 世界模型的一般概念
- [[具身智能/概念/Sim-to-Real Gap]] — 物理模拟与真实世界的差距
