---
type: concept
area: embodied
tags:
  - inverse-dynamics-model
  - action-extraction
  - world-model
  - video-generation
  - robotics
sources:
  - arxiv:2607.19876
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/DhT7dlwHBoRodlxogqvcnkBWnxg
---

# 逆动力学模型（Inverse Dynamics Model, IDM）

## 定义

逆动力学模型（IDM）是一种学习从连续视觉帧到机器人关节动作映射的模型。在具身世界模型（EWM）的闭环评估中，IDM 用于从生成视频中提取可执行的动作序列。

## 工作原理

```
输入：连续帧 (o_t, o_{t+1})
      ↓
IDM 模型：f_IDM(o_t, o_{t+1}) → a_t
      ↓
输出：关节动作 a_t
```

IDM 学习的是"从当前帧到下一帧的变化对应什么动作"这一逆动力学映射。

## 在 EWM 评估中的角色

传统闭环评估流水线：

```
EWM 生成视频 → IDM 提取动作 → 模拟器执行 → 评估任务成功率
```

IDM 作为连接"生成视频"与"物理执行"的桥梁。

## 固有缺陷

### 1. 分布外脆弱性

- IDM 学习的是从 **2D 像素空间** 到 **3D 运动学空间** 的复杂映射
- 当生成视频中出现**新物体、新场景**时，IDM 可能失效
- 这种脆弱性随着视觉复杂度增加而加剧

### 2. 归因歧义（Attribution Ambiguity）

当闭环评估结果不佳时，无法区分：

| 可能原因 | 描述 |
|----------|------|
| 世界模型不准确 | EWM 生成的视频本身物理不一致 |
| 提取器误差 | IDM 未能正确提取动作 |

这种歧义使得评估结果难以解释。

## KineBench 的解决方案

KineBench 通过**显式运动学定位**完全避开 IDM：

```
EWM 生成视频 → 视觉基础模型提取 6D 位姿 → 模拟器执行
```

优势：
- 消除归因歧义（位姿直接