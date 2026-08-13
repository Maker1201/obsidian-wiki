---
type: concept
area: embodied
tags:
  - affordance
  - 价值函数
  - 强化学习
  - 机器人能力
  - 世界落地
sources:
  - raw/论文/SayCan.md
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/T2P0deEpSowHdwxhTvLc0wJznPe
---

# Affordance（功能可供性）

## 定义

**Affordance**（功能可供性，也译"示能性"）在 SayCan 框架中定义为：**特定技能在当前状态下能够成功执行的概率**。形式化为 $p(c_\pi|s,\ell_\pi)$，表示在状态 $s$ 下执行描述为 $\ell_\pi$ 的技能 $\pi$ 的成功概率。

> 直觉含义："如果我要求机器人做 $\ell_\pi$，它会做吗？"

## 理论起源

| 来源 | 概念 |
|------|------|
| **Gibson (1977)** | 生态心理学：环境为特定行动提供的可能性 |
| **RL 价值函数** | 稀疏奖励（0/1）下训练的 Q 函数即为 affordance |
| **SayCan 创新** | 将价值函数重新解释为 affordance 函数，作为 LLM 与物理世界的桥梁 |

## 在 SayCan 中的角色

```
用户指令 → LLM (Say) → p(ℓ_π|i)  → 任务落地（什么有用）
                                    ↓
                              概率乘积 → 选择技能 → 执行
                                    ↑
当前状态 → 价值函数 (Can) → p(c_π|s,ℓ_π) → 世界落地（什么可能）
```

**Affordance 的两个核心作用**：
1. **约束 LLM 输出**：使 LLM 只能选择当前物理上可行的技能
2. **感知场景**：使 LLM 间接"看到"当前环境（有什么物体、在哪里）

## 各技能族的 Affordance 实现

| 技能族 | 计算方法 | 公式 | 参数 |
|--------|---------|------|------|
| **Pick** | 归一化 Q 值 | $\text{clamp}\left(\frac{v - v_{\min}}{v_{\max} - v_{\min}}, 0, 1\right)$ | $v_{\max}=0.5, v_{\min}=0.2$ |
| **Go to** | 基于距离 | $\text{clamp}\left(\frac{d_{\max} - d}{d_{\max} - d_{\min}}, 0, 1\right)$ | $d_{\max}=100\text{m}, d_{\min}=0\text{m}$ |
| **Place** | 固定值 | $1.0$ | 语言约束保证仅在 pick 后 |
| **Terminate** | 固定值 | $0.1$ | 确保无可行技能时终止 |

## 训练方法

SayCan 使用**时序差分强化学习**（TD-RL）训练 affordance 函数：

| 要素 | 实现 |
|------|------|
| **算法** | MT-Opt（多任务 RL） |
| **奖励** | 稀疏：成功 1.0，失败 0.0 |
| **成功判定** | 3 位人类评分者，2/3 同意 |
| **语言条件** | Universal Sentence Encoder 嵌入 |
| **仿真-真实转移** | RetinaGAN |
| **训练规模** | 16 TPUv3 + 3000 CPU workers，~100 小时 |

## 关键洞察

1. **价值函数 = Affordance**：在无折扣稀疏奖励情况下，RL 价值函数 $Q(s,a)$ 等价于 affordance 函数 $p(c|s,a)$
2. **抽象层作用**：价值函数作为"控制能力"到"语义理解"的翻译器——RL 策略提供执行能力，其价值函数提供 affordance
3. **混合使用**：BC 策略提供更高执行成功率，RL 的价值函数提供 affordance——两者互补
4. **校准必要性**：原始 Q 值需要归一化/校准才能直接作为概率使用

## 与其他概念的关系

- [[LLM Grounding]] — Affordance 是世界落地（world-grounding）的核心机制
- [[具身智能/概念/Sim-to-Real Gap]] — Affordance 函数从仿真训练迁移到真实世界
- [[具身智能/概念/分层架构 vs 端到端]] — SayCan 的 affordance 层是高层规划与低水平控制之间的接口

## 局限性

| 局限 | 说明 |
|------|------|
| **校准参数经验性** | $v_{\max}=0.5, v_{\min}=0.2$ 需要手动调整 |
| **开环反馈** | 仅基于当前状态，无法应对技能执行失败 |
| **技能覆盖** | 只能评估预训练技能库中的技能 |
| **感知依赖** | 依赖视觉检测的准确性（物体识别失败 → affordance 错误） |

## 代码/伪代码表示

```python
def compute_affordance(skill_description, state, value_functions):
    """
    计算技能的 affordance 值
    """
    vf = value_functions[skill_description]
    raw_value = vf(state)
    
    # 归一化到 [0, 1]
    v_min, v_max = get_calibration_params(skill_description)
    affordance = clamp((raw_value - v_min) / (v_max - v_min), 0, 1)
    
    return affordance
```

---

*相关页面：[[LLM Grounding]] | [[论文笔记]] | [[翻译]] | [[具身智能/概念/SayCan]]*