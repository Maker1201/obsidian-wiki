---
type: concept
area: embodied
tags:
  - world-action-model
  - tactile-sensing
  - contact-rich
  - manipulation
  - multi-modal
  - architecture
sources:
  - arxiv:2607.23783
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/XIQJdsJh2oy8aHxQuawckuWdnJe
---

# Tactile-Native World Action Model (触觉原生世界动作模型)

## 概念定义

**Tactile-Native World Action Model (触觉原生世界动作模型)** 是一种将触觉（Tactile Sensing）作为一等公民（First-class Citizen）集成到世界动作模型（World-Action Model, WAM）中的建模范式。与传统仅依赖视觉的 WAM 不同，触觉原生 WAM 同时建模视觉-触觉-动作的联合分布，实现接触密集型任务的精确预测与控制。

## 核心特征

| 特征 | 说明 | 与传统 WAM 的区别 |
|---|---|---|
| **触觉原生** | 触觉不是后融合模块，而是与视觉平等的输入模态 | 传统 WAM 仅视觉，触觉作为辅助 |
| **联合预测** | 同时预测未来视觉、未来接触状态、未来动作 | 传统 WAM 仅预测视觉和动作 |
| **统一力表示** | 使用基于力的统一表示（如 NeoForce）兼容多种传感器 | 传统方法依赖传感器特定表示 |
| **事件驱动** | 通过接触事件实现时间抽象和任务分段 | 传统方法使用固定时间步长 |
| **非对称架构** | 不同模态使用不同容量的专家网络 | 传统方法使用统一网络 |

## 与传统 WAM 的架构对比

### 传统视觉 WAM (如 RT-2, SuSIE)

```
视觉帧 → [视觉编码器] → [Transformer] → 动作预测
                                      → 视觉预测
```

### 触觉原生 WAM ($N_0$-TWAM)

```
视觉帧 → [视觉编码器] → [视觉 Token]  ─┐
                                       ├→ [非对称 MoT] → 动作预测
触觉信号 → [NeoForce 转换] → [触觉 Token] ─┤      → 触觉预测
                                       │      → 视觉预测
语言指令 → [语言编码器] → [语言 Token]  ─┘
```

## 关键技术组件

### 1. 统一触觉表示 (Unified Tactile Representation)

**问题**: 不同触觉传感器输出格式异构

| 传感器 | 原始输出 | 维度 |
|---|---|---|
| GelSight | 高分辨率变形图像 | $H \times W \times 3$ |
| DIGIT | IMU 振动 + 视觉 | 多通道 |
| BioTac | 电极阻抗 | 19 维 |

**解决方案**: NeoForce 将所有传感器映射到统一的 6D 力-力矩空间

$$\mathbf{f}_{\text{NeoForce}} = [\tau_x, \tau_y, \tau_z, F_x, F_y, F_z] \in \mathbb{R}^6$$

**优势**:
- 跨传感器兼容
- 物理可解释
- 低维度，易于与视觉 Token 对齐

### 2. 非对称 Mixture-of-Transformers (非对称 MoT)

**核心洞察**: 不同预测任务需要不同网络容量

| 任务 | 复杂度 | 所需专家宽度 |
|---|---|---|
| 视频预测 | 高（像素级细节） | 全宽 ($d_{full}$) |
| 动作预测 | 中（低维连续值) | 窄 ($d_{narrow}$) |
| 触觉预测 | 低（稀疏事件） | 窄 ($d_{narrow}$) |

**路由策略**:
- 视觉 Token → 全宽视频专家
- 触觉 Token → 窄触觉专家
- 动作 Token → 窄动作专家
- 跨专家通信通过共享注意力实现

### 3. 触觉接触事件分段 (Contact Event Segmentation)

**动机**: 长时间任务中接触事件是自然的时间抽象单元

**事件类型**:

| 事件 | 定义 | 触发条件 |
|---|---|---|
| 接触开始 (Contact Onset) | 从无接触到接触 | $\|f\| > \tau_{on}$ |
| 接触结束 (Contact Offset) | 从接触到无接触 | $\|f\| < \tau_{off}$ |
| 滑移事件 (Slip) | 切向力突变 | $\|\Delta f_{tangential}\| > \tau_{slip}$ |

**执行循环**:
```
1. 预测下一接触事件 (类型 + 时间)
2. 生成动作序列
3. 执行并监测触觉信号
4. 事件触发 → 更新上下文 → 回到步骤 1
```

## 数学形式化

### 联合预测目标

$$P(a_{t+1:t+H}, c_{t+1:t+K}, o^{vis}_{t+1:t+K} \mid o^{vis}_{1:t}, o^{tac}_{1:t}, \ell)$$

其中:
- $a_{t+1:t+H}$: 未来动作序列
- $c_{t+1:t+K}$: 未来接触状态
- $o^{vis}_{1:t}$: 历史视觉观测
- $o^{tac}_{1:t}$: 历史触觉观测
- $\ell$: 语言指令

### 训练损失

$$\mathcal{L} = \lambda_{act}\mathcal{L}_{action} + \lambda_{tac}\mathcal{L}_{tactile} + \lambda_{vis}\mathcal{L}_{video}$$

## 应用场景

| 场景 | 为什么需要触觉原生 WAM |
|---|---|
| **精密插销** | 需要感知接触力以精确对齐 |
| **柔性物体操作** | 需要力控制防止滑脱或损坏 |
| **多步装配** | 需要事件驱动管理长时间序列 |
| **表面探索** | 需要触觉识别表面特性 |
| **人机协作** | 需要力感知保证安全 |

## 设计权衡

| 优势 | 挑战 |
|---|---|
| 接触密集型任务性能显著提升 | 需要传感器标定 |
| 统一表示跨硬件兼容 | 事件阈值需手动调整 |
| 非对称架构计算高效 | 新形态适配成本 |
| 事件分段支持长时间任务 | 全宽视频专家推理延迟 |
| 数据缩放带来持续收益 | 触觉数据收集成本高 |

## 与相关概念的关系

| 概念 | 关系 |
|---|---|
| [[World Action Model]] | 触觉原生 WAM 是 WAM 的模态扩展 |
| [[NeoForce]] | 触觉原生 WAM 的核心触觉表示 |
| [[非对称 Mixture-of-Transformers]] | 触觉原生 WAM 的架构选择 |
| [[触觉接触事件分段]] | 触觉原生 WAM 的时间抽象机制 |
| [[接触密集型操作]] | 触觉原生 WAM 的主要应用场景 |

## 开放问题

1. **自适应事件检测**: 如何自动学习事件阈值而非手动调整？
2. **在线标定**: 能否在部署过程中实时校准 NeoForce 转换？
3. **缩放定律**: 触觉-视觉-语言三模态的统一缩放规律是什么？
4. **实时性**: 如何降低全宽视频专家的推理延迟？
5. **泛化**: 如何在未见过的接触动力学下保持性能？

## 参考论文

- $N_0$-TWAM (NeoteAI, 2026) — 本概念的首个实例化
- RT-2 (Google DeepMind, 2023) — 视觉-语言-动作模型先驱
- SuSIE (Stanford, 2024) — 基于图像子目标的 WAM
- MoE 原始论文 (Shazeer et al., 2017) — 混合专家架构
