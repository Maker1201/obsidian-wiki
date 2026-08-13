---
type: concept
area: rl
tags:
  - consistency-model
  - distillation
  - one-step-inference
  - high-frequency-control
sources:
  - raw/Performant robotic manipulation with real-world reinforcement learning.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/M8JQdSVcAogslqx2bdkc3Tj6n3d
---

# Consistency Model (一致性模型)

## 定义

Consistency Model (CM) 是一种通过**单步前向传播**直接从噪声映射到动作的生成模型。在 RL-100 中，CM 通过**一致性蒸馏**（Consistency Distillation）从多步扩散教师策略中学习，实现高频（100Hz）控制。

## 动机

### 扩散策略的延迟问题

| 方法 | 采样步数 | 延迟 | 控制频率 |
|------|----------|------|----------|
| RL-100 (DDIM) | K=10 步 | ~100ms | ~10Hz |
| RL-100 (CM) | 1 步 | ~10ms | ~100Hz |

### 高频控制的意义

- 工厂自动化中循环时间直接影响生产力
- 20Hz 操作比 10Hz 快一倍完成相同轨迹
- 对接触密集任务（如倒水、折叠）的稳定性至关重要

## 蒸馏机制

### 蒸馏损失

$$\mathcal{L}_{total} = \mathcal{L}_{RL} + \lambda_{CD} \cdot \mathcal{L}_{CD}$$

### 训练过程

```
扩散教师 π_θ (K 步去噪)
    │
    │  stop-gradient
    ▼
一致性学生 c_w (单步)
```

- **教师**：继续通过 RL 目标改进
- **学生**：学习在单步内复现教师的输出
- **stop-gradient**：确保教师不被蒸馏梯度干扰

### 推理

$$a^{\tau_0} = c_w(a^{\tau_K}, \tau_K | o)$$

单步生成，实现 K× 加速。

## 在 RL-100 中的集成

### 离线 + 在线阶段同时蒸馏

| 阶段 | 蒸馏来源 | 目标 |
|------|----------|------|
| 离线 RL | 离线改进的扩散教师 | 压缩离线增益到单步 |
| 在线 RL | 在线改进的扩散教师 | 压缩在线增益到单步 |

### 部署选项

| 策略 | 适用场景 |
|------|----------|
| DDIM (10步) | 精度优先，延迟不敏感 |
| CM (1步) | 速度优先，高频控制 |

## 实验结果

### 成功率

CM 在 7 个评估任务上达到 100% 成功率（550/550），包括：
- 双臂软毛巾折叠：连续 250/250 次成功

### 效率

| 任务 | DDIM 墙钟时间 | CM 墙钟时间 | 加速 |
|------|---------------|-------------|------|
| Box folding | 45.6s | 41.4s | 1.10× |

### 注意事项

Juicing-removal 任务未评估 CM：
- 存在逆运动学导致的姿态不连续性
- 噪声敏感的一步 CM 可能不安全

## 相关概念

- [[扩散策略]]：CM 蒸馏的教师来源
- [[两级 MDP]]：教师策略的 RL 微调框架
- [[PPO]]：教师策略的优化算法
