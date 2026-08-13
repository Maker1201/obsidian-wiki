---
type: concept
area: embodied
tags:
  - mixture-of-transformers
  - diffusion-transformer
  - flow-matching
  - knowledge-distillation
  - asymmetric-attention
sources:
  - https://arxiv.org/abs/2607.23969
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/HNJtdi0HmobUoLxywJXcxQoxnNe
---

# 非对称混合 Transformer（Asymmetric MoT）

## 定义

非对称混合 Transformer（Asymmetric Mixture-of-Transformers, MoT）是 LeapBot-WA 的核心生成架构，由 Anchor DiT（锚点扩散 Transformer）和 Action DiT（动作扩散 Transformer）组成。通过**非对称掩码注意力机制**，在训练时实现从动力学专家到策略的知识蒸馏，推理时剪枝重型分支实现零开销执行。

## 核心设计动机

| 问题 | 传统方法 | 非对称 MoT 方案 |
|------|----------|-----------------|
| 世界建模与策略执行耦合 | 部署时被迫依赖生成分支 | 推理时剪枝 Anchor DiT |
| 动力学知识传递困难 | 端到端训练难以显式建模动态 | Anchor DiT 作为特权专家指导 Action DiT |
| 推理开销大 | 需要运行完整世界模型 | 仅运行 Action DiT，零额外开销 |

## 架构

### 双分支结构

```
                    ┌─────────────────┐
  语义潜变量 z ────→│   Anchor DiT    │──→ 语义动力学预测（仅训练）
                    │ (特权动力学专家) │
                    └────────┬────────┘
                             │ 非掩码方向
                             │ (Anchor → Action ✗)
                             │ (Action → Anchor ✓)
                    ┌────────▼────────┐
  动作轨迹 a ───────→│   Action DiT    │──→ 控制动作
                    │ (策略执行器)     │
                    └─────────────────┘
                             ↑
                    共享上下文 c（语言指令 + 本体感知）
```

### 对称配置

| 参数 | Anchor DiT | Action DiT |
|------|-----------|-----------|
| **Transformer blocks** | 30 | 30 |
| **隐藏维度** | 1664 | 1664 |
| **注意力头数** | 24 | 24 |
| **角色** | 特权动力学专家 | 策略执行器 |
| **推理时** | 剪枝（不运行） | 保留（运行） |

## 非对称掩码注意力

### 噪声注入

语义和动作序列在共享扩散时间步 $t$ 被独立加噪：

$$z_t = (1-t)z + t\epsilon_z, \quad a_t = (1-t)a + t\epsilon_a, \quad \epsilon_z, \epsilon_a \sim \mathcal{N}(0, I)$$

### 掩码机制

设 $H_s^{(\ell)}$ 和 $H_a^{(\ell)}$ 为第 $\ell$ 层的语义和动作 token，拼接为 $H^{(\ell)} = [H_s^{(\ell)}; H_a^{(\ell)}]$。

联合掩码自注意力：

$$\text{Attn}_{\text{asym}}(H^{(\ell)}) = \text{Softmax}\left(\frac{QK^\top}{\sqrt{d}} + M\right)V$$

**掩码规则**：

| 方向 | 是否允许 | 设计意图 |
|------|----------|----------|
| Anchor DiT → Action token | ✗ 阻止 | 防止动力学分支"偷看"动作 |
| Action DiT → Anchor token | ✓ 允许 | 策略可以读取语义表示 |
| 两者 → 共享上下文 c | ✓ 允许 | 共同以意图和状态为条件 |

### 层级控制结构

| 角色 | DiT | 功能 |
|------|-----|------|
| **Key/Value** | Anchor DiT | "梦想家"：想象目标导向的未来 |
| **Query** | Action DiT | "逆控制器"：读取语义表示，生成运动指令 |

## 训练目标

$$\mathcal{L}_{\text{train}} = \lambda_a \mathcal{L}_{\text{action}} + \lambda_s \mathcal{L}_{\text{semantic}} + \lambda_f \mathcal{L}_{\text{future}}$$

| 损失项 | 公式 | 作用 |
|--------|------|------|
| $\mathcal{L}_{\text{action}}$ | 速度预测损失 | Action DiT 学习动作去噪 |
| $\mathcal{L}_{\text{semantic}}$ | 速度预测损失 | Anchor DiT 学习语义去噪 |
| $\mathcal{L}_{\text{future}}$ | SmoothL1(LN(ẑ_future), LN(z_future)) | 鼓励 Anchor DiT 保持前瞻动态 |

## 推理时零开销执行

### 步骤

| 步骤 | 操作 | 计算成本 |
|------|------|----------|
| 1 | 从当前观测 $o_0$ 计算语义 token 缓存：$H_{s,\text{cache}} = f_{\text{sem}}(o_0, c)$ | 一次性 |
| 2 | Action DiT attend 到静态语义缓存 + 共享上下文 | 标准推理 |
| 3 | **完全省略 Anchor DiT 分支** | 零 |

### 关键特性

- **保留语义引导**：Action DiT 仍获得世界锚点的语义信息
- **消除动力学成本**：无需运行 Anchor DiT 的前向传播
- **零开销**：推理时计算量等同于标准 Action DiT

## 意图条件设计

Anchor DiT 被故意设计为**意图条件**而非**动作条件**：

| 输入 | 是否提供 | 原因 |
|------|----------|------|
| 语言指令 + 本体感知（上下文 c） | ✓ | 提供任务目标 |
| 目标动作轨迹 a | ✗ | 防止语义表示坍缩为控制shortcut |

**效果**：模型被迫学习广义的、意图驱动的物理先验，而非记忆动作序列。

## 与其他组件的关系

```
ISAE 潜变量 z → 非对称 MoT → 动作 a
                     ↑
              共享上下文 c（语言 + 本体感知）
```

| 组件 | 为 MoT 提供 | MoT 输出 |
|------|------------|----------|
| ISAE | 扩散友好的语义潜变量 | — |
| 世界锚点 | 语义 token（经 ISAE） | — |
| 非对称 MoT | — | 控制动作 |

## 实验验证

| 指标 | 结果 |
|------|------|
| **LIBERO** | 预测 WAM 中 SOTA（97.3%） |
| **RoboTwin 2.0 Randomized** | WAM 类别 SOTA（92.34%） |
| **零样本鲁棒性** | 大幅超越 JEPA-VLA 和 VLA-JEPA |
| **推理开销** | 零（Anchor DiT 被剪枝） |

## 关键洞察

1. **非对称性是关键**：阻止 Anchor → Action 的信息流防止动力学分支依赖动作标签
2. **蒸馏优于联合训练**：特权专家指导比端到端联合训练产生更鲁棒的策略
3. **剪枝可行**：语义缓存足以替代动态预测，无需牺牲性能
4. **意图条件防止坍缩**：剥夺动作访问迫使模型学习真正的物理理解

## 参考文献

- LeapBot-WA 论文（arXiv:2607.23969）第 3.4-3.6 节
- Esser et al. 2024. "Scaling Rectified Flow Transformers"
- Yuan et al. 2026b. "Fast-WAM: Do World Action Models Need Test-time Future Imagination?"

## 相关页面

- [[论文/LeapBot-WA/论文笔记]] — 完整精读笔记
- [[论文/LeapBot-WA/翻译]] — 全文翻译
- [[论文/LeapBot-WA/世界锚点]] — 上游世界锚点
- [[论文/LeapBot-WA/ISAE]] — 上游 ISAE
- [[论文/LeapBot-WA/预测语义对齐]] — 整体范式
