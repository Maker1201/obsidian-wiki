---
type: concept
area: simulation
tags:
  - hydra
  - config
  - cli
  - hyperparameter
  - experiment
sources:
  - raw/isaaclab/features/hydra.html
  - raw/isaaclab/setup/quickstart.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/QpoidQZx4oHQUYxahIxcIBGMnCd
---

# Hydra 配置系统

> Isaac Lab 支持 [Hydra](https://hydra.cc/docs/intro/) 配置系统，通过命令行参数动态修改任务配置，实现自动化实验和超参数调整。

## 核心原理

Hydra 允许在**不修改代码**的情况下，通过命令行参数覆盖配置类中的任何字段。配置类通过 `@configclass` 装饰器标记，无 `__init__` 方法。

## 基本用法

### 命令行语法

```bash
python scripts/reinforcement_learning/rsl_rl/train.py \
    --task=Isaac-Cartpole-v0 \
    --headless \
    env.actions.joint_effort.scale=10.0 \
    agent.seed=2024
```

### 参数层次结构

参数路径反映配置的层次结构：

```
env.actions.joint_effort.scale=10.0
│   │       │         │     └── 值
│   │       │         └── 属性名
│   │       └── 子配置类
│   └── 顶级配置
└── 前缀（env/agent）
```

## 配置类示例

```python
@configclass
class CartpoleEnvCfg(DirectRLEnvCfg):
    # 仿真
    decimation = 2
    episode_length_s = 5.0
    action_scale = 100.0  # [N]
    action_space = 1
    observation_space = 4
    
    # 仿真设置
    sim: SimulationCfg = SimulationCfg(dt=1 / 120, render_interval=decimation)
    
    # 机器人
    robot_cfg: ArticulationCfg = CARTPOLE_CFG.replace(prim_path="/World/envs/env_.*/Robot")
    
    # 奖励缩放
    rew_scale_alive = 1.0
    rew_scale_terminated = -2.0
    rew_scale_pole_pos = -1.0
```

## 高级用法

### 修改可调用对象

可以替换配置中的函数/类：

```bash
# 将 joint_pos_rel 替换为 joint_pos（绝对位置）
env.observations.policy.joint_pos_rel.func=isaaclab.envs.mdp:joint_pos
```

### 设置为 None

```bash
# 禁用某个配置项
env.rewards.pole_pos=None
```

### 不同 RL 框架的参数前缀

| RL 框架 | 种子参数路径 |
|---------|-------------|
| rl_games | `agent.params.seed` |
| rsl_rl | `agent.seed` |
| skrl | `agent.seed` |
| sb3 | `agent.seed` |

## 向后兼容

Isaac Lab 保留了旧的 CLI 参数形式：

```bash
# 旧形式（仍可用）
python train.py --task=Isaac-Cartpole-v0 --num_envs=2048 --seed=42

# 新形式（Hydra）
python train.py --task=Isaac-Cartpole-v0 env.scene.num_envs=2048 agent.seed=42
```

**优先级**：旧 CLI 参数 > Hydra 参数 > 配置默认值

## 最佳实践

| 策略 | 说明 |
|------|------|
| 使用配置文件 | 将常用配置保存为 YAML 文件 |
| 版本控制 | 将配置与代码一起版本控制 |
| 实验记录 | 记录每次实验的 Hydra 参数 |
| 自动化脚本 | 使用脚本批量运行不同参数组合 |

## 相关概念

- [[仿真/概念/任务设计工作流]] — 配置类是两种工作流的基础
- [[仿真/概念/向量化环境]] — 通过 Hydra 修改 `num_envs`
- [[仿真/概念/域随机化]] — 通过 Hydra 调整随机化范围

## 教程参考

- [[仿真/教程/03 - 环境与RL训练]] — 使用 Hydra 配置 RL 训练
