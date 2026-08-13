---
type: entity
area: simulation
tags:
  - robot-manufacturer
  - quadruped
  - humanoid
  - china
sources:
  - raw/isaaclab/overview/environments.html
  - raw/isaaclab/setup/quickstart.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/FIS9dbkpPokk9oxN5FXcM2oXnRX
---

# Unitree (宇树科技)

> Unitree（杭州宇树科技有限公司）是中国的四足/人形机器人制造商，其多款机器人被集成到 Isaac Lab 中作为内置资产。

## 基本信息

| 属性 | 值 |
|------|-----|
| **公司** | 杭州宇树科技有限公司 |
| **国家** | 中国 |
| **官网** | https://www.unitree.com/ |
| **成立时间** | 2016 年 |
| **创始人** | 王兴兴 |

## Isaac Lab 中的 Unitree 机器人

| 机器人 | 类型 | Isaac Lab 环境 |
|--------|------|---------------|
| **Unitree A1** | 四足 | Isaac-Ant-v0（类似） |
| **Unitree Go1** | 四足 | Isaac-Go1-v0 |
| **Unitree Go2** | 四足 | Isaac-Go2-v0 |
| **Unitree H1** | 人形 | Isaac-H1-v0 |
| **Unitree G1** | 人形 | Isaac-G1-v0 |

## 机器人规格

### Unitree Go2（四足）

| 属性 | 值 |
|------|-----|
| **自由度** | 12 DOF |
| **重量** | ~15 kg |
| **最大速度** | ~3.5 m/s |
| **传感器** | 深度相机、激光雷达 |

### Unitree G1（人形）

| 属性 | 值 |
|------|-----|
| **自由度** | 23-37 DOF（视配置） |
| **高度** | ~127 cm |
| **重量** | ~35 kg |
| **手部** | 灵巧手（可选） |

## 在 Isaac Lab 中的应用

Unitree 机器人在 Isaac Lab 中用于：
- **运动控制** — 四足步态、人形平衡
- **操作任务** — 人形抓取、放置
- **导航** — 室内外导航
- **Sim-to-Real** — 仿真训练后部署到真实机器人

## 相关实体

- [[仿真/实体/Isaac Lab]] — 集成 Unitree 机器人的框架
- [[仿真/实体/Boston Dynamics]] — 另一家四足机器人制造商
- [[仿真/实体/Franka]] — 机械臂制造商

## 相关概念

- [[仿真/概念/Sim-to-Real 迁移]] — Unitree 机器人的主要应用
- [[仿真/概念/域随机化]] — 训练鲁棒策略
