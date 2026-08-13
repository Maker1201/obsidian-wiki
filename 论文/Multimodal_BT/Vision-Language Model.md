---
type: concept
area: embodied
tags:
  - VLM
  - vision-language model
  - multimodal
  - visual encoder
  - language model
  - robot planning
sources:
  - raw/论文/Multimodal_BT_2603.06084.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JxNLdKEAQo11tMxwScncDbzenxh
---

# Vision-Language Model (视觉-语言模型)

## 定义

**Vision-Language Model (VLM)** 是一种能够同时处理视觉输入（图像/视频）和文本输入的多模态模型，能够执行需要联合理解视觉内容和自然语言的任务。VLM 通过将视觉编码器（Visual Encoder）与大语言模型（LLM）结合，扩展了纯文本 LLM 的能力。

## 核心架构

| 组件 | 功能 | 典型实现 |
|------|------|---------|
| **视觉编码器** | 将图像转换为特征向量 | ViT (Vision Transformer), MobileNetV2 |
| **投影模块** | 将视觉特征映射到语言模型嵌入空间 | MLP / Q-Former |
| **语言主干** | 处理文本并生成输出 | LLaMA, Gemma, Qwen |

## 与相关概念的关系

| 概念 | 区别 |
|------|------|
| **LLM** | 仅处理文本；VLM 扩展了视觉输入能力 |
| **VLA (Vision-Language-Action)** | VLM + 动作输出；VLA 直接输出机器人动作，VLM 输出文本/结构 |
| **MLLM (Multimodal LLM)** | 更广泛的多模态（音频、视频等）；VLM 特指视觉+语言 |

## 在机器人任务规划中的应用

### 优势（相比纯文本 LLM）

| 优势 | 说明 |
|------|------|
| **场景感知** | 直接观察环境状态，而非依赖文本描述 |
| **视觉 grounding** | 将语言指令中的物体引用链接到视觉感知 |
| **反应式规划** | 根据当前场景状态调整计划 |

### 在 Multimodal_BT 论文中的使用

本论文使用三个紧凑开源 VLM：

| 模型 | 参数量 | 特点 |
|------|--------|------|
| SmolVLM2-500M | 500M | 极小，适合资源受限场景 |
| Qwen2.5-VL-3B | 3B | 阿里巴巴开源，中英双语 |
| Gemma 3 4B Vision | 4B | Google 开源，本论文最佳性能 |

### 微调方法

论文采用 **QLoRA**（Quantized Low-Rank Adaptation）进行参数高效微调：

- 基权重量化至 4-bit NF4 精度
- 仅训练低秩适配器（rank=16, α=16）
- 适配器注入所有线性层（语言主干 + 视觉编码器 + 投影模块）
- 内存消耗减少约 4 倍，性能匹配标准 LoRA

## 关键发现（来自论文）

| 发现 | 说明 |
|------|------|
| **3B 参数阈值** | 低于 3B 无法可靠生成结构化输出（如 XML BT） |
| **微调必不可少** | 未经微调的 VLM 无法产生有效 BT |
| **视觉输入填补研究空白** | 首次实现"紧凑模型 + 视觉输入"的 BT 生成 |

## 相关概念

- [[Multimodal Grounding]] — 多模态接地：将语言引用链接到视觉感知
- [[论文/BTGenBot-2/论文笔记|BTGenBot-2]] — 纯文本小型 LLM 生成 BT（同一团队前期工作）
- [[论文/RT-2/论文笔记|RT-2]] — 视觉-语言-动作模型（Google DeepMind）
