---
type: concept
area: embodied
tags:
  - LLM grounding
  - 语义落地
  - 任务落地
  - 世界落地
  - 机器人规划
sources:
  - raw/论文/SayCan.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/BYVbdJNSuo3uX5xBVxIcS5AXn0E
---

# LLM Grounding（大语言模型落地）

## 定义

**LLM Grounding**（大语言模型落地）是指将大型语言模型的语义知识**锚定**（anchor）到物理世界或具体情境中的过程，使 LLM 的输出不仅语义上合理，而且在物理上可行、上下文上适当。

> 核心问题：LLM 从未与环境交互并观察其响应的结果，因此未锚定在现实世界中。

## 为什么需要 Grounding

| LLM 的局限 | 后果 | 示例 |
|-----------|------|------|
| **无物理经验** | 建议物理上不可能的动作 | "用吸尘器清理"（场景中没有吸尘器） |
| **无环境感知** | 不知道当前有什么/在哪里 | 要求捡起不在场景中的苹果 |
| **无能力边界** | 不知道机器人能做什么 | 建议机器人完成超出其技能库的任务 |
| **无后果意识** | 不观察动作的实际结果 | 重复执行已完成的动作 |

## SayCan 的双层 Grounding 机制

### Task Grounding（任务落地）

| 要素 | 说明 |
|------|------|
| **提供方** | LLM（PaLM 540B） |
| **输出** | $p(\ell_\pi\|i)$：技能对完成指令的有用性概率 |
| **作用** | 将高级指令分解为有用的技能序列 |
| **实现** | Scoring-based LLM 查询（非生成式） |

### World Grounding（世界落地）

| 要素 | 说明 |
|------|------|
| **提供方** | 预训练技能的 [[Affordance]] 函数 |
| **输出** | $p(c_\pi\|s,\ell_\pi)$：技能在当前状态下的成功概率 |
| **作用** | 约束技能选择在当前物理上可行 |
| **实现** | RL 价值函数（稀疏奖励训练） |

### 组合公式

$$p(c_i|i,s,\ell_\pi) \propto \underbrace{p(c_\pi|s,\ell_\pi)}_{\text{World Grounding}} \cdot \underbrace{p(\ell_\pi|i)}_{\text{Task Grounding}}$$

**直觉**：选择**既有用**（LLM 认为对指令有帮助）**又可能**（affordance 认为在当前状态下能成功）的技能。

## Grounding 的实现技术

### 1. LLM Scoring（评分而非生成）

| 方法 | 操作 | 优势 |
|------|------|------|
| **Scoring** | 计算 $p(w_k\|w_{<k})$ 对固定候选的似然 | 可约束输出空间，可解释 |
| **Generation** | 采样或解码最大似然完成 | 自由但不可控 |

SayCan 使用 scoring：对候选技能描述集 $\ell_\Pi$ 中的每个 $\ell_\pi$ 计算 $p(\ell_\pi\|i, \text{history})$。

### 2. Prompt Engineering（提示工程）

| 设计选择 | 效果 |
|---------|------|
| **17 个示例** | 从 0 示例的 10% 提升到 88% 规划率（含 done） |
| **显式编号**（1. 2. 3.） | 提高解析准确性 |
| **分行**（`\n`） | 提高步骤分离度 |
| **对话式**（"你会..." → "我会..."） | 更自然且性能更好 |

### 3. Affordance 函数作为接口

Affordance 函数充当 LLM 与物理世界之间的**概率接口**：
- LLM 不需要理解底层控制
- 价值函数不需要理解高级语义
- 两者通过概率乘积结合

## 与其他 Grounding 方法的对比

| 方法 | Grounding 来源 | 闭环 | 可解释性 |
|------|---------------|------|---------|
| **SayCan** | 价值函数（affordance） | 开环 | 高（自然语言步骤） |
| **Inner Monologue** | 环境反馈（内心独白） | 闭环 | 高（内心独白） |
| **Code as Policies** | 代码结构 | 开环 | 中（代码） |
| **Generative (Huang et al.)** | 无额外机制 | 开环 | 低（无显式概率） |
| **BC NL** | 端到端训练 | 闭环 | 低（黑盒） |

## Grounding 的评估

SayCan 通过两个指标评估 grounding 效果：

| 指标 | 测量 | 结果 |
|------|------|------|
| **规划成功率** | LLM 选择的技能序列是否正确 | 84%（vs No VF 67%） |
| **执行成功率** | 机器人是否实际成功执行 | 74%（vs FLAN 61%） |

**消融实验证明**：
- 移除价值函数（No VF）：67% → 证明 world-grounding 的必要性
- 使用生成式替代评分式（Generative）：74% → 证明 scoring + affordance 的必要性
- 端到端策略（BC NL）：0% → 证明 LLM grounding 的必要性

## 局限性与未来方向

| 局限 | 未来方向 |
|------|---------|
| **开环规划** | 闭环反馈（Inner Monologue 已解决） |
| **LLM 偏见继承** | 通过 grounding 数据改进 LLM |
| **技能库限制** | 自动技能学习与扩展 |
| **否定/模糊引用** | 链式思维推理（已部分解决） |
| **价值函数校准** | 自适应校准方法 |

## 关键洞察

1. **Grounding ≠ 训练**：SayCan 无需微调 LLM，通过外部接口实现落地
2. **概率接口**：affordance 函数提供了一种通用的概率接口，可替换为其他落地源
3. **LLM 改进可直接转化**：更好的 LLM → 更好的机器人性能（无需重新训练机器人）
4. **自然语言作为编程媒介**：自然语言提供抽象层，使机器人能根据自身感知和 affordance 决定执行策略

## 相关概念

- [[Affordance]] — World-grounding 的核心机制
- [[具身智能/概念/SayCan]] — 整体框架
- [[具身智能/概念/Code as Policies]] — 同期相关方法
- [[具身智能/概念/分层架构 vs 端到端]] — 架构设计哲学

---

*相关页面：[[Affordance]] | [[论文笔记]] | [[翻译]] | [[具身智能/概念/SayCan]]*