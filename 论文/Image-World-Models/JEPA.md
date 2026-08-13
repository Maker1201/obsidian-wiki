---
type: concept
area: embodied
tags:
  - JEPA
  - self-supervised-learning
  - world-model
  - representation-learning
  - LeCun
sources:
  - raw/论文/World Models/2024-03-01_IWM.md
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/S3qWdjMJUoefuzxLWhqcaC6KnfH
---

# JEPA (Joint Embedding Predictive Architecture)

## 定义

**JEPA (Joint Embedding Predictive Architecture，联合嵌入预测架构)** 是 Yann LeCun 提出的一类自监督学习架构，其核心思想是在潜空间 (latent space) 中进行预测，而非在输入空间 (像素空间) 中。JEPA 通过编码器提取表征，通过预测器预测变换后的表征，从而实现从数据中学习有用的世界模型。

## 核心思想

| 对比维度 | 生成式方法 (Generative) | JEPA (预测式) |
|----------|----------------------|--------------|
| **预测空间** | 输入空间 (像素) | 潜空间 (表征) |
| **目标** | 重建/生成像素 | 预测变换后的表征 |
| **信息过滤** | 需建模所有像素变化 | 可过滤不可预测信息 |
| **表征质量** | 可能与生成质量负相关 | 通过潜空间预测学习语义 |

## 架构组成

| 组件 | 功能 | 说明 |
|------|------|------|
| **编码器 f_θ** | 提取图表征 | Vision Transformer |
| **预测器 p_φ** | 预测变换后的表征 | 作为"世界模型" |
| **教师网络** | 生成目标表征 | 通常为编码器的 EMA 版本 |
| **损失函数** | 预测与目标的距离 | L2 距离 |

## JEPA 家族分类

| 类型 | 代表方法 | 预测空间 | 世界模型 |
|------|----------|----------|----------|
| **生成式世界模型** | MAE, BEiT | 像素空间 | 解码器 |
| **联合嵌入 (无预测器)** | BYOL, SimSiam | 潜空间 | 无 (不变表征) |
| **JEPA 世界模型** | I-JEPA, IWM, data2vec | 潜空间 | 预测器 |

## I-JEPA (Assran et al., 2023)

I-JEPA 是 JEPA 的代表实现：

| 组件 | 设置 |
|------|------|
| **编码器** | ViT |
| **预测器** | 多层 Transformer |
| **变换** | 仅掩码 |
| **目标** | EMA 编码器输出的 patch 表征 |
| **损失** | 掩码位置上的 L2 距离 |

### 训练流程

```
1. 从图像生成源视图 (掩码) 和目标视图 (完整)
2. 编码器处理源视图 → z_x
3. EMA 编码器处理目标视图 → z_y
4. 预测器从 z_x 预测 z_y (仅掩码位置)
5. L2 损失
```

## IWM 对 JEPA 的扩展

IWM (Image World Models) 将 JEPA 从掩码推广到更广泛的变换：

| 扩展 | I-JEPA | IWM |
|------|--------|-----|
| **变换类型** | 仅掩码 | 掩码 + 光度变换 |
| **条件化** | 无 | 变换参数 a_{x→y} |
| **世界模型能力** | 受限 | 可控 (不变/等变) |
| **下游重用** | 未探索 | 预测器微调 |

## 损失函数

```
L(x,y) = Σ_{i∈M_x^C} ‖p_φ(f_θ(x), a_{x→y}, m_a)_i - f_θ^EMA(y)_i‖²
```

其中：
- M_x^C 是掩码 patch 的集合
- a_{x→y} 是变换参数
- m_a 是 mask tokens

## JEPA 的优势

| 优势 | 说明 |
|------|------|
| **过滤不可预测信息** | 潜空间可自然过滤噪声和不可预测细节 |
| **语义表征** | 通过潜空间预测学习抽象语义 |
| **无需像素重建** | 避免像素级生成的计算成本 |
| **世界模型** | 预测器即为可学习的世界模型 |

## 关键概念

| 概念 | 定义 |
|------|------|
| **不变世界模型** | 无法应用变换，编码器学习去除不可预测信息 → 高抽象表征 |
| **等变世界模型** | 可有效应用变换，编码器保留更多信息 → 低抽象表征 |
| **条件化** | 将变换信息注入预测器，使其能区分不同变换 |
| **EMA 教师** | 编码器的指数移动平均，提供稳定目标 |

## 与相关架构的关系

```
                 条件化？
                    |
            是 ————|———— 否
           |              |
    JEPA 世界模型      联合嵌入 (不变)
    (IWM, I-JEPA)     (BYOL, SimSiam)
           |
      世界模型能力
           |
    强 ————|———— 弱
   |              |
等变 (Equi)   不变 (Inv)
(IWM^{Equi})  (IWM^{Inv}, Contrastive)
```

## 应用

- [[Image World Models]] — IWM 基于 JEPA 框架
- 视觉表征学习
- 自监督预训练
- 世界模型学习

## 相关概念

- [[Image World Models]]
- I-JEPA (Assran et al., 2023)
- data2vec (Baevski et al., 2022)
- VICReg, VICRegL (Bardes et al.)
- Masked Image Modeling (MAE, BEiT)
