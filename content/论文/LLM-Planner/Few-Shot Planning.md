---
type: concept
area: embodied
tags:
  - few-shot-learning
  - in-context-learning
  - LLM
  - planning
  - prompt-engineering
sources:
  - raw/论文/LLM-Planner.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JBxRdVuX9oGbkExdAelcq9xgnaf
---

# Few-Shot Planning（少样本规划）

## 定义

**少样本规划**（Few-Shot Planning）是指智能体仅凭少量示例（通常 1-100 条）就能学会为新任务生成可执行计划的能力。在 LLM-Planner 中，这一能力通过 [[GPT-3]] 的 [[In-Context Learning]] 实现——无需更新模型参数，仅通过在 prompt 中提供示例即可让 LLM 生成高质量的高层计划（HLP）。

## 核心机制

| 组件 | 说明 |
|------|------|
| **In-Context Learning** | 在 prompt 中放入 K 个 (指令, HLP) 示例，LLM 通过模式匹配生成新计划 |
| **kNN 检索** | 用 BERT 编码指令，检索与当前任务最相似的 K 个训练示例作为上下文 |
| **Logit Bias** | 对 LLM 输出 token 施加偏置，优先输出允许的动作和环境中存在的物体 |
| **True Few-Shot** | 通过 LOOCV 在训练集上做 prompt 设计，避免使用独立验证集造成的偏差 |

## 与传统方法的对比

| 维度 | 传统监督学习 | 少样本规划 |
|------|-------------|-----------|
| 数据需求 | 数万条配对数据 | 数十到数百条 |
| 训练方式 | 梯度更新微调 | 无需参数更新 |
| 泛化能力 | 对分布外任务弱 | 利用 LLM 先验知识泛化 |
| 部署成本 | 需要 GPU 训练 | 仅需 LLM API 调用 |

## 在 LLM-Planner 中的具体实现

1. **训练集**: 从 ALFRED 的 21,023 条数据中随机分层采样 100 条
2. **In-context 示例数**: K=9（通过 LOOCV 选择）
3. **LLM**: GPT-3 text-davinci-003，temperature=0
4. **Prompt 设计**: 包含任务描述、允许动作列表、kNN 检索的示例、测试指令

## 关键发现

- 仅用 **<0.5%** 的数据即可达到与全量数据训练基线竞争的性能
- 在相同少样本设置下，传统方法（HLSM、FILM）几乎无法完成任何任务
- 数据效率提升的核心来源：LLM 的**常识知识**（如"食物通常存放在冰箱里"）

## 相关概念

- [[Physical Grounding]] — 将 LLM 计划锚定到物理环境
- [[In-Context Learning]] — 通过示例学习而不更新参数
- [[Prompt Engineering]] — 设计有效 prompt 的艺术与科学

## 相关论文

- [[论文/LLM-Planner/论文笔记]] — LLM-Planner 完整精读
- [[论文/SayCan/论文笔记]] — SayCan：LLM 排序可行动作
- [[论文/Inner_Monologue/论文笔记]] — Inner Monologue：具身推理闭环
