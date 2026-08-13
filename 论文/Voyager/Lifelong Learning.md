---
type: concept
area: embodied
tags:
  - lifelong-learning
  - continual-learning
  - embodied-agent
  - LLM
  - skill-accumulation
  - catastrophic-forgetting
sources:
  - Voyager.md
  - https://arxiv.org/abs/2305.16291
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Nsv0d2Aiio8G6RxNvwycttTLnIc
---

# Lifelong Learning（终身学习）

## 定义

**终身学习（Lifelong Learning）**，又称**持续学习（Continual Learning）**，指 agent 在长时间跨度上逐步**获取、更新、积累和迁移知识**的能力，而非仅在单一任务或固定数据集上训练。

在 Voyager 的语境下，终身学习特指 agent 在 Minecraft 开放世界中：
1. 持续探索环境并发现新事物
2. 将掌握的技能存储到长期记忆中
3. 在新情境中复用和组合已有技能
4. 无需人类干预地自我驱动学习

## 核心挑战

| 挑战 | 说明 | Voyager 的应对 |
|------|------|---------------|
| **灾难性遗忘（Catastrophic Forgetting）** | 学习新知识时遗忘旧知识 | 技能库显式存储所有已掌握技能 |
| **探索-利用权衡（Exploration-Exploitation）** | 何时探索新事物 vs 利用已知技能 | 自动课程持续提出新任务 |
| **知识迁移（Knowledge Transfer）** | 将旧技能应用于新任务 | 技能组合：新技能调用旧技能 |
| **学习顺序（Learning Order）** | 任务难度应循序渐进 | 自底向上自动课程 |

## 与传统持续学习的区别

| 维度 | 传统持续学习 | Voyager 的终身学习 |
|------|------------|-------------------|
| **知识表示** | 神经网络权重 | 可执行代码（技能库） |
| **学习方式** | 梯度更新 | 上下文学习（in-context learning） |
| **知识存储** | 参数共享/正则化 | 向量数据库显式存储 |
| **任务序列** | 预定义 | 自动课程动态生成 |
| **遗忘问题** | 灾难性遗忘是核心难题 | 显式存储，无遗忘 |

## 关键机制

### 1. 技能积累（Skill Accumulation）

```
基础技能 → 组合技能 → 复杂技能
   │           │           │
mineWood → craftPlanks → craftTable → craftPickaxe → mineStone → ...
```

每个成功解决的任务生成一个可执行函数，存入技能库。新技能可以复用旧技能，实现能力的**复合增长**。

### 2. 技能检索（Skill Retrieval）

- 使用 text-embedding-ada-002 生成任务描述和技能描述的嵌入向量
- 基于向量相似度检索 top-5 相关技能
- Top-5 准确率：96.5%

### 3. 自我驱动探索（Self-Driven Exploration）

- 自动课程基于"发现尽可能多多样事物"的终极目标
- 考虑 agent 当前状态和能力边界
- 避免重复任务，鼓励新颖性

## 在 Voyager 中的实现

Voyager 的终身学习通过三个组件协同实现：

1. **自动课程**：驱动持续探索，提出越来越复杂的任务
2. **技能库**：显式存储所有已掌握技能，支持检索和复用
3. **迭代提示**：通过环境反馈、执行错误、自我验证不断改进代码

## 实验验证

Voyager 在 160 次提示迭代中：
- 发现 **63 个独特物品**（SOTA 的 3.3 倍）
- 解锁**钻石级科技树**（唯一方法）
- 穿越 **8+ 种生物群系**
- 在新世界中**零样本泛化**解决未见任务

## 相关概念

- [[Skill Library]] — 技能库：终身学习的知识存储机制
- [[具身智能/概念/Sim-to-Real 迁移]] — 另一种知识迁移范式
- [[强化学习/概念/课程学习]] — 自动课程的强化学习版本
- [[具身智能/概念/Agentic RL]] — 智能体强化学习

## 学术背景

终身学习在神经网络中的经典挑战 [31, 32]：
- **参数隔离**：为每个任务分配独立参数
- **正则化**：惩罚对重要参数的改变
- **回放**：存储旧任务样本进行复习

Voyager 的创新在于用**显式代码存储**替代了这些近似方法，从根本上避免了灾难性遗忘。
