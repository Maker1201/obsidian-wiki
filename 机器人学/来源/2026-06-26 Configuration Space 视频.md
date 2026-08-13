---
type: source
tags:
  - 来源
  - 机器人学
  - 配置空间
  - C-space
  - 运动规划
  - B站
  - 视频
sources:
  - https://www.bilibili.com/video/BV1ku411q7de?p=6
created: 2026-06-26
updated: 2026-06-26
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/C5RWdQmHGoQln7xtAEFciNOsnjh
---

*来源: [【中文机翻】现代机器人学 Modern Robotics - Bilibili](https://www.bilibili.com/video/BV1ku411q7de?p=6)*

[[机器人学/来源/2026-06-26 Configuration Space 视频]]

# Configuration Space 视频讲座

## 概述

这是 [[Modern Robotics]] 教材第 2 章 "Configuration Space" 的中文机翻视频讲座，由 B 站用户 [[大七妙妙屋]] 上传（2022-03-25）。原始视频来自 YouTube 的 Modern Robotics 官方课程。

**注意**：视频内容无法直接读取，此页面基于视频标题和教材内容整理。

## Configuration Space 核心概念

### 定义

**Configuration Space（配置空间）** 是描述机器人所有可能位形（位置+姿态）的空间，通常记为 $\mathcal{C}$。

| 术语 | 英文 | 定义 |
|------|------|------|
| 配置 | Configuration | 机器人在某一时刻的完整描述 |
| 配置空间 | Configuration Space ($\mathcal{C}$) | 所有可能配置的集合 |
| 自由配置空间 | Free C-space ($\mathcal{C}_{\text{free}}$) | 不与障碍物碰撞的配置 |
| 障碍物配置空间 | Obstacle C-space ($\mathcal{C}_{\text{obs}}$) | 与障碍物碰撞的配置 |

### 数学关系

$$
\mathcal{C} = \mathcal{C}_{\text{free}} \cup \mathcal{C}_{\text{obs}}
$$

- $\mathcal{C}_{\text{free}} \cap \mathcal{C}_{\text{obs}} = \emptyset$（互斥）
- 运动规划的目标：在 $\mathcal{C}_{\text{free}}$ 中寻找从起点到终点的路径

### 常见机器人的 C-space

| 机器人类型 | C-space 表示 | 维度 | 说明 |
|-----------|-------------|------|------|
| 平面点机器人 | $\mathbb{R}^2$ | 2 | x, y 坐标 |
| 平面刚体 | $\mathbb{R}^2 \times SO(2)$ | 3 | x, y, θ（位置+朝向） |
| 空间刚体 | $\mathbb{R}^3 \times SO(3)$ | 6 | x, y, z + 3 个姿态角 |
| n 关节串联机器人 | $S^1 \times S^1 \times \cdots \times S^1$ | n | n 个关节角度 |

**注**：
- $SO(2) \cong S^1$：平面旋转群同构于圆环
- $SO(3)$：空间旋转群，3 维李群
- 每个旋转关节的 C-space 是 $S^1$（圆环，0° 和 360° 重合）

### 关键特性

1. **拓扑结构**：C-space 不总是欧几里得空间
   - 旋转关节：$S^1$（圆环，有界但无边界）
   - 球关节：$SO(3)$ 或 $S^3$（四元数表示）

2. **维度等于自由度数**：
   - 平面刚体：3 维 C-space → 3 个自由度
   - 6R 机器人：6 维 C-space → 6 个自由度

3. **与任务空间的区别**：
   - C-space：关节空间（joint space）
   - Task space：末端执行器的工作空间（workspace）

## 在 Modern Robotics 教材中的位置

**第 2 章 Configuration Space** 是教材的基础章节，为后续内容奠定基础：

| 后续章节 | 与 C-space 的关系 |
|---------|------------------|
| 第 3 章：刚体运动 | C-space 中的点对应 SE(3) 中的元素 |
| 第 4 章：正运动学 | 映射 $q \in \mathcal{C} \to T \in SE(3)$ |
| 第 6 章：逆运动学 | 映射 $T \in SE(3) \to q \in \mathcal{C}$ |
| 第 10 章：运动规划 | 在 $\mathcal{C}_{\text{free}}$ 中搜索路径 |

## 与代码库的关联

在 [[2026-06-26 MRlib 代码库文档]] 中：

- **正运动学**：`FKinBody(M, Blist, thetalist)` 将关节变量 $\theta$（C-space 中的点）映射到位形 $T$
- **逆运动学**：`IKinBody(Blist, M, T, thetalist0, eomg, ev)` 从目标位形 $T$ 求解关节变量 $\theta$

## 学习建议

1. 先理解 C-space 的几何直觉（画图！）
2. 区分 C-space（关节空间）和 Task space（工作空间）
3. 注意拓扑结构的影响（圆环 vs 平面）
4. 结合 CoppeliaSim 仿真观察机器人的 C-space

## 关联概念

- [[自由度]] — C-space 的维度 = 自由度数
- [[李群与李代数]] — $SO(2)$、$SO(3)$、$SE(3)$ 的数学基础
- 运动规划 — 在 $\mathcal{C}_{\text{free}}$ 中搜索路径
- 正运动学 — C-space → Task space 映射
- 逆运动学 — Task space → C-space 映射

## 关联实体

- [[Modern Robotics]] — 教材第 2 章主题
- [[Kevin Lynch]] — 教材作者
- [[Frank C. Park]] — 教材作者

## 来源

- [[2026-06-23 Modern Robotics 教科书主页]] — 教材内容结构
- [[2026-06-26 Configuration Space 视频]] — 本页来源
