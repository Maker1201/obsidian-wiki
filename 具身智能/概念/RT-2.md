---
type: concept
area: embodied
tags:
  - 概念
  - 机器人学
  - VLA
  - Google
  - Transformer
  - 动作离散化
sources:
  - https://gemini.google.com/app/9415ccd0c73527d9
created: 2026-07-10
updated: 2026-07-10
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/GpUddr0v1oN6VrxGSYfcg0EPnle
---

# RT-2（Robotics Transformer 2）

Google 于 2023 年推出的里程碑式 VLA 模型，首次将 VLM 直接训练成能输出机器人动作的端到端模型。

## 核心创新

### 1. Action Tokenization（动作字词化）

传统 VLM 预测文本 Token（如 "apple"），RT-2 将机械臂控制参数**离散化**：

- 动作向量：`[X, Y, Z, Roll, Pitch, Yaw, 夹爪, 终止]`（8 维）
- 每维均匀切分为 256 个 Bin，映射到词表中的 Token
- 动作从此变成模型能预测的"黑话"序列

### 2. Co-fine-tuning（联合微调）

训练数据 = 互联网图文数据 + 机器人实操数据

模型同时做：
- 网络图片的视觉问答
- 机器人的动作预测

保留原有常识推理 + 学会控制机械臂

### 涌现能力（Emergent Capabilities）

1. **符号理解**：说"放到爱因斯坦照片上"，模型能认出未见过的人
2. **基础推理**：说"拿最健康的零食"，能理解苹果 > 薯片

## 学术意义

首次证明大模型可以通过简单改造直接控制机器人，开创了 VLA 这一研究方向。

## 相关概念

- [[VLA 视觉-语言-动作模型]] — RT-2 所属的模型类别
- [[Code as Policies]] — 另一种技术路线
- [[世界模型]] — 互补方向
