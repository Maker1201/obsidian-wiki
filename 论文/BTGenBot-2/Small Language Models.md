---
type: concept
area: embodied
tags:
  - SLM
  - LLM
  - QLoRA
  - fine-tuning
  - parameter-efficient
  - Llama
sources:
  - BTGenBot-2_2602.01870.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JDfodYpmpoWXZIxRBbPcHrdOnod
---

# Small Language Models（小型语言模型）

## 定义

Small Language Models（SLM，小型语言模型）是指参数量通常在 1B-10B 范围内的语言模型，相比 GPT-4/5、Claude Opus 等大模型（数百 B 至数 T 参数），SLM 具有更低的推理延迟、更小的显存占用，适合在边缘设备和资源受限机器人上本地部署。

## SLM vs LLM 在机器人任务规划中的对比

| 维度 | SLM（如 Llama-3.2-1B） | LLM（如 GPT-5, Claude Opus 4.1） |
|------|------------------------|----------------------------------|
| 参数量 | 1B | 数百 B ~ 数 T |
| 推理硬件 | 消费级 GPU（GTX 1080 8GB） | 数据中心级 GPU |
| 推理延迟 | ~11 秒 | 15-42 秒 |
| 离线部署 | 完全本地 | 需外部 API |
| 开源程度 | 完全开源 | 闭源 |
| 微调成本 | 低（QLoRA ~1M 参数） | 极高 |
| 零样本能力 | 需领域微调 | 原生强 |
| 任务特定性能 | 微调后可超越大模型 | 通用但非最优 |

## BTGenBot-2 的 SLM 选择

BTGenBot-2 选用 **Llama-3.2-1B-Instruct** 作为基座模型：
- 指令微调版本（Instruct），8k 上下文长度
- 在 Hugging Face Open LLM Leaderboard 上表现优秀的开源 SLM
- 适合 QLoRA 参数高效微调

## QLoRA 微调技术

BTGenBot-2 采用 **QLoRA**（Quantized LoRA）进行参数高效微调：

| 特性 | 说明 |
|------|------|
| 量化方式 | 4-bit 量化基座模型 |
| 可训练参数 | LoRA 适配器（约 1/1000 原始参数量） |
| 目标模块 | 注意力层 [k_proj, q_proj, v_proj, o_proj] + MLP 层 [gate_proj, down_proj, up_proj] |
| 训练参数规模 | ~1M 参数（1B 模型的 ~0.1%） |
| 显存需求 | 2× RTX Quadro 6000 (48GB) |
| 训练时长 | ~30 小时 |

### 训练配置

| 超参数 | 值 |
|--------|-----|
| 学习率 | 1e-4（固定） |
| Warmup ratio | 0.1 |
| 训练轮次 | 5 epochs |
| Batch size | 16 |
| 训练准确率 | >95% |

## 数据效率

15 tokens per parameter 启发式建议 1B 模型需要约 15M tokens，但 BTGenBot-2 仅用 ~3.5M tokens 即达到优秀性能。这验证了"小而精"数据集的有效性（参考 "Smaller, weaker, yet better" 研究）。

## SLM 在具身智能中的优势

1. **本地部署**：无需网络连接，保护隐私
2. **低延迟**：适合实时控制循环
3. **可微调**：领域特定数据可显著提升性能
4. **可复现**：开源权重 + 开源数据
5. **成本效益**：消费级硬件即可运行

## 相关论文

- [[Behavior Tree Generation]] — SLM 在 BT 生成中的应用
- [[论文/LLM-as-BT-Planner/论文笔记]] — 使用闭源大模型生成 BT
- [[论文/RL-100/论文笔记]] — 真实机器人 RL 中的模型选择
