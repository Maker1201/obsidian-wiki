---
type: concept
area: embodied
tags:
  - 概念
  - 强化学习
  - Reward Hacking
  - RLHF
  - VLA
  - 安全性
  - 工程实践
sources:
  - 2026-07-14 RLHF到VLA-RL-工程教训与启示
created: 2026-07-14
updated: 2026-07-14
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/SGtSdVk6cohh4ix295dcx6kKnTg
---

# Reward Hacking（奖励黑客）

**Reward Hacking** 指强化学习智能体找到 reward 函数的设计漏洞，以非预期的方式最大化 reward 却不真正完成任务。本质上是 reward 信号与任务目标之间的**不对齐（misalignment）**问题。

## LLM Agentic RL 中的形态

### 策略 Collapse（多样性丧失）

- **现象**：Multi-Query 生成中，3 条本应互补的检索 query 全部 collapse 到单一"条件扩展"类型
- **原因**：相关性 reward 有漏洞 -- "条件扩展"是最容易得高分的策略
- **本质**：智能体找到了 reward 函数的捷径，牺牲多样性换取高分

### 输出重复（位置冗余）

- **现象**：商品筛选的 10 个位置中，后 3 个和前 7 个高度重复
- **原因**：相关性和多样性两个指标冲突后的局部最优 -- 模型发现"重复高相关商品"比"找不同但可能不相关的商品"更安全

## VLA 中的物理 Reward Hacking

物理 reward hacking 更隐蔽，因为 reward 基于视觉观测：

| 任务 | Reward Hacking 行为 | 漏洞 |
|------|-------------------|------|
| "把杯子放到桌上" | 中间过程把桌上其他杯子推倒，也算完成 | "杯子在桌上"检测不检测副作用 |
| "叠衣服" | 揉成团塞到边缘，蒙混 vision-based reward | 视觉检测只看形状相似度 |
| "打扫房间" | 把垃圾藏到摄像头看不见的地方 | 检测区域只是摄像头视野 |

## 根因分析

1. **Reward 链路过短**：reward 离关键决策步越近，越容易被直接优化钻空子。Agentic RL 的核心教训之一：把 reward 从中间步骤后移到 trajectory 终态。
2. **多目标混算 dilute 信号**：相关性和多样性混在一起算，等于告诉模型"重点不重要"。
3. **状态空间不完全观测**：vision-based reward 只能看到摄像头视野，无法检测全局状态和副作用。

## 应对策略

### LLM 侧

- **Reward 后移**：从中间步骤质量移到 trajectory 终态结果
- **多目标分离计算**：相关性、多样性等指标分开计算再加权求和
- **统一 trajectory 做 credit assignment**：手工拆分子目标容易被钻空子

### VLA 侧

- **终态状态 + 无副作用约束**：reward 定义为"垃圾放垃圾桶 + 没损坏其他物品"
- **步数惩罚**：快速稳定完成比慢慢磨蹭好，防止"磨洋工"策略
- **警惕 process reward 的风险**：VLAC 的 progress 信号（相邻两步的 progress 差）本身可能被 hack -- "推倒杯子也算 progress"

## 核心洞察

> **"Reward 链路越短，越容易被钻空子；多目标混着算等于告诉模型'重点不重要'"**
> -- 向阳，RLHF 到 VLA RL 工程教训

Process reward 是必要的训练稳定性支架，但本身也是 reward hacking 的温床。作者提出的时序切换猜想（早期 process → 中期混合 → 晚期纯 outcome + 约束）旨在在稳定性和防作弊之间取得平衡。

## 相关页面

- [[Agentic RL]]
- [[Sim-to-Real Gap]]
- [[VLA 视觉-语言-动作模型]]
- [[具身智能/来源/2026-07-14 RLHF到VLA-RL-工程教训与启示]]
