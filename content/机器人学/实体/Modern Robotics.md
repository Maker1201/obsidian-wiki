---
type: entity
tags:
  - 实体
  - 产品
  - 教科书
  - 机器人学
  - 运动学
  - 动力学
sources:
  - https://hades.mech.northwestern.edu/index.php/Modern_Robotics
  - https://github.com/NxRLab/ModernRobotics
  - https://chat.deepseek.com/a/chat/s/62f9fa56-5d17-49a0-bed8-caa439bfee9d
  - https://github.com/NxRLab/ModernRobotics/blob/master/doc/MRlib.pdf
created: 2026-06-23
updated: 2026-06-26
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Me8UdorsVo5Ceoxb5i4coE39nZ6
---

# Modern Robotics: Mechanics, Planning, and Control

## 基本信息

| 属性 | 值 |
|------|-----|
| 全称 | Modern Robotics: Mechanics, Planning, and Control |
| 作者 | [[Kevin Lynch]]、[[Frank C. Park]] |
| 出版社 | Cambridge University Press |
| 出版年 | 2017（更新版第一版，2019 年第三次印刷或之后） |
| ISBN | 9781107156302 |
| 课程起源 | 首尔大学 M2794.0027 Introduction to Robotics、西北大学 ME 449 Robotic Manipulation |

## 核心特色

- 以**李群理论**（Lie group theory）为核心工具讲解运动学
- 用**旋量理论**（screw theory）统一表示刚体运动
- 从本科水平出发，逐步深入前沿研究内容
- 被 IEEE Control Systems Magazine 评为"注定成为该领域的经典"

## 教科书结构（13 章）

| 部分 | 章节 | 主题 |
|------|------|------|
| 基础 | 1–3 | 导论、配置空间、刚体运动 |
| 运动学 | 4–7 | 正运动学、速度运动学与静力学、逆运动学、闭链运动学 |
| 动力学 | 8–9 | 开链动力学、轨迹生成 |
| 规划与控制 | 10–11 | 运动规划、机器人控制 |
| 应用 | 12–13 | 抓取与操作、轮式移动机器人 |
| 附录 | A–D | 公式汇总、旋转表示、D-H 参数、优化 |

## 配套资源

| 资源 | 说明 |
|------|------|
| 代码库 | [[ModernRobotics 代码库]]（Python / MATLAB / Mathematica） |
| 视频讲座 | 使用 Northwestern Lightboard 制作 |
| Coursera | 6 门课程的专项课程 |
| edX | Robot Mechanics and Control I & II |
| 仿真 | CoppeliaSim（原 V-REP）场景文件 |
| 练习题 | 附解答练习题 + 首尔大学 2017–2020 考试题 |
| 幻灯片 | 覆盖大部分章节的课堂幻灯片 |

## 翻译版本

- **中文版**：机械工业出版社（[京东购买](https://item.jd.com/12788036.html)）
- **韩文版**：acorn Publishing Korea

## 来源

- [[2026-06-23 Modern Robotics 教科书主页]]
- [[2026-06-23 ModernRobotics 代码库]]
- [[2026-06-26 DeepSeek DOF公式讨论]]
- [[2026-06-26 MRlib 代码库文档]]
- [[来源/2026-07-09 LLM-as-BT-Planner]]（基于教材概念的延伸研究）
- [[来源/2026-07-09 Video-to-BT]]（基于教材概念的延伸研究）

## 相关概念
- [[论文/LLM-as-BT-Planner/行为树]] — 教材未深入，但后续研究用 BT 作为任务规划表示
- [[机器人学/概念/旋量理论]] — 教材第 3 章核心
- [[机器人学/概念/正运动学]] — 教材第 4 章核心
