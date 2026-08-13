---
type: concept
area: embodied
tags:
  - skill-library
  - code-as-action
  - vector-database
  - skill-retrieval
  - compositional-behavior
  - LLM
sources:
  - Voyager.md
  - https://arxiv.org/abs/2305.16291
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/CWEDdB9lUoBxECxCq8Acvh2unJd
---

# Skill Library（技能库）

## 定义

**技能库（Skill Library）** 是 Voyager 中用于**存储、检索和复用复杂行为**的核心组件。它是一个向量数据库，将每个已掌握的技能表示为可执行代码函数，按描述的嵌入索引，支持基于语义相似度的检索。

技能库的本质是一个**可复用的行为库**：每个技能是一个 JavaScript 函数，新技能可以通过调用旧技能来构建更复杂的行为。

## 核心设计

### 数据结构

```
技能库 = {
  嵌入向量₁: 程序₁,  // 如 craftWoodenPlanks(bot)
  嵌入向量₂: 程序₂,  // 如 mineTenCobbledDeepslateBelowY0(bot)
  嵌入向量₃: 程序₃,  // 如 smeltFiveRawIron(bot)
  ...
}
```

| 字段 | 类型 | 生成方式 | 说明 |
|------|------|---------|------|
| **键（Key）** | 嵌入向量 | text-embedding-ada-002 | 程序描述的语义嵌入 |
| **值（Value）** | JavaScript 函数 | GPT-4 生成 | 可执行的 Mineflayer 代码 |
| **描述** | 自然语言 | GPT-3.5 生成 | 函数功能的简短描述 |

### 添加技能流程

```
任务成功完成
    │
    ▼
GPT-4 生成技能程序
    │
    ▼
GPT-3.5 生成函数描述（≤6 句话）
    │
    ▼
text-embedding-ada-002 生成描述嵌入
    │
    ▼
存入向量数据库
```

### 技能检索流程

```
新任务 + 环境反馈
    │
    ▼
GPT-3.5 生成一般解决建议
    │
    ▼
组合为查询上下文
    │
    ▼
嵌入查询 → 向量相似度检索
    │
    ▼
返回 top-5 相关技能
    │
    ▼
注入 GPT-4 代码生成提示
```

## 技能组合机制

技能库的核心优势在于**技能组合（Skill Composition）**：新技能可以调用旧技能，实现能力的复合增长。

### 组合示例

```
craftWoodenPlanks(bot)
    └── mineWoodLog(bot)  ← 复用旧技能

smeltFiveRawIron(bot)
    ├── craftFurnace(bot)  ← 复用旧技能
    └── placeItem(bot, "furnace", pos)  ← 复用旧技能

catchFiveFishSafely(bot)
    ├── craftFishingRod(bot)  ← 复用旧技能
    └── exploreUntil(...)  ← 使用控制原语
```

### 组合的数学本质

技能组合是一种**层次化程序合成**：
- 基础层：控制原语 APIs（mineBlock, craftItem, placeItem...）
- 中间层：简单技能（craftWoodenPlanks, killMob...）
- 高层：复杂技能（craftDiamondPickaxe, buildNetherPortal...）

每一层建立在下层之上，形成**技能层级结构**。

## 检索准确率

**Table A.4**：技能检索准确率（309 个样本）

| Top-1 Acc | Top-2 Acc | Top-3 Acc | Top-4 Acc | Top-5 Acc |
|---|---|---|---|---|
| 80.2 ± 3.0 | 89.3 ± 1.8 | 93.2 ± 0.7 | 95.2 ± 1.8 | 96.5 ± 0.3 |

Top-5 准确率 96.5% 表明检索过程高度可靠。

## 技能库 vs 其他知识存储方式

| 存储方式 | 代表工作 | 优点 | 缺点 |
|---------|---------|------|------|
| **神经网络权重** | 传统 RL/IL | 端到端优化 | 灾难性遗忘、不可解释 |
| **记忆（Memory）** | Reflexion, Generative Agents | 灵活 | 非直接可执行 |
| **技能库（代码）** | **Voyager** | 可解释、可组合、无遗忘 | 依赖代码生成质量 |
| **预训练表示** | VPT, MineDojo | 大规模知识 | 需要微调 |

## 消融研究

移除技能库的影响：
- 后期阶段出现**平台期**：无法构建更复杂的技能
- 每个任务**从头开始**：无法复用已有技能
- 零样本泛化能力**显著下降**

## 技能库的可迁移性

实验证明技能库具有**即插即用（plug-and-play）**特性：
- AutoGPT + Voyager 技能库 → 从 0/3 成功变为部分成功
- 技能库不依赖特定 agent 架构
- 可作为独立模块增强其他方法

## 典型技能示例

### 技能 1：craftWoodenPlanks

```javascript
async function craftWoodenPlanks(bot) {
  const logNames = ["oak_log", "birch_log", "spruce_log", ...];
  const plankNames = ["oak_planks", "birch_planks", "spruce_planks", ...];
  const logInInventory = logNames.find(logName => 
    bot.inventory.count(mcData.itemsByName[logName].id) > 0);
  if (!logInInventory) {
    bot.chat("No wooden log in inventory. Mining a wooden log...");
    await mineWoodLog(bot);  // ← 复用旧技能
  }
  const logIndex = logNames.indexOf(logInInventory);
  const plankName = plankNames[logIndex];
  await craftItem(bot, plankName, 1);
}
```

### 技能 2：smeltFiveRawIronV2

```javascript
async function smeltFiveRawIron(bot) {
  const furnaceItem = bot.inventory.findInventoryItem(
    mcData.itemsByName.furnace.id);
  if (!furnaceItem) {
    await craftFurnace(bot);  // ← 复用旧技能
  }
  const furnacePosition = await findSuitablePosition(bot);
  await placeItem(bot, "furnace", furnacePosition);
  await smeltItem(bot, "raw_iron", "coal", 5);
}
```

## 在 Voyager 架构中的位置

```
┌─────────────────────────────────────────────┐
│              Voyager Agent                   │
│                                              │
│  ┌────────────┐      ┌──────────────┐       │
│  │ Automatic  │─────▶│  Iterative   │       │
│  │ Curriculum │      │  Prompting   │       │
│  └────────────┘      └──────┬───────┘       │
│                             │                │
│                             ▼                │
│                      ┌──────────────┐        │
│                      │ Skill Library│◀───────┤ 检索
│                      │  (Vector DB) │        │
│                      └──────┬───────┘        │
│                             │                │
│                             ▼                │
│                      ┌──────────────┐        │
│                      │   Self-      │        │
│                      │ Verification │        │
│                      └──────────────┘        │
└─────────────────────────────────────────────┘
```

## 相关概念

- [[Lifelong Learning]] — 终身学习：技能库服务的上层目标
- [[具身智能/概念/Code as Policies]] — 代码即策略：技能库的理论基础
- [[具身智能/概念/行为树教程]] — 另一种行为表示方式

## 未来方向

1. **技能库规模扩展**：当技能数量达到数千时，检索效率和质量如何保证？
2. **技能抽象**：自动提取更通用的技能模板
3. **跨域迁移**：Minecraft 技能库能否迁移到机器人任务？
4. **技能验证**：自动验证技能的正确性和安全性
