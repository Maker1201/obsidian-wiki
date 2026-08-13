---
type: entity
tags:
  - 实体
  - 产品
  - 代码库
  - 开源
  - Python
  - MATLAB
sources:
  - https://hades.mech.northwestern.edu/index.php/Modern_Robotics
  - https://github.com/NxRLab/ModernRobotics
  - https://github.com/NxRLab/ModernRobotics/blob/master/doc/MRlib.pdf
created: 2026-06-23
updated: 2026-06-26
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/YbrWdgJFAommr1xBNJMcBmFZnlb
---

# ModernRobotics 代码库

## 基本信息

| 属性 | 值 |
|------|-----|
| 名称 | ModernRobotics |
| 维护者 | NxRLab |
| 仓库 | [GitHub - NxRLab/ModernRobotics](https://github.com/NxRLab/ModernRobotics) |
| 伴随 | [[Modern Robotics]] 教科书 |
| 设计理念 | 教学优先，可读性 > 效率/鲁棒性 |

## 官方语言支持

| 语言 | 说明 |
|------|------|
| **Python** | 开源，最广泛使用 |
| **MATLAB** | 也可用 GNU Octave 替代 |
| **Mathematica** | Wolfram 语言实现 |

## 代码特点

- 函数按教科书章节组织
- 每个函数有详细注释：输入参数、使用示例、输出说明
- `doc/MRlib.pdf` 提供用户手册（MATLAB 语法）
- 基础函数（向量运算、矩阵运算等）未单独文档化

## 社区衍生版本

非官方第三方实现：

| 语言 | 仓库 | 说明 |
|------|------|------|
| C++ | [ModernRoboticsCpp](https://github.com/Le0nX/ModernRoboticsCpp) | 社区维护 |
| Julia | [ModernRoboticsBook.jl](https://github.com/ferrolho/ModernRoboticsBook.jl) | 社区维护 |
| Nim | [ModernRoboticsNim](https://github.com/Nimbotics/ModernRoboticsNim) | 社区维护 |
| PyTorch | [PyTorch_MR](https://github.com/Agaggar/PyTorch_MR) | TensorFlow 风格 |
| Rust | [modern_robotics_rust](https://crates.io/crates/modern_robotics_rust) | crates.io |

## 关联工具库

- **KinematicsFromDescriptionTool**：从 URDF 计算运动学参数（ROS + Python3）
- **mr_urdf_loader**：生成 M/Slist/Blist/Mlist/Glist 参数，含 PyBullet UR5 仿真
- **tf_rbdl**：TensorFlow 重构版

## 历史

- 起源：学生作业解答代码
- 2017 年 1 月：重大更新，修复早期 bug
- 社区贡献欢迎，但官方不对第三方版本做保证

## 来源

- [[2026-06-23 Modern Robotics 教科书主页]]
- [[2026-06-23 ModernRobotics 代码库]]
- [[2026-06-26 MRlib 代码库文档]]
- [[2026-06-26 MRlib 代码库文档]]
