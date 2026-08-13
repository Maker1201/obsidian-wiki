---
type: concept
area: robotics
tags:
  - 机会约束
  - CVaR
  - VaR
  - 风险度量
  - 随机优化
  - 约束满足
  - 尾部风险
sources:
  - https://journals.sagepub.com/doi/10.1177/02783649261464639
created: 2026-07-20
updated: 2026-07-20
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/IYModoTqCoIivpxnfo1cTBiFnWb
---

# 机会约束与 CVaR 对比 (Chance Constraints vs. Conditional Value-at-Risk)

> 两种主流风险度量：机会约束 (CC) 约束违反概率，CVaR 约束尾部期望——后者更保守但数学性质更好。

[[论文/CC-VPSTO_Chance_Constrained_VPSTO/论文笔记]] | [[CC-VPSTO 框架]]

---

## 1. 定义

### 1.1 机会约束 (Chance Constraint, CC)

$$P[g(x,δ) > 0] ≤ η$$

> 约束违反的**概率**不超过 η（如 5%）。

### 1.2 风险价值 (Value-at-Risk, VaR)

$$\text{VaR}_η(g(x,δ)) = \inf\{λ \in \mathbb{R} \mid P[g(x,δ) > λ] ≤ η\}$$

> 以概率 1-η 保证 g 不超过 VaR。

### 1.3 条件风险价值 (Conditional Value-at-Risk, CVaR)

$$\text{CVaR}_η(g(x,δ)) = \mathbb{E}[g(x,δ) \mid g(x,δ) > \text{VaR}_η]$$

> 在**最坏 η% 情况**下 g 的期望值（尾部期望）。

---

## 2. 三者关系

### 2.1 对于一般约束函数 g

$$\text{CVaR}_η(g) ≤ 0 \Rightarrow \text{VaR}_η(g) ≤ 0 \Leftrightarrow P[g > 0] ≤ η$$

> **CVaR 约束 ⇒ 机会约束**（但反之不然）

即 CVaR 约束**更保守**（可行域更小）。

### 2.2 对于二值指示函数 $G_x = \mathbb{1}[g(x,δ) > 0]$

CC-VPSTO 论文推导了**精确关系**:

$$\text{CVaR}_η(G_x) = \begin{cases} \frac{P[G_x=1]}{η}, & \text{if } P[G_x=1] < η \\ 1, & \text{otherwise} \end{cases}$$

由此得到等价转换:

$$P[G_x = 1] ≤ η \cdot \text{CVaR}_{max} \Leftrightarrow \text{CVaR}_η(G_x) ≤ \text{CVaR}_{max}$$

> 对二值函数，CVaR 约束等价于**更紧的机会约束**（有效 η' = η · CVaR_max）。

---

## 3. 对比表

| 特性 | 机会约束 (CC) | CVaR 约束 |
|------|-------------|----------|
| **约束对象** | 违反概率 | 尾部期望 |
| **保守性** | 较低 | 较高 |
| **数学性质** | 非凸、不可微 | 凸、可微（对连续 g） |
| **优化难度** | 高（需特殊处理） | 低（可用 SCP 等标准工具） |
| **尾部信息** | 不考虑 | 考虑最坏情况 |
| **适用场景** | 允许偶发违反 | 高风险厌恶场景 |

---

## 4. 在 CC-VPSTO 中的实证对比

论文图 10 对比了三种近似在在线 MPC 中的表现:

| 近似方法 | 小样本 (N=100) 成功率 | 碰撞率 | 大样本收敛 |
|---------|---------------------|--------|-----------|
| **置信界 (CC-VPSTO)** | **高** | **低** | 收敛到最优 |
| VaR (朴素 SAA) | 低 | 高 | 收敛到最优 |
| CVaR | 中 | 中 | **下降**（过度保守） |

**关键发现**:
- CVaR 随样本增加**成功率下降**（过度保守导致不可行）
- CC-VPSTO 的置信界对样本数**最不敏感**
- VaR 在小样本下**碰撞率极高**（乐观偏差）

---

## 5. 何时选哪个？

| 场景 | 推荐度量 | 理由 |
|------|---------|------|
| 碰撞避免（偶尔违反可接受） | CC | 不过度保守，保持效率 |
| 人机交互/高风险 | CVaR | 尾部安全保证 |
| 力限制（连续约束） | CVaR | 凸性保证，易优化 |
| 实时在线规划 | CC (CC-VPSTO) | 小样本有效，计算快 |
| 离线安全验证 | CVaR | 更强保证 |

---

## 6. 数学细节：CVaR 的凸性优势

对于连续约束函数 g，CVaR 可重写为凸优化:

$$\text{CVaR}_η(g(x,δ)) = \min_{λ \in \mathbb{R}} \left\{λ + \frac{1}{η}\mathbb{E}[\max(g(x,δ) - λ, 0)]\right\}\right\}$$

> 这是 CVaR 被广泛使用的原因：可嵌入凸优化框架（如 SCP）。

但对于**二值指示函数**（如碰撞检测），此优势消失——CC-VPSTO 论文显示此时 CVaR 等价于更紧的 CC，无额外数学便利。

---

## 参见

- [[CC-VPSTO 框架]] — CC 在管线中的使用
- [[Bernoulli 过程与二项置信界]] — CC 的近似方法
- [[VP-STO 与 CMA-ES 轨迹优化]] — 优化器如何处理约束
