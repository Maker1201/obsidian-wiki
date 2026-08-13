---
type: source
area: robotics
tags:
  - 来源
  - 机器人学
  - 代码库
  - Python
  - MATLAB
  - Mathematica
  - 开源
sources:
  - https://github.com/NxRLab/ModernRobotics
created: 2026-06-23
updated: 2026-06-23
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/ULBzddqD4otRhcxCiwTccZHMnmf
---

*来源: [NxRLab/ModernRobotics - GitHub](https://github.com/NxRLab/ModernRobotics)*

# ModernRobotics 代码库

## 概述

[[ModernRobotics 代码库]] 是 [[Modern Robotics]] 教科书的官方配套代码库，由 NxRLab 维护。代码的主要目的是**教学性和可读性**，用于强化书中的概念，而非追求计算效率或鲁棒性。

## 官方语言支持

| 语言 | 说明 |
|------|------|
| Python | 官方支持，开源 |
| MATLAB | 官方支持（也可用 GNU Octave） |
| Mathematica | 官方支持 |

## 代码组织

- 函数按教科书章节组织
- 每个函数上方有注释，说明输入参数、使用示例和输出
- `doc/` 目录下有 [用户手册](https://github.com/NxRLab/ModernRobotics/blob/master/doc/MRlib.pdf)（PDF），使用 MATLAB 语法概述所有可用函数
- 基础函数（向量归一化、矩阵运算等）未单独文档化

## 社区衍生版本

非官方但受认可的其他语言实现：

| 语言 | 仓库 |
|------|------|
| C++ | [ModernRoboticsCpp](https://github.com/Le0nX/ModernRoboticsCpp) |
| Julia | [ModernRoboticsBook.jl](https://github.com/ferrolho/ModernRoboticsBook.jl) |
| Nim | [ModernRoboticsNim](https://github.com/Nimbotics/ModernRoboticsNim) |
| PyTorch | [PyTorch_MR](https://github.com/Agaggar/PyTorch_MR/tree/master/packages/Python/modern_robotics/pytorch_mr) |
| Rust | [modern_robotics_rust](https://crates.io/crates/modern_robotics_rust) |

## 关联工具库

- **KinematicsFromDescriptionTool**：从 URDF 或 robot_description 参数（ROS + Python3）计算运动学输入参数
- **mr_urdf_loader**：生成运动学和动力学的 M、Slist、Blist、Mlist、Glist 参数，提供基于 PyBullet 的 UR5 仿真
- **tf_rbdl**：使用 TensorFlow 重构的 Python 版本

## 起源与维护

- 代码最初来源于学生作业解答
- 2017 年 1 月进行过一次重大更新，修复了早期版本的若干 bug
- 社区贡献受欢迎，但官方维护团队不对第三方项目的可靠性做保证

## 关联实体

- [[Modern Robotics]]
- [[Kevin Lynch]]
- [[Frank C. Park]]

## 关联概念

- 正运动学 — 对应教科书第 4 章函数
- 逆运动学 — 对应教科书第 6 章函数
- 动力学 — 对应教科书第 8 章函数
- 运动规划 — 对应教科书第 10 章函数
