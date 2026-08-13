---
type: concept
area: embodied
tags:
  - multi-modal-token
  - autonomous-driving
  - transformer
  - next-token-generation
sources:
  - 2412.09627
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/DxRTd6plToTcRexdjGHc9fMQnhc
---

# 多模态 Token 自动驾驶 (Multi-modal Token Autonomous Driving)

> 将感知、预测、规划统一为多模态 Token 序列的自动驾驶建模方法

## 概念定义

多模态 Token 自动驾驶是一种将自动驾驶中的感知、预测、规划任务统一建模为多模态 Token 序列的方法，通过单一 Transformer 自回归生成。

## 核心思想

传统自动驾驶系统采用模块化架构，各模块独立优化。多模态 Token 自动驾驶通过以下方式统一：

| Token 类型 | 用途 | 表示方法 |
|------------|------|----------|
| 文本 Token | 感知 | 自由格式文本 |
| 图像 Token | 预测 | VQ-VAE 离散化 |
| 位置 Token | 规划 | 位置感知分词器 |

## 技术实现

1. **Token 化**: 将不同模态信息离散化为统一 Token 序列
2. **自回归生成**: 通过 Transformer 依次生成各模态 Token
3. **闭环推理**: 根据环境反馈调整生成

## 与其他概念的关系

- [[论文/Doe-1/位置感知分词器]]: 位置 Token 的实现
- [[具身智能/概念/世界模型]]: 世界模型的统一表示

## 典型应用场景

- 端到端自动驾驶
- 感知-预测-规划统一建模
- 闭环驾驶系统

## 相关论文

- [[论文/Doe-1/论文笔记]] — Doe-1
- [[论文/DrivingWorld/论文笔记]] — DrivingWorld
