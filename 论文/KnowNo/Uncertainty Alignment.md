---
type: concept
area: embodied
tags: [uncertainty-alignment, conformal-prediction, calibrated-confidence, minimal-help, LLM-planning]
sources: [raw/论文/KnowNo.md]
created: 2026-07-28
updated: 2026-07-28
---

# Uncertainty Alignment（不确定性对齐）

## 定义

**不确定性对齐**（Uncertainty Alignment）是 KnowNo 框架的核心目标，指让 LLM 规划器在"知道何时不知道"的前提下，实现以下两个互补目标的统一：

| 目标 | 定义 | 作用 |
|------|------|------|
| **校准置信度**（Calibrated Confidence） | 机器人通过寻求帮助，确保任务成功率 $\geq 1-\epsilon$（$\epsilon$ 由用户指定） | 提供**统计保证** |
| **最小帮助**（Minimal Help） | 机器人平均向人类展示的选项数 $\|C(\cdot)\|$ 最小化 | 提升**效率与自主性** |

## 形式化描述

设联合分布 $\mathcal{D}$ 定义在场景 $\xi \coloneqq (e, \ell, g)$ 上，其中：
- $e$：环境（POMDP）
- $\ell$：语言指令（可能模糊）
- $g$：目标

不确定性对齐要求策略 $\pi$ 满足：

1. **校准置信度**：$\mathbb{P}_{\xi \sim \mathcal{D}}(\text{任务成功}) \geq 1 - \epsilon$
2. **最小帮助**：$\mathbb{E}_{\xi \sim \mathcal{D}}[|C(\cdot)|]$ 最小化

## 实现机制

KnowNo 通过[[Conformal Prediction]]实现不确定性对齐：

1. **MCQA 生成**：LLM 生成语义不同的候选方案 $\{y_i\}$
2. **预测集构建**：CP 基于校准集计算分位数 $\hat{q}$，构建 $C(\tilde{x}_{\text{test}}) = \{y \in \mathcal{Y} \mid \hat{f}(\tilde{x}_{\text{test}})_y \geq 1 - \hat{q}\}$
3. **求助触发**：当 $|C| > 1$ 时请求人类帮助

## 理论保证

**命题 1（单步不确定性对齐）**：在覆盖率 $1-\epsilon$ 下，任务完成率 $\geq 1-\epsilon$（概率 $1-\delta$ 超过校准集采样）。若 $\hat{f}$ 建模真实条件概率，则平均预测集大小最小化。

**命题 2（多步不确定性对齐）**：通过序列级 CP 校准和因果重建，多步设置下同样保证任务完成率 $\geq 1-\epsilon$。

## 与其他概念的关系

- [[Conformal Prediction]]：提供统计保证的理论基础
- [[Help-Seeking Behavior]]：不确定性对齐在机器人行为层面的体现
- [[论文/SayCan/Affordance]]：SayCan 通过 affordance 落地，KnowNo 通过 CP 提供保证

## 意义

不确定性对齐将 LLM 规划的"置信度"从**主观感受**转化为**可证明的统计量**，是连接 LLM 能力与机器人安全部署的关键桥梁。
