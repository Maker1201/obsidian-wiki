---
type: concept
area: embodied
tags:
  - Web Knowledge Transfer
  - 知识迁移
  - 预训练
  - VLA
  - RT-2
  - 具身智能
  - 泛化
sources:
  - https://arxiv.org/abs/2307.15818
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/YD4LdIdgJosF9vx1FuzcHVtMnOd
---

# Web Knowledge Transfer（Web 知识迁移）

> Web Knowledge Transfer（Web 知识迁移）是 RT-2 的核心机制，指将视觉-语言模型（VLM）在 Web 规模数据上预训练获得的语义、视觉和推理能力迁移到机器人控制任务中。

## 定义

Web Knowledge Transfer 是指：
- **来源**：VLM 在数十亿图文对（如 WebLI 数据集）上预训练获得的知识
- **目标**：将这些知识应用于机器人控制任务
- **方式**：通过联合微调（Co-Fine-Tuning）保留预训练知识，同时学习控制

## 可迁移的知识类型

| 知识类型 | 来源 | 在机器人控制中的表现 |
|----------|------|----------------------|
| **物体识别** | Web 图像标注 | 识别新物体（如玩具、图标） |
| **语义关系** | Web 文本 | 理解物体间关系（如"相同颜色"） |
| **符号理解** | Web 图文对 | 理解数字、图标、文字含义 |
| **推理能力** | Web VQA | 视觉推理、数学计算、逻辑推理 |
| **多语言理解** | 多语言 Web 数据 | 理解非英语指令 |
| **人类识别** | Web 人脸/人物图像 | 识别戴眼镜的人等 |

## 不可迁移的能力

| 能力 | 原因 |
|------|------|
| **新物理运动** | Web 数据无物理交互信息 |
| **精细操作技能** | 需要物理演示而非视觉理解 |
| **动力学预测** | 推动、抓取等物理交互需实际经验 |

## 迁移机制

### 联合微调（Co-Fine-Tuning）

```
训练数据 = Web 数据（50%）+ 机器人数据（50%）
         ↓
模型同时接触：
  - 抽象视觉概念（来自 Web）
  - 低级机器人动作（来自演示）
         ↓
结果：保留预训练知识 + 学会控制
```

### 符号调优（Symbol Tuning）

- 覆盖 VLM 词表中 256 个最不常用 Token 作为动作 Token
- 使模型学会将特定 Token 与动作关联
- 不破坏原有语言知识的前提下扩展输出空间

## 涌现能力（Emergent Capabilities）

RT-2 通过 Web Knowledge Transfer 获得的涌现能力：

### 1. 符号理解（Symbol Understanding）
- **示例**："move apple to 3"、"push coke can on top of heart"
- **来源**：Web 数据中的数字、图标、符号知识
- **表现**：成功率比 RT-1 高 3 倍以上

### 2. 推理（Reasoning）
- **视觉推理**："move the apple to cup with same color"
- **数学推理**："move X near the sum of two plus one"
- **多语言理解**："mueve la manzana al vaso verde"（西班牙语）

### 3. 人类识别（Human Recognition）
- **示例**："move the coke can to the person with glasses"
- **来源**：Web 数据中的人脸/人物图像

## 定量评估结果

| 能力类别 | RT-2 成功率 | 基线（RT-1）成功率 | 提升倍数 |
|----------|-------------|---------------------|----------|
| 符号理解 | ~70% | ~20% | ~3.5x |
| 推理（平均） | ~55% | ~12% | ~4.5x |
| 人类识别 | ~70% | ~15% | ~4.7x |

## 影响迁移效果的因素

| 因素 | 影响 |
|------|------|
| **模型规模** | 55B 模型泛化显著优于 5B |
| **训练方式** | 共同微调 > 纯微调 > 从头训练 |
| **预训练数据** | PaLM-E 在数学推理上优于 PaLI-X（数据混合不同） |
| **机器人数据比例** | 需平衡（50-66% 为最佳） |

## 与相关概念的关系

| 概念 | 与 Web Knowledge Transfer 的关系 |
|------|----------------------------------|
| **迁移学习** | 是迁移学习的一种特殊形式，从 Web 到机器人 |
| **预训练-微调范式** | 扩展了传统范式，同时保留预训练和微调知识 |
| **Sim-to-Real** | 类似但不同：Sim-to-Real 是仿真→真实，Web Transfer 是 Web→机器人 |

## 未来方向

1. **新运动学习**：通过人类视频学习新物理技能
2. **多模态迁移**：整合深度、触觉、音频等多模态 Web 数据
3. **持续学习**：在部署后继续从 Web 和机器人数据学习
4. **量化/蒸馏**：使大模型能在边缘设备运行

## 相关概念

- [[Vision-Language-Action]] — VLA 模型类别
- [[来源]] — RT-2 论文来源信息
- [[论文/RT-2/论文笔记]] — 完整论文精读笔记
