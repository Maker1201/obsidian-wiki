---
type: concept
area: robotics
tags:
  - Bernoulli过程
  - 二项分布
  - 置信界
  - Monte Carlo
  - 机会约束
  - 样本近似
  - 随机优化
sources:
  - https://journals.sagepub.com/doi/10.1177/02783649261464639
created: 2026-07-20
updated: 2026-07-20
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JwONdkDYOoiFzqxWptccuniWnAb
---

# Bernoulli 过程与二项置信界 (Bernoulli Process & Binomial Confidence Bound)

> CC-VPSTO 核心理论：将样本平均近似解释为 Bernoulli 过程，利用二项分布 CDF 推导保证置信度 1-β 的阈值 $k_{binom}$。

[[论文/CC-VPSTO_Chance_Constrained_VPSTO/论文笔记]] | [[CC-VPSTO 框架]]

---

## 1. 动机

在机会约束优化 $P[g(x,δ) > 0] ≤ η$ 中，我们使用 Monte Carlo 近似:

$$P[G_x = 1] \approx \frac{1}{N}\sum_{i=1}^N \mathbb{1}[g(x,δ_i) > 0] = \frac{s_N(x;D)}{N}$$

**朴素方法的问题**: 设 $s_N ≤ ηN$（即 $η_{binom}=η$），这相当于令置信度 $β ≈ 0.5$。

> 换句话说，朴素 SAA 接受那些**约 50% 机会违反真实约束**的解！

---

## 2. Bernoulli 过程建模

### 2.1 二值随机变量

给定解 x，定义:
$$G_{x,i} = \mathbb{1}[g(x,δ_i) > 0] \sim \text{Bernoulli}(p), \quad p = P[G_x = 1]$$

- $G_{x,i} = 1$: 样本 δᵢ 违反约束
- $G_{x,i} = 0$: 样本 δᵢ 满足约束

### 2.2 计数统计量

$$s_N(x;D) = \sum_{i=1}^N G_{x,i} \sim \text{Binomial}(N, p)$$

由于 $G_{x,i}$ 在给定 x 和 i.i.d 样本 $δ_i$ 时独立:

$$P[s_N = k] = \binom{N}{k} p^k (1-p)^{N-k}$$

### 2.3 累积分布函数 (CDF)

$$C(k; N, p) = \sum_{\ell=0}^k \binom{N}{\ell} p^\ell (1-p)^{N-\ell}$$

---

## 3. 置信界推导

### 3.1 阈值 $k_{binom}$ 定义

$$k_{binom}(β, N, η) = \max\{k \in \mathbb{N} \mid C(k; N, η) ≤ β\}$$

**含义**: 当真实违反概率为 η 时，观察到 ≤k 次违反的累积概率不超过 β。

### 3.2 Proposition 1 (正确性保证)

令 $x_{reject}$ 为违反机会约束的解（即 $P[G_{x_{reject}}=1] > η$）:

$$P_{D}[s_N(x_{reject}; D) > k_{binom}] ≥ 1 - β$$

> 以至少 1-β 的概率，代理约束**正确拒绝**不可行解。

### 3.3 证明直觉

1. $G_{x_{reject}} \sim \text{Bernoulli}(p)$, $p > η$
2. 二项分布 CDF 对 p 单调递减: $p_1 < p_2 \Rightarrow C(k;N,p_1) > C(k;N,p_2)$
3. $C(k_{binom}; N, p) ≤ C(k_{binom}; N, η) ≤ β$ (因为 $p > η$)
4. 故 $P[s_N ≤ k_{binom}] ≤ β$, 即 $P[s_N > k_{binom}] ≥ 1-β$

---

## 4. 有效阈值表（η=0.1）

从论文推导的有效 $η_{binom} = k_{binom}/N$ 值:

|k_{binom}|N=100|η_binom|N=1000|η_binom|
|---|---------|---------|----------|---------|
|朴素 SAA (β=0.5)|10|0.1|100|0.1|
|**CC-VPSTO** (β=0.05)|**5**|0.05|**89**|0.089|

**观察**: 小样本 (N=100) 时，$η_{binom}$ 明显小于 η，体现保守性；大样本时趋近 η。

---

## 5. 与场景优化 (Scenario Optimization) 对比

| 特性 | 场景优化 (Calafiore 2006) | CC-VPSTO (二项置信界) |
|------|-------------------------|---------------------|
| 要求 | 问题需凸/拟凸 | 无问题结构假设 |
| 样本复杂度 | $N ≥ 2/η \ln(1/β)$ (凸问题界限) | 理论保证但在非凸下启发式 |
| 保守性 | 非常高 (大样本要求) | 低 (N=100 即有效) |
| 适用性 | 凸 MPC | 任意非线性机器人系统 |

> **CC-VPSTO 选择启发式**: 论文证明即使在独立性假设不成立的 MPC 中，实际违反概率也**低于**η，表明 Bernoulli 过程建模虽理论保守但实用有效。

---

## 6. 实际影响

从论文实验（图 5）:

| 样本数 N | 朴素 SAA $\hat{β}$ | CC-VPSTO $\hat{β}$ |
|---------|-------------------|---------------------|
| 100 | ≈0.40 (远超 0.05) | ≈0.05 (接近目标) |
| 1000 | ≈0.30 | ≈0.05 |

> 朴素 SAA 在有限样本下**不可能**实现 β=0.05 的安全性；CC-VPSTO 始终实现接近目标的违反概率。

---

## 参见

- [[CC-VPSTO 框架]] — k_binom 在管线中的位置
- [[VP-STO 与 CMA-ES 轨迹优化]] — 如何利用代理约束
- [[机会约束与 CVaR 对比]] — 替代风险度量
