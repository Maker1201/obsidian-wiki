---
type: concept
area: embodied
tags:
  - thought-decomposition
  - problem-decomposition
  - intermediate-steps
  - semantic-units
sources:
  - TreeOfThoughts.md
  - https://arxiv.org/abs/2305.10601
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/MJCfdYqkUoTaRIxxglQcWje2npe
---

# Thought Decomposition（思维分解）

> 概念页：ToT 框架中将问题求解过程拆分为可评估的中间语义单元

## 定义

**Thought Decomposition**（思维分解）是 Tree of Thoughts 框架的第一步，指将问题的求解过程分解为一系列**连贯的语言序列**（称为"思维"/thought），每个思维作为朝向最终解的中间步骤。

## 核心原则

思维的分解需满足两个相互制约的条件：

| 条件 | 要求 | 原因 |
|------|------|------|
| **足够小** | 能生成多样且有意义的候选 | 整本书太大，难以连贯生成 |
| **足够大** | 能进行有效的自我评估 | 单个 token 太小，无法判断前景 |

## 不同任务中的思维粒度

| 任务 | 思维粒度 | 示例 |
|------|---------|------|
| **Game of 24** | 一行方程 | `13 - 9 = 4 (left: 4 4 10)` |
| **Creative Writing** | 一个段落写作计划 | 故事大纲/情节安排 |
| **Mini Crosswords** | 一个单词 | `h2.motor` |

## 与 CoT 的分解对比

| 维度 | CoT | ToT |
|------|-----|-----|
| **分解方式** | 隐式、连续采样 | 显式、按问题特性设计 |
| **思维边界** | 模糊（短语/句子/段落） | 清晰（按任务定义） |
| **评估能力** | 无中间评估 | 每步可评估与剪枝 |
| **回溯能力** | 无 | 支持 |

## 设计思维分解的实践指南

1. **分析问题结构**：确定解的自然中间步骤
2. **定义思维单元**：明确每个思维的粒度与格式
3. **设计生成策略**：
   - 丰富空间（如创意写作）→ i.i.d. 采样
   - 约束空间（如填字游戏）→ 顺序提议
4. **设计评估策略**：
   - 可量化评估 → 独立估值（1-10 分）
   - 难以量化 → 跨状态投票

## Game of 24 的思维分解示例

```
输入: 4 9 10 13

Step 1 思维: 13 - 9 = 4 (left: 4 4 10)
Step 2 思维: 10 - 4 = 6 (left: 4 6)
Step 3 思维: 4 * 6 = 24 (left: 24)  ✓
```

每个思维是一个中间方程，将剩余数字逐步化简。

## 相关页面

- [[论文/Tree_of_Thoughts/论文笔记]] — 完整论文精读
- [[论文/Tree_of_Thoughts/Deliberate Reasoning]] — 审慎推理框架
- [[论文/Tree_of_Thoughts/来源]] — 论文来源信息
