---
type: concept
area: embodied
tags:
  - sparse-MoE
  - mixture-of-experts
  - efficient-inference
  - foundation-model
  - capacity-scaling
sources:
  - arxiv:2607.08639
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/DE40d0m0toyKZhxlOBQcLCJ2nTd
---

# 稀疏 MoE（Sparse Mixture-of-Experts）

## 定义

稀疏混合专家（Sparse Mixture-of-Experts, Sparse MoE）是一种神经网络架构，通过将模型分解为多个"专家"子网络，并仅激活其中一小部分来处理每个输入，从而在扩展模型容量的同时保持推理效率。

## 核心公式

```
MoE(x) = Σ_{i=1}^{N} G(x)_i · E_i(x)
```

其中：
- **N**：专家总数
- **G(x)**：门控网络（Gating Network），输出稀疏权重向量
- **E_i**：第 i 个专家网络（通常是前馈网络 FFN）
- **Top-k 激活**：仅 G(x) 中权重最大的 k 个专家被激活（k << N）

## 工作原理

```
输入 x
  ↓
门控网络 G(x) → 选择 top-k 专家
  ↓
仅激活的 k 个专家处理 x
  ↓
加权求和输出
```

## 稀疏 vs 密集

| 特性 | 密集模型 | 稀疏 MoE |
|------|----------|----------|
| 总参数量 | P | N × P_e（N 倍） |
| 激活参数量 | P | k × P_e（仅 k/N） |
| 推理计算量 | FLOPS | ≈ (k/N) × FLOPS |
| 模型容量 | 有限 | 大（专家多样性） |
| 推理效率 | 标准 | 高（稀疏激活） |

## 在 LingBot-VA 2.0 中的应用

LingBot-VA 2.0 采用稀疏 MoE 骨干以满足**高频推理需求**：

- **问题**：高频控制需要低延迟，但大模型容量需要多参数
- **解决方案**：稀疏 MoE 扩展总容量，同时保持单次推理计算量可控
- **效果**：在机器人控制任务中实现高效推理

## 关键设计选择

### 专家数量与激活数

- 专家总数 N 越大，容量越大
- 激活数 k 越小，效率越高
- 典型配置：k = 2-4，N = 8-64

### 门控策略

| 策略 | 描述 |
|------|------|
| Top-k 门控 | 选择权重最大的 k 个专家 |
| Soft 门控 | 所有专家都参与，但权重不同 |
| Token 选择 | 专家主动选择处理的 token |

### 负载均衡

- 需要确保各专家被均匀使用
- 常用方法：辅助损失、专家容量限制
- 避免"专家坍塌"（所有 token 涌向少数专家）

## 优势与挑战

### 优势
1. **大容量**：总参数量随专家数线性增长
2. **高效率**：单次推理仅激活少量专家
3. **专家特化**：不同专家可学习处理不同类型的输入
4. **可扩展性**：通过增加专家数扩展容量

### 挑战
1. **通信开销**：分布式部署时专家间通信
2. **负载均衡**：需要额外机制确保均匀使用
3. **训练稳定性**：稀疏性可能导致训练不稳定

## 应用场景

- **大型语言模型**：GPT-4、Mixtral 等
- **具身基础模型**：LingBot-VA 2.0
- **多模态模型**：不同专家处理不同模态
- **高频推理场景**：需要低延迟大容量的任务

## 相关概念

- [[因果预训练]]：LingBot-VA 2.0 的另一核心设计
- [[基础模型]]：MoE 架构的典型应用对象
- [[模型容量]]：MoE 扩展的关键指标

## 参考文献

- Native Video-Action Pretraining for Generalizable Robot Control (LingBot-VA 2.0) (arXiv:2607.08639)