---
type: source
area: embodied
tags:
  - 来源
  - 具身智能
  - 四足机器人
  - IsaacLab
  - robot_lab
  - 强化学习
  - 轮腿机器人
  - Unitree B2W
sources:
  - https://mp.weixin.qq.com/s/cMfzAPNkbp1PXrpsPuIEtQ
created: 2026-07-14
updated: 2026-07-14
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/TnGbdx3IRoFHoIxeaWDcgfQCnjd
---

# robot_lab：IsaacLab 时代的四足强化学习框架

## 基本信息

| 属性 | 内容 |
|------|------|
| 标题 | 具身智能 \| robot_lab之robot_lab篇——issac lab时代适合四足的强化学习框架 |
| 来源 | 微信公众号「敢敢AUTOHUB」 |
| 作者 | 敢敢不敢写bug |
| 发布日期 | 2025-12-17 |
| 原始链接 | https://mp.weixin.qq.com/s/cMfzAPNkbp1PXrpsPuIEtQ |

## 核心要点

robot_lab 是一个基于 **IsaacLab** 的机器人强化学习扩展库，以独立扩展包形式运行，不依赖 Isaac Lab 核心代码库。重点分析了 MDP 组件（尤其是 `rewards.py`）以及完整的 Unitree B2W 轮腿机器人训练流程。

## 框架架构

### 项目结构

```
robot_lab/
├── assets/            # 机器人 URDF 资产配置（Unitree 系列、FFTAI 系列）
├── tasks/
│   └── locomotion/velocity/
│       ├── mdp/       # 核心 MDP 组件
│       │   ├── rewards.py       # 奖励函数定义（20+ 种）
│       │   ├── commands.py      # 命令生成器
│       │   ├── observations.py  # 观察空间定义
│       │   ├── events.py        # 域随机化事件
│       │   └── curriculums.py   # 课程学习
│       └── config/    # 机器人特定配置
│           ├── quadruped/       # 四足机器人
│           ├── wheeled/         # 轮式机器人
│           └── humanoid/        # 人形机器人
├── third_party/       # AMP（Adversarial Motion Priors）工具
├── scripts/           # 训练/播放/工具脚本
│   ├── rsl_rl/        # RSL RL PPO 训练脚本
│   ├── base/          # 基础 RL 训练
│   └── tools/         # URDF 转换、批量训练等
└── data/Robots/       # 机器人模型文件
    ├── Unitree/       # A1, B2, Go2, B2W, Go2W
    └── FFTAI/
```

### 核心设计模式：配置继承

框架采用 Python `@configclass` 装饰器的**多层继承**设计：

```
LocomotionVelocityRoughEnvCfg (velocity_env_cfg.py)   ← 基类：定义 MDP 通用框架
  └── UnitreeB2WRoughEnvCfg (rough_env_cfg.py)        ← 子类：B2W 特定调整
       └── UnitreeB2WFlatEnvCfg (flat_env_cfg.py)     ← 孙类：平坦地形简化版
```

每个层级只需覆写差异部分，大幅减少配置冗余。

## MDP 组件详解

### 1. RewardsCfg -- 奖励函数系统（`rewards.py`）

奖励项按功能分为五类，基类全部初始化为 `weight=0.0`，子类按需覆写权重：

| 类别 | 奖励项 | 功能 | B2W Rough 权重 |
|------|--------|------|:---:|
| **根部惩罚** | `lin_vel_z_l2` | 惩罚 Z 轴垂直速度 | -2.0 |
| | `ang_vel_xy_l2` | 惩罚 XY 平面角速度 | -0.05 |
| | `flat_orientation_l2` | 投影重力 XY 分量，保持水平姿态 | 0（关闭） |
| | `base_height_l2` | 高度跟踪（支持地形自适应调整 target_height） | -10.0 |
| **关节惩罚** | `joint_torques_l2` | 扭矩惩罚，提升能效 | -1e-5 |
| | `joint_acc_l2` | 加速度平滑惩罚 | -1e-7 |
| | `joint_pos_limits` | 关节限位软约束 | -5.0 |
| | `joint_power` | 功率惩罚（velocity x torque） | -1e-5 |
| | `joint_mirror` | 左右关节对称性 | -0.05 |
| **动作惩罚** | `action_rate_l2` | 动作平滑性 | -0.01 |
| **速度跟踪** | `track_lin_vel_xy_exp` | 线速度跟踪（指数核） | 3.0 |
| | `track_ang_vel_z_exp` | 角速度跟踪 | 1.5 |
| **足部/接触** | `feet_slide` | 足部滑动惩罚 | -0.1 |
| | `feet_stumble` | 足部碰撞垂直障碍 | -0.1 |
| | `undesired_contacts` | 非足部身体接触惩罚 | -1.0 |
| | `upward` | 保持向上姿态 | 3.0 |

#### 关键技术点

**速度跟踪的指数核设计**：
```
reward = exp(-error / std²) * clamp(projected_gravity_z, 0, 0.7) / 0.7
```
- `exp(-error/std²)` 将误差映射为 [0, 1]，误差越小奖励越高
- `std` 参数控制对误差的敏感度
- 重力投影调制因子确保只有在直立姿态时才有正向奖励

**基座高度控制的自适应地形**：
`base_height_l2` 通过 RayCaster 传感器射线击中信息自动调整目标高度：`adjusted_target_height = target_height + mean(ray_hits_z)`，使机器人在粗糙地形上也能正确维持期望高度。

**关节位置惩罚的动态策略**（`joint_pos_penalty`）：
- 有速度指令或机器人正在运动时：正常惩罚关节偏离默认位置
- 无指令且静止时：惩罚力度放大 5 倍（`stand_still_scale=5.0`），强制保持站立姿态

### 2. GaitReward -- 步态强制奖励类

参见独立概念页：[[具身智能/概念/步态奖励 GaitReward]]

核心设计：将四足的两对同步脚（如 FL+RR、FR+RL）通过**同步奖励**（`_sync_reward_func`：惩罚同一对脚接触/腾空时间差）和**异步奖励**（`_async_reward_func`：惩罚不同对脚同时接触/腾空）的**乘积组合**，强制机器人学习小跑等特定步态。

### 3. ObservationsCfg -- 观察空间

分为 **Policy组**（含噪声/数据损坏）和 **Critic组**（不含噪声）：

| 观察项 | 函数 | 说明 | 噪声 |
|--------|------|------|------|
| `base_lin_vel` | `mdp.base_lin_vel` | 基座线速度 | U(-0.1, 0.1) |
| `base_ang_vel` | `mdp.base_ang_vel` | 基座角速度 | U(-0.2, 0.2) |
| `projected_gravity` | `mdp.projected_gravity` | 投影重力向量 | U(-0.05, 0.05) |
| `velocity_commands` | `mdp.generated_commands` | 速度指令 | 无 |
| `joint_pos` | `mdp.joint_pos_rel` | 关节位置（相对默认值） | U(-0.01, 0.01) |
| `joint_vel` | `mdp.joint_vel_rel` | 关节速度 | U(-1.5, 1.5) |
| `actions` | `mdp.last_action` | 上一步动作 | 无 |
| `height_scan` | `mdp.height_scan` | 高度扫描（地形感知） | U(-0.1, 0.1) |

B2W 定制：使用 `joint_pos_rel_without_wheel` 替换 `joint_pos_rel`，将轮子关节位置置零，避免轮子旋转角度干扰姿态观察。

### 4. EventsCfg -- 域随机化

参见独立概念页：[[具身智能/概念/域随机化]]

三种触发模式的随机化事件：

| 模式 | 事件 | 用途 |
|------|------|------|
| **startup** | `randomize_rigid_body_material` | 随机化摩擦系数 |
| | `randomize_rigid_body_mass` | 随机化质量（±3.0 kg add） |
| | `randomize_rigid_body_inertia` | 随机化惯性张量（0.5-1.5 scale） |
| | `randomize_com_positions` | 随机化质心位置（±0.1 m add） |
| **reset** | `randomize_apply_external_force_torque` | 外部力/扭矩扰动（±30N / ±10Nm） |
| | `randomize_reset_joints` | 关节初始位置/速度随机化 |
| | `randomize_actuator_gains` | 执行器刚度/阻尼随机化（log-uniform, 0.5-2.0 scale） |
| | `randomize_reset_base` | 初始基座姿态/速度随机化 |
| **interval** | `randomize_push_robot` | 间隔 10-15s 随机推动机器人 |

### 5. CurriculumCfg -- 课程学习

两层课程学习：

1. **地形课程**（`terrain_levels_vel`）：随着训练推进，自动增加地形粗糙度
2. **指令课程**（`command_levels_vel`）：当线速度跟踪奖励超过理论最大值 80% 时，自动扩大速度指令范围（步长 ±0.1，上限 max_curriculum=1.5）

## Unitree B2W 训练流程

### 两阶段训练

| 阶段 | 环境 | 配置 | 迭代 | 目标 |
|------|------|------|:---:|------|
| 初始 | 平坦地形 | `UnitreeB2WFlatEnvCfg` | 5,000 | 学习基础控制策略 |
| 进阶 | 粗糙地形 | `UnitreeB2WRoughEnvCfg` | 20,000 | 获得鲁棒运动策略 |

### 混合动作空间

B2W 是轮腿混合机器人，动作空间分为两类：

```
腿部关节（前 12 个）: joint_pos  → 位置控制 (scale=0.125/0.25)
轮子关节（后 4 个）:  joint_vel  → 速度控制 (scale=5.0)
```

### PPO 超参数

| 参数 | 值 | 参数 | 值 |
|------|:---:|------|:---:|
| 网络结构 | [512, 256, 128] | 激活函数 | ELU |
| 学习率 | 1e-3 | 调度器 | adaptive |
| 折扣因子 γ | 0.99 | GAE λ | 0.95 |
| 剪切参数 | 0.2 | 熵系数 | 0.01 |
| 学习轮数 | 5 | Mini-batch | 4 |
| 期望 KL | 0.01 | 梯度裁剪 | 1.0 |
| 每环境步数 | 24 | Episode 长度 | 20s |
| 并行环境数 | 4096 | 仿真 dt | 0.005s |
| Decimation | 4 | 控制频率 | 50Hz |

## 技术亮点总结

1. **模块化配置继承**：通过 `@configclass` + 多级继承，消除配置冗余，机器人切换只需覆写差异部分
2. **精心设计的奖励函数**：指数核速度跟踪 + 重力投影调制 + 动态惩罚策略（运动/静止区分）
3. **GaitReward 类**：通过同步/异步奖励的乘法组合，精确强制四足步态
4. **全面的域随机化**：startup + reset + interval 三层随机化，覆盖质量、惯性、摩擦、质心、执行器、外部扰动
5. **自适应课程学习**：地形难度 + 速度指令范围双重课程
6. **B2W 的混合动作空间**：腿部位置控制 + 轮子速度控制，为轮腿机器人提供范式

## 参考链接

- https://blog.csdn.net/weixin_52162723/article/details/146324140
- https://blog.csdn.net/weixin_52162723/article/details/146350272
- https://blog.csdn.net/weixin_52162723/article/details/146360110
- https://blog.csdn.net/weixin_52162723/article/details/146363030
