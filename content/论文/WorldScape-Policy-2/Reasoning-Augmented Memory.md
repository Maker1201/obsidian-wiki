---
type: concept
area: embodied
tags:
  - reasoning-memory
  - long-short-term-memory
  - event-memory
  - visual-memory
  - subgoal-planning
  - world-action-model
sources:
  - arxiv:2607.18840
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Nfjbd0Qzxo3x7VxESs8cUm6xnKb
---

# Reasoning-Augmented Memory (推理增强记忆)

## 概念定义

**推理增强记忆 (Reasoning-Augmented Long Short-Term Memory)** 是 WorldScape Policy 2.0 的核心架构创新，通过耦合两种互补的时间上下文形式来解决长时间机器人操作中的记忆挑战：

1. **因果短期视觉记忆 (Causal Short-Term Visual Memory)** — 帧级视觉动态
2. **长短期事件记忆 (Long Short-Term Event Memory)** — 语义级事件进度

## 设计动机

| 现有 WAM 的局限 | 推理增强记忆的解决方案 |
|---|---|
| 有限的时间上下文（仅当前观测或短窗口） | 双记忆架构：视觉记忆保持局部动态，事件记忆跟踪全局进度 |
| 粗粒度片段级语言监督 | 事件级对齐：每个片段对应细粒度子目标语义 |
| 主要为文本条件化 | 多模态接口：文本、目标图像、视频演示均可作为控制信号 |

## 双记忆架构详解

### 1. 因果短期视觉记忆

| 属性 | 说明 |
|---|---|
| **功能** | 保持帧级局部交互动态（接触变化、物体运动） |
| **实现** | 最近 $S_v$ 个观测的 VAE 潜在表示作为 DiT 因果预填充 |
| **更新方式** | 每个动作块执行后在线更新 |
| **注意力机制** | 因果自注意力，未来 token 可关注干净历史但防止信息泄漏 |
| **持久性** | 滑动窗口，仅保留最近 4 个 chunk |

### 2. 长短期事件记忆

| 属性 | 说明 |
|---|---|
| **功能** | 语义级任务进度跟踪与历史检索 |
| **实现** | VLM 分支处理历史 chunk，构建结构化记忆视图 |
| **记忆组件** | 全局历史 (Global-History)、局部活跃 (Local-Active)、事件边界 (Event-Boundary) |
| **检索机制** | 基于注意力的检索 + 门控融合 |
| **持久性** | 保留 8 个历史 chunk（可调整） |

### 三种记忆视图

| 记忆视图 | 表示 | 作用 |
|---|---|---|
| **Global-History** | $m_t^{gh}$ | 融合任务意图与完整轨迹的紧凑摘要 |
| **Local-Active** | $m_t^{la}$ | 最近 $S_e$ 个已完成 chunk 的完整 token 锚点 |
| **Event-Boundary** | $m_t^{eb}$ | 语义变化最大的 $S_b$ 个过渡点，稀疏保留关键状态 |

## 关键机制

### 事件边界检测

通过连续 chunk 的 VLM 输出余弦距离变化检测事件边界：

$$d_j = 1 - \cos(\bar{q}_j, \bar{q}_{j-1})$$

使用 TopK 贪婪选择最高变化点，同时强制最小时间间隔 $\Delta$。

### 门控记忆融合

$$\gamma_t = \sigma(W_g[q_t; \tilde{m}_t] + b_g), \quad \hat{q}_t = q_t + \alpha \gamma_t \odot \tilde{m}_t$$

- $\gamma_t$：token 级记忆重要性门
- $\alpha$：残差缩放因子
- 允许模型选择性利用历史信息

### 语义强制 (Semantic Forcing)

$$\mathcal{L}_{sem} = 1 - \tilde{s}_t^\top \tilde{q}_t$$

- 将 VLM 潜在规划通路与 T5 事件级嵌入对齐
- 训练时提供语义目标，推理时无需显式细粒度指令
- 防止对齐目标漂移（stop-gradient + 固定 T5 目标编码器）

## 与其他记忆方法的对比

| 方法 | 记忆类型 | 粒度 | 推理能力 |
|---|---|---|---|
| **MemoryWAM** | 混合视觉记忆 | 帧级 | 无显式推理 |
| **MemoryVLA** | 感知-认知记忆 | 多尺度 | 有限 |
| **LoHo-Manip** | 显式子任务计划 | 任务级 | 显式规划 |
| **WorldScape 2.0 (本文)** | 推理增强双记忆 | 帧级 + 事件级 | 隐式子目标推理 |

## 实验验证

| 消融组件 | Clean | Randomized | Average |
|---|---|---|---|
| 无记忆基线 | 64.60% | 17.22% | 40.91% |
| + STM | 66.92% | 22.42% | 44.67% |
| + STM + LTM | 68.49% | 24.01% | 46.25% |
| + STM + LTM + LSR (完整) | 69.74% | 26.03% | 47.89% |

> 消融实验在 RoboTwin 2.0 clean-only 训练设置下进行

## 相关概念

- [[论文/WorldScape-Policy-2/论文笔记]] — 完整论文精读，含记忆架构的详细工作机制
- [[论文/WorldScape-Policy-2/翻译]] — 全文中文翻译
- [[论文/WorldScape-Policy-2/来源]] — 论文来源与核心贡献
