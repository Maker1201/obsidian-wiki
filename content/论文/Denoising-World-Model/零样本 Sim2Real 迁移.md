---
type: concept
area: embodied
tags:
  - sim2real
  - transfer-learning
  - humanoid
  - locomotion
  - domain-randomization
sources:
  - raw/论文/World Models/2024-08-26_Denoising-World-Model-Learning-Humanoid.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/OyNAd4Rwjoei0BxuyxWctTpinYf
---

# 零样本 Sim2Real 迁移

## 定义

**零样本 Sim2Real 迁移（Zero-shot Sim2Real Transfer）** 指的是在仿真（simulation）中训练的策略无需任何真实世界微调（fine-tuning）或额外适应（adaptation），即可直接部署到真实机器人并正常工作的能力。"零样本"强调从仿真到真实的迁移过程中不使用任何真实世界的训练数据或试错。

## 在人形机器人运动控制中的挑战

| 挑战 | 说明 |
|---|---|
| 接触动力学复杂性 | 人形机器人与地面的接触涉及复杂的摩擦、碰撞、滑动等非线性动力学 |
| 地形多样性 | 雪地、斜坡、楼梯、不平整地面的动力学差异巨大 |
| 传感器噪声 | 真实世界的传感器噪声与仿真存在显著差异 |
| 执行器延迟 | 真实执行器的响应延迟与仿真模型不一致 |

## DWL 实现零样本迁移的关键

- **去噪世界模型**：通过概率化建模更好地捕捉动态不确定性，增强对仿真-真实差异的鲁棒性
- **端到端训练**：避免模块间误差累积导致的迁移退化
- **统一网络架构**：单一网络编码多种地形特征，避免过拟合特定场景

## 与相关方法的对比

| 方法 | 是否需要真实数据 | 地形泛化 | 典型应用 |
|---|---|---|---|
| Domain Randomization | 否 | 中等 | 机械臂抓取 |
| System Identification | 是 | 差 | 特定地形适配 |
| Meta-Learning | 少量 | 中等 | 多任务适应 |
| **DWL** | **否** | **强** | **人形多地形运动** |

## 相关概念

- [[Denoising World Model Learning]]
- [[具身智能/概念/世界模型]]
- [[强化学习/概念/世界模型]]
