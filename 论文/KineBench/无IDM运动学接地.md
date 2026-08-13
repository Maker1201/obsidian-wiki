---
type: concept
area: embodied
tags:
  - benchmark
  - kinematic-grounding
  - 6D-pose
  - visual-foundation-model
  - action-extraction
sources:
  - https://arxiv.org/abs/2607.19876
created: 2026-07-29
updated: 2026-07-29
title: 无IDM运动学接地
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/MufQdKD9jopapCxOMdwci9Denbf
---

# 无 IDM 运动学接地（IDM-Free Kinematic Grounding）

## 定义

无 IDM 运动学接地是一种具身世界模型评估方法，不依赖学习的逆动力学模型（IDM）进行动作提取，而是采用级联视觉基础模型直接从生成视频的单帧中提取 6D 末端执行器位姿，用于物理模拟器的闭环验证。

## 动机

| 问题 | 说明 |
|------|------|
| IDM 脆弱性 | 学习的 IDM 对训练分布外的数据不可靠 |
| 归因模糊性 | 无法区分世界模型不准确还是 IDM 提取误差 |
| OOD 泛化 | 生成视频常包含新颖物体和场景 |

## 技术实现

- **级联 VFM**：多个视觉基础模型串联
- **6D 位姿提取**：3D 位置 + 3D 姿态
- **单帧独立**：每帧独立提取，不依赖时序
- **物理执行**：提取的位姿输入模拟器闭环验证

## 与 IDM 方法的对比

| 方法 | 动作提取方式 | 归因模糊性 | OOD 鲁棒性 |
|------|-------------|-----------|-----------|
| IDM 方法 | 学习的逆动力学模型 | 高 | 弱 |
| **无 IDM 接地** | **视觉基础模型直接提取** | **低** | **强** |

## 关键优势

- **消除归因模糊性**：世界模型误差与提取器误差解耦
- **OOD 鲁棒性**：视觉基础模型泛化能力强
- **物理一致性**：直接执行验证物理合理性

## 应用场景

- 具身世界模型评估
- 生成视频的物理合理性验证
- 机器人操作基准测试

## 相关链接

- [[论文/KineBench/论文笔记]] — 论文精读笔记
- [[论文/KineBench/具身世界模型评估指标]] — 配套的新评估指标
