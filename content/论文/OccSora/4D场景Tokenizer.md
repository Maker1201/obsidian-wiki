---
type: concept
area: embodied
tags:
  - Tokenizer
  - 4D
  - 占用栅格
  - 时空表示
sources:
  - 2024-05-30_OccSora_4D_Occupancy_Generation.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/NuikduXzEooryfx8yAGcsPWun7e
---

# 4D 场景 Tokenizer (4D Scene Tokenizer)

## 定义

4D 场景 Tokenizer 是 OccSora 提出的核心组件，为 occupancy 数据生成紧凑的离散时空表示（Compact Discrete Spatiotemporal Representation），作为扩散模型的输入。

## 技术原理

| 维度 | 描述 |
|------|------|
| 输入 | 4D occupancy 数据（3D 空间 + 时间维度） |
| 编码 | 压缩为紧凑离散表示 |
| 输出 | 离散时空 token |

## 关键功能

- **时空压缩**：将高维 4D 数据压缩为低维表示
- **离散化**：为扩散模型提供离散输入
- **保真**：保留 3D 结构信息

## 与其他 Tokenizer 的区别

| 方法 | 维度 | 应用 |
|------|------|------|
| VQ-VAE | 2D/3D | 图像/视频 |
| 4D 场景 Tokenizer | 3D+时间 | 4D occupancy |

## 相关概念

- [[论文/OccSora/扩散式4D生成]]
- [[具身智能/概念/世界模型]]
