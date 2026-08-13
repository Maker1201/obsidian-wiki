---
type: concept
area: embodied
tags:
  - behavior-tree
  - LLM
  - task-planning
  - zero-shot
  - ROS2
  - BTGenBot
sources:
  - BTGenBot-2_2602.01870.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/BcMMd8a5Oo1fhnxeYzrckISXnsh
---

# Behavior Tree Generation（行为树生成）

## 定义

Behavior Tree Generation（行为树生成）是指将自然语言任务描述和机器人动作原语列表自动转化为可执行的行为树（Behavior Tree, BT）的过程。这是 LLM 在机器人任务规划领域的重要应用方向。

## 问题形式化

BTGenBot-2 将 BT 生成形式化为**监督学习任务**：

给定数据集 $\mathcal{D}=\{(\mathcal{I}_{i},\mathcal{A}_{i},\mathcal{T}_{i})\}_{i=1}^{N}$，其中：
- $\mathcal{I}$ = 自然语言指令
- $\mathcal{A}$ = 机器人动作原语集合
- $\mathcal{T}$ = XML 格式行为树

目标：微调 SLM 参数 $\theta$，最大化给定输入下生成正确 BT 的概率：

$$\theta^{*}=\operatorname*{argmax}_{\theta}\sum_{(\mathcal{I},\mathcal{A},\mathcal{T})\in\mathcal{D}}\log P_{\theta}(\mathcal{T}\mid\mathcal{I},\mathcal{A})$$

生成的输出被隐式约束为符合 BehaviorTree.CPP 的有效 XML Schema，且仅包含动作空间 $\mathcal{A}$ 中的叶节点。

## 技术路线对比

| 方法 | 模型 | 参数规模 | 开源 | 生成方式 | 需示例 |
|------|------|----------|------|----------|--------|
| BTGenBot | 轻量 LLM | 7B | 部分 | 零样本 | 否 |
| LLM-as-BT-Planner | GPT-4 | 闭源 | 否 | In-context learning | 是（few-shot） |
| LLM-BrAIn | GPT-4 | 闭源 | 否 | 合成数据 | 否 |
| OBTEA | GPT | 闭源 | 否 | 一阶逻辑→BT 扩展 | 否 |
| BETR-XP-LLM | GPT | 闭源 | 否 | 动态扩展 | 否 |
| **BTGenBot-2** | **Llama-3.2-1B** | **1B** | **完全** | **零样本直接生成** | **否** |

## 关键挑战

1. **语法正确性**：LLM 可能产生格式不良的 XML 输出
2. **动作空间一致性**：生成未在机器人 API 中定义的幻觉动作
3. **语义正确性**：BT 结构/逻辑与自然语言任务描述不匹配
4. **运行时错误**：执行阶段可能出现的未预期错误

## 双 Validator 错误恢复机制

BTGenBot-2 引入两层验证：

| 验证层 | 时机 | 功能 | 失败处理 |
|--------|------|------|----------|
| 推理时 Validator | 生成后、执行前 | 语法校验 + 动作空间闭词汇约束 | 拒绝并重新生成 |
| 运行时 Validator | 执行中 | 追踪 stack trace + blackboard 快照 | 触发子树再生 |

## 与其他 BT 生成论文的关系

- 参见 [[论文/LLM-as-BT-Planner/论文笔记]] — 四种上下文学习方法
- 参见 [[论文/Video-to-BT/翻译]] — 视频演示生成 BT
- 参见 [[Small Language Models]] — SLM 在机器人中的优势

## 应用场景

- 资源受限机器人（消费级 GPU 可运行）
- 离线部署（无需外部 API）
- 快速任务重编程（自然语言→可执行 BT）
- ROS2 Navigation2 系统集成
