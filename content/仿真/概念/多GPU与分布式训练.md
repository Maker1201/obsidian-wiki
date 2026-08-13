---
type: concept
area: simulation
tags:
  - multi-gpu
  - distributed-training
  - ray
  - pbt
  - multi-node
sources:
  - raw/isaaclab/features/multi_gpu.html
  - raw/isaaclab/features/population_based_training.html
  - raw/isaaclab/features/ray.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/AuOXdVLoGogHRYxdFprcKhi6n1g
---

# 多GPU与分布式训练

> Isaac Lab 支持多 GPU 和多节点分布式训练，以及基于人群的训练 (PBT) 和 Ray 作业调度，用于大规模 RL 实验。

## 多GPU训练

### 原理

将环境和策略分布到多个 GPU 上：
- **环境并行** — 每个 GPU 运行一部分环境副本
- **梯度聚合**— 跨 GPU 聚合梯度更新策略

### 配置

```bash
# 使用 2 GPU 训练
torchrun --nproc_per_node=2 scripts/reinforcement_learning/rsl_rl/train.py \
    --task=Isaac-Ant-v0 \
    --num_envs=8192
```

### 性能扩展

| GPU 数 | 环境数 | 相对速度 |
|--------|--------|---------|
| 1 | 4096 | 1x |
| 2 | 8192 | ~1.8x |
| 4 | 16384 | ~3.5x |
| 8 | 32768 | ~6.5x |

## 多节点训练

### 配置

```bash
# 节点 0 (主节点)
torchrun --nproc_per_node=8 \
    --nnodes=4 \
    --node_rank=0 \
    --master_addr=node0 \
    --master_port=29500 \
    scripts/reinforcement_learning/rsl_rl/train.py \
    --task=Isaac-Ant-v0

# 节点 1-3
torchrun --nproc_per_node=8 \
    --nnodes=4 \
    --node_rank=1 \
    --master_addr=node0 \
    --master_port=29500 \
    scripts/reinforcement_learning/rsl_rl/train.py \
    --task=Isaac-Ant-v0
```

## 基于人群的训练 (PBT)

### 原理

Population Based Training (PBT) 是一种超参数优化方法：
1. 训练多个策略（种群）
2. 定期评估性能
3. 表现差的策略复制表现好的策略的权重和超参数
4. 对复制后的策略进行超参数变异

### 配置

```python
@configclass
class PbtCfg:
    """PBT 配置"""
    population_size = 16
    num_generations = 50
    selection_ratio = 0.25  # 保留前 25%
    mutation_rate = 0.1
    hyperparams_ranges = {
        "lr": (1e-5, 1e-3),
        "clip_epsilon": (0.1, 0.3),
        "entropy_coef": (0.0, 0.05),
    }
```

## Ray 作业调度

### 原理

Ray 提供分布式计算框架，Isaac Lab 集成 Ray 用于：
- 超参数搜索
- 实验管理
- 分布式评估

### 配置

```python
from ray import tune

# 定义搜索空间
search_space = {
    "lr": tune.loguniform(1e-5, 1e-3),
    "clip_epsilon": tune.uniform(0.1, 0.3),
    "entropy_coef": tune.uniform(0.0, 0.05),
}

# 运行超参数搜索
tune.run(
    train_isaaclab,
    config=search_space,
    num_samples=100,
    resources_per_trial={"gpu": 1, "cpu": 4},
)
```

## 选择指南

| 场景 | 推荐方法 |
|------|---------|
| 单机多 GPU | `torchrun --nproc_per_node=N` |
| 多机多 GPU | `torchrun --nnodes=M` |
| 超参数优化 | Ray Tune 或 PBT |
| 大规模实验 | Ray 集群 |
| 快速实验 | 单 GPU |

## 相关概念

- [[仿真/概念/向量化环境]] — 多GPU 扩展向量化环境
- [[仿真/概念/Hydra 配置系统]] — 配置多GPU参数
- [[仿真/概念/强化学习框架比较]] — 不同框架对多GPU的支持

## 教程参考

- [[仿真/教程/03 - 环境与RL训练]] — 配置多GPU训练
