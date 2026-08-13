---
type: concept
area: embodied
tags:
  - environment-feedback
  - closed-loop
  - success-detection
  - scene-description
  - human-feedback
sources:
  - InnerMonologue.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/PP4hdDCRQo3OpBx4HNjcHgCBnuf
---

# Environment Feedback（环境反馈）

## 定义

**Environment Feedback（环境反馈）** 是指在具身智能体执行任务过程中，从环境获取并以文本形式注入 LLM 规划器的信息。反馈使 LLM 能够了解动作执行结果、场景状态变化，从而实现闭环规划和错误恢复。

## 反馈分类体系

论文将环境反馈分为三大类：

### 1. 成功检测（Success Detection）

| 属性 | 描述 |
|------|------|
| **类型** | 任务特定反馈 |
| **内容** | 二元信号：技能是否成功执行 |
| **实现方式** | 仿真：基于真实状态的启发式；真实：学习分类器或启发式 |
| **输出格式** | "[success: yes/no]" 或 "Successful action: True/False" |

**实现细节**：

| 环境 | 方法 | 阈值 |
|------|------|------|
| 仿真桌面 | 2D 欧几里得距离 | < 4cm |
| 真实桌面（堆叠） | 边界框中心距离 | < 3cm |
| 真实桌面（分类） | 边界框中心距离 | < 10cm |
| 真实厨房 | CLIP 嵌入 + MLP 分类器 | 概率阈值 |

### 2. 被动场景描述（Passive Scene Description）

| 属性 | 描述 |
|------|------|
| **类型** | 场景特定反馈，自动提供 |
| **触发方式** | 每步自动注入，无需 LLM 请求 |
| **子类型** | Object feedback（物体列表）、Scene feedback（任务进度） |

**Object feedback**：
- 内容：当前可见物体列表 + 不再可见的先前物体
- 来源：脚本（仿真）/ MDETR 开放词汇检测（真实）/ 人类（厨房）
- 格式："[scene: coke can, apple]" 或 "Visible objects are [...]"

**Scene feedback**：
- 内容：已实现的子目标列表
- 生成方式：LLM 首先生成期望子目标，然后检查满足情况
- 格式："You have completed [cyan block is on the top left corner]"

### 3. 主动场景描述（Active Scene Description）

| 属性 | 描述 |
|------|------|
| **类型** | 场景特定反馈，按需查询 |
| **触发方式** | LLM 主动选择"提问"而非"继续" |
| **回答来源** | 人类（本工作）/ VQA 模型（未来方向） |
| **回答类型** | 开放式，从场景事实到计划修正 |

**人类反馈示例**：
- 场景确认："There are kettle chips and apple on the table"
- 偏好表达："I don't want too much sugar, bring me something healthier"
- 计划修正："Actually, can you also bring me an energy bar?"
- 事实提示："the purple block is too heavy"

## 反馈在规划循环中的作用

```
人类指令 → LLM 生成动作 → 执行动作 → 收集反馈 → 注入 LLM → LLM 推理下一步
                ↑                                              │
                └──────────── 闭环反馈 ←────────────────────────┘
```

| 反馈类型 | 解决的问题 | 典型场景 |
|----------|-----------|----------|
| **Success** | 动作是否成功？ | 拾取失败→重试 |
| **Object** | 场景中有什么？ | 遮挡物体→后续步骤发现 |
| **Scene** | 任务进度如何？ | 子目标跟踪→避免重复/遗漏 |
| **Human** | 模糊/困难情况 | 偏好、修正、提示 |

## 反馈互补性

论文实验表明不同反馈类型具有互补效果：

| 环境 | 仅 Object | Object + Success | Object + Scene |
|------|-----------|-----------------|----------------|
| 仿真桌面 | 86%（未见） | 87%（未见） | **92%**（未见） |
| 真实桌面 | 50-60% | **80-90%** | — |

**结论**：
- 成功检测解决"动作是否执行成功"的问题
- 场景描述解决"任务进度跟踪"的问题
- 两者结合提供完整的闭环信息

## 实现挑战与解决方案

| 挑战 | 解决方案 |
|------|----------|
| 感知噪声（检测错误） | 闭环反馈 + 多次检测取一致 |
| 遮挡导致信息缺失 | 每步更新可见/遮挡列表 |
| 反馈顺序变化 | LLM 对反馈顺序具有稳健性 |
| 假阳性成功检测 | 厨房环境使用前瞻+后见双模型消歧 |

## 未来方向

1. **全自动化**：用学习 VQA 模型替代人类 oracle
2. **不确定性量化**：在反馈中包含置信度信息
3. **安全/伦理反馈**：增加专门的安全检查模块
4. **多模态反馈**：除文本外融入视觉、触觉等模态

## 相关概念

- [[Embodied Reasoning]] — 环境反馈支撑具身推理
- [[具身智能/概念/SayCan]] — 早期方案缺乏闭环反馈
- [[论文/Inner_Monologue/论文笔记]] — Inner Monologue 论文精读
- [[论文/Inner_Monologue/翻译]] — 全文中文翻译
