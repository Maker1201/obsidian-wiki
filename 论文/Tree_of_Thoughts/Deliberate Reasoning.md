---
type: concept
area: embodied
tags:
  - deliberate-reasoning
  - system-2
  - planning
  - lookahead
  - backtracking
  - tree-search
sources:
  - TreeOfThoughts.md
  - https://arxiv.org/abs/2305.10601
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Fps3d2tjyo5LE5xka9ccZ5y3nRf
---

# Deliberate Reasoning（审慎推理）

> 概念页：ToT 框架的核心推理范式——从 System 1 到 System 2 的跃迁

## 定义

**Deliberate Reasoning**（审慎推理）是 Tree of Thoughts 框架的核心推理范式，指语言模型在求解问题时不再进行单 token 级别的左到右自回归决策（System 1），而是通过**维护多条推理路径、前瞻评估、必要时回溯**的方式，进行有意识的、全局性的决策（System 2）。

## 理论背景：Dual Process 理论

| 系统 | 特征 | LM 对应 |
|------|------|---------|
| **System 1** | 快速、自动、无意识 | 标准 LM 的 token 级自回归生成 |
| **System 2** | 缓慢、审慎、有意识 | ToT 的树搜索 + 自评估 + 回溯 |

ToT 将 Newell & Simon 的经典"问题空间搜索"（1950s-1970s）与现代 LLM 结合，实现了：
- **局部探索**：在每个思维步骤生成多个候选分支
- **全局规划**：通过前瞻（lookahead）和回溯（backtracking）进行启发式引导的搜索

## ToT 的四个核心组件

| 组件 | 功能 | 实现方式 |
|------|------|---------|
| **思维分解** | 将问题拆分为中间语义单元 | 按问题特性设计（词/方程/段落） |
| **思维生成器 G** | 从当前状态生成 k 个候选思维 | (a) i.i.d. 采样 (b) 顺序提议 |
| **状态评估器 V** | 评估各状态向目标推进的程度 | (a) 独立估值 (b) 跨状态投票 |
| **搜索算法** | 决定探索顺序与剪枝策略 | BFS / DFS（可扩展 A*, MCTS） |

## 关键创新点

1. **LM 自评估作为启发式**：不同于 DeepBlue（手工规则）或 AlphaGo（学习模型），ToT 利用 LM 自身进行状态评估
2. **语言化推理过程**：评估过程本身也用自然语言表达（"sure/maybe/impossible"），可解释性强
3. **模块化设计**：四个组件可独立替换，适配不同问题

## 与现有方法的关系

| 方法 | 树深度 | 树宽度 | 在 ToT 框架中的位置 |
|------|--------|--------|---------------------|
| IO prompting | 1 | 1 | 退化的 ToT |
| CoT | T | 1 | 单路径 ToT |
| CoT-SC | T | k（独立） | 无交互的多路径 |
| Self-Refine | 迭代 | 1 | 特殊生成策略 |
| **ToT** | T | b（交互） | **完整框架** |

## 适用场景

ToT 在以下特征的任务上优势显著：
- 需要**探索**多个可能路径
- 需要**前瞻**评估中间步骤
- 需要**回溯**修正错误决策
- 初始决策对最终结果有**关键影响**

典型任务：数学推理、创意写作、填字游戏、代码生成、机器人任务规划。

## 相关页面

- [[论文/Tree_of_Thoughts/论文笔记]] — 完整论文精读
- [[论文/Tree_of_Thoughts/Thought Decomposition]] — 思维分解机制
- [[论文/Tree_of_Thoughts/来源]] — 论文来源信息
