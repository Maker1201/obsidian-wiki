---
type: concept
area: simulation
tags:
  - sim-to-real
  - domain-randomization
  - policy-deployment
  - real-robot
sources:
  - raw/isaaclab/policy_deployment/index.html
  - raw/isaaclab/experimental-features/newton-physics-integration/sim-to-real.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/LPI7dTf8jofcPcxlV00c995NnPd
---

# Sim-to-Real 迁移

> Sim-to-Real 迁移是 Isaac Lab 的核心目标之一：将在仿真中训练的策略成功部署到真实机器人上。

## 核心挑战

**仿真-真实差距 (Sim-to-Real Gap)** 来源：

| 差距来源 | 说明 |
|---------|------|
| **物理建模误差** | 摩擦、质量、阻尼等参数不准确 |
| **执行器动态** | 真实电机有延迟、饱和、非线性 |
| **传感器噪声** | 真实传感器有噪声、漂移、延迟 |
| **环境变化** | 光照、地形、外部扰动 |
| **接触动力学** | 碰撞、摩擦的精确建模困难 |

## Isaac Lab 的解决方案

### 1. 域随机化 (Domain Randomization)

在训练中随机化仿真参数，使策略对参数变化具有鲁棒性。详见 [[仿真/概念/域随机化]]。

### 2. 系统辨识 (System Identification)

通过实验测量真实机器人的物理参数，在仿真中匹配：
- 质量、惯性
- 摩擦系数
- 电机常数

### 3. 执行器建模

使用 [[仿真/概念/执行器模型]] 模拟真实电机的动态特性（延迟、力矩限制等）。

### 4. 传感器噪声模型

在仿真中添加高斯噪声、延迟等，模拟真实传感器特性。

## 部署流程

```
仿真训练 → 策略验证 → 真实部署
    │           │           │
    ▼           ▼           ▼
 域随机化    真机测试     ROS 集成
 性能评估     安全监控     实时控制
```

### 部署工具

Isaac Lab 提供以下部署工具：

| 工具 | 用途 |
|------|------|
| **IO 描述符** | 定义策略输入输出接口 |
| **ROS 部署** | 通过 ROS 2 连接真实机器人 |
| **HOVER 策略** | 预训练的人形机器人平衡策略 |
| **rl_sar** | 真实机器人部署参考项目 |

## 部署示例：HOVER 策略

HOVER（Humanoid Versatile Expressive RL）是 Isaac Lab 提供的预训练人形机器人策略：

```bash
# 在仿真中测试
python scripts/reinforcement_learning/rsl_rl/play.py \
    --task=Isaac-Hover-v0

# 部署到真实机器人
# 参考 rl_sar 项目
```

## 部署示例：齿轮插入

```bash
# 训练
python scripts/reinforcement_learning/rsl_rl/train.py \
    --task=Isaac-Stack-Cube-Franka-v0

# ROS 部署
# 参考 policy_deployment/02_gear_assembly
```

## 最佳实践

| 策略 | 说明 |
|------|------|
| 渐进部署 | 先仿真 → 真机低速 → 全速 |
| 安全监控 | 实时监测关节力矩、速度 |
| 紧急停止 | 配置硬件和软件急停 |
| 域随机化 | 训练时充分随机化关键参数 |
| 真机微调 | 在真实机器人上少量微调 |

## 相关概念

- [[仿真/概念/域随机化]] — Sim-to-Real 的核心技术
- [[仿真/概念/执行器模型]] — 模拟真实电机特性
- [[仿真/概念/向量化环境]] — 支持大规模并行训练
- [[仿真/实体/Isaac Lab]] — 提供部署工具和示例

## 教程参考

- [[仿真/教程/03 - 环境与RL训练]] — 训练可部署的策略
