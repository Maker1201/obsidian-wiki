---
type: concept
area: embodied
tags:
  - 概念
  - 具身智能
  - 强化学习
  - 四足机器人
  - 步态控制
  - 奖励设计
  - GaitReward
sources:
  - https://mp.weixin.qq.com/s/cMfzAPNkbp1PXrpsPuIEtQ
created: 2026-07-14
updated: 2026-07-14
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/HNIIdYn7eoI5gKxFmNOcYQG8nkf
---

# 步态奖励 GaitReward

## 概述

**GaitReward** 是 robot_lab 框架中专门用于强制四足机器人学习特定步态（如小跑 trot、跳跃 bound、踱步 pace）的奖励类。它继承自 `ManagerTermBase`，通过**同步奖励**和**异步奖励**的乘法组合，精确引导机器人的足部接触/腾空时序。

## 问题背景

四足机器人的步态由其足部的**接触时间**（stance phase）和**腾空时间**（swing phase）的相对关系决定。常见步态：

| 步态 | 同步脚对 | 异步关系 |
|------|----------|------|
| **小跑 (Trot)** | FL+RR、FR+RL | 两对交替触地 |
| **跳跃 (Bound)** | FL+FR、RR+RL | 前后对交替触地 |
| **踱步 (Pace)** | FL+RL、FR+RR | 左右对交替触地 |

不加步态约束时，RL 策略往往会收敛到**非自然的、不可预测的足部时序**，导致：
- 运动效率低下
- 外观不自然
- 难以实现 sim-to-real 迁移

## 核心设计

### 足部分组

GaitReward 将四足分为**两对同步脚**（`synced_feet_pair_names`），例如对于小跑步态：

```python
synced_feet_pair_names = (("FL_foot", "RR_foot"), ("FR_foot", "RL_foot"))
```

### 两种子奖励

#### 1. 同步奖励 `_sync_reward_func`

**惩罚同一对脚之间的接触/腾空时间差**，确保它们同时触地和同时离地：

```python
def _sync_reward_func(self, foot_0, foot_1):
    air_time = self.contact_sensor.data.current_air_time
    contact_time = self.contact_sensor.data.current_contact_time
    # 两个脚的腾空时间差
    se_air = clip(square(air_time[foot_0] - air_time[foot_1]), max=max_err²)
    # 两个脚的接触时间差
    se_contact = clip(square(contact_time[foot_0] - contact_time[foot_1]), max=max_err²)
    return exp(-(se_air + se_contact) / std)
```

使用 `clip(..., max=max_err²)` 防止极端误差主导奖励信号，`exp(-error/std)` 将误差映射为 [0, 1]。

#### 2. 异步奖励 `_async_reward_func`

**惩罚不同对脚之间的同时接触或同时腾空**，确保它们错开：

```python
def _async_reward_func(self, foot_0, foot_1):
    air_time = self.contact_sensor.data.current_air_time
    contact_time = self.contact_sensor.data.current_contact_time
    # foot_0 腾空时间 与 foot_1 接触时间 之差 → 应匹配
    se_act_0 = clip(square(air_time[foot_0] - contact_time[foot_1]), max=max_err²)
    # foot_0 接触时间 与 foot_1 腾空时间 之差 → 应匹配
    se_act_1 = clip(square(contact_time[foot_0] - air_time[foot_1]), max=max_err²)
    return exp(-(se_act_0 + se_act_1) / std)
```

核心洞察：一个脚的**腾空时间**应该等于另一个异相脚的**接触时间**，反之亦然。

### 乘法组合

```python
# 同步奖励
sync_reward = sync_reward_0 * sync_reward_1

# 异步奖励（4 个交叉对）
async_reward = async_reward_0 * async_reward_1 * async_reward_2 * async_reward_3

# 总奖励 = 同步 × 异步（仅在运动时激活）
reward = sync_reward * async_reward
```

**为什么用乘法而非加法？**

- **加法**：某个条件不满足只是损失部分奖励，策略仍可能获得正向信号
- **乘法**：任一条件不满足 → 整体奖励趋近于零，强制所有条件同时满足

### 条件激活

只在机器人被命令移动时强制步态：

```python
reward = torch.where(
    logical_or(cmd > command_threshold, body_vel > velocity_threshold),
    sync_reward * async_reward,  # 运动时强制步态
    0.0,                         # 静止时不强制
)
reward *= clamp(-projected_gravity_z, 0, 0.7) / 0.7  # 姿态调制
```

## 关键参数

| 参数 | 含义 | 典型值 |
|------|------|:---:|
| `std` | 指数核标准差，控制误差敏感度 | sqrt(0.5) |
| `max_err` | 误差裁剪上限，防止极端值主导 | 0.2 |
| `velocity_threshold` | 速度阈值（m/s），低于此值不强制步态 | 0.5 |
| `command_threshold` | 指令阈值，低于此值不强制步态 | 0.1 |

## 注意事项

1. **仅支持两对同步脚**：GaitReward 的当前实现仅适用于恰好有两对同步足的四足步态（trot/bound/pace），不适用于全异步步态（如 walk）
2. **依赖 ContactSensor**：需要正确配置 `track_air_time=True`
3. **足部命名必须正确**：`synced_feet_pair_names` 必须在机器人模型中有对应的 body name

## 相关页面

- [[具身智能/来源/2026-07-14 robot_lab-IsaacLab四足RL框架]] — robot_lab 框架总览
- [[具身智能/概念/域随机化]] — 增强策略鲁棒性
- [[robot_lab 中的奖励函数]] — 其他 20+ 种奖励函数的详细设计
