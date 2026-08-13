---
type: concept
area: embodied
tags:
  - physical-grounding
  - re-planning
  - object-detection
  - environment-perception
  - LLM
sources:
  - raw/论文/LLM-Planner.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/MPZbdzDEio8kACxf9YQcRvDknGh
---

# Physical Grounding（物理落地）

## 定义

**物理落地**（Physical Grounding）是指将 LLM 生成的计划锚定到智能体当前所处的物理环境中，确保计划中的物体和动作在实际环境中是可执行的。这是具身智能的核心挑战之一——LLM 基于语言先验生成的计划可能包含环境中不存在的物体或不可达的路径。

## 问题背景

LLM 生成的计划存在"幻觉"问题：
- 计划要求去拿"土豆"，但当前环境根本没有土豆
- 计划要求"放到冰箱里"，但冰箱在另一个房间且尚未被观测到
- 语言指令中的"灯"可能是台灯、落地灯或吊灯，需要消歧

## LLM-Planner 的解决方案：Grounded Re-planning

### 核心思想

在执行过程中，当智能体遇到困难时，将**环境感知信息**（观测到的物体列表）注入 prompt，让 LLM 基于实际环境重新生成计划。

### 触发条件

| 条件 | 说明 |
|------|------|
| **动作执行失败** | 智能体撞到墙或无法与物体交互 |
| **超时** | 经过固定时间步后仍未完成当前子目标 |

### 算法流程

```
1. 初始 HLP ← LLM-Planner(指令, 观测物体, 目标)
2. 执行当前子目标
3. if 失败 or 超时:
     新 HLP ← LLM-Planner(指令, 已观测物体列表, 目标)
   else if 子目标完成:
     推进到下一个子目标
```

### 落地机制

| 技术 | 作用 |
|------|------|
| **物体列表注入** | 将环境中检测到的物体名称加入 prompt |
| **Logit Bias** | 对观测到的物体施加正偏置，提高其被选中概率 |
| **已完成子目标** | 在重规划时告知 LLM 哪些子目标已完成，避免重复 |

## 效果

- 在 goal instruction only 设置下，grounded re-planning 将 unseen 测试集的 SR 提升 **1.83%**
- 帮助智能体克服不可达计划（如找不到土豆时，根据观测到冰箱重新规划）
- 实现物体消歧（如将"灯"正确落地到环境中的 TableLamp）

## 与其他落地方法的对比

| 方法 | 机制 | 局限 |
|------|------|------|
| **SayCan** | 训练价值函数预测技能可执行性 | 需要枚举所有可行动作 |
| **Inner Monologue** | 多模态反馈（成功检测+场景描述） | 需要训练反馈模型 |
| **LLM-Planner** | 物体列表 + logit bias + 动态重规划 | 依赖物体检测器精度 |

## 相关概念

- [[Few-Shot Planning]] — 少样本规划能力
- [[Object Detection]] — 物体检测是获取环境信息的基础
- [[Re-planning]] — 动态重规划策略

## 相关论文

- [[论文/LLM-Planner/论文笔记]] — LLM-Planner 完整精读
- [[论文/SayCan/论文笔记]] — SayCan：Affordance 落地
- [[论文/Inner_Monologue/论文笔记]] — Inner Monologue：环境反馈闭环
