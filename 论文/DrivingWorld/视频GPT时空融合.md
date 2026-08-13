---
type: concept
area: embodied
tags:
  - video-gpt
  - spatial-temporal-fusion
  - next-token-prediction
  - next-state-prediction
sources:
  - 2412.19505
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/KpsxdaALeo43jJxFEPNcsTCknzg
---

# 视频 GPT 时空融合 (Video GPT Spatial-Temporal Fusion)

> 将空间建模和时间建模统一到 GPT 框架中的视频生成方法

## 概念定义

视频 GPT 时空融合是一种将空间 Token（帧内）和时间 Token（帧间）统一到 GPT 框架中的视频生成方法，通过下一 Token 预测和下一状态预测分别捕获空间细节和时间连贯性。

## 核心思想

传统 GPT 针对 1D 文本序列设计，难以处理视频时空数据。时空融合通过以下方式解决：

| 策略 | 作用 | 建模对象 |
|------|------|----------|
| 下一状态预测 | 保持帧间时间连贯性 | 帧间关系 |
| 下一 Token 预测 | 捕获帧内空间细节 | 帧内细节 |

## 技术实现

1. **空间 Token**: 将每帧图像离散化为 Token
2. **时间 Token**: 将帧间关系建模为 Token 序列
3. **统一 GPT**: 使用统一 GPT 骨干处理时空 Token

## 与其他概念的关系

- [[论文/DrivingWorld/长期一致性掩码策略]]: 长期一致性的掩码方法
- [[论文/Doe-1/多模态Token自动驾驶]]: 另一种 Token 化方法

## 典型应用场景

- 长视频生成
- 时空数据建模
- 可控视频合成

## 相关论文

- [[论文/DrivingWorld/论文笔记]] — DrivingWorld
- [[论文/Doe-1/论文笔记]] — Doe-1
