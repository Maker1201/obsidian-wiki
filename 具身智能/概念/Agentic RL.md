---
type: concept
area: embodied
tags:
  - 概念
  - 强化学习
  - Agentic RL
  - LLM
  - VLA
  - 多步决策
  - 端到端
sources:
  - 2026-07-14 RLHF到VLA-RL-工程教训与启示
created: 2026-07-14
updated: 2026-07-14
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/LOUhddvT5ofnFzxidGmcaV1cnNb
---

# Agentic RL（智能体强化学习）

**Agentic RL** 指对具备工具调用能力（function calling / tool use）的 LLM 进行端到端强化学习优化，模型在 trajectory 中间显式调用外部工具，最终以 trajectory 终态结果作为统一 reward 信号。

与标准 RLHF 的关键区别：Agentic RL 的 trajectory 包含工具调用步骤，reward 信号来自整个多步交互的最终结果，而非单步 token 级别的偏好。

## 核心特征

| 特征 | 标准 RLHF | Agentic RL |
|------|----------|------------|
| 优化粒度 | Token 级别 preference | Trajectory 终态 reward |
| 模型结构 | 单一 LLM | LLM + 外部工具调用 |
| Credit assignment | 隐式（per-token KL penalty） | 跨工具调用步的显式分配 |
| Reward 来源 | 人类偏好 / reward model | 任务终态（检索结果、代码执行等） |

## 作者的三阶段演进

来自电商智能导购系统的工程实践：

1. **阶段一：两模型独立 SFT + PPO**
   - Query 改写模型 + 商品筛选模型各自独立训练
   - 问题：query 改写看不到最终商品列表，3 条 query 全部 collapse 到"条件扩展"策略（reward hacking）

2. **阶段二：下游指导上游 RL**
   - 用筛选后商品列表反向指导 query RL
   - 问题：趋同解决，但两模型仍割裂

3. **阶段三：Agentic RL 联合优化**
   - 两模型合并为一个，中间显式调用检索工具
   - 用最终商品的 preference 做统一 reward
   - 踩坑：reward 震荡、梯度爆炸、reward 停滞、critic loss 早早归零、KL 飙升、新形态 reward hacking

## Agentic RL 的核心挑战

1. **训推不一致**：vLLM 推理引擎与 Torch 训练引擎的 logits 差异，引入 importance ratio bias。解：TIS（Truncated Importance Sampling）。
2. **长序列 PPO 崩溃**：trajectory >2K-4K token 时 cumulative log-ratio 放大，advantage 方差非平稳。解：自适应 KL controller + advantage normalization。
3. **Reward Hacking 的工业级形态**：reward 链路越短越容易被钻空子，多目标混算容易 dilute 信号。解：reward 后移到 trajectory 终态 + 多目标分开算再加权。
4. **多步 Credit Assignment**：上游对下游无 awareness，下游对上游分布敏感。解：合并模型端到端 RL。

## 与 VLA-RL 的关联

VLA（Vision-Language-Action）的端到端 RL 本质上是 Agentic RL 的物理世界版本：
- LLM Agentic RL：模型调用检索/计算工具 → 终态商品列表 reward
- VLA-RL：模型输出动作控制机器人 → 终态任务完成 reward

但 VLA-RL 的挑战更严峻：采样成本高、action space 连续、trajectory 长达数千 timestep、reward 信噪比低（vision-based）。

## 相关页面

- [[具身智能/概念/Reward Hacking]]
- [[具身智能/概念/Sim-to-Real Gap]]
- [[具身智能/概念/VLA 视觉-语言-动作模型]]
- [[具身智能/来源/2026-07-14 RLHF到VLA-RL-工程教训与启示]]
