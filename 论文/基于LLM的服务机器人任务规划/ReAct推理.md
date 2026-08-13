---
type: concept
area: embodied
tags:
  - 概念
  - 具身智能
  - CoT
  - ReAct
  - 推理
  - Agent
  - 提示工程
sources:
  - https://doi.org/10.13245/j.hust.240258
  - https://arxiv.org/abs/2210.03629
created: 2026-07-14
updated: 2026-07-14
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Xp8Pdjqxvolc70xe2REct7dAntb
---

# ReAct（Reasoning + Acting）

一种将**推理（Reasoning）**和**行动（Acting）**交替结合的 Agent 推理框架。

## 与 CoT 的区别

| 方法 | 流程 | 与外部交互 | 适用场景 |
|------|------|-----------|---------|
| **CoT**（Chain-of-Thought） | input → reasoning → output | ❌ 无 | 纯语言推理 |
| **ReAct** | Thought → Action → Observation → ... | ✅ 调用工具 | Agent 任务执行 |

## ReAct 执行循环

```
Thought 1: 用户要我找《机器人学》这本书，我需要先确认书架区域
Action 1: Navigation Tool(location="书架区")
Observation 1: 已到达书架区

Thought 2: 现在我需要在书架上找到《机器人学》这本书
Action 2: YOLO-World Tool(target="机器人学")
Observation 2: 检测到目标，坐标 (x,y,z)

Thought 3: 书找到了，我需要抓取它
Action 3: Movement Tool(direction="forward", distance=0.5)
Observation 3: 移动成功

Thought 4: 任务完成
Action 4: 回复用户 "找到了《机器人学》"
```

## 在本论文中的应用

### 双模板设计

| 模板 | 作用 | 设置 |
|------|------|------|
| **Few-Shot-CoT** | 引导推理链 | 提供少量示例，增强指令遵循 |
| **ReAct** | 推理+行动交替 | 每次行动后记录 Observation，用于下一步 Thought |

### Agent 记忆配合

ReAct 的每次 Thought/Action/Observation 都会记录到**短期记忆**中，形成完整推理链，支持：
- 任务进度判断
- 失败回溯
- 长期记忆压缩存储

## 效果

在本论文实验中，ReAct + CoT 双模板配合：
- 简单任务成功率：92-95%
- 正常任务成功率：79-85%
- 困难任务成功率：68-76%

## 相关概念

- [[Code as Policies]] — 类似的 Agent 控制方案
- [[Agentic RL]] — 结合 RL 的 Agent 框架
