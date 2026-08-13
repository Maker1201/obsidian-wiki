---
type: entity
area: rl
tags:
  - robot
  - quadruped
  - hardware
  - research-platform
sources:
  - RMA-Rapid-Motor-Adaptation
  - Learning-to-Walk-in-Minutes
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/BegCdhKAfogcIoxftpbcCEh0nB0
---

# Unitree A1

## 概述

**Unitree A1** 是宇树科技（Unitree Robotics）推出的中型四足机器人，广泛用于学术研究和 RL 实验。

## 规格

| 参数 | 值 |
|------|-----|
| **重量** | ~12 kg |
| **站立尺寸** | 625 × 300 × 400 mm |
| **腿长** | ~400 mm |
| **自由度** | 12 (每条腿 3 关节) |
| **关节扭矩** | ~25 Nm (峰值) |
| **最大速度** | ~3.3 m/s |
| **电池** | 锂电池，~2-3 小时 |
| **通信** | UDP/WiFi |
| **价格** | ~$10,000-15,000 |

## 关节配置

每条腿 3 个关节：
1. **Hip Abduction/Adduction (HAA)**：髋部外展/内收
2. **Hip Flexion/Extension (HFE)**：髋部屈/伸
3. **Knee Flexion/Extension (KFE)**：膝部屈/伸

## 在 RL 研究中的应用

### 经典论文

| 论文 | 年份 | 贡献 |
|------|------|------|
| **RMA** | 2021 | 在线适应未知地形 |
| **Learning to Walk in Minutes** | 2022 | 分钟级训练 |
| **Extreme Parkour** | 2023 | 复杂技能学习 |

### 常用仿真模型
- Isaac Gym URDF/MJCF
- PyBullet 模型
- Gazebo 模型

## 优势与局限

### ✅ 优势
- 价格便宜（相比 ANYmal、Spot）
- 开源控制接口
- 社区支持广泛
- 适合学术研究

### ❌ 局限
- 关节扭矩有限
- 电池续航短
- 户外能力有限

## 相关实体

- [[ANYmal 机器人]]
- [[Unitree Go2]]
- [[宇树科技 Unitree]]
