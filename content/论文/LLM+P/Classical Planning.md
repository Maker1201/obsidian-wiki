---
type: concept
area: embodied
tags:
  - classical planning
  - PDDL
  - task planning
  - symbolic planning
  - STRIPS
  - Fast Downward
sources:
  - raw/论文/LLM+P.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/DqhRd7r0MoSGt7xJ2bZcc4mDn7d
---

# Classical Planning（经典规划）

> 经典规划是 LLM+P 框架的核心求解引擎，提供逻辑正确性和最优性保证。

## 定义

经典规划（Classical Planning）是自动规划的一个分支，研究如何在**有限离散状态空间**中，通过**符号动作序列**从初始状态到达目标状态。

## 形式化定义

规划问题 $P$ 定义为五元组 $\langle\mathcal{S}, s^{init}, \mathcal{S}^G, \mathcal{A}, f\rangle$：

| 符号 | 含义 |
|------|------|
| $\mathcal{S}$ | 有限离散状态空间（状态集合） |
| $s^{init} \in \mathcal{S}$ | 初始状态 |
| $\mathcal{S}^G \subset \mathcal{S}$ | 目标状态集合（通常表示为目标条件列表） |
| $\mathcal{A}$ | 符号动作集合 |
| $f$ | 状态转移函数：$f(s, a) \to s'$ |

**解（计划）**：符号计划 $\pi = \langle a_1, a_2, \dots, a_N\rangle$，满足：
- $a_1$ 的前置条件在 $s^{init}$ 中成立
- $a_2$ 的前置条件在 $f(s^{init}, a_1)$ 的结果状态中成立
- ...
- 所有目标条件在 $f(\dots f(f(s^{init}, a_1), a_2)\dots, a_N)$ 的结果状态中成立

## 关键性质

| 性质 | 含义 |
|------|------|
| **Sound（可靠性）** | 输出的计划一定正确（逻辑上可执行） |
| **Complete（完备性）** | 若解存在，一定能找到 |
| **Optimal（最优性）** | 能找到最短/最低成本计划（部分规划器支持） |

## PDDL 表示

[[PDDL Generation|PDDL]]（Planning Domain Definition Language）是经典规划的标准编码语言，将规划问题分为两个文件：

| 文件 | 内容 |
|------|------|
| **Domain 文件** | 世界规则：谓词（定义状态空间 $\mathcal{S}$）+ 动作（前置条件与效果，即转移函数 $f$） |
| **Problem 文件** | 具体实例：对象列表 + 初始状态 $s^{init}$ + 目标条件 $\mathcal{S}^G$ |

## 经典规划器

| 规划器 | 特点 |
|--------|------|
| **Fast Downward** | LLM+P 使用的规划器，支持多种搜索算法和启发式 |
| **FF (Fast-Forward)** | 基于松弛启发式的前向搜索 |
| **LAMA** | 基于 landmarks 的搜索，不保证最优但速度快 |
| **seq-opt-fdss-1** | Fast Downward 的别名，保证最优性 |

## 在 LLM+P 中的角色

LLM+P 利用经典规划器的核心优势：
1. **逻辑正确性**：避免 LLM 单独规划时的前置条件忽略问题
2. **最优性保证**：找到最短计划（如机器人演示中成本 22 vs LLM 的 31）
3. **高效搜索**：在 PDDL 形式化后，搜索算法快速求解

## 历史脉络

- **1960s**：STRIPS（Stanford Research Institute Problem Solver）开创符号规划
- **1971**：Fikes & Nilsson 正式定义 STRIPS
- **1998**：PDDL 作为标准化语言发布
- **2006**：Fast Downward 发布，成为最广泛使用的经典规划器
- **2010s**：International Planning Competition (IPC) 推动基准测试标准化

## 关联概念

- [[PDDL Generation]] — PDDL 的自动生成方法
- [[论文/LLM+P/论文笔记]] — LLM+P 如何利用经典规划器
