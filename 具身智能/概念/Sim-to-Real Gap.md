---
type: concept
area: embodied
tags:
  - 概念
  - 具身智能
  - Sim-to-Real
  - 仿真
  - 迁移学习
  - 分布漂移
  - VLA
sources:
  - 2026-07-14 RLHF到VLA-RL-工程教训与启示
created: 2026-07-14
updated: 2026-07-14
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/WyTcd5HxmozqWaxJDGxcO5F2nrb
---

# Sim-to-Real Gap（仿真到真实差距）

**Sim-to-Real Gap** 指在仿真环境中训练好的机器人策略部署到真实硬件上时，由于仿真和真实世界的物理分布差异导致性能大幅下降甚至完全崩溃的现象。

作者将其定性为 **训推不一致的物理世界版本** -- 这是一个结构性问题，不是 bug。

## LLM 中的对应：训推不一致

| | LLM 训推不一致 | VLA Sim-to-Real Gap |
|---|---|---|
| **现象** | vLLM 推理引擎与 Torch 训练引擎在同一 sequence 上 logits 有可测量差异 | 仿真训练的 policy 到真机崩溃 |
| **根因** | vLLM 为加速做算子融合和计算顺序调整 | 摩擦、传感器噪声、时延在仿真中未建模或建模不准确 |
| **本质** | on-policy 训练变 off-policy 推理，importance ratio 引入 bias | sim 分布和 real 分布之间的分布漂移 |
| **LLM 解法** | TIS（Truncated Importance Sampling）截断训推 bias | **尚无成熟方案** |

## Sim-to-Real Gap 的来源

1. **物理参数差异**：摩擦系数、质量分布、弹性模量等仿真参数与真实世界不一致
2. **传感器噪声**：仿真中通常使用理想传感器，真实相机/力传感器有噪声
3. **时延**：真实系统的通信延迟、计算延迟在仿真中难以精确建模
4. **渲染差异**：仿真渲染图像与真实相机图像存在 domain gap
5. **未建模动力学**：接触力学、柔性体变形等复杂物理现象在仿真中被简化

## 潜在解决方向

### TIS 启发方案（作者提议）

借鉴 LLM 中 TIS 的思路：
1. 同一任务集分别在 sim 和 real 采样
2. 统计 sim/real 之间的 log-ratio 分布
3. 超阈值样本截断以纠偏

核心思路：把 importance ratio 分解为两部分 -- 仿真偏差（异常，需要截断）+ 策略更新带来的正常变化（保留）。

### 其他主流方案

- **Domain Randomization**：仿真中随机化物理参数，迫使策略学习对参数变化鲁棒
- **Domain Adaptation**：用 GAN 或 feature alignment 缩小 sim/real 的视觉差距
- **System Identification**：在真机上做参数辨识，校准仿真模型
- **Real-to-Sim**：从真实数据反推仿真参数

## 与 VLA-RL 的特殊关系

VLA 的 Sim-to-Real Gap 比传统 RL 更复杂：
- VLA 的视觉编码器通常在互联网数据上预训练，对仿真渲染图像和真实相机图像的特征表示存在 gap
- Flow matching 的连续动作空间使策略对微小物理差异更敏感
- VLA 的端到端特性意味着 perception 和 action 的漂移会耦合放大

## 相关页面

- [[Agentic RL]]
- [[Reward Hacking]]
- [[VLA 视觉-语言-动作模型]]
- [[具身智能/来源/2026-07-14 RLHF到VLA-RL-工程教训与启示]]
