---
type: concept
area: embodied
tags:
  - TVAE
  - Transformer
  - VAE
  - 表示学习
  - 力矩控制
  - 步态生成
  - 潜在空间
sources:
  - https://www.science.org/doi/10.1126/scirobotics.adz7397
created: 2026-07-20
updated: 2026-07-20
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Kt8odC7GyolpjBxuaAlcnszFngb
---

# TVAE 力矩解码器 (Transformer Variational Autoencoder Torque Decoder)

> 基于 Transformer 的变分自编码器，从大规模 TO 数据中学习统一潜在空间与步态特定力矩解码器。

[[论文/Agile_perceptive_multiskill_locomotion/论文笔记]] | [[APT-RL]] | [[2D SRBD 轨迹优化]]

---

## 1. 架构概览

TVAE 是 APT-RL 表示学习阶段的核心，解决两个问题：
1. **共享状态编码**：捕获 trot/bound 共同结构
2. **步态特定力矩映射**：每种步态独立的潜在-力矩解码

```
                   ┌─────────────────┐
三帧状态 (s_t,     │  Transformer    │    μ(s), σ(s) ∈ R^16
 s_{t+1}, s_{t+2}) │   Encoder       │────────────┐
                   └─────────────────┘            │
                                      ┌───────────▼───────────┐
                                      │ 采样 z ~ N(μ, σ²)     │
                                      └───────────┬───────────┘
                                                   │
                           ┌───────────────────────┼────────────────────┐
                           │                       │                    │
                    ┌──────▼──────┐         ┌──────▼──────┐
                    │ Trot Decoder│         │Bound Decoder│
                    │  (冻结用于  │         │  (冻结用于  │
                    │   RL)       │         │   RL)       │
                    └──────┬──────┘         └──────┬──────┘
                           │                       │
                      τ_trot                  τ_bound
```

---

## 2. 状态编码器 (训练后冻结)

### 2.1 输入表示

连续三帧本体感知状态 $s_t, s_{t+1}, s_{t+2} \in \mathbb{R}^{69}$，拼接为 $\mathbb{R}^{69 \times 3}$。

包含的历史信息：
- 机体线性速度 (3) 与角速度 (3)
- 机体高度 (1) 与足端高度 (4)
- 接触信息 (4)
- 重力向量 (3)
- 关节位置 (12) 与速度 (12)
- 历史信息（维度扩充至 69）

### 2.2 Transformer 编码器输出

编码器输出潜在分布的参数：

$$q(z|s) = \mathcal{N}(z | \mu(s), \text{diag}(\sigma^2(s)))$$

- Token 1: 均值 $\mu \in \mathbb{R}^{16}$
- Token 2: 对数方差 $\log \sigma^2 \in \mathbb{R}^{16}$

### 2.3 编码器训练损失

$$\mathcal{L}_{TVAE\_ENC} := \mathcal{L}_{recon} + \lambda_{KL} \mathcal{L}_{KL}$$

| 损失项 | 公式 | 作用 |
|--------|------|------|
| 重建损失 | $\sum_{t=1}^3 \|s_t - \hat{s}_t\|_2^2$ | 强制潜在变量捕获状态信息 |
| KL 散度 | $D_{KL}(q(z|s) \| \mathcal{N}(0,I))$ | 正则化潜在分布接近标准正态 |

**超参数**：$\lambda_{KL} = 0.1$

---

## 3. 步态特定力矩解码器

### 3.1 训练流程

1. **冻结共享编码器**：将三帧状态编码为潜在分布
2. **重参数化采样**：$z \sim q(z|s)$
3. **独立解码器训练**：
   - Trot Decoder：仅 $D_{trot}$ 数据训练
   - Bound Decoder：仅 $D_{bound}$ 数据训练

### 3.2 解码器损失

$$\mathcal{L}_{TVAE\_DEC} := \mathcal{L}_{recon} := \|\tau_t - \hat{\tau}_t\|_2^2$$

**仅取第一个时间步的力矩** $\tau_t \in \mathbb{R}^{12}$（12 个关节电机）。

### 3.3 步态选择机制 (部署阶段)

RL 策略输出 gait logit → sigmoid → $a_{gait} \in [0,1]$：

$$
\text{decoder} = \begin{cases}
\text{Trot} & \text{if } a_{gait} < 0.5 \\
\text{Bound} & \text{if } a_{gait} \geq 0.5
\end{cases}
$$

- 切换频率：2 Hz (每 0.5 秒至多切换一次)
- 特定解码器在 RL 阶段保持冻结，仅潜在动作和辅助动作被优化。

### 3.4 潜在空间结构

论文通过 PCA/t-SNE 分析显示：
- 潜在空间按**步态类型**自然聚类（trot vs bound）
- 每个步态内部存在**子簇**对应特定运动变体
- 这种结构仅由 2D TO 数据塑造，但可泛化到 3D 行为

---

## 4. 与其他 VAE 方法的对比

| 方法 | 编码器类型 | 潜在维度 | 训练数据 | 应用 |
|------|-----------|---------|---------|------|
| **APT-RL TVAE** | Transformer | 16 | 2D TO (自生成) | 多步态力矩控制 |
| VAE-Loco | — | — | 运动捕捉 | 步态表示 |
| Action-conditioned 3D (Petrovich) | Transformer | — | 人体动作 | 人体动画 |
| ASE | — | — | 物理模拟角色 | 技能嵌入 |

**TVAE 的独特设计**：
- 使用 Transformer 而非 MLP 捕获时序依赖
- 三帧状态输入（而非单帧）捕获动态信息
- 共享编码器 + 独立解码器实现跨步态知识迁移

---

## 5. 关键超参数

| 参数 | 数值 | 说明 |
|------|------|------|
| 潜在维度 | 16 | 平衡表达力与正则化 |
| KL 权重 $\lambda_{KL}$ | 0.1 | 重建与正则化的平衡 |
| 输入帧数 | 3 | $s_t, s_{t+1}, s_{t+2}$ |
| 状态维度 | 69 × 3 | 三帧本体感知拼接 |
| 力矩维度 | 12 | 12 个关节电机 |

---

## 参见

- [[APT-RL]] — 整体架构
- [[2D SRBD 轨迹优化]] — 训练数据来源
- [[辅助动作与混合控制]] — 解码器在 RL 阶段如何被使用
