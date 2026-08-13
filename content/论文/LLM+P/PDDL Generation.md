---
type: concept
area: embodied
tags:
  - PDDL
  - LLM translation
  - in-context learning
  - problem generation
  - domain specification
sources:
  - raw/论文/LLM+P.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Dt55doyJxoB6u4x231LcUJNjnPg
---

# PDDL Generation（PDDL 生成）

> PDDL Generation 是 LLM+P 框架中 LLM 的核心任务：将自然语言问题描述翻译为结构化的 PDDL 文件。

## 定义

PDDL Generation 指利用大语言模型（LLM）将自然语言描述的规划问题自动转换为 PDDL（Planning Domain Definition Language）格式的过程。在 LLM+P 中，这被视为一种**"机器翻译"任务**——将自然语言"翻译"为形式化规划语言。

## 核心思想

将 PDDL 视为一种与英语不同的"语言"：
- LLM 擅长文本描述和翻译
- PDDL 有严格的语法和语义规则
- 翻译任务比直接求解规划问题更适合 LLM 的能力

## 生成流程

```
自然语言问题描述
       ↓
  [LLM + 上下文示例]
       ↓
  PDDL Problem 文件
       ↓
  [+ Domain 文件（人工提供）]
       ↓
  经典规划器求解
```

## 上下文学习的关键作用

LLM+P 依赖 In-Context Learning（上下文学习）来生成正确的 PDDL：

| 条件 | 效果 |
|------|------|
| **无上下文** | LLM 无法生成正确 PDDL（成功率 0%） |
| **有上下文**（1 个示例问题-PDDL 对） | LLM 能生成可求解的正确 PDDL |

**上下文内容**：
1. 一个简单问题的自然语言描述
2. 对应的 PDDL Problem 文件
3. 对应的计划描述

## 典型失败模式

| 失败类型 | 示例 |
|----------|------|
| **虚构谓词** | 使用不存在的谓词如 `(empty ...)` |
| **遗漏初始条件** | 忘记声明 `b1` 在桌子上 |
| **语法错误** | PDDL 格式不符合规范 |
| **语义错误** | 初始状态与目标条件矛盾 |

## 与 Domain 文件的关系

| 文件 | 生成方式 | 任务相关性 |
|------|----------|------------|
| **Domain 文件** | 人工专家提供 | 任务无关（固定） |
| **Problem 文件** | LLM 自动生成 | 任务相关（每问题不同） |

Domain 文件定义了：
- 谓词集合（状态空间）
- 动作集合（前置条件 + 效果）

Problem 文件定义了：
- 对象实例
- 初始状态
- 目标条件

## 在 LLM+P 中的位置

PDDL Generation 是 LLM+P 三步管线的第一步：

1. **PDDL Generation**（LLM 翻译）← 本概念
2. **经典规划器求解**（[[Classical Planning]]）
3. **计划翻译回自然语言**（LLM 翻译）

## 技术挑战

1. **精确性要求**：PDDL 语法严格，任何小错误都导致规划器无法求解
2. **完整性要求**：必须捕获所有初始条件和目标条件
3. **一致性要求**：生成的 Problem 文件必须与 Domain 文件的谓词/动作定义一致

## 关联概念

- [[Classical Planning]] — PDDL 生成后的求解阶段
- [[论文/LLM+P/论文笔记]] — LLM+P 完整框架
