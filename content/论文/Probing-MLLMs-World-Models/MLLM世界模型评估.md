---
type: concept
area: embodied
tags:
  - MLLM
  - 世界模型
  - 评估
  - 自动驾驶
sources:
  - 2024-05-09_Probing_MLLMs_World_Models_Driving.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/BiOkd421JohYFkxr57wcLhl2nMc
---

# MLLM 世界模型评估 (MLLM World Model Evaluation)

## 定义

MLLM 世界模型评估是系统检验多模态大语言模型（MLLM）作为世界模型能力的实验方法论。核心在于评估模型对动态场景的理解和预测能力，而非仅测试单帧图像的感知。

## 评估维度

| 维度 | 描述 | 典型发现 |
|------|------|----------|
| 单帧理解 | 单张图像的内容解释 | 表现良好 |
| 多帧叙事 | 跨帧的连贯叙事合成 | 面临困难 |
| 自车动力学 | 理解车辆自身运动 | 存在局限 |
| 交互理解 | 多智能体交互建模 | 存在局限 |
| 轨迹规划 | 安全轨迹生成 | 存在局限 |
| 开放集推理 | 未见过的情景处理 | 存在局限 |

## 评估工具

- **Eval-LLM-Dataset**：专门用于评估 MLLM 驾驶能力的数据集
- **DriveSim 仿真器**：用于生成评估场景的仿真环境

## 核心发现

MLLM 在单图像解释上表现良好，但在跨多帧合成连贯叙事方面面临困难。这揭示了当前 MLLM 作为世界模型的关键瓶颈：时序推理能力不足。

## 相关概念

- [[论文/Probing-MLLMs-World-Models/驾驶场景理解局限]]
- [[具身智能/概念/世界模型]]
