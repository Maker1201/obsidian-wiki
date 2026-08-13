---
type: entity
area: rl
tags:
  - robot
  - quadruped
  - industrial
  - outdoor
sources:
  - Learning-Agile-Locomotion-ANYmal
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/WtZodooxPoSYyvxj7SacTCownrd
---

# ANYmal 机器人

## 概述

**ANYmal** 是由瑞士 ANYbotics 公司开发的高性能四足机器人，广泛用于工业巡检和学术研究。

## 型号对比

| 型号 | 重量 | 自由度 | 防护等级 | 应用 |
|------|------|--------|----------|------|
| **ANYmal B** | ~35 kg | 12 | IP67 | 工业巡检 |
| **ANYmal C** | ~50 kg | 12 | IP67 | 重载工业 |
| **ANYmal X** | ~50 kg | 12 | 防爆 | 危险环境 |

## 规格 (ANYmal C)

| 参数 | 值 |
|------|-----|
| **重量** | ~50 kg |
| **站立尺寸** | 1050 × 650 × 400 mm |
| **自由度** | 12 (每条腿 3 关节) |
| **关节扭矩** | ~52 Nm (持续) |
| **最大速度** | ~1.0 m/s |
| **电池** | ~2-4 小时 |
| **防护** | IP67 (防水防尘) |
| **价格** | ~$100,000+ |

## 在 RL 研究中的应用

### 经典论文

| 论文 | 年份 | 贡献 |
|------|------|------|
| **Learning Agile Locomotion** | 2020 | RL 训练敏捷运动 |
| **Learning to Walk in the Real World** | 2020 | Sim-to-Real 迁移 |

### ETH Zurich 机器人系统实验室 (RSL)

ANYmal 是 ETH Zurich RSL 的主要研究平台：
- Jemin Hwangbo 等人开创性工作
- 系统辨识 + 域随机化
- 工业级 Sim-to-Real 验证

## 优势与局限

### ✅ 优势
- 工业级质量
- 户外能力强 (IP67)
- 高扭矩输出
- 长续航

### ❌ 局限
- 价格昂贵
- 重量较大
- 学术研究门槛高

## 相关实体

- [[Unitree A1]]
- [[ANYbotics]]
- [[ETH Zurich RSL]]
