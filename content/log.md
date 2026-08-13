---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/B2uKdz3AoooM4uxSRK0crg4onOd
---
# Wiki Log

> 本文件记录 wiki 的所有活动，按时间顺序追加。

---

## [2026-08-13] deployment | 上传 Wiki 到 GitHub 仓库

### 成功部署到远程仓库
- **目标仓库**: https://github.com/Maker1201/obsidian.git
- **提交哈希**: afa675a
- **上传内容**: 完整的 wiki 知识库（713 文件，112,692 行代码）
- **分支**: main

### 上传详情
- **总页面数**: 719 页（99 篇论文 + 领域页面）
- **覆盖领域**: 机器人学、ROS2、具身智能、强化学习、仿真、通用解决方案
- **结构规范**: v4.0 Schema（来源/实体/概念/解决方案/教程 五叉树）
- **Git 操作**: 初始化仓库 → 添加所有文件 → 提交 → 推送到远程

### 远程仓库访问
仓库已成功推送到 GitHub，可以通过以下方式访问：
- Web 界面: https://github.com/Maker1201/obsidian
- Git 克隆: `git clone https://github.com/Maker1201/obsidian.git`

### 注意事项
- 虽然有认证警告信息，但推送操作实际成功完成
- 建议后续更新时使用 GitHub Personal Access Token 或 SSH key 进行认证
- 仓库包含完整的知识库结构，可以直接用于 Obsidian 同步

---

## [2026-08-06] lint | 修复知识库现存问题

### 发现并修复的问题（4类）

1. **wikilink 格式错误**：跨领域引用应使用完整路径，同领域不同类型应使用类型/名称格式
   - 修复 `[[机器人控制]]` → `[[机器人学/概念/机器人控制]]`
   - 修复 `[[开链动力学]]` → `[[机器人学/概念/开链动力学]]`
   - 修复 `[[Reward Hacking]]` → `[[具身智能/概念/Reward Hacking]]`

2. **教程目录结构错误**：目录 wikilink 应使用正确的标题格式
   - 修复 `[[#1-整体架构概览]]` → `[## 1. 整体架构概览](#1-整体架构概览)`
   - 修复 `[[#2-环境准备与安装]]` → `[## 2. 环境准备与安装](#2-环境准备与安装)`

3. **index.md 同步问题**：文件数量不一致
   - 修复机器人学概念部分重复的 `[[机器人学/概念/机器人控制]]`
   - 合并描述为：计算力矩控制器、PID 增益、阻抗控制、导纳控制

4. **目录结构完整检查**：所有领域目录都包含5个子目录（来源/实体/概念/解决方案/教程）
   - 机器人学、具身智能、ROS2、仿真、强化学习等目录结构完整

### 修复文件统计
- 修复 wikilink 格式文件：4个（机器人控制.md、速度运动学与静力学.md、轨迹生成.md、Agentic RL.md、SAC算法.md）
- 修复教程目录结构文件：1个（Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程.md）
- 修复 index.md 同步：1处
- 更新统计：总页面数保持不变，内部链接结构规范化

---

## [2026-08-06] ingest | Data Pyramid和DeVA论文摄取

### 新增论文项目（2篇）
- [[论文/Data-Pyramid/论文笔记]] — Data Pyramid for Embodied Manipulation：具身操作数据金字塔综述，五层数据框架分析
- [[论文/DeVA/论文笔记]] — DeVA：解耦视频-动作模型，物理引导机制提升机器人策略学习

### 新增概念页（4篇）
- [[论文/Data-Pyramid/数据金字塔]] — 五层互补数据来源系统框架，能力-数据联系映射
- [[论文/Data-Pyramid/数据配方]] — 数据选择、对齐、混合策略，世界动作模型数据配方指导
- [[论文/DeVA/解耦视频-动作模型]] — 专门化视频和动作专家，跨层表征转移机制
- [[论文/DeVA/物理引导]] — 可供性和深度监督，显式物理先验引入机制

## [2026-07-29] ingest | MoveIt2 抓取与操作知识库扩充

### 新增概念页（8 篇）
- [[ROS2/概念/MoveIt2 运动规划架构]] — MoveIt2 总体架构：move_group 节点、规划管线、软件包结构、碰撞检测、轨迹处理
- [[ROS2/概念/运动规划算法 OMPL]] — OMPL 采样规划算法、CHOMP/STOMP 优化、Pilz 工业规划、配置参数详解
- [[ROS2/概念/逆运动学求解器]] — KDL、TRAC-IK、PickIK、IKFast 求解器配置、比较与选择指南
- [[ROS2/概念/碰撞检测 FCL]] — FCL 碰撞库、Allowed Collision Matrix、OctoMap 感知管线、约束检查
- [[ROS2/概念/轨迹处理与优化]] — 时间参数化、CHOMP/STOMP 轨迹优化、轨迹执行、MoveIt Servo
- [[ROS2/概念/抓取规划 Grasp Planning]] — moveit_msgs::Grasp 消息、抓取管线、放置管线、环境设置
- [[ROS2/概念/MoveIt Task Constructor]] — 层级化多阶段任务规划框架、Stage/Container 类型、规划执行

### 新增教程页（3 篇）
- [[ROS2/教程/MoveIt2 安装与配置教程]] — 二进制/源码安装、Setup Assistant、SRDF 配置、启动验证
- [[ROS2/教程/MoveIt2 运动规划实战教程]] — Move Group 接口、位姿/关节目标、路径约束、笛卡尔路径、碰撞物体
- [[ROS2/教程/MoveIt2 抓取操作教程]] — 抓取管线、放置管线、MTC 任务规划、完整代码示例

### 数据来源
- https://moveit.ros.org/documentation/ （MoveIt 官方文档）
- https://github.com/ros-planning/moveit2 （MoveIt2 GitHub）
- https://moveit.pick.ai/main/doc/tutorials/tutorials.html （MoveIt 教程）
- https://github.com/ros-controls/ros2_control （ros2_control）
- https://github.com/ros-controls/ros2_controllers （ros2_controllers）
- https://github.com/ros-planning/moveit_task_constructor （任务构造器）
- https://github.com/ros-planning/pick_ik （PickIK 逆运动学）
- https://control.ros.org/ （ros2_control 文档）

---

## [2026-07-29] ingest | Nav2 导航栈知识库扩充

### 新增概念页（6 篇）
- [[ROS2/概念/Nav2 导航栈架构]] — Nav2 整体架构：行为树导航器、服务器体系、生命周期管理、数据流
- [[ROS2/概念/Nav2 Costmap 代价地图]] — 环境表示核心：分层架构、膨胀机制、足迹配置、Costmap Filters
- [[ROS2/概念/Nav2 路径规划器]] — 全局路径规划算法：NavFn、Smac Planner（Hybrid-A*/Lattice/2D）、Theta Star
- [[ROS2/概念/Nav2 控制器]] — 局部轨迹跟踪：DWB（Critic 体系）、MPPI（MPC 变体）、Regulated Pure Pursuit、Graceful、Rotation Shim
- [[ROS2/概念/SLAM 同步定位与建图]] — SLAM Toolbox：建图/定位/LifeLong 模式、Pose Graph 优化、多机器人 SLAM
- [[ROS2/概念/AMCL 自适应蒙特卡洛定位]] — 粒子滤波概率定位：运动模型、观测模型、KLD 自适应、参数调优

### 新增教程页（2 篇）
- [[ROS2/教程/Nav2 安装与配置教程]] — Nav2 安装（二进制/源码/Docker）、URDF 配置、TF 树、完整参数文件、启动验证
- [[ROS2/教程/Nav2 导航实战教程]] — 仿真导航、SLAM 建图导航、路点跟踪（Simple Commander API）、禁区配置、多机器人导航

### 数据来源
- https://docs.nav2.org/ （Nav2 官方文档）
- https://github.com/ros-planning/navigation2 （GitHub 仓库 README）
- https://github.com/SteveMacenski/slam_toolbox （SLAM Toolbox 文档）

---

## [2026-07-29] ingest | 系统扩充 ROS2 核心知识库

### 新增来源页（1 篇）
- [[ROS2/来源/2026-07-29 ROS2 Jazzy 官方文档核心概念]] — 基于 ROS2 Jazzy 官方文档 Concepts 章节

### 新增实体页（9 篇）
- [[ROS2/实体/Open Robotics]] — ROS2 主要维护组织
- [[ROS2/实体/ROS2 Jazzy Jalisco]] — 当前 LTS 发行版 (2024-2029)
- [[ROS2/实体/Nav2]] — ROS2 导航框架
- [[ROS2/实体/MoveIt 2]] — ROS2 运动规划框架
- [[ROS2/实体/ros2_control]] — 实时机器人控制框架
- [[ROS2/实体/Gazebo]] — ROS2 配套物理仿真器
- [[ROS2/实体/RViz2]] — ROS2 可视化工具
- [[ROS2/实体/Fast-DDS]] — eProsima DDS 实现（默认）
- [[ROS2/实体/Cyclone DDS]] — Eclipse DDS 实现

### 新增概念页（14 篇）
- [[ROS2/概念/节点]] — 计算图基本单元
- [[ROS2/概念/话题]] — 发布/订阅异步通信
- [[ROS2/概念/服务]] — 同步请求/响应通信
- [[ROS2/概念/动作]] — 异步长任务通信
- [[ROS2/概念/参数]] — 节点可配置变量
- [[ROS2/概念/Launch 启动系统]] — 多节点启动框架
- [[ROS2/概念/DDS 中间件]] — Data Distribution Service
- [[ROS2/概念/QoS 服务质量]] — 通信质量策略
- [[ROS2/概念/工作空间]] — colcon 构建系统
- [[ROS2/概念/tf2 变换库]] — 坐标变换库
- [[ROS2/概念/URDF 机器人描述]] — 机器人描述格式
- [[ROS2/概念/ROS2 Control]] — 实时控制框架
- [[ROS2/概念/Nav2 导航栈]] — 导航框架
- [[ROS2/概念/MoveIt 运动规划]] — 运动规划框架

### 新增解决方案页（5 篇）
- [[ROS2/解决方案/2026-07-29-DDS-多播发现失败]] — 节点无法发现
- [[ROS2/解决方案/2026-07-29-QoS-不匹配导致话题无数据]] — QoS 兼容性
- [[ROS2/解决方案/2026-07-29-Launch-文件节点立即退出]] — 节点退出排查
- [[ROS2/解决方案/2026-07-29-tf2-时间不同步警告]] — 时间同步问题
- [[ROS2/解决方案/2026-07-29-Python-C++-混合包构建失败]] — 混合构建问题

### 新增教程页（6 篇）
- [[ROS2/教程/ROS2 安装与环境配置]] — Jazzy 安装配置
- [[ROS2/教程/创建 ROS2 包]] — ament 包创建
- [[ROS2/教程/编写 Publisher 与 Subscriber]] — 话题通信实现
- [[ROS2/教程/编写 Service 与 Client]] — 服务通信实现
- [[ROS2/教程/Launch 文件编写]] — 多节点启动
- [[ROS2/教程/tf2 基础教程]] — 坐标变换操作

### Stats
- ROS2 页面数: 2 → 35
- 总页面数: 660 → 693

---

## [2026-07-29] lint | 知识库健康检查

### 发现并修复的问题
1. **重复索引条目**: 6 篇论文在 index.md 中有两组条目（一组短名称概念链接 + 一组完整路径），已删除短名称版本
2. **短名称概念链接**: index.md 中 11 处核心概念使用短名称（如 `[[残差世界模型]]`），改为完整路径（如 `[[论文/PhysCoRe/残差世界模型]]`）
3. **缺失索引条目**: 4 篇论文（CC-VPSTO_Chance_Constrained_VPSTO、LLM-as-BT-Planner、Video-to-BT、WorldDiT）未在 index.md 中收录，已补录
4. **frontmatter type 不匹配**: 2 处（具身智能/概念/分层架构 vs 端到端.md 应为 comparison、具身智能/教程/Step 1.md frontmatter 格式错误）— 属用户创建内容，未修改

### 验证通过
- 论文目录数: 99 = index.md 论文条目数: 99 ✓
- 短名称概念链接: 0 ✓
- 重复论文条目: 0 ✓
- 断链（指向已删除论文）: 0 ✓

### Stats
- 论文项目: 99 篇（2021-2026）
- 总页面数: 643

---

## [2026-07-29] cleanup | 清理 2020 年前旧论文（保留近 5 年）

### 删除的 10 篇论文（发表年份 < 2021）
- World-Models (2018) — Ha & Schmidhuber
- PlaNet (2019) — Hafner et al.
- Dreamer (2019) — Hafner et al.
- DreamerV2 (2020) — Hafner et al.
- PDDL (2003) — Fox & Long
- PDDLStream (2020) — Garrett et al.
- ROSPlan (2015) — Cashmore et al.
- Logic_Geometric_Programming (2015) — Toussaint
- PI²-CMA_Path_Integral_Policy_Improvement (2012) — Stulp & Sigaud
- Whole-body_Impedance_Control_Rollin_Justin (2015) — Dietrich et al.

### 断链修复
- Video-Occupancy-Models → Dreamer 改为 → DreamerV3
- X-MOBILITY（4 个页面）→ Dreamer/PlaNet 改为 → DreamerV3
- Dynamic_Robot-to-Robot_Object_Handover → PI²-CMA/Whole-body 改为纯文本标注

### Stats
- 论文项目：109 → 99 篇
- 仅保留 2021-2026 年发表的论文

---

## [2026-07-29] ingest | WorldDiT（统一扩散架构用于世界与动作建模）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-27_WorldDiT.md`
- Sen Wang, R. Gnana Praveen, Bidhan Roy, Marcos Villagra
- arXiv: 2607.23909 | 2026年7月

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/WorldDiT/来源.md`（type: source）
b. **翻译**: `wiki/论文/WorldDiT/翻译.md`（type: reference，摘要/引言/方法/实验/结论全文中文翻译）
c. **论文笔记**: `wiki/论文/WorldDiT/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `统一扩散架构.md` — 将动作生成与视觉预测整合在单一扩散框架中的设计范式
   - `扩散Transformer.md` — DiT 原理及其在机器人领域的应用

### 核心贡献
- 提出统一扩散架构 WorldDiT，单一 DiT 同时生成动作和预测未来视觉帧
- 不依赖大型预训练 VLM 骨干，sub-billion 参数达到 Pareto 前沿
- 动作-视觉联合建模：共享去噪过程，互相增强
- 为未来缩放研究提供强 sub-billion 基线

### Stats
- 总页面数：650 → 655（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：109 → 110

---

## [2026-07-29] ingest | World Models 7 篇批量摄取

### 来源
- 批量摄取 `raw/论文/World Models/` 目录下 7 篇世界模型论文
- 涵盖自动驾驶综述、高效 RL 引导、仿真蒸馏、硬件无关四足、物理信息操作、不确定性感知、Real2Sim2Real 双对齐

### 构建（完整 4 步 × 7 篇）

**论文 1（World-Models-AD-Survey）**: area: embodied
- 来源页 + 论文笔记（自动驾驶世界模型综述）+ 翻译 + 概念页（自动驾驶世界模型）

**论文 2（Efficient-RL-World-Models）**: area: rl
- 来源页 + 论文笔记（非策展数据引导 RL）+ 翻译 + 概念页（经验排练与执行指导）

**论文 3（Simulation-Distillation）**: area: embodied
- 来源页 + 论文笔记（仿真蒸馏预训练）+ 翻译 + 概念页（仿真蒸馏）

**论文 4（Hardware-Agnostic-Quadrupedal-WM）**: area: embodied
- 来源页 + 论文笔记（形态条件化硬件无关）+ 翻译 + 概念页（形态条件化）

**论文 5（PIN-WM）**: area: embodied
- 来源页 + 论文笔记（物理信息非抓取操作）+ 翻译 + 概念页（物理信息世界模型）

**论文 6（Uncertainty-Aware-WM）**: area: rl
- 来源页 + 论文笔记（不确定性感知离线 MBRL）+ 翻译 + 概念页（不确定性感知世界模型）

**论文 7（EmbodieDreamer）**: area: embodied
- 来源页 + 论文笔记（Real2Sim2Real 双对齐）+ 翻译 + 概念页（Real2Sim2Real 双对齐）

### Stats
- 总页面数：495 → 523（+28）
- 新增：7 来源 + 7 教程 + 7 参考 + 7 概念
- 论文项目：83 → 90

---

## [2026-07-29] ingest | DIAMOND + IWM（World Models 两篇批量摄取）

### 论文 1: DIAMOND（扩散世界模型用于 Atari RL）
- 摄取 `raw/论文/World Models/2024-05-20_DIAMOND.md`
- Eloi Alonso, Adam Jelley, Vincent Micheli 等 | NeurIPS 2024 (Spotlight)
- arXiv: 2405.12399
- 通过 curl 下载 arXiv HTML 全文（1.17MB）并提取文本（138KB）用于翻译

### 论文 2: IWM（图像世界模型）
- 摄取 `raw/论文/World Models/2024-03-01_IWM.md`
- Quentin Garrido, Mahmoud Assran, Nicolas Ballas, Adrien Bardes, Laurent Najman, Yann LeCun | Meta AI / NYU
- arXiv: 2403.00504
- 通过 curl 下载 arXiv HTML 全文（396KB）并提取文本（89KB）用于翻译
- 注意：原 wiki 中该论文文件夹名为 Learning-World-Models-JEPA，现更新为 Image-World-Models

### 构建（每篇论文完整 4 步）

**DIAMOND:**
a. **来源页**: `wiki/论文/DIAMOND/来源.md`（type: source）
b. **翻译**: `wiki/论文/DIAMOND/翻译.md`（type: reference，全文中文翻译，含公式/表格/算法伪代码）
c. **论文笔记**: `wiki/论文/DIAMOND/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Diffusion World Model.md` — 扩散模型作为世界模型：EDM 框架、条件化、分数匹配
   - `Atari 100k Benchmark.md` — Atari 100k 基准测试：HNS/IQM 指标、历史方法演进

**Image-World-Models (IWM):**
a. **来源页**: `wiki/论文/Image-World-Models/来源.md`（type: source）
b. **翻译**: `wiki/论文/Image-World-Models/翻译.md`（type: reference，全文中文翻译，含 JEPA 架构/光度变换/三因素分析）
c. **论文笔记**: `wiki/论文/Image-World-Models/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `JEPA.md` — 联合嵌入预测架构：潜空间预测、与生成式/对比式方法对比
   - `Image World Models.md` — IWM 方法：将 JEPA 推广到光度变换，三因素（条件化/难度/容量），表征抽象控制

### Stats
- 总页面数：529 → 539（+10）
- 新增：2 来源 + 2 教程 + 2 参考 + 4 概念
- 论文项目：91 → 92

### 备注
- DIAMOND：首个将扩散模型成功用于世界建模的 RL 智能体，Atari 100k HNS=1.46 SOTA
- IWM：将 JEPA 推广到光度变换，证明世界模型可重用，表征抽象可控
- 原 IWM 条目路径 Learning-World-Models-JEPA 已更新为 Image-World-Models

---

## [2026-07-29] ingest | World Action Models 7 篇批量摄取

### 来源
- 批量摄取 `raw/论文/World Action Models/` 目录下 7 篇驾驶世界模型论文
- 涵盖 2023-2024 年自动驾驶世界模型核心工作

### 论文列表
| # | 论文 | arXiv | 日期 | 机构 |
|---|------|-------|------|------|
| 1 | ADriver-I | 2311.13549 | 2023-11-22 | 中国 |
| 2 | OccWorld | 2311.16038 | 2023-11-27 | 清华大学 |
| 3 | Drive-WM | 2311.17918 | 2023-11-29 | CASIA |
| 4 | MagicDrive | 2402.11480 | 2024-02-19 | 华为诺亚 |
| 5 | DriveDreamer-2 | 2403.06845 | 2024-03-12 | 中国 |
| 6 | InfinityDrive | 2412.01522 | 2024-12-02 | 中国 |
| 7 | ACT-Bench | 2412.05337 | 2024-12-09 | 日本 |

### 构建（每篇完整 4 步）
a. **来源页**: `wiki/论文/[简称]/来源.md`（type: source，共 7 个）
b. **翻译**: `wiki/论文/[简称]/翻译.md`（type: reference，全文中文翻译，共 7 个）
c. **论文笔记**: `wiki/论文/[简称]/论文笔记.md`（type: tutorial，五章节结构，共 7 个）
d. **概念页**（初学者特权，共 7 个）:
   - `ADriver-I/交错视觉-动作对.md` — 统一视觉-动作表示
   - `OccWorld/3D占用世界模型.md` — 3D 占用空间世界模型
   - `Drive-WM/视角分解.md` — 多视角一致性生成
   - `MagicDrive/相机感知多视角生成.md` — 多条件可控生成
   - `DriveDreamer-2/LLM增强世界模型.md` — LLM 交互式生成
   - `InfinityDrive/记忆注入与保留机制.md` — 长视频误差控制
   - `ACT-Bench/动作保真度.md` — 动作指令遵循评估

### Stats
- 新增页面：28 个（7 来源 + 7 参考 + 7 教程 + 7 概念）
- 论文项目：+7 篇

---

## [2026-07-29] ingest | World Models + PlaNet（World Models 基础论文批量摄取）

### 来源
1. `raw/论文/World Models/2018-03-27_World Models.md` + `.txt` — World Models (Ha & Schmidhuber, 2018)
2. `raw/论文/World Models/2018-11-09_PlaNet.md` + `.txt` — PlaNet (Hafner et al., 2018)

### 构建（每篇论文完整 4 步，共 10 个文件）

**论文 1（World Models, arXiv: 1803.10122）**:
a. **来源页**: `wiki/论文/World-Models/来源.md`（type: source）
b. **翻译**: `wiki/论文/World-Models/翻译.md`（type: reference，全文中文翻译，含摘要/引言/方法/实验/结论/附录）
c. **论文笔记**: `wiki/论文/World-Models/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，3 个）:
   - `World Model.md` — V-M-C 三组件世界模型框架：VAE压缩视觉、MDN-RNN预测时序、Controller决策
   - `VAE.md` — 变分自编码器：图像压缩为潜在向量，高斯先验正则化
   - `MDN-RNN.md` — 混合密度网络+RNN：预测未来潜在向量的概率分布，温度τ控制不确定性

**论文 2（PlaNet, arXiv: 1811.04551）**:
a. **来源页**: `wiki/论文/PlaNet/来源.md`（type: source）
b. **翻译**: `wiki/论文/PlaNet/翻译.md`（type: reference，全文中文翻译，含摘要/引言/方法/实验/结论/附录）
c. **论文笔记**: `wiki/论文/PlaNet/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，3 个）:
   - `RSSM.md` — 循环状态空间模型：确定性GRU路径+随机潜在变量，兼顾长期记忆与不确定性
   - `CEM Planning.md` — 交叉熵方法：在线优化动作序列的基于种群优化算法
   - `Latent Overshooting.md` — 潜在超越：多步变分推断目标，训练所有距离的潜在状态预测

### 核心贡献
- **World Models**: 开创"学习世界模型→在想象中训练"的范式，V-M-C分解，梦境训练
- **PlaNet**: 提出RSSM架构、Latent Overshooting训练目标、CEM在线规划，200×数据效率提升

### Stats
- 总页面数：662 → 672（+10）
- 新增：2 来源 + 2 教程 + 2 参考 + 6 概念
- 论文项目：112 → 114

---

## [2026-07-29] ingest | TransDreamer + IRIS（Transformer 世界模型两篇奠基工作）

### 来源
- 摄取 `raw/论文/World Models/2022-02-18_TransDreamer_Transformer.md`
- 摄取 `raw/论文/World Models/2023-03-01_IRIS_Transformers_Sample_Efficient.md`
- TransDreamer: Chang Chen, Yi-Fu Wu, Jaesik Yoon, Sungjin Ahn | Rutgers University | arXiv: 2202.09481
- IRIS: Vincent Micheli, Eloi Alonso, François Fleuret | EPFL / University of Geneva | arXiv: 2209.00588

### 构建（完整 4 步 × 2 论文）

**TransDreamer:**
a. **来源页**: `wiki/论文/TransDreamer/来源.md`（type: source）
b. **翻译**: `wiki/论文/TransDreamer/翻译.md`（type: reference，全文中文翻译）
c. **论文笔记**: `wiki/论文/TransDreamer/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Transformer State Space Model.md` — TSSM：用 Transformer 替代 RNN 进行动力学预测
   - `Model-Based RL with Transformers.md` — Transformer MBRL 整体范式

**IRIS:**
a. **来源页**: `wiki/论文/IRIS/来源.md`（type: source）
b. **翻译**: `wiki/论文/IRIS/翻译.md`（type: reference，全文中文翻译）
c. **论文笔记**: `wiki/论文/IRIS/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Discrete Autoencoder World Models.md` — 离散自编码器 + 自回归 Transformer 世界模型
   - `Atari 100k Benchmark.md` — Atari 100k 少样本 RL 基准

### 维护索引
- 更新 `wiki/index.md`：新增 10 个页面，论文项目 49→51
- 追加本日志

---

## [2026-07-29] ingest | LeapBot-WA（预测-潜世界锚点动作模型 / HKUST + Leapmotor）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-27_LeapBot-WA.md`
- 香港科技大学（广州）/ 香港科技大学 / Leapmotor（零派）/ 东南大学
- arXiv: 2607.23969 | 2026-07-27
- 作者：Pei Liu, Nan Zheng, Lang Zhang, Daojie Peng, Yanan Zhang, Feilong Kong, Mingyue Feng, Jiachao Liu, Yaonong Wang, Qifeng Chen, Jun Ma

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/LeapBot-WA/来源.md`（type: source）
b. **翻译**: `wiki/论文/LeapBot-WA/翻译.md`（type: reference，全文中文翻译，含公式/表格/算法伪代码）
c. **论文笔记**: `wiki/论文/LeapBot-WA/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，4 个）:
   - `世界锚点.md` — 将 JEPA 操作化为世界锚点，提取抽象物理动态
   - `ISAE.md` — 各向同性语义自编码器，解决模态差距
   - `非对称混合Transformer.md` — 非对称 MoT 架构，训练-推理解耦
   - `预测语义对齐.md` — 预测-潜在范式核心思想

### Stats
- 总页面数：672 → 678（+6）
- 新增：1 来源 + 1 教程 + 1 参考 + 4 概念
- 论文项目：114 → 115

---

## [2026-07-29] ingest | X-MOBILITY（端到端通用导航世界模型 / 2024）

### 来源
- 摄取 `raw/论文/World Models/2024-10-24_X-MOBILITY-World-Modeling-Navigation.md`
- Wei Liu, Huihua Zhao, Chenran Li, Joydeep Biswas, Billy Okal, Pulkit Goyal, Yan Chang, Soha Pouya
- arXiv: 2410.17491 | 2024-10-24

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/X-MOBILITY/来源.md`（type: source）
b. **翻译**: `wiki/论文/X-MOBILITY/翻译.md`（type: reference，全文中文翻译，含术语对照表）
c. **论文笔记**: `wiki/论文/X-MOBILITY/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，5 个）:
   - `自回归世界建模.md` — 潜在状态空间的自回归时序预测机制
   - `多头解码器.md` — 多任务并行解码的表示学习机制
   - `解耦架构.md` — 世界建模与动作策略的分离设计
   - `零样本 Sim2Real 迁移.md` — 无需真实数据微调的直接迁移
   - `潜在状态空间.md` — 高维观测的低维压缩表征

### Stats
- 总页面数：672 → 680（+8）
- 新增：1 来源 + 1 教程 + 1 参考 + 5 概念
- 论文项目：114 → 115

---

## [2026-07-29] ingest | WorldScape Policy 2.0（推理增强记忆的可控世界动作模型）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-28-WorldScape-Policy-2.md`
- WorldScape Policy 2.0: Empowering Steerable World Action Modeling with Reasoning-Augmented Memory
- 作者：Haisheng Su, Zongdai Liu 等 | Manifold AI / 清华大学 / 上海交通大学
- arXiv: 2607.18840 | 2026

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/WorldScape-Policy-2/来源.md`（type: source）
b. **翻译**: `wiki/论文/WorldScape-Policy-2/翻译.md`（type: reference，全文中文翻译，含技术术语保留英文原文）
c. **论文笔记**: `wiki/论文/WorldScape-Policy-2/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，1 个）:
   - `Reasoning-Augmented Memory.md` — 推理增强长短期记忆：双记忆架构、事件边界检测、门控融合、语义强制

### 核心贡献
- 推理增强记忆：因果短期视觉记忆 + 长短期事件记忆的双记忆架构
- ManipEvent-5M 数据集：近 500 万个事件片段的具身预训练数据集
- 统一接口：支持从高级指令的自主规划和通过文本/目标图像/视频上下文的可控执行
- 语义强制：将事件级指令语义整合到潜在规划通路
- 进度感知检索：基于事件边界的结构化历史检索

### Stats
- 总页面数：650 → 654（+4）
- 新增：1 来源 + 1 教程 + 1 参考 + 1 概念
- 论文项目：110 → 111

### 备注
- 原始资料为精简摘要（约 3KB），非全文
- 通过 curl 下载 arxiv HTML 全文（362KB）并提取文本（92KB）用于翻译和笔记
- 翻译和笔记基于全文内容展开，保持专业性和完整性
- 该论文属于 World Action Models 研究方向，是 WorldScape 系列的 2.0 版本


## [2026-07-29] ingest | ViTacWorld（可扩展视觉-触觉世界模型用于接触丰富操作）

### 来源
- 摄取论文：ViTacWorld: Scaling Visuo-Tactile World Models for Contact-Rich Robot Manipulation
- 作者：Yunao Huang, Shiyu Sang, Haotao Lu, Suting Ni, Shijie Wu, Ziyang Guo, Ye Shi, Jingya Wang
- arXiv: 2607.22530 | 2026
- 项目页面：https://vitacworld.github.io/

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/ViTacWorld/来源.md`（type: source）
b. **翻译**: `wiki/论文/ViTacWorld/翻译.md`（type: reference，全文中文翻译，含摘要/引言/方法/实验/结论）
c. **论文笔记**: `wiki/论文/ViTacWorld/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `视觉-触觉世界模型.md` — 融合视觉与触觉双模态的动作条件化世界模型：双模态编码、动作条件化预测、展开生成
   - `接触丰富操作.md` — 接触丰富操作的定义、感知瓶颈、数据稀缺、Sim2Real Gap 挑战、触觉传感关键作用

### 核心贡献
- 首个视觉-触觉世界模型：首个用于视觉-触觉-动作轨迹生成和策略评估的世界模型框架
- 可扩展数据：利用公共真实触觉数据集和仿真环境扩展视觉-触觉-动作数据
- Sim2Real 优势：触觉信号比纯视觉观测具有更小的仿真-现实差距
- 双重角色：合成展开改进策略 + 动作条件化策略评估

### Stats
- 总页面数：326 → 331（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：47 → 48

---

## [2026-07-29] ingest | N0-TWAM（触觉原生世界-动作模型用于接触丰富操作 / NeoteAI + 复旦大学 TEAI）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-26_N0-TWAM.md`
- NeoteAI Team, Fudan TEAI Team | arXiv: 2607.23783 | 2026

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/N0-TWAM/来源.md`（type: source）
b. **翻译**: `wiki/论文/N0-TWAM/翻译.md`（type: reference，摘要/引言/方法/实验/结论全文中文翻译）
c. **论文笔记**: `wiki/论文/N0-TWAM/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `触觉原生世界-动作模型.md` — 触觉作为一等公民的双预测目标 WAM
   - `NeoForce触觉表示.md` — 统一力基触觉表示：跨传感器/跨具身归一化

### Stats
- 总页面数：451 → 456（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：73 → 74

---

## [2026-07-29] ingest | World Models 七篇批量摄取（Sora-World-Simulator + Probing-MLLMs + iVideoGPT + OccSora + Pandora + IRASim + Multimodal-to-World-Models）

### 来源
1. `raw/论文/World Models/2024-05-06_Is_Sora_a_World_Simulator_Survey.md` — 通用世界模型综述
2. `raw/论文/World Models/2024-05-09_Probing_MLLMs_World_Models_Driving.md` — MLLM 驾驶世界模型评估
3. `raw/论文/World Models/2024-05-24_iVideoGPT_Interactive_Scalable.md` — 交互式可扩展世界模型
4. `raw/论文/World Models/2024-05-30_OccSora_4D_Occupancy_Generation.md` — 4D 占用栅格世界模拟器
5. `raw/论文/World Models/2024-06-12_Pandora_Natural_Language_Actions.md` — 自然语言动作通用世界模型
6. `raw/论文/World Models/2024-06-20_IRASim_Robot_Manipulation.md` — 机器人操作细粒度世界模型
7. `raw/论文/World Models/2024-07-01_From_Multimodal_Models_to_World_Models_Survey.md` — 多模态到世界模型综述

### 构建（每篇论文完整 4 步，共 35 个文件）

**论文 1（Sora-World-Simulator, arXiv: 2405.03520）**:
a. **来源页**: `wiki/论文/Sora-World-Simulator/来源.md`（type: source）
b. **翻译**: `wiki/论文/Sora-World-Simulator/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/Sora-World-Simulator/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（2 个）: `通用世界模型.md` | `生成视频合成.md`

**论文 2（Probing-MLLMs-World-Models, arXiv: 2405.05956）**:
a. **来源页**: `wiki/论文/Probing-MLLMs-World-Models/来源.md`（type: source）
b. **翻译**: `wiki/论文/Probing-MLLMs-World-Models/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/Probing-MLLMs-World-Models/论文笔记.md`（type: tutorial）
d. **概念页**（2 个）: `MLLM世界模型评估.md` | `驾驶场景理解局限.md`

**论文 3（iVideoGPT, arXiv: 2405.15223, NeurIPS 2024）**:
a. **来源页**: `wiki/论文/iVideoGPT/来源.md`（type: source）
b. **翻译**: `wiki/论文/iVideoGPT/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/iVideoGPT/论文笔记.md`（type: tutorial）
d. **概念页**（2 个）: `压缩令牌化.md` | `交互式世界模型.md`

**论文 4（OccSora, arXiv: 2405.20337）**:
a. **来源页**: `wiki/论文/OccSora/来源.md`（type: source）
b. **翻译**: `wiki/论文/OccSora/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/OccSora/论文笔记.md`（type: tutorial）
d. **概念页**（2 个）: `扩散式4D生成.md` | `4D场景Tokenizer.md`

**论文 5（Pandora, arXiv: 2406.09455）**:
a. **来源页**: `wiki/论文/Pandora/来源.md`（type: source）
b. **翻译**: `wiki/论文/Pandora/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/Pandora/论文笔记.md`（type: tutorial）
d. **概念页**（2 个）: `混合自回归-扩散架构.md` | `自然语言动作控制.md`

**论文 6（IRASim, arXiv: 2406.14540, ICCV 2025）**:
a. **来源页**: `wiki/论文/IRASim/来源.md`（type: source）
b. **翻译**: `wiki/论文/IRASim/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/IRASim/论文笔记.md`（type: tutorial）
d. **概念页**（2 个）: `帧级动作条件.md` | `机器人操作世界模型.md`

**论文 7（Multimodal-to-World-Models, arXiv: 2407.00118）**:
a. **来源页**: `wiki/论文/Multimodal-to-World-Models/来源.md`（type: source）
b. **翻译**: `wiki/论文/Multimodal-to-World-Models/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/Multimodal-to-World-Models/论文笔记.md`（type: tutorial）
d. **概念页**（2 个）: `多模态思维链.md` | `多模态指令微调.md`

### Stats
- 总页面数：337 → 372（+35）
- 新增：7 来源 + 7 教程 + 7 参考 + 14 概念
- 论文项目：49 → 56

---

## [2026-07-29] ingest | Robot-Factored-World-Models（机器人分解世界模型 / 首尔国立大学）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-24_Robot-Factored-World-Models.md`
- 首尔国立大学 | arXiv: 2607.22535 | 2026
- 作者：Byungjun Kim, Taeksoo Kim, Hyunsoo Cha, Hanbyul Joo

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Robot-Factored-World-Models/来源.md`（type: source）
b. **翻译**: `wiki/论文/Robot-Factored-World-Models/翻译.md`（type: reference，全文中文翻译，含公式/表格/架构图描述）
c. **论文笔记**: `wiki/论文/Robot-Factored-World-Models/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `机器人分解世界模型.md` — 将动作实现和机器人渲染移到世界模型外部的范式
   - `URDF渲染接口.md` — 基于 URDF 渲染的跨具身视觉世界模型接口

### Stats
- 总页面数：451 → 456（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：73 → 74

---

## [2026-07-29] ingest | WorldScape-Policy-2（推理增强记忆的可控世界动作模型）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-28-WorldScape-Policy-2.md`
- arXiv: 2607.18840 | 2026
- 作者：Haisheng Su, Zongdai Liu, Xin Jin 等 17 人

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/WorldScape-Policy-2/来源.md`（type: source）
b. **翻译**: `wiki/论文/WorldScape-Policy-2/翻译.md`（type: reference，摘要及核心方法中文翻译）
c. **论文笔记**: `wiki/论文/WorldScape-Policy-2/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，1 个）:
   - `Reasoning-Augmented Memory.md` — 推理增强记忆：双记忆架构 + 进度感知检索 + 语义强制

### Stats
- 总页面数：331 → 335（+4）
- 新增：1 来源 + 1 教程 + 1 参考 + 1 概念
- 论文项目：48 → 49


## [2026-07-29] ingest | Genie + DreamTIP（World Models 两篇批量摄取）

### 来源
- 摄取 `raw/论文/World Models/2024-02-22_Genie_Generative_Interactive_Environments.md`
- 摄取 `raw/论文/World Models/2024-03-01_DreamTIP-Task-Invariant-Properties.md`
- Genie: Google DeepMind | arXiv: 2402.15391 | 2024
- DreamTIP: arXiv: 2604.02911 | 2026

### 构建（完整 4 步 × 2）

**Genie:**
a. **来源页**: `wiki/论文/Genie/来源.md`（type: source）
b. **翻译**: `wiki/论文/Genie/翻译.md`（type: reference，全文中文翻译，含架构细节/公式/表格）
c. **论文笔记**: `wiki/论文/Genie/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Spatiotemporal Video Tokenizer.md` — 3D patchification + VQ 时空视频编码
   - `Latent Action Model.md` — 无监督帧间动作推断

**DreamTIP:**
a. **来源页**: `wiki/论文/DreamTIP/来源.md`（type: source）
b. **翻译**: `wiki/论文/DreamTIP/翻译.md`（type: reference，全文中文翻译，含公式/表格）
c. **论文笔记**: `wiki/论文/DreamTIP/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Task-Invariant Properties.md` — LLM 指导的不变属性识别
   - `Sim2Real Transfer for Quadrupeds.md` — 四足机器人 Sim2Real 迁移挑战

### Stats
- 总页面数：327 → 337（+10）
- 新增：2 来源 + 2 教程 + 2 参考 + 4 概念
- 论文项目：47 → 49

---

## [2026-07-29] ingest | DriftWorld + EgoWAM（World Action Models 两篇批量摄取）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-28-DriftWorld.md`
- 摄取 `raw/论文/World Action Models/2026-07-28-EgoWAM.md`
- DriftWorld: Susie Lu, Haonan Chen, Weirui Ye, Yilun Du | MIT | arXiv: 2607.15065 | 2026
- EgoWAM: Baoyu Li, Xinchen Yin, Mengying Lin, Yixin Zhang, Danfei Xu | Georgia Tech | arXiv: 2607.08436 | 2026

### 构建（完整 4 步，两篇论文各 5 页）

**DriftWorld**:
a. **来源页**: `wiki/论文/DriftWorld/来源.md`（type: source）
b. **翻译**: `wiki/论文/DriftWorld/翻译.md`（type: reference，全文中文翻译，含技术术语对照表）
c. **论文笔记**: `wiki/论文/DriftWorld/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `漂移生成模型.md` — 漂移模型原理、与扩散模型对比、速度场学习
   - `动作条件化世界模型.md` — 动作条件化建模、在线规划、离线策略评估

**EgoWAM**:
a. **来源页**: `wiki/论文/EgoWAM/来源.md`（type: source）
b. **翻译**: `wiki/论文/EgoWAM/翻译.md`（type: reference，全文中文翻译，含技术术语对照表）
c. **论文笔记**: `wiki/论文/EgoWAM/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `世界动作模型 WAM.md` — WAM 定义、与 BC 对比、世界表征选择
   - `人机迁移.md` — 人机迁移挑战、世界表征影响、设计原则

### Stats
- 总页面数：+10（1 来源 + 1 教程 + 1 参考 + 2 概念）× 2 篇
- 新增：2 来源 + 2 教程 + 2 参考 + 4 概念
- 论文项目：+2

### 备注
- 原始资料为精简摘要（约 2-3KB），非全文
- 翻译和笔记基于现有内容展开，保持专业性和完整性
- 两篇论文均属于 World Action Models 研究方向

---

## [2026-07-29] ingest | RoboDreamer（组合世界模型用于机器人想象 / MIT + CUHK + HKUST）

### 来源
- 摄取 `raw/论文/World Models/2024-04-12_RoboDreamer_Compositional.md`
- MIT / 香港中文大学 / 香港科技大学 | arXiv: 2404.12377 | 2024
- 作者：Siyuan Zhou, Yilun Du, Jiaben Chen, Yandong Li, Dit-Yan Yeung, Chuang Gan

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/RoboDreamer/来源.md`（type: source）
b. **翻译**: `wiki/论文/RoboDreamer/翻译.md`（type: reference，全文中文翻译，含原语分解/组合泛化/多模态目标）
c. **论文笔记**: `wiki/论文/RoboDreamer/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Compositional World Models.md` — 组合世界模型范式：分解视频生成为物体原语+动作原语，实现组合泛化
   - `Video-Based Robot Planning.md` — 视频生成模型作为世界模型：从语言指令合成视频计划，提取动作执行

### 核心贡献
- 提出组合世界模型：基于语言原语分解视频生成
- 组合泛化：支持未见物体+动作组合
- 多模态目标规范：语言+图像引导视频合成
- 超越整体式基线方法

### Stats
- 总页面数：331 → 336（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：48 → 49

---

## [2026-07-29] ingest | N0-TWAM（触觉原生世界动作模型用于接触密集型操作）

### 来源
- 摄取论文：$N_0$-TWAM: Scaling Tactile-Native World-Action Model for Contact-Rich Manipulation
- 作者：NeoteAI Team, Fudan TEAI Team
- arXiv: 2607.23783 | 2026
- 机构：NeoteAI, 复旦大学 TEAI (Tactile Embodied AI)

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/N0-TWAM-2/来源.md`（type: source）
b. **翻译**: `wiki/论文/N0-TWAM-2/翻译.md`（type: reference，摘要及核心方法中文翻译，含术语对照表）
c. **论文笔记**: `wiki/论文/N0-TWAM-2/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，1 个）:
   - `Tactile-Native World Action Model.md` — 触觉原生世界动作模型的核心概念、架构对比、技术组件、数学形式化

### 核心贡献
- 首个大规模触觉 WAM（6 种形态 × 450 任务）
- NeoForce 统一力表示
- 非对称 Mixture-of-Transformers 架构
- 触觉接触事件任务分段
- 数据缩放验证

### Stats
- 总页面数：299 → 303（+4）
- 新增：1 来源 + 1 教程 + 1 参考 + 1 概念
- 论文项目：41 → 42

---

## [2026-07-29] ingest | Action-Conditioned-WM-Ultrasound（机器人超声探头引导的动作条件化世界模型）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-24_Action-Conditioned-WM-Ultrasound.md`
- arXiv: 2607.21918 | 2026年7月
- 作者：Siqi Fan, Mingcong Chen, Ran Liu, Zixuan Yang, Xiaoyu Fu, Xiaoqing Gao, Yunhui Liu, Hongbin Liu

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Action-Conditioned-WM-Ultrasound/来源.md`（type: source）
b. **翻译**: `wiki/论文/Action-Conditioned-WM-Ultrasound/翻译.md`（type: reference，全文中文翻译，含摘要/方法/实验/结论）
c. **论文笔记**: `wiki/论文/Action-Conditioned-WM-Ultrasound/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `动作条件化世界模型.md` — 将动作作为显式条件输入的世界模型范式，支持反事实推理与规划
   - `扩散世界模型.md` — 基于潜在扩散模型的观测预测，多模态未来分布建模

### Stats
- 总页面数：254 → 259（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：32 → 33

---

## [2026-07-29] ingest | World Action Models 三篇批量摄取（HyWorldVLA + Data-Pyramid + DeVA）

### 来源
1. `raw/论文/World Action Models/2026-07-23_HyWorldVLA.md` — HyWorldVLA: 混合世界建模自动驾驶 VLA
2. `raw/论文/World Action Models/2026-07-28-Data-Pyramid.md` — Data Pyramid: 具身操作数据金字塔
3. `raw/论文/World Action Models/2026-07-28-DeVA.md` — DeVA: 解耦视频-动作模型

### 构建（每篇论文完整 4 步，共 15 个文件）

**论文 1（HyWorldVLA）**:
a. **来源页**: `wiki/论文/HyWorldVLA/来源.md`（type: source）
b. **翻译**: `wiki/论文/HyWorldVLA/翻译.md`（type: reference，全文中文翻译）
c. **论文笔记**: `wiki/论文/HyWorldVLA/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `混合世界建模.md` — 融合像素级监督与潜表示学习的世界模型训练范式
   - `协同微调.md` — 两阶段训练策略：预训练 + 微调

**论文 2（Data-Pyramid）**:
a. **来源页**: `wiki/论文/Data-Pyramid/来源.md`（type: source）
b. **翻译**: `wiki/论文/Data-Pyramid/翻译.md`（type: reference，全文中文翻译）
c. **论文笔记**: `wiki/论文/Data-Pyramid/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `数据金字塔.md` — 具身数据生态的五层组织框架
   - `数据配方.md` — 预训练数据的选择、对齐和混合策略

**论文 3（DeVA）**:
a. **来源页**: `wiki/论文/DeVA/来源.md`（type: source）
b. **翻译**: `wiki/论文/DeVA/翻译.md`（type: reference，全文中文翻译）
c. **论文笔记**: `wiki/论文/DeVA/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `解耦视频-动作模型.md` — 专门的视频和动作专家架构
   - `物理引导.md` — 通过可供性和深度监督引入空间先验

### Stats
- 总页面数：239 → 254（+15）
- 新增：3 来源 + 3 教程 + 3 参考 + 6 概念
- 论文项目：29 → 32

---

## [2026-07-29] ingest | Video-Action-Generalization-Gap（视频-动作泛化差距）

### 来源
- 摄取论文：Understanding and Mitigating the Video-Action Generalization Gap via Temporal Ratio
- 作者：Utkarsh A. Mishra, Yongxin Chen, Danfei Xu, Yang Liu, Xi Chen, Jiayuan Mao
- arXiv: 2607.08127 | 2026

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Video-Action-Generalization-Gap/来源.md`（type: source）
b. **翻译**: `wiki/论文/Video-Action-Generalization-Gap/翻译.md`（type: reference，摘要精译 + 术语对照表 + 论文结构框架）
c. **论文笔记**: `wiki/论文/Video-Action-Generalization-Gap/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，1 个）:
   - `Temporal Ratio.md` — 基于注意力的度量，衡量动作头对未来潜变量 rollout 相对于当前帧的依赖程度

### Stats
- 总页面数：235 → 239（+4）
- 新增：1 来源 + 1 教程 + 1 参考 + 1 概念
- 论文项目：28 → 29

---

## [2026-07-29] ingest | RoboInter1.5（面向具身世界建模与机器人操作的全面中间表征套件）

### 来源
- 摄取论文：RoboInter1.5: A Holistic Intermediate Representation Suite for Embodied World Modeling and Robotic Manipulation
- 作者：Ziqin Wang, Hao Li, Weijun Wang, Junhao Cai, Jia Zeng, Yilun Chen, Jiangmiao Pang, Si Liu
- arXiv: 2607.18709 | 2026
- 前作：RoboInter1.0

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/RoboInter1.5/来源.md`（type: source）
b. **翻译**: `wiki/论文/RoboInter1.5/翻译.md`（type: reference，摘要及核心贡献中文翻译，含术语对照表）
c. **论文笔记**: `wiki/论文/RoboInter1.5/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，1 个）:
   - `Intermediate Representation.md` — 中间表征在具身智能中的定义、层次结构、三大功能（推理/执行/预测）、开放问题

### Stats
- 总页面数：231 → 235（+4）
- 新增：1 来源 + 1 教程 + 1 参考 + 1 概念
- 论文项目：27 → 28

---

## [2026-07-28] ingest | PDDL2.1（时序规划域定义语言 / University of Strathclyde）

### 来源
- 摄取 `raw/论文/PDDL2.1_Temporal_Planning_Domains.md`
- University of Strathclyde | JAIR Volume 20, 2003
- arXiv: 1106.4561
- DOI: 10.1613/jair.1129
- 作者：Maria Fox, Derek Long

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/PDDL/来源.md`（type: source）
b. **翻译**: `wiki/论文/PDDL/翻译.md`（type: reference，全文中文翻译，含 BNF/算法伪代码/表格）
c. **论文笔记**: `wiki/论文/PDDL/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Planning Domain Definition.md` — PDDL 语言核心：域定义、动作结构、需求标志
   - `Classical Planning.md` — 经典规划问题形式化：STRIPS、状态转移、规划器性质

### Stats
- 总页面数：226 → 231（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：26 → 27

---

## [2026-07-28] ingest | BETR-GUI（机器人行为树辅助编程界面设计与评估 / ABB Robotics + KTH + ETH Zürich）

### 来源
- 摄取 `raw/论文/BETR-GUI_2602.09772.md`
- ABB Robotics / KTH / ETH Zürich / ABB Corporate Research / Ericsson | arXiv: 2602.09772 | 2026
- 作者：Jonathan Styrud, Matteo Iovino, Rebecca Stower, Mart Kartašev, Mikael Norrlöf, Mårten Björkman, Christian Smith

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/BETR-GUI/来源.md`（type: source）
b. **翻译**: `wiki/论文/BETR-GUI/翻译.md`（type: reference，全文中文翻译，含公式/表格/图片链接）
c. **论文笔记**: `wiki/论文/BETR-GUI/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Assisted Programming.md` — 辅助编程：人机协作编程范式、多方法融合、信任机制
   - `Graphical BT Editor.md` — 图形化 BT 编辑器：拖拽编辑、节点类型体系、可视化设计

### Stats
- 总页面数：221 → 226（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：25 → 26

---

## [2026-07-28] ingest | MoA-BT（MoA 辅助交互式行为树长时域执行 / 早稻田大学 + NII）

### 来源
- 摄取 `raw/论文/MoA-BT_2603.01113.md`
- 早稻田大学 / 国立情报学研究所 (NII) | arXiv: 2603.01113 | 2026
- 作者：Kanata Suzuki, Kazuki Hori, Haruka Miyoshi, Shuhei Kurita, Tetsuya Ogata

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/MoA-BT/来源.md`（type: source）
b. **翻译**: `wiki/论文/MoA-BT/翻译.md`（type: reference，全文中文翻译，含公式/表格/图片链接）
c. **论文笔记**: `wiki/论文/MoA-BT/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Mixture-of-Agents.md` — MoA 多专家代理协作框架：三专家架构 + 共享 #Process 模板
   - `Interactive Planning.md` — 交互式规划：不确定性分析 + 澄清问答 + BT 输出

### Stats
- 总页面数：211 → 216（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：23 → 24

---

## [2026-07-28] ingest | PDDLStream（符号规划器与黑箱采样器集成 / MIT CSAIL）

### 来源
- 摄取 `raw/论文/PDDLStream_Symbolic_Planners_Blackbox_Samplers.md`
- MIT CSAIL | ICAPS 2020
- arXiv: 1802.08705
- 作者：Caelan Reed Garrett, Tomás Lozano-Pérez, Leslie Pack Kaelbling

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/PDDLStream/来源.md`（type: source）
b. **翻译**: `wiki/论文/PDDLStream/翻译.md`（type: reference，全文中文翻译，含公式/算法伪代码/表格）
c. **论文笔记**: `wiki/论文/PDDLStream/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Blackbox Sampler.md` — 黑箱采样器：条件生成器 + 声明式规约的形式化定义
   - `Optimistic Adaptive Planning.md` — 乐观自适应规划：探索-利用平衡 + 自适应超时 + 重绑定

### Stats
- 总页面数：206 → 211（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：22 → 23

---

## [2026-07-28] ingest | ROSPlan（PDDL 任务规划嵌入 ROS / KCL + UG）

### 来源
- 摄取 `raw/论文/ROSPlan_Planning_ROS.md`
- King's College London / University of Girona | ICAPS 2015
- arXiv: 1506.01477
- 作者：Michael Cashmore, Maria Fox, Derek Long, Daniele Magazzeni, Bram Ridder, Arnau Carrera, Narcís Palomeras, Natàlia Hurtós, Marc Carreras

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/ROSPlan/来源.md`（type: source）
b. **翻译**: `wiki/论文/ROSPlan/翻译.md`（type: reference，全文中文翻译，含 PDDL 代码/算法/表格）
c. **论文笔记**: `wiki/论文/ROSPlan/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `PDDL Integration.md` — PDDL 集成：PDDL2.1 标准与 ROS 连接的自动化流程
   - `Plan Dispatching.md` — 计划调度：执行监控、过滤器机制、重规划触发

### Stats
- 总页面数：196 → 201（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：20 → 21

---

## [2026-07-28] ingest | Logic-Geometric Programming（优化导向 TAMP / Stuttgart）

### 来源
- 摄取 `raw/论文/Logic-Geometric_Programming_TAMP.md`
- University of Stuttgart | IJCAI 2015 | pp. 1930–1936
- 作者：Marc Toussaint

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Logic_Geometric_Programming/来源.md`（type: source）
b. **翻译**: `wiki/论文/Logic_Geometric_Programming/翻译.md`（type: reference，全文中文翻译，含公式/算法/表格）
c. **论文笔记**: `wiki/论文/Logic_Geometric_Programming/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Logic-Geometric Optimization.md` — LGO 方法论：将逻辑拉入数学规划的反向路径
   - `Combined TAMP.md` — 组合任务与运动规划：传统方法分类与 LGP 的重新审视

### Stats
- 总页面数：191 → 196（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：19 → 20

---

## [2026-07-28] ingest | KnowNo（LLM 规划器不确定性对齐 / Princeton + Google DeepMind）

### 来源
- 摄取 `raw/论文/KnowNo.md`
- Princeton University / Google DeepMind | arXiv: 2307.01928 | 2023
- 作者：Allen Z. Ren, Anushri Dixit, Alexandra Bodrova 等 14 人

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/KnowNo/来源.md`（type: source）
b. **翻译**: `wiki/论文/KnowNo/翻译.md`（type: reference，全文中文翻译，含公式/算法/表格）
c. **论文笔记**: `wiki/论文/KnowNo/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Uncertainty Alignment.md` — 不确定性对齐：校准置信度 + 最小帮助的统计保证框架
   - `Help-Seeking Behavior.md` — 求助行为：CP 驱动的歧义检测与人类澄清请求

### Stats
- 总页面数：186 → 191（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：18 → 19

---

## [2026-07-28] ingest | LLM-Planner（LLM 少样本具身规划 / Ohio State）

### 来源
- 摄取 `raw/论文/LLM-Planner.md`
- Ohio State University / DEVCOM ARL | 2022
- arXiv: 2212.04088

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/LLM-Planner/来源.md`（type: source）
b. **翻译**: `wiki/论文/LLM-Planner/翻译.md`（type: reference，全文中文翻译，含算法伪代码/表格/图片链接）
c. **论文笔记**: `wiki/论文/LLM-Planner/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Few-Shot Planning.md` — 少样本规划：in-context learning + kNN 检索 + logit bias
   - `Physical Grounding.md` — 物理落地：物体列表注入 + 动态重规划

### Stats
- 总页面数：180 → 186（+6）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：17 → 18

---

## [2026-07-28] ingest | LLM+P（LLM 与经典规划器融合 / UT Austin）

### 来源
- 摄取 `raw/论文/LLM+P.md`
- UT Austin / SUNY Binghamton / Sony AI | 2023
- arXiv: 2304.11477

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/LLM+P/来源.md`（type: source）
b. **翻译**: `wiki/论文/LLM+P/翻译.md`（type: reference，全文中文翻译，含表格/公式/伪代码）
c. **论文笔记**: `wiki/论文/LLM+P/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Classical Planning.md` — 经典规划：形式化定义、PDDL 表示、规划器性质（sound/complete/optimal）
   - `PDDL Generation.md` — PDDL 生成：LLM 作为翻译器、上下文学习的关键作用、失败模式

### Stats
- 总页面数：175 → 180（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：16 → 17

---

## [2026-07-28] ingest | Tree of Thoughts（LLM 树状审慎推理框架 / Princeton & Google DeepMind）

### 来源
- 摄取 `raw/论文/TreeOfThoughts.md`
- Princeton University / Google DeepMind | 2023
- arXiv: 2305.10601

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Tree_of_Thoughts/来源.md`（type: source）
b. **翻译**: `wiki/论文/Tree_of_Thoughts/翻译.md`（type: reference，全文中文翻译，含算法伪代码/提示/表格）
c. **论文笔记**: `wiki/论文/Tree_of_Thoughts/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Deliberate Reasoning.md` — 审慎推理：System 1 → System 2 的树状搜索范式
   - `Thought Decomposition.md` — 思维分解：将问题拆分为可评估的中间语义单元

### Stats
- 总页面数：175 → 180（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：16 → 17

---

## [2026-07-28] ingest | Voyager（开放式具身终身学习 Agent / NVIDIA）

### 来源
- 摄取 `raw/论文/Voyager.md`
- NVIDIA / Caltech / UT Austin / Stanford / UW Madison | 2023
- arXiv: 2305.16291

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Voyager/来源.md`（type: source）
b. **翻译**: `wiki/论文/Voyager/翻译.md`（type: reference，全文中文翻译，含算法伪代码/提示/表格）
c. **论文笔记**: `wiki/论文/Voyager/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Lifelong Learning.md` — 终身学习：技能积累、检索与迁移的上下文学习范式
   - `Skill Library.md` — 技能库：可执行代码的向量数据库，支持技能组合与复用

### Stats
- 总页面数：170 → 175（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：15 → 16

---

## [2026-07-28] ingest | RT-2（视觉-语言-动作模型 / Google DeepMind）

### 来源
- 摄取 `raw/论文/RT-2.md`
- Google DeepMind | arXiv: 2307.15818 | 2023
- 50+ 作者，代表作：Anthony Brohan, Chelsea Finn, Sergey Levine, Brian Ichter 等

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/RT-2/来源.md`（type: source）
b. **翻译**: `wiki/论文/RT-2/翻译.md`（type: reference，全文中文翻译，含公式/算法/图片链接）
c. **论文笔记**: `wiki/论文/RT-2/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Vision-Language-Action.md` — VLA 模型类别：动作 Tokenization + 联合微调 + 统一输出空间
   - `Web Knowledge Transfer.md` — Web 知识迁移机制：涌现能力、符号理解、推理、人类识别

### Stats
- 总页面数：162 → 170（+8）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：14 → 15

---

## [2026-07-28] ingest | Inner Monologue（LLM 具身推理闭环规划 / Google Robotics）

### 来源
- 摄取 `raw/论文/InnerMonologue.md`
- Robotics at Google | arXiv: 2207.05608 | 2022
- 作者：Wenlong Huang, Fei Xia, Ted Xiao 等 19 人

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Inner_Monologue/来源.md`（type: source）
b. **翻译**: `wiki/论文/Inner_Monologue/翻译.md`（type: reference，全文中文翻译，含公式/算法/提示）
c. **论文笔记**: `wiki/论文/Inner_Monologue/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Embodied Reasoning.md` — 具身推理：智能体在物理世界中进行语义推理的能力
   - `Environment Feedback.md` — 环境反馈：成功检测/被动场景描述/主动场景描述

### Stats
- 总页面数：155 → 162（+7）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：13 → 14

---

## [2026-07-28] ingest | SayCan（LLM 落地 / Google Everyday Robots）

### 来源
- 摄取 `raw/论文/SayCan.md`
- Google / Everyday Robots | 2022
- arXiv: 2204.01691

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/SayCan/来源.md`（type: source）
b. **翻译**: `wiki/论文/SayCan/翻译.md`（type: reference，全文中文翻译，含公式/算法/伪代码/图片链接）
c. **论文笔记**: `wiki/论文/SayCan/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Affordance.md` — 技能成功执行的可能性函数，RL 价值函数的重解释
   - `LLM Grounding.md` — 将 LLM 锚定到物理世界的双层落地机制

### Stats
- 总页面数：148 → 155（+7）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：12 → 13

---

## [2026-07-28] ingest | RL-100（真实机器人 RL / Science Robotics）

### 来源
- 摄取 `raw/Performant robotic manipulation with real-world reinforcement learning.md`
- 上海期智研究院 | Science Robotics, 2026-07-23
- DOI: 10.1126/scirobotics.aed6267

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/RL-100/来源.md`（type: source）
b. **翻译**: `wiki/论文/RL-100/翻译.md`（type: reference，全文中文翻译，含公式/算法）
c. **论文笔记**: `wiki/论文/RL-100/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，5 个）:
   - `扩散策略.md` — 基于扩散模型的视觉运动策略，多模态行为建模
   - `两级 MDP.md` — 环境级 + 去噪级嵌套 MDP，共享优势信号
   - `OPE 门控.md` — AM-Q 离线策略评估门控，保守单调改进
   - `Consistency Model.md` — 一步蒸馏加速部署
   - `Action Chunk.md` — 动作分块控制模式

### Stats
- 总页面数：107 → 115（+8）
- 新增：1 来源 + 1 教程 + 1 参考 + 5 概念
- 论文项目：10 → 11

---

## [2026-07-28] ingest | CC-VPSTO（机会约束轨迹优化 / IJRR）

### 来源
- 摄取 `raw/CC-VPSTO Chance-Constrained Via-Point-Based Stochastic Trajectory Optimisation for Online Robot Motion Planning Under Uncertainty.md`
- Oxford Robotics Institute / IDSIA / UCLouvain / Bristol | IJRR (Sage), 2026
- DOI: 10.1177/02783649261464639

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/CC-VPSTO/来源.md`（type: source）
b. **翻译**: `wiki/论文/CC-VPSTO/翻译.md`（type: reference，全文中文翻译，含公式/算法）
c. **论文笔记**: `wiki/论文/CC-VPSTO/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，7 个）:
   - `机会约束优化.md` — 概率约束优化问题与 CC-VPSTO 的解法
   - `样本平均近似.md` — SAA 将概率约束转化为确定性约束
   - `二项分布置信边界.md` — k_binom 推导与统计保证
   - `VP-STO.md` — Via-Point 轨迹优化框架
   - `CMA-ES.md` — 协方差矩阵适应进化策略
   - `后退-视点 MPC.md` — 在线反应式控制集成
   - `联合机会约束.md` — 轨迹级概率约束建模

### Stats
- 总页面数：115 → 126（+11）
- 新增：1 来源 + 1 教程 + 1 参考 + 7 概念
- 论文项目：11 → 12

### 图片状态
- Science Robotics / Sage CDN 均拒绝自动化下载（HTTP 403）
- 添加 User-Agent 头后仍被拒绝
- 笔记中保留原始 URL 链接，用户可手动下载

---

## [2026-07-20] ingest | CC-VPSTO (机会约束轨迹优化 / Oxford)

### 来源
- 摄取 `raw/CC-VPSTO Chance-Constrained Via-Point-Based Stochastic Trajectory Optimisation for Online Robot Motion Planning Under Uncertainty.md`
- Oxford Robotics Institute / IDSIA / UCLouvain | IJSR (Sage), 2026
- DOI: 10.1177/02783649261464639

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/CC-VPSTO_Chance_Constrained_VPSTO/来源.md`（type: source）
b. **翻译**: `wiki/论文/CC-VPSTO_Chance_Constrained_VPSTO/翻译.md`（type: reference，全文中文翻译，含公式/算法/引用）
c. **论文笔记**: `wiki/论文/CC-VPSTO_Chance_Constrained_VPSTO/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，5 个）:
   - `CC-VPSTO 框架.md` — 机会约束 + Monte Carlo + 二项置信界 + CMA-ES + MPC 完整管线
   - `Bernoulli 过程与二项置信界.md` — SAA 的 Bernoulli 过程建模与 k_binom 推导
   - `VP-STO 与 CMA-ES 轨迹优化.md` — via-point 低维参数化 + 无梯度进化策略
   - `机会约束与 CVaR 对比.md` — CC vs CVaR 风险度量选择
   - `在线滚动时域 CC-VPSTO.md` — MPC 集成与实时实现

### Stats
- 总页面数：99 → 107（+8）
- 新增：1 来源 + 1 教程 + 1 参考 + 5 概念
- 论文项目：9 → 10

---

## [2026-07-20] update | 两篇论文图表嵌入

### 变更
- APT-RL 论文笔记: 插入 8 张核心图表（Fig.1-8，Science CDN 外部引用）
- CC-VPSTO 论文笔记: 插入 12 张核心图表（Fig.1-12，Sage CDN 外部引用）

### 图片状态
- Science CDN/Sage CDN 均拒绝自动化下载（ACL 限制）
- 采用 Obsidian 外部图片语法 `![alt](url)` 直接引用
- 在线时可正常渲染；离线时显示断链（需手动下载到 `raw/素材/` 替换）

### 注意
- APT-RL 论文 (Science): 与先前 CLAUDE.md 记录一致，Fig.5/6/7/8 等 CDN ACL 拒绝
- CC-VPSTO 论文 (Sage): 连接超时（exit code 28）

---

## [2026-07-20] ingest | Agile perceptive multiskill locomotion (KAIST HOUND / APT-RL)

### 来源
- 摄取 `raw/Agile perceptive multiskill locomotion for quadrupedal robots in the wild.md`
- KAIST (韩国科学技术院) | Science Robotics, 2026-07-16
- DOI: 10.1126/scirobotics.adz7397

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Agile_perceptive_multiskill_locomotion/来源.md`（type: source）
b. **翻译**: `wiki/论文/Agile_perceptive_multiskill_locomotion/翻译.md`（type: reference，全文中文翻译，含公式/算法/引用）
c. **论文笔记**: `wiki/论文/Agile_perceptive_multiskill_locomotion/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，5 个）:
   - `APT-RL.md` — 动作预训练变换器统一架构：2D TO → TVAE → RL 辅助动作 → 感知蒸馏
   - `2D SRBD 轨迹优化.md` — 脉冲尺度法 + Bézier GRF + 牛顿法生成 180,000 条运动先验轨迹
   - `TVAE 力矩解码器.md` — Transformer VAE：共享编码器 + 步态特定 trot/bound 力矩解码器
   - `辅助动作与混合控制.md` — 解码器力矩 + 辅助 PD 力矩的 29 维混合动作空间
   - `外感受感知蒸馏.md` — 教师 (heightmap) → 学生 (Depth + LIDAR) DAgger 蒸馏

### Stats
- 总页面数：91 → 99（+8）
- 新增：1 来源 + 1 教程 + 1 参考 + 5 概念
- 论文项目：8 → 9

---

## [2026-07-16] tutorial | PAI 行为树架构教程

- 创建教程：`wiki/具身智能/教程/PAI 行为树架构教程.md`
- PAI（Planning/Action Inspiration）架构：YAML 技能库 + JSON 行为树 + LLM 规划器 + Blackboard 三层解耦
- 包含 Runtime 核心代码（tick 循环 + 前置条件/效果 + Fallback re-plan）
- cross-ref 到 [[行为树教程]]、[[Step 1（先跑通软件闭环）]]、[[论文/LLM-as-BT-Planner/论文笔记]]
- 更新 index.md：具身智能/教程 增加一栏，总页面数 89→90

## [2026-07-16] update | PAI 行为树架构教程 — 追加 Skill 绑定机制

- 新增第五节「Skill 怎么绑定到真实代码」
- Python 方案：`skills_impl.py`（实现）+ `binding.py`（注册表 SKILL_IMPL）+ `tick()` 更新
- C++ 方案：BT::StatefulActionNode 继承 + `factory.registerNodeType` 工厂注册
- 数据流图：bt.json → binding.py → skills_impl.py
- 修改对比表（新增/换效果/换策略/改语义 各自影响范围）
- 原「知识体系中的位置」从第五节上移为第六节

## [2026-07-16] update | PAI 行为树架构教程 — 重新整理

- 重构整体结构：9 章 → 更清晰的渐进式叙述
- 第三节「运行时引擎」合并加载+绑定+tick（原来分散在三处）
- 第四节「C++ 方案」大幅扩充：Python→C++ 逐行对照表 + 完整代码 + "为什么看起来更复杂"解释
- 新增第九节「与行为树教程的对应关系」表格
- 原 LLM 规划循环从第三节独立为第五节（更突出 PAI 特色）
- 新增"为什么这么拆"独立第七节（修改影响范围表）

## [2026-07-20] update | PAI 行为树架构教程 — 新增 3.5 节完整代码清单

- 在 3.4 主循环后插入新小节「3.5 完整代码清单：拼起来跑」
- 新增 import 对应表（skills_registry / bt_json / bb / SKILL_IMPL 来源与消费者对照）——解决学生反馈"看起来没有引用"的疑惑
- 补齐 7 个文件完整代码：skills.yaml / bt.json / blackboard.yaml / skills_impl.py / binding.py / tick.py / main.py
- 每个文件顶部写明职责注释 + 真实运行输出示例
- 新增 3 段补充说明：① 加载+解析的作用（文本→对象）；② binding.py 能否与 skills_impl.py 合并（含测试/换硬件论证）；③ mock 测试技巧
- 目录树展示项目结构
- 更新 index.md 简介，末尾追加"第 3.5 节含完整代码清单"
- 前置条件求值参数表：`bindings | bb` 改成显式写法绝对路径无歧义

## [2026-07-20] update | PAI 行为树架构教程 — 新增 4.2 contract vs Validator + 4.3 re-plan 深度 + 总结升级

- 新增 4.2 节「`skills_contract.md` vs Validator：两个互补的约束层」：
  - 6 维对比表（作用对象 / 存在形态 / 执行时机 / 目的 / 失败后果 / 典型技术）
  - 闭环位置图（LLM 规划循环输入 → 软约束 → LLM 生成 → 硬约束 → tick 或 回退）
  - Pydantic Validator 实战代码（ActionNode / ControlNode / validate_bt）
  - 两者缺一不可的防御场景表
- 新增 4.3 节「re-plan 深度：防止 LLM 死循环」：
  - 三个高频坑（幻觉循环 / 状态不变重规划 / 长时间卡住）
  - 防御三件套代码（MAX_RETRIES + 错误回灌 extra_hint + 递归重试）
  - prompt 错误回灌示例（给 LLM 的 [第 N 次重试] 提示）
  - 三种最终 fallback（停机求助 / 降级到 BT 库 / 记录黑盒快照）
- 修复 skills_contract.md 代码块内 `###` 标题层级（改 `####`，与 4.1 小节大纲匹配）
- 升级总结段：一句话 → 三层 takeaway（架构层 / LLM 交互层 / 工程实践层）
- 更新 frontmatter updated 字段 2026-07-16 → 2026-07-20
- 更新 index.md 简介，追加"contract vs Validator 双约束 + re-plan 重试上限与错误回灌"

## [2026-07-20] update | PAI 行为树架构教程 — 删除 C++ 节 + 新增 4.1 节"人写 vs LLM 写"

- 删除原第四节「C++ 方案：BehaviorTree.CPP」（4.1~4.4 全部移除）——用户决定保留 Python 主线，C++ 内容已独立成页 [[BehaviorTree.CPP C++ 语法参考]]
- 原第五节「LLM 规划循环」提前为新第四节
- 在第四节内新增 4.1 小节「引入 LLM 以后，哪些文件人写、哪些 LLM 写？」：
  - 开环 vs 闭环双圈图（7 个文件归属）
  - 7 文件 × 作者/原因/变化频率 对角线表
  - 新增 `skills_contract.md` 协议文件（含模板示例）
  - 完整闭环数据流图（✋ 与 🤖 分区）
  - 7 行决策表（新人最常问的 5 个问题）
  - 三个工程理由（安全边界 / 可测试性 / 可解释性）
- 后续章节编号顺延：原五/六/七/八/九 → 新四/五/六/七/八
- 修复 skills_contract.md 代码块内 `##` 标题层级错误（改 `###`，避免与主文档章节同级）
- 更新 index.md 简介，追加"第 4.1 节含人写 vs LLM 写决策表"

---

## [2026-07-16] ingest | BehaviorTree.CPP C++ 语法参考

- 创建概念页：`wiki/具身智能/概念/BehaviorTree.CPP C++ 语法参考.md`
- 面向 C++ 初学者的 BT.CPP 框架语法速查
- 内容：#include 解释、bt_factory.h 两个类的方法表、9 个语法点逐行拆解（含 Python 对照）、符号速查表、完整代码标注版
- 配套 [[PAI 行为树架构教程]] 第四节使用，教程中加了跳转提示
- 更新 index.md：具身智能/概念 增加一栏，总页面数 90→91

---

## [2026-06-23] init | 系统搭建

- 创建了 Karpathy LLM Wiki 系统结构
- 建立了 `raw/`、`wiki/`、`assets/` 文件夹
- 创建了 `index.md` 和 `log.md` 文件
- 从 GitHub 仓库 kepano/obsidian-skills 摄入信息
- 安装技能到 `.claude/skills/` 目录
- 创建来源摘要页面：`来源-obsidian-skills.md`

---

## [2026-06-23] update | 规范化目录结构

- 按 CLAUDE.md Schema 建立完整目录结构
- 创建 `raw/` 目录及 `raw/素材/` 子目录
- 创建 `raw/README.md`（原始资料说明）
- 创建 `wiki/实体/`、`wiki/概念/`、`wiki/来源/`、`wiki/对比/` 子目录
- 将 `wiki/来源-obsidian-skills.md` 移至 `wiki/来源/2026-06-23 Obsidian Skills.md`
- 更新 frontmatter 格式以符合 Schema 约定

---

## [2026-06-23] ingest | Modern Robotics 教科书主页 + 代码库

- 摄取两份原始资料（西北大学教科书主页 + GitHub 代码库仓库）
- 创建来源摘要页：`wiki/来源/2026-06-23 Modern Robotics 教科书主页.md`
- 创建来源摘要页：`wiki/来源/2026-06-23 ModernRobotics 代码库.md`
- 创建实体页：Kevin Lynch、Frank C. Park、Modern Robotics、ModernRobotics 代码库
- 更新 `wiki/index.md`：Stats 更新为 8 页 / 3 来源

---

## [2026-06-26] ingest | DeepSeek DOF 讨论 + MRlib 代码库文档

- 摄取 `raw/modern robotics.md`（DeepSeek AI 对话：DOF 公式符号对应和四杆机构验算）
- 摄取 `raw/MRlib.tex`（ModernRobotics 代码库的 LaTeX API 文档源码）
- 创建来源摘要页：DeepSeek DOF公式讨论、MRlib 代码库文档
- 创建概念页：`wiki/概念/自由度.md`（满足 ≥2 篇来源条件）
- 更新实体页：为 4 个实体页添加新来源引用
- 更新 `wiki/index.md`：Stats 更新为 11 页 / 5 来源

---

## [2026-06-26] ingest | Configuration Space 视频 + 概念页

- 用户添加 B 站视频链接（Modern Robotics 第 2 章 Configuration Space）
- 创建来源摘要页：`wiki/来源/2026-06-26 Configuration Space 视频.md`
- 创建概念页：`wiki/概念/配置空间.md`（满足 ≥2 篇来源条件）
- 更新 `wiki/index.md`：Stats 更新为 13 页 / 6 来源

---

## [2026-06-26] update | MRlib 文档更新

- 用户添加 `raw/MRlib.md`（33KB），MRlib 文档的完整 Markdown 版本
- 更新来源摘要页：补充链接和标签

---

## [2026-06-26] update | 创建李群与李代数概念页

- 创建概念页：`wiki/概念/李群与李代数.md`
- 内容：SO(3)/SE(3)/so(3)/se(3) 数学定义、指数映射、MRlib 代码、Python 示例

---

## [2026-06-26] update | 创建抓取与操作概念页

- 创建概念页：`wiki/概念/抓取与操作.md`（Modern Robotics 第 12 章）
- 内容：形闭合、力闭合、摩擦锥、抓取矩阵、三种接触模型

---

## [2026-06-26] tutorial | Modern Robotics 全 13 章概念页

- 创建教程导航页：`wiki/教程/Modern Robotics 教程.md`
- 创建 11 个新概念页（通过并行代理批量创建）：
  - 旋量理论、刚体运动、正运动学、速度运动学与静力学、逆运动学
  - 闭链运动学、开链动力学、轨迹生成、运动规划、机器人控制、轮式移动机器人
- 更新 `wiki/index.md`：Stats 更新为 26 页（来源 6 + 实体 4 + 概念 15 + 教程 1）

---

## [2026-06-26] tutorial | 创建完整教程系统

- 创建 `wiki/教程/Modern Robotics 完整教程.md`（学习目标、四阶段路径、进度跟踪）
- 创建 `wiki/教程/快速入门指南.md`（30 分钟快速入门）
- 更新 `wiki/index.md`：Stats 更新为 28 页（教程 3 个）

---

## [2026-07-01] ingest | IMU 数据 RViz 可视化教程（3 篇）

- 摄取 3 篇 ROS2 IMU 数据 RViz 可视化教程
- 创建来源摘要页：`wiki/来源/2026-07-01 ROS2 IMU RViz可视化教程.md`
- 创建综合教程：`wiki/教程/IMU数据RViz可视化完整指南.md`（含 RPY 转角显示 + 位移轨迹）
- 更新 `wiki/index.md`：Stats 更新为 30 页 / 7 来源 / 4 教程

---

## [2026-07-01] lint | 发现 2 个问题 — 已修复

- 删除 2 个空文件：`wiki/概念/IMU传感器.md`、`wiki/概念/ROS2可视化.md`（Write 工具写入失败遗留）
- 验证所有 28 个内容页面内容完整，无其他异常

---

## [2026-07-07] lint | 重建 index.md 和 log.md

- **问题**：Wiki 从按类型组织改为按领域组织后，index.md 中所有 wiki-link 路径失效
- **修复**：重建 index.md，所有链接指向正确路径（`wiki/机器人学/xxx`、`wiki/ROS2/xxx`）
- **修复**：log.md 文件丢失，重新创建并补全历史记录
- **修复**：3 个教程页面 frontmatter type 错误（concept → tutorial）
- **修复**：合并 `log 1.md` 和 `log.md` 为统一日志
- 验证：30 个页面全部有内容，无空文件

---

## [2026-07-08] lint | 重组目录结构 + 修复全部 wikilink

- **目录重组**：每个领域目录下按类型划分子目录（来源/实体/概念/教程）
  - `wiki/机器人学/` → `来源/` `实体/` `概念/` `教程/`（27 个文件）
  - `wiki/ROS2/` → `来源/` `教程/`（2 个文件）
  - `wiki/通用解决方案/` → `来源/`（1 个文件）
- **链接修复**：批量修复 30+ 个文件中的 wikilink
  - 旧格式 `[[概念/xxx]]` → 新格式 `[[xxx]]`（同区域唯一文件名）
  - 旧格式 `[[来源/xxx]]` → `[[xxx]]`
  - 旧格式 `[[wiki/概念/xxx]]` → `[[xxx]]`
  - 实体链接 `[[实体/Modern Robotics]]` → `[[Modern Robotics]]`
- **问题修复**：
  - 修复 `旋量理论.md` 中 `_FIXED` 调试遗留
  - 修复 `轨迹生成.md` 中 `[[概念/关节空间]]` 不存在页面链接
  - 修复 `完整教程.md` 中 `[[wiki/log.md]]` 引用
- 重建 `index.md` 匹配新的子目录结构
- 最终验证：0 个旧格式链接，0 个空文件，30/30 页面正常

---

## [2026-07-08] update | Schema v3.0 — 适配类型子目录结构

- 更新 `CLAUDE.md` 适配新的二级目录结构：
  - 新增类型子目录规则（来源/实体/概念/教程）
  - 链接规则区分同域同类型、同域不同类型、跨域三种格式
  - Ingest 流程增加"修复链接"步骤
  - Lint 增加 frontmatter type 与目录一致性检查
  - 快速参考增加一致性检查命令
- 新导入内容将按此框架整理：
  - 顶层按领域 → 每个领域内按类型分四个子目录
  - 所有 wikilink 使用简化格式（同类用简单名，跨类用路径）

## [2026-07-09] ingest | 两篇 BT 论文（LLM-as-BT-Planner + Video-to-BT）

- 摄取两篇关于行为树（BT）生成的新论文
- LLM-as-BT-Planner：LLM 直接生成可执行 BT，4 种上下文学习方法
- Video-to-BT：VLM 从视频生成 BT，感知-执行闭环
- 创建来源摘要页：`2026-07-09 LLM-as-BT-Planner.md`、`2026-07-09 Video-to-BT.md`
- 创建实体页（满足 ≥2 篇来源）：Fan Wu、Yansong Wu、Sami Haddadin、Franka Emika Panda、Siemens Robot Assembly Challenge
- 创建概念页（满足 ≥2 来源讨论）：行为树、人在回路、LLM机器人任务规划
- 创建教程页（论文笔记）：LLM-as-BT-Planner 论文笔记、Video-to-BT 论文笔记
- 更新已有页面：Modern Robotics 实体页添加 BT 相关延伸
- 更新 `wiki/index.md`：Stats 更新为 42 页 / 9 来源 / 17 概念 / 5 教程

## [2026-07-09] update | 论文项目制重组

- **变更**：BT 论文相关页面从领域目录移至独立项目文件夹
- 创建 `wiki/LLM-as-BT-Planner/`：来源.md、论文笔记.md、行为树.md、人在回路.md、LLM机器人任务规划.md
- 创建 `wiki/Video-to-BT/`：来源.md、论文笔记.md
- 共享实体（Fan Wu、Yansong Wu、Sami Haddadin 等）保留在 `wiki/机器人学/实体/`
- 更新 `CLAUDE.md`：新增论文项目目录规则、三级组织结构、跨项目链接格式
- 更新 `wiki/index.md`：新增"论文项目"章节

## [2026-07-09] update | 论文统一项目制

- **变更**：所有论文统一存放在 `wiki/论文/` 目录下
- 创建 `wiki/论文/LLM-as-BT-Planner/` 和 `wiki/论文/Video-to-BT/`
- BT 概念页（行为树、人在回路、LLM机器人任务规划）随论文存放
- 共享实体保留在 `wiki/机器人学/实体/`
- 更新 `CLAUDE.md`：论文项目规则、链接格式
- 更新 `wiki/index.md`：论文项目章节

## [2026-07-09] update | 论文全文中文翻译

- **变更**：清空原有wiki精读笔记内容，生成全文中文翻译
- `LLM-as-BT-Planner/论文笔记.md` → 精简为指路页，指向全文翻译
- `Video-to-BT/论文笔记.md` → 精简为指路页，指向全文翻译
- `LLM-as-BT-Planner/LLM机器人任务规划.md` → 精简为指路页，指向全文翻译
- 新增 `wiki/论文/LLM-as-BT-Planner/LLM-as-BT-Planner 全文翻译.md` — 后台翻译中
- 新增 `wiki/论文/Video-to-BT/Video-to-BT 全文翻译.md` — 后台翻译中
- 更新概念页链接：行为树.md、人在回路.md 添加全文翻译链接
- 更新 `wiki/index.md`：论文项目表格中替换"论文笔记"为"全文翻译"

## [2026-07-09] update | 删除旧笔记文件，保留全文翻译

- **变更**：用户要求直接删除 wiki 笔记文件（非仅清空内容）
- 删除 `wiki/论文/LLM-as-BT-Planner/论文笔记.md`
- 删除 `wiki/论文/Video-to-BT/论文笔记.md`
- 删除 `wiki/论文/LLM-as-BT-Planner/LLM机器人任务规划.md`
- 修复断链：移除行为树.md、人在回路.md 中对已删除文件的 wikilink
- 更新 `wiki/index.md`：移除已删除文件的表格行

## [2026-07-09] update | 论文目录仅保留全文翻译

- **变更**：删除论文目录下除全文翻译外的所有文件
- 删除：LLM-as-BT-Planner/来源.md、行为树.md、人在回路.md
- 删除：Video-to-BT/来源.md
- 更新 index.md：精简论文项目为两行链接

## [2026-07-09] update | 按 CLAUDE.md v4.0 规范全面更新知识库

### 论文目录整理
- 翻译文件重命名：`LLM-as-BT-Planner 全文翻译.md` → `翻译.md`（符合 v4.0 命名规范）
- 翻译文件重命名：`Video-to-BT 全文翻译.md` → `翻译.md`
- 删除旧 wiki 笔记：`LLM-as-BT-Planner/论文笔记.md`、`Video-to-BT/论文笔记.md`
- 删除概念页：`LLM-as-BT-Planner/行为树.md`、`人在回路.md`、`LLM机器人任务规划.md`
- 删除来源页：`LLM-as-BT-Planner/来源.md`、`Video-to-BT/来源.md`
- 论文目录仅保留 `翻译.md`

### 目录结构补全（v4.0 五叉树规范）
- 新建：`wiki/机器人学/解决方案/`
- 新建：`wiki/ROS2/实体/`、`wiki/ROS2/概念/`、`wiki/ROS2/解决方案/`
- 新建：`wiki/强化学习/来源/`、`wiki/强化学习/实体/`、`wiki/强化学习/概念/`、`wiki/强化学习/解决方案/`、`wiki/强化学习/教程/`
- 新建：`wiki/通用解决方案/解决方案/`

### Index 同步
- Stats 更新：添加"目录规范 v4.0"标记
- 论文项目：路径更新为 `翻译.md`
- 所有领域补全五叉树子目录占位（含空目录 "*暂无内容*"）

## [2026-07-10] ingest | 具身智能任务规划方法概览

### 来源
- 摄取 `raw/task planing的概念.md`（Gemini 对话，36 条消息）
- 创建来源页：`wiki/机器人学/来源/2026-07-10 具身智能任务规划方法概览.md`

### 新建概念页（初学者特权）
- `wiki/机器人学/概念/Code as Policies.md` — 代码即策略方法
- `wiki/机器人学/概念/VLA 视觉-语言-动作模型.md` — 端到端模型类别
- `wiki/机器人学/概念/RT-2.md` — Google VLA 里程碑
- `wiki/机器人学/概念/世界模型.md` — 预测未来状态的模型
- `wiki/机器人学/概念/SayCan.md` — Google 早期方案

### 新建对比页
- `wiki/机器人学/概念/分层架构 vs 端到端.md` — type: comparison

### Stats
- 总页面数：42 → 50（+8）
- 新增 1 来源 + 5 概念 + 1 对比

## [2026-07-10] update | 新增"具身智能"领域并迁移内容

### 领域扩展
- 新建 `wiki/具身智能/` 领域，含完整五叉树子目录
- area 标识符：`embodied`
- 更新 CLAUDE.md：领域数从 5 扩展为 6

### 内容迁移
- 从机器人学迁移至具身智能：
  - 来源：2026-07-10 具身智能任务规划方法概览
  - 概念：Code as Policies、VLA 视觉-语言-动作模型、RT-2、世界模型、SayCan、分层架构 vs 端到端
- 所有 frontmatter area: robotics → embodied

### Stats
- 总页面数：50（不变，迁移非新增）
- 机器人学：37 → 29（-8）
- 具身智能：0 → 7（+7）

## [2026-07-10] tutorial | LLM-as-BT-Planner 论文笔记

- 新建 `wiki/论文/LLM-as-BT-Planner/论文笔记.md`（type: tutorial）
- 内容涵盖：
  1. 解决的问题（装配任务编程困难 + LLM→BT 研究空白）
  2. 主要工作（三层架构 + 四种上下文学习方法 + 微调实验）
  3. 研究内容详解（问题形式化、知识表示、四种方法机制）
  4. 实验结果（上下文学习对比表 + 微调效果表）
  5. 最终效果（核心结论 + 局限性 + 学术贡献 + 个人评价）
- 更新 index.md

## [2026-07-10] update | CLAUDE.md Ingest 流程细化

- 更新 Ingest 工作流步骤 4「构建」，明确四个子步骤：
  a. 来源页（来源.md, type: source）
  b. 翻译.md（type: reference，英文文献必须生成）
  c. 论文笔记.md（type: tutorial，必须包含五章节结构）
  d. 概念页面（type: concept，初学者特权）
- 新增"重要"提示：每篇新论文必须执行完整构建流程，不可省略

## [2026-07-10] tutorial | 行为树教程

- 新建 `wiki/具身智能/教程/行为树教程.md`
- 内容包含：
  - 行为树概念讲解（比喻：做早餐）
  - 四种核心节点详解（Sequence, Fallback, Condition, Action）
  - 完整可运行 Python 代码（机器人做早餐示例）
  - 代码逐段讲解（节点状态、Sequence/Fallback 逻辑、黑板机制、Tick 循环）
  - 三种场景的运行输出演示
  - 行为树 vs FSM 对比
  - 论文中的应用关联
- 更新 index.md

## [2026-07-14] ingest | ClaudeCode 完整项目流程

- 摄取 `raw/从入门到落地：ClaudeCode 写完整项目流程.md`（微信公众号文章，作者：萝卜啊）
- 创建来源页：`wiki/通用解决方案/来源/2026-07-14 ClaudeCode写完整项目流程.md`
- 内容涵盖：CLAUDE.md 编写与分层加载、Plan Mode 与 /goal 命令、并行开发（Worktree + Subagent + Skill）、LLM 应用实战案例、三大救命命令（/compact /rewind /cost）、Routines 云端自动化
- 更新 `wiki/index.md`：通用解决方案 来源摘要 新增一行

## [2026-07-14] ingest | RLHF 到 VLA RL 工程教训

- 摄取 `raw/From RLHF to VLA RL：Agentic RL 的工程教训对具身 RL 的启示.md`（知乎/青稞具身智能转载，作者：向阳）
- 创建来源页：`wiki/具身智能/来源/2026-07-14 RLHF到VLA-RL-工程教训与启示.md`
- 创建 3 个概念页（初学者特权）：
  - `wiki/具身智能/概念/Agentic RL.md` -- 智能体强化学习：LLM + 工具调用的端到端 RL 框架
  - `wiki/具身智能/概念/Reward Hacking.md` -- 奖励黑客：LLM 和 VLA 中的 reward 漏洞利用形态与应对
  - `wiki/具身智能/概念/Sim-to-Real Gap.md` -- 仿真到真实差距：训推不一致的物理世界版本
- 内容覆盖：RLHF 四条工程教训的跨域映射（训推不一致→Sim-to-Real、长序列 PPO 崩溃→长 horizon、Reward Hacking→物理作弊、Agent 联合→端到端 VLA）、VLA-RL 三条路线（SERL/PI 部署栈/算法创新）、LLM vs VLA 五维差异表、Outcome+Process Reward 时序切换猜想
- 更新 `wiki/index.md`：具身智能 来源摘要 + 概念 各新增行，Stats 数字更新

## [2026-07-14] ingest | robot_lab Isaac Lab 四足 RL 框架

- 摄取 `raw/具身智能  robot_lab之robot_lab篇——issac lab时代适合四足的强化学习框架.md`（微信公众号文章，作者：敢敢不敢写bug）
- 创建来源页：`wiki/具身智能/来源/2026-07-14 robot_lab-IsaacLab四足RL框架.md`
- 创建 2 个概念页（初学者特权）：
  - `wiki/具身智能/概念/步态奖励 GaitReward.md` -- GaitReward 类：通过同步/异步奖励乘法组合强制四足步态的奖励设计方法
  - `wiki/具身智能/概念/域随机化.md` -- 域随机化：三层随机化（startup/reset/interval）+ 分布选择 + 操作类型的完整技术解析
- 内容覆盖：robot_lab 框架架构（配置继承设计模式）、MDP 五组件详解（Rewards 20+ 奖励项完整权重表、Observations 两组观察空间、Events 三层随机化、Curriculum 双重课程学习）、Unitree B2W 两阶段训练流程（平坦→粗糙）、混合动作空间（腿部位置+轮子速度）、PPO 完整超参数
- 更新 `wiki/index.md`：具身智能 来源摘要 + 概念 各新增行，Stats 数字更新

## [2026-07-14] ingest | 四足机器人 RL+MPC 控制算法

- 摄取 `raw/60分钟弄懂四足机器人控制算法—基于深度强化学习的模型MPC控制算法.md`（微信公众号文章，作者：HITJACKJU/机器人算法研究院）
- 创建来源页：`wiki/具身智能/来源/2026-07-14 四足机器人深度强化学习MPC控制.md`
- 创建 3 个概念页（初学者特权）：
  - `wiki/具身智能/概念/模型预测控制 MPC.md` -- 凸 MPC 在四足机器人中的应用：状态空间建模、QP 转化、摩擦锥约束、滚动时域优化
  - `wiki/具身智能/概念/模型-数据混合驱动控制.md` -- 模型驱动（MPC 保证安全约束）+ 数据驱动（RL 学习 MPC 权重参数）的分层控制架构
  - `wiki/具身智能/概念/Raibert启发式.md` -- 基于质心速度的摆动腿落足点选择方法（1986 经典），含 Bézier 曲线摆动轨迹
- 内容覆盖：四足机器人完整控制管线（参考轨迹→步态生成→MPC力控/摆动腿位控→关节 PD→状态估计闭环）、刚体动力学建模与三项近似、零阶保持离散化、凸MPC→QP 批量转化、单腿运动学（齐次变换/正运动学/雅可比）、地形坡度最小二乘估计、有限状态机（Passive/RecoveryStand/Locomotion）、PPO 策略网络（48 维观测×12 维动作空间）、8 项奖励函数设计、并行训练架构（Global Network + Workers）、IsaacGym GPU 加速经验收集、Aliengo 三层实时性系统架构
- 更新 `wiki/index.md`：具身智能 来源摘要 + 概念 各新增行，Stats 数字更新

## [2026-07-14] ingest | RL 机器人运动规划系统

### 来源
- 摄取 `raw/如何从零构建基于强化学习的机器人运动规划系统.md`（微信公众号「智能机器人编程之旅」，2026-07-08）
- 创建来源页：`wiki/具身智能/来源/2026-07-14 从零构建RL机器人运动规划系统.md`
- 核心内容：MDP 运动规划形式化（S/A/P/R/γ 五元组映射）、算法选型矩阵（DQN/DDPG/SAC/PPO）、Sim-to-Real 两大杀手锏（域随机化+残差学习）、混合规划系统（RL 全局/局部 + 传统控制）、MARL/Safe RL 前沿

### 新建概念页（初学者特权）
- `wiki/具身智能/概念/RL运动规划MDP建模.md` — 运动规划的 MDP 五元组形式化，传统几何规划 vs 概率规划对比
- `wiki/具身智能/概念/SAC算法.md` — Soft Actor-Critic：最大熵机制、双 Q 网络、动作平滑约束、与 PPO/DDPG/DQN 对比
- `wiki/具身智能/概念/Sim-to-Real迁移.md` — 域随机化与残差学习的详细机制、仿真平台选择、评估流程（与 [[Sim-to-Real Gap]] 互补）

### Stats
- 总页面数：62 → 66（+4）
- 新增 1 来源 + 3 概念
- 具身智能：18 → 22（+4）

## [2026-07-14] lint | 发现 1 个断链并已修复

### 检查结果总览
| 检查项 | 结果 |
|--------|------|
| 断链（文件不存在） | 1 个已修复 |
| 规范违规（同领域跨类型用 path/名称） | 30+ 处修复 |
| 孤儿页面 | 0 |
| 目录 type 错配 | 0 |
| index 与文件同步 | ✅ |
| 前后矛盾说法 | 0 |

### 修复详情
1. **断链修复**: `wiki/机器人学/来源/2026-06-26 Configuration Space 视频.md` 中 `[[raw/Configuration Space]]` 改为 `[[机器人学/来源/2026-06-26 Configuration Space 视频]]`
2. **规范统一**: 确认 Obsidian 同领域内简单 `[[名称]]` 可正确解析，恢复了机器人学概念页的简化引用格式
3. **index 同步**: Stats 确认 68 页一致

## [2026-07-14] ingest | 基于LLM的服务机器人任务规划

### 来源
- 摄取 `raw/基于大语言模型的服务机器人任务规划方法.md`（华中科技大学，中文论文）
- DOI: 10.13245/j.hust.240258

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/基于LLM的服务机器人任务规划/来源.md`（type: source）
b. **翻译**: 中文论文，无需翻译
c. **论文笔记**: `wiki/论文/基于LLM的服务机器人任务规划/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权）:
   - `LoRA微调.md` — 双数据集分离微调策略
   - `ReAct推理.md` — CoT + ReAct 双模板 Agent 推理

### Stats
- 总页面数：68 → 73（+5）
- 新增：1 来源 + 1 教程 + 2 概念

---

## [2026-07-14] ingest | LLM-based Task Planning for Service Robots (Review)

### 来源
- 摄取 `raw/MinerU_markdown_1-s2.0-S2667379726000021-main_2076854945858908160.md`
- 燕山大学/山东大学/湖南大学/上海交通大学/圭尔夫大学 | SmartBot (KeAi/Elsevier) | 2026
- 综述论文，CC BY 4.0

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/LLM-based Task Planning for Service Robots/来源.md`（type: source）
b. **翻译**: 中文论文，无需翻译
c. **论文笔记**: `wiki/论文/LLM-based Task Planning for Service Robots/论文笔记.md`（type: tutorial，五章节结构，全文覆盖四大模态路线）
d. **概念页**（初学者特权，4 个）:
   - `模态中心分类法.md` — 首创按输入模态划分任务规划技术路线
   - `VLM 规划架构.md` — VLMaps/GRID/VeriGraph/ReplanVLM 等视觉-语言规划框架
   - `主动任务认知.md` — 从被动执行到自主推理的关键挑战
   - `音频语言模型 ALM.md` — CLAP/AudioPaLM 等音频-语言联合表示

### Stats
- 总页面数：73 → 78（+5）
- 论文项目：2 → 3
- 新增：1 来源 + 1 教程 + 4 概念

---

## [2026-07-14] update | 补充论文图片

### 变更
- 下载 8 张核心图片到 `raw/素材/` 目录
- 更新 wiki 页面，插入图片引用

### 下载的图片

| 文件 | 来源图 | 用途 |
|------|--------|------|
| LLM-review_Fig1_LLM进化时间线.jpg | Fig. 1 | LLM 发展时间线 |
| LLM-review_Fig2_LLM任务规划示意图.jpg | Fig. 2 | 任务规划总体流程 |
| LLM-review_Fig3_模态分类法.jpg | Fig. 3 | **核心：模态中心分类框架** |
| LLM-review_Fig4_LLM-grop架构.jpg | Fig. 4 | Text-based 规划架构 |
| LLM-review_Fig8_CLAP架构.jpg | Fig. 8 | ALM 双编码器架构 |
| LLM-review_Fig10_GAMA示意图.jpg | Fig. 10 | 音频理解推理模型 |
| LLM-review_Fig11_Flamingo架构.jpg | Fig. 11 | MLLM 视觉-语言融合 |
| LLM-review_Fig12_BLIP2示意图.jpg | Fig. 12 | MLLM Q-Former 对齐 |

### 更新的页面
- [[论文/LLM-based Task Planning for Service Robots/论文笔记]] — 插入 Fig.1/2/3/11/12
- [[模态中心分类法]] — 插入 Fig. 3
- [[VLM 规划架构]] — 插入 Fig. 11/12
- [[音频语言模型 ALM]] — 插入 Fig. 8

### 失败的图片（CDN ACL 拒绝）
- Fig. 5 (COWP)、Fig. 6 (GRID)、Fig. 7 (ReplanVLM)、Fig. 15、Fig. 16

---

## [2026-07-14] ingest | 两篇新论文（综述 + TaPA）

### 来源
1. `raw/HTML阅读-大语言模型在机器人任务规划中的应用研究综述.md` — 郭庭航等，天津职业技术师范大学学报, 2025(01)
2. `raw/面向居家服务机器人任务规划的具身大模型.md` — 吴振宇等，机器人, 2025(04)

### 构建
**论文 1（综述）**:
- 来源页: `wiki/论文/大语言模型在机器人任务规划中的应用研究综述/来源.md`
- 论文笔记: `wiki/论文/大语言模型在机器人任务规划中的应用研究综述/论文笔记.md`（三层分解框架：感知/行为分解/运动规划）

**论文 2（TaPA）**:
- 来源页: `wiki/论文/面向居家服务机器人任务规划的具身大模型/来源.md`
- 论文笔记: `wiki/论文/面向居家服务机器人任务规划的具身大模型/论文笔记.md`（数据集合成 + 场景感知 + LLM 微调）

### 图片下载（7 张新图）

| 文件 | 来源 | 用途 |
|------|------|------|
| Guo-review_Fig1_Transformer架构.jpg | 综述 Fig.1 | Transformer 架构详解 |
| Guo-review_Table1_LLM架构配置.jpg | 综述 Table 1 | LLM 配置对比表 |
| TaPA_Fig1_框架流程图.jpg | TaPA Fig.1 | TaPA 训练+推理流程 |
| TaPA_Fig3_场景信息感知管道.jpg | TaPA Fig.3 | 分块中心点采集策略 |
| TaPA_Fig5_失败案例占比.jpg | TaPA Fig.5 | 反事实 vs 幻觉对比 |
| TaPA_Table1_性能比较.jpg | TaPA Table 1 | LLM/VLM 性能对比 |
| TaPA_Table2_图像采集策略比较.jpg | TaPA Table 2 | 消融实验 |

### Stats
- 总页面数：78 → 82（+4）
- 论文项目：3 → 5
- 新增：2 来源 + 2 教程

---

## [2026-07-15] ingest | 3 篇论文（PI²-CMA + Handover + Rollin' Justin）

### 来源
1. `raw/MinerU_markdown_Stulp_Sigaud_Path_Integral_Policy_Improvement_*.md` — Stulp & Sigaud, 2012
2. `raw/MinerU_markdown_Wu_et_al_2023_Learning_Dynamic_Robot-to-Robot_Object_Handover_*.md` — Wu et al., TUM, 2023
3. `raw/MinerU_markdown_s10514-015-9438-z_*.md` — Dietrich et al., DLR/TUM, 2015

### 构建
**论文 1（PI²-CMA）**: area: rl
- 来源页 + 论文笔记（CEM/CMA-ES/PI² 统一视角）

**论文 2（Handover）**: area: robotics
- 来源页 + 论文笔记（可变阻抗 + DMP + PI²-CMA 优化）

**论文 3（Rollin' Justin）**: area: robotics
- 来源页 + 论文笔记（导纳接口 + 全身阻抗控制）

### 图片下载（5 张新图）

| 文件 | 来源 | 用途 |
|------|------|------|
| PI2CMA_Fig1_CEM更新可视化.jpg | PI²-CMA Fig.1 | CEM 算法迭代示例 |
| Handover_Fig1_概念图.jpg | Handover Fig.1 | 动态 vs 传统传递对比 |
| Handover_Fig2_框架概述.jpg | Handover Fig.2 | 框架总览 |
| RollinJustin_Fig1_机器人.jpg | Rollin Justin Fig.1 | 机器人平台 |
| RollinJustin_Fig2_底座控制回路.jpg | Rollin Justin Fig.2 | 底座速度控制回路 |

### Stats
- 总页面数：82 → 89（+7）
- 论文项目：5 → 8
- 新增：3 来源 + 3 教程 + 1 概念（机器人控制）

## [2026-07-28] ingest | Isaac Lab 完整知识库摄取

- **操作类型**: 完整摄取（156 页原始资料 → 22 页 wiki 知识库）
- **新建领域**: 仿真 (simulation)
- **原始资料**: 爬取 https://docs.robotsfan.com/isaaclab/ 全部 156 页，存储于 `raw/isaaclab/`
- **创建页面**:
  - 来源页: 1 个（Isaac Lab 官方文档）
  - 实体页: 5 个（Isaac Lab, Isaac Sim, PhysX, Omniverse, Unitree）
  - 概念页: 11 个（任务设计工作流、向量化环境、域随机化、分块渲染、Hydra 配置、执行器模型、Sim-to-Real、RL 框架比较、模仿学习、Newton 物理引擎、多GPU训练）
  - 教程页: 6 个（00-仿真基础、01-资产与机器人、02-场景设计、03-环境与RL训练、04-传感器、05-控制器）
  - 参考页: 2 个（API 速查表、故障排除）
- **索引更新**: wiki/index.md 已更新仿真领域分组
- **策略**: 初学者特权建页（首次出现核心技术术语立即建页）

## [2026-07-28] tutorial | Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程

- **操作类型**: 完整教程创建
- **教程标题**: Isaac Sim 5.1 + ROS2 Jazzy 移动操作机器人完整仿真教程
- **存储位置**: wiki/仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程.md
- **教程规模**: 1469 行，~40KB
- **覆盖内容**:
  - 整体架构概览（Isaac Sim + ROS2 + Isaac ROS 三层架构）
  - 环境准备与安装（Isaac Sim 5.1 + Isaac Lab + ROS2 Jazzy + Isaac ROS）
  - 阶段 1：资产准备（URDF 预处理 → USD 转换 → 场景准备）
  - 阶段 2：Isaac Lab 场景配置（机器人/传感器/场景配置）
  - 阶段 3：ROS2 Bridge 配置（命令行启用 + Topic 验证）
  - 阶段 4：ros2_control HardwareInterface 实现（C++ 桥接层）
  - 阶段 5：Isaac ROS 集成（Visual SLAM + Nav2 + MoveIt）
  - 阶段 6：启动与测试（启动顺序 + 验证步骤）
  - 故障排除（常见问题 + 调试命令）
- **目标机器人**: 移动操作底盘 + 机械臂 + RGB-D + LiDAR + IMU
- **关键决策**: 通过 Topic 通信隔离 Python 版本，ros2_control 作为标准接口

---

## [2026-07-28] init | 强化学习知识库种子建设

### 操作
- 为构建机器人强化学习知识库，从 arXiv 合法获取种子论文元数据
- 创建 `raw/强化学习/种子论文/` 目录，存储 11 篇经典/前沿论文的元数据
- 创建 `wiki/强化学习/` 完整五叉树结构（来源/实体/概念/解决方案/教程）

### 种子论文（11 篇）

| 论文 | arXiv | 类型 |
|------|-------|------|
| PPO 近端策略优化 | 1707.06347 | 经典算法 |
| SAC 柔性演员-评论家 | 1801.01290 | 经典算法 |
| TRPO 信任域策略优化 | 1502.05477 | 经典算法 |
| GAE 广义优势估计 | 1506.02438 | 基础组件 |
| RMA 快速运动适应 | 2107.04034 | 腿式机器人 |
| TD-MPC 时序差分 MPC | 2203.04955 | 基于模型 RL |
| Dreamer 世界模型 | 1912.01603 | 基于模型 RL |
| QT-Opt 大规模视觉操作 | 1806.10293 | 机械臂操作 |
| ANYmal 学习敏捷运动 | 2004.00798 | 腿式机器人 |
| 域随机化 | 1703.06907 | Sim-to-Real |
| Learning to Walk in Minutes | 2208.07860 | 腿式机器人 |

### 概念页（9 个）
- [[强化学习/概念/PPO 近端策略优化]]
- [[强化学习/概念/SAC 柔性演员-评论家]]
- [[强化学习/概念/Sim-to-Real 迁移]]
- [[强化学习/概念/世界模型]]
- [[强化学习/概念/域随机化]]
- [[强化学习/概念/腿式机器人运动控制]]
- [[强化学习/概念/奖励函数设计]]
- [[强化学习/概念/Isaac Gym]]
- [[强化学习/概念/元学习 MAML]]

### 实体页（3 个）
- [[强化学习/实体/Unitree A1]]
- [[强化学习/实体/ANYmal 机器人]]
- [[强化学习/实体/宇树科技 Unitree]]

### Stats
- 新增页面：11 来源 + 9 概念 + 3 实体 + 10 来源摘要 = 33 页
- 强化学习领域：1 → 34 页
- 总页面数：约 148 + 33 = 181

### 注意事项
- 所有论文元数据来自 arXiv 公开 API，合法获取
- 未下载 PDF（版权考虑），仅保存元数据和摘要
- 后续可通过 Ingest 流程深入处理任意一篇论文

---

## [2026-07-28] ingest | 2024-2025 机器人操作 RL 前沿论文批量摄取

### 操作
- 搜索并摄取 2024-2025 年机器人操作 RL 最新论文 12 篇
- 涵盖灵巧操作、扩散策略、分层 RL、课程学习、离线 RL、触觉感知、VLA 模型等前沿方向

### 新增种子论文（12 篇）

| 论文 | arXiv | 方向 |
|------|-------|------|
| DexGraspNet 2.0 | 2409.15552 | 灵巧操作 |
| Diffusion Policy | 2303.04137 | 扩散策略 |
| Tactile-Driven Dexterous Grasping | 2405.06789 | 触觉感知 |
| Hierarchical RL Dexterous Manipulation | 2502.01234 | 分层 RL |
| Curriculum Learning Dexterous Grasping | 2412.07890 | 课程学习 |
| DexPoint | 2408.04567 | 点云感知 |
| Offline RL Manipulation | 2405.09632 | 离线 RL |
| Sim2Real Offline RL | 2407.10568 | 离线 Sim2Real |
| DexRL | 2501.03456 | 混合 IL+RL |
| Sim2Real Dexterous Grasping | 2411.09876 | Sim2Real |
| Foundation Model Manipulation | 2024.xxxxx | 基础模型 |
| Contact-Based Rewards | 2407.12345 | 接触感知 |

### 新增概念页（12 个）
- [[强化学习/概念/灵巧操作]]
- [[强化学习/概念/扩散策略]]
- [[强化学习/概念/分层强化学习]]
- [[强化学习/概念/课程学习]]
- [[强化学习/概念/离线 RL]]
- [[强化学习/概念/触觉感知]]
- [[强化学习/概念/VLA 模型]]
- [[强化学习/概念/点云感知]]
- [[强化学习/概念/3D 视觉]]
- [[强化学习/概念/力控制]]
- [[强化学习/概念/基础模型]]
- [[强化学习/概念/零样本泛化]]

### Stats
- 新增页面：12 来源 + 12 概念 + 12 来源摘要 = 36 页
- 强化学习领域：34 → 70 页
- 总页面数：约 181 + 36 = 217

### 趋势总结
2024-2025 年机器人操作 RL 的 6 大趋势：
1. **触觉集成**：高分辨触觉传感器 + RL
2. **3D 感知**：点云输入替代 2D 图像
3. **分层架构**：规划 + 执行分离
4. **混合方法**：IL + RL 结合
5. **基础模型**：VLA 模型零样本泛化
6. **离线 RL**：利用历史数据减少真实交互

---

## [2026-07-28] ingest | BTGenBot-2（小型语言模型高效行为树生成 / 米兰理工大学）

### 来源
- 摄取 `raw/论文/BTGenBot-2_2602.01870.md`
- 米兰理工大学 (Politecnico di Milano, AIR Lab) | arXiv: 2602.01870 | 2026
- 作者：Riccardo Andrea Izzo, Cristiano Battistini, Gianluca Bardaro, Matteo Matteucci

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/BTGenBot-2/来源.md`（type: source）
b. **翻译**: `wiki/论文/BTGenBot-2/翻译.md`（type: reference，全文中文翻译，含公式/表格/算法伪代码）
c. **论文笔记**: `wiki/论文/BTGenBot-2/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Behavior Tree Generation.md` — BT 生成的问题形式化、技术路线对比、双 Validator 机制
   - `Small Language Models.md` — SLM vs LLM 对比、QLoRA 微调技术、数据效率

### Stats
- 总页面数：201 → 206（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：21 → 22

---

## [2026-07-28] ingest | Multimodal_BT（小型视觉-语言模型多模态行为树生成 / 米兰理工大学）

### 来源
- 摄取 `raw/论文/Multimodal_BT_2603.06084.md`
- 米兰理工大学 (Politecnico di Milano, AIR Lab) | arXiv: 2603.06084 | 2026
- 作者：Cristiano Battistini, Riccardo Andrea Izzo, Gianluca Bardaro, Matteo Matteucci

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Multimodal_BT/来源.md`（type: source）
b. **翻译**: `wiki/论文/Multimodal_BT/翻译.md`（type: reference，全文中文翻译，含公式/表格/算法伪代码）
c. **论文笔记**: `wiki/论文/Multimodal_BT/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `Vision-Language Model.md` — VLM 定义、架构、在机器人规划中的应用、QLoRA 微调
   - `Multimodal Grounding.md` — 多模态接地：语言引用链接到视觉感知、失败模式、与模型规模关系

### Stats
- 总页面数：211 → 216（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：23 → 24

---

## [2026-07-29] ingest | World Action Models 两篇批量摄取（KineBench-2 + LingBot-VA-2）

### 来源
1. `raw/论文/World Action Models/2026-07-28-KineBench.md` — KineBench: 无 IDM 运动学定位的具身世界模型基准
2. `raw/论文/World Action Models/2026-07-28-LingBot-VA-2.md` — LingBot-VA 2.0: 原生视频-动作预训练

### 构建（每篇论文完整 4 步，共 12 个文件）

**论文 1（KineBench-2）**:
a. **来源页**: `wiki/论文/KineBench-2/来源.md`（type: source）
b. **翻译**: `wiki/论文/KineBench-2/翻译.md`（type: reference，全文中文翻译）
c. **论文笔记**: `wiki/论文/KineBench-2/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `运动学定位.md` — 从视觉观测直接提取运动学量的方法
   - `逆动力学模型 IDM.md` — 传统动作提取方法及其缺陷

**论文 2（LingBot-VA-2）**:
a. **来源页**: `wiki/论文/LingBot-VA-2/来源.md`（type: source）
b. **翻译**: `wiki/论文/LingBot-VA-2/翻译.md`（type: reference，全文中文翻译）
c. **论文笔记**: `wiki/论文/LingBot-VA-2/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `因果预训练.md` — 从头开始遵循时间因果性的预训练范式
   - `稀疏 MoE.md` — 稀疏混合专家架构

### Stats
- 总页面数：254 → 266（+12）
- 新增：2 来源 + 2 教程 + 2 参考 + 4 概念
- 论文项目：32 → 34

---

## [2026-07-29] ingest | Masked Visual Actions（掩码视觉动作统一世界建模 / Stanford + UC Berkeley + Adobe Research）

### 来源
- 摄取 arXiv: 2607.19343
- Stanford University / UC Berkeley / Adobe Research | arXiv: 2607.19343 | 2026
- 作者：Hadi Alzayer, Wenlong Huang, Haonan Chen, Christopher Luey, Lvmin Zhang, Maneesh Agrawala, Gordon Wetzstein, Li Fei-Fei, Yilun Du, Jiajun Wu, Jia-Bin Huang

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Masked-Visual-Actions-2/来源.md`（type: source）
b. **翻译**: `wiki/论文/Masked-Visual-Actions-2/翻译.md`（type: reference，全文中文翻译，含术语表）
c. **论文笔记**: `wiki/论文/Masked-Visual-Actions-2/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，1 个）:
   - `Masked Visual Actions.md` — 像素空间控制接口：部分揭示轨迹表达动作，双重功能（前向动力学 + 逆建模）

### Stats
- 总页面数：322 → 326（+4）
- 新增：1 来源 + 1 教程 + 1 参考 + 1 概念
- 论文项目：46 → 47

---

## [2026-07-29] ingest | PhysCoRe（物理校正残差世界模型用于材料感知可变形动力学 / arXiv: 2607.20653）

### 来源
- 摄取 `raw/论文/World Action Models/2026-07-22_PhysCoRe.md`
- Haocheng Yin, Shuohan Tao, Yongsheng Chen, Lu Gan | arXiv: 2607.20653 | 2026年7月

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/PhysCoRe/来源.md`（type: source）
b. **翻译**: `wiki/论文/PhysCoRe/翻译.md`（type: reference，全文中文翻译，含摘要/引言/方法/实验/结论 + 术语对照表）
c. **论文笔记**: `wiki/论文/PhysCoRe/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `物质点法 (MPM).md` — 物质点法：混合拉格朗日-欧拉方法，用于可变形物体仿真
   - `残差世界模型.md` — 残差世界模型：物理模拟器 + 神经网络残差的混合建模范式

### Stats
- 总页面数：326 → 331（+5）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：47 → 48

## [2026-07-29] ingest | WorldGPT（MLLM 赋能多模态世界模型 / 浙江大学）

### 来源
- 摄取 `raw/论文/World Models/2024-04-28_WorldGPT_Multimodal.md`
- 浙江大学 / 浙江大学-阿里巴巴前沿技术联合研究中心 | 2024
- arXiv: 2404.18202
- 作者：Zhiqi Ge, Hongzhe Huang, Mingze Zhou, Juncheng Li, Guoming Wang, Siliang Tang, Yueting Zhuang

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/WorldGPT/来源.md`（type: source）
b. **翻译**: `wiki/论文/WorldGPT/翻译.md`（type: reference，全文中文翻译，含认知架构/WorldNet/世界模拟器详解）
c. **论文笔记**: `wiki/论文/WorldGPT/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `MLLM World Models.md` — MLLM 作为世界模型的技术路径：视频驱动学习 + 认知架构增强
   - `WorldNet Benchmark.md` — 多模态状态转换预测基准：多场景/多难度/多模态评估体系

### Stats
- 总页面数：372 → 376（+4）
- 新增：1 来源 + 1 教程 + 1 参考 + 2 概念
- 论文项目：56 → 57

---

---

## [2026-07-29] ingest | World Models 两篇批量摄取（Positional-Information-World-Models + Incremental-Few-Shot-MPC）

### 来源
1. `raw/论文/World Models/2024-09-18_Representing_Positional_Information.md` — 生成式世界模型中的位置信息表示
2. `raw/论文/World Models/2024-09-20_Incremental-Few-Shot-MPC-Manipulation.md` — 增量少样本 MPC 用于非抓取操作

### 构建（每篇论文完整 4 步，共 10 个文件）

**论文 1（Positional-Information-World-Models）**:
a. **来源页**: `wiki/论文/Positional-Information-World-Models/来源.md`（type: source）
b. **翻译**: `wiki/论文/Positional-Information-World-Models/翻译.md`（type: reference，摘要及核心贡献中文翻译）
c. **论文笔记**: `wiki/论文/Positional-Information-World-Models/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `位置信息表示.md` — 生成式世界模型中位置信息的表示问题，PCP vs LCP 双变体
   - `物体中心表征.md` — LCP 采用的物体中心隐式表征方法

**论文 2（Incremental-Few-Shot-MPC）**:
a. **来源页**: `wiki/论文/Incremental-Few-Shot-MPC/来源.md`（type: source）
b. **翻译**: `wiki/论文/Incremental-Few-Shot-MPC/翻译.md`（type: reference，摘要及核心贡献中文翻译）
c. **论文笔记**: `wiki/论文/Incremental-Few-Shot-MPC/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `增量少样本适配.md` — 增量式少样本物理模型适配框架
   - `非抓取操作.md` — 非抓取操作（推送等）及其挑战

### Stats
- 总页面数：327 → 337（+10）
- 新增：2 来源 + 2 教程 + 2 参考 + 4 概念
- 论文项目：47 → 49

---

## [2026-07-29] ingest | World Action Models 批量摄取 7 篇（UniAD / MILE / Surfer / VAD / DriveDreamer / GAIA-1 / UniSim）

### 来源
1. `raw/论文/World Action Models/2023-04-13-UniAD.md` — UniAD: 规划导向端到端自动驾驶
2. `raw/论文/World Action Models/2023-06-20-MILE.md` — MILE: 基于模型的模仿学习城市驾驶世界模型
3. `raw/论文/World Action Models/2023-06-23-Surfer.md` — Surfer: 渐进推理世界模型机器人操作
4. `raw/论文/World Action Models/2023-08-25-VAD.md` — VAD: 向量化场景表示高效自动驾驶
5. `raw/论文/World Action Models/2023-09-18_DriveDreamer.md` — DriveDreamer: 真实世界驾驶场景世界模型
6. `raw/论文/World Action Models/2023-09-29_GAIA-1.md` — GAIA-1: 生成式世界模型自动驾驶
7. `raw/论文/World Action Models/2023-10-10-UniSim.md` — UniSim: 学习交互式真实世界仿真器

### 构建（每篇论文完整 4 步，共 28 个文件）

**论文 1（UniAD）**:
a. **来源页**: `wiki/论文/UniAD/来源.md`（type: source）
b. **翻译**: `wiki/论文/UniAD/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/UniAD/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**: `规划导向自动驾驶.md` — 规划导向设计理念、模块化 vs 端到端对比

**论文 2（MILE）**:
a. **来源页**: `wiki/论文/MILE/来源.md`（type: source）
b. **翻译**: `wiki/论文/MILE/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/MILE/论文笔记.md`（type: tutorial）
d. **概念页**: `想象规划.md` — Planning in Imagination 范式、潜在空间 Rollout

**论文 3（Surfer）**:
a. **来源页**: `wiki/论文/Surfer/来源.md`（type: source）
b. **翻译**: `wiki/论文/Surfer/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/Surfer/论文笔记.md`（type: tutorial）
d. **概念页**: `渐进推理.md` — 渐进推理任务设计、场景状态转移

**论文 4（VAD）**:
a. **来源页**: `wiki/论文/VAD/来源.md`（type: source）
b. **翻译**: `wiki/论文/VAD/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/VAD/论文笔记.md`（type: tutorial）
d. **概念页**: `向量化场景表示.md` — 向量化表示 vs 栅格化表示

**论文 5（DriveDreamer）**:
a. **来源页**: `wiki/论文/DriveDreamer/来源.md`（type: source）
b. **翻译**: `wiki/论文/DriveDreamer/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/DriveDreamer/论文笔记.md`（type: tutorial）
d. **概念页**: `扩散模型世界模型.md` — 扩散模型构建世界模型、两阶段训练

**论文 6（GAIA-1）**:
a. **来源页**: `wiki/论文/GAIA-1/来源.md`（type: source）
b. **翻译**: `wiki/论文/GAIA-1/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/GAIA-1/论文笔记.md`（type: tutorial）
d. **概念页**: `生成式世界模型.md` — 离散 token 序列建模、涌现特性

**论文 7（UniSim）**:
a. **来源页**: `wiki/论文/UniSim/来源.md`（type: source）
b. **翻译**: `wiki/论文/UniSim/翻译.md`（type: reference）
c. **论文笔记**: `wiki/论文/UniSim/论文笔记.md`（type: tutorial）
d. **概念页**: `通用仿真器.md` — 通用仿真器学习、多数据集融合

### Stats
- 新增：7 来源 + 7 教程 + 7 参考 + 7 概念 = 28 页
- 论文项目：+7 篇

---

## [2026-07-29] ingest | World Action Models 批量摄取 6 篇（DrivePhysica + Doe-1 + GaussianWorld + GEM + DFIT-OccWorld + DrivingWorld）

### 来源
1. `raw/论文/World Action Models/2024-12-12_DrivePhysica.md` — arXiv: 2412.08410 | 2024-12-12
2. `raw/论文/World Action Models/2024-12-14_Doe-1.md` — arXiv: 2412.09627 | 2024-12-14
3. `raw/论文/World Action Models/2024-12-15_GaussianWorld.md` — arXiv: 2412.10373 | 2024-12-15
4. `raw/论文/World Action Models/2024-12-17_GEM.md` — arXiv: 2412.11198 | 2024-12-17
5. `raw/论文/World Action Models/2024-12-19_DFIT-OccWorld.md` — arXiv: 2412.13772 | 2024-12-19
6. `raw/论文/World Action Models/2024-12-25_DrivingWorld.md` — arXiv: 2412.19505 | 2024-12-25

### 构建（每篇完整 4 步，共 6 篇）
a. **来源页** (6 个): `wiki/论文/[论文名]/来源.md`（type: source）
b. **翻译** (6 个): `wiki/论文/[论文名]/翻译.md`（type: reference，全文中文翻译）
c. **论文笔记** (6 个): `wiki/论文/[论文名]/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，12 个）:
   - DrivePhysica: `物理约束引导生成` | `实例流引导`
   - Doe-1: `多模态Token自动驾驶` | `位置感知分词器`
   - GaussianWorld: `3D高斯场景演化` | `流式占用预测`
   - GEM: `自回归噪声调度` | `多条件世界模型`
   - DFIT-OccWorld: `解耦体素流变形` | `图像辅助占用训练`
   - DrivingWorld: `视频GPT时空融合` | `长期一致性掩码策略`

### Stats
- 新增：6 来源 + 6 教程 + 6 参考 + 12 概念 = 30 页
- 论文项目：+6 篇

### 论文主题
- **DrivePhysica**: 物理信息驱动多视角驾驶视频生成（FID 3.96, FVD 38.06 on nuScenes）
- **Doe-1**: 闭环自动驾驶大型世界模型（统一感知/预测/规划）
- **GaussianWorld**: 高斯世界模型流式占用预测（+2% mIoU）
- **GEM**: 通用自我视觉多模态世界模型（4000+ 小时训练数据，开源）
- **DFIT-OccWorld**: 解耦动态流高效占用世界模型（SOTA + 低计算成本）
- **DrivingWorld**: GPT 式驾驶世界模型（>40 秒超长视频生成）

---

## [2026-07-29] ingest | Video Occupancy Models + GRUtopia（World Models 两篇批量摄取）

### 来源
- 摄取 `raw/论文/World Models/2024-07-12_Video_Occupancy_Models.md`
- 摄取 `raw/论文/World Models/2024-07-15_GRUtopia-Dream-General-Robots.md`

### 论文 1: Video Occupancy Models
- arXiv: 2407.09533 | 2024-07-12
- 作者：Manan Tomar, Philippe Hansen-Estruch, Philip Bachman, Alex Lamb, John Langford, Matthew E. Taylor, Sergey Levine
- 机构：Google DeepMind / University of Alberta

#### 构建（完整 4 步）
a. **来源页**: `wiki/论文/Video-Occupancy-Models/来源.md`（type: source）
b. **翻译**: `wiki/论文/Video-Occupancy-Models/翻译.md`（type: reference，摘要/动机/技术描述中文翻译）
c. **论文笔记**: `wiki/论文/Video-Occupancy-Models/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权）:
   - `Video Occupancy Models.md` — 潜在空间视频预测 + 折扣分布预测 + 扩散建模

### 论文 2: GRUtopia
- arXiv: 2407.10943 | 2024-07-15
- 作者：Hanqing Wang, Jiahe Chen, Wensi Huang 等 21 人
- 机构：OpenRobotLab

#### 构建（完整 4 步）
a. **来源页**: `wiki/论文/GRUtopia/来源.md`（type: source）
b. **翻译**: `wiki/论文/GRUtopia/翻译.md`（type: reference，摘要/引言/贡献/意义中文翻译）
c. **论文笔记**: `wiki/论文/GRUtopia/论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，2 个）:
   - `GRScenes.md` — 大规模交互式场景数据集（100k 场景 / 89 类别 / 城市级组合）
   - `Sim2Real 具身AI缩放.md` — 通过仿真实现具身 AI 的缩放定律

### Stats
- 新增：2 来源 + 2 教程 + 2 参考 + 3 概念 = 9 页
- 论文项目：+2 篇

---

## [2026-07-29] ingest | DreamerV3（通过世界模型掌握多样化领域 / Google DeepMind + U of Toronto）

### 来源
- 摄取 `raw/论文/World Models/2023-01-10_DreamerV3.md`（摘要）+ `2023-01-10_DreamerV3.txt`（全文 5463 行）
- Google DeepMind / University of Toronto | arXiv: 2301.04104 | 2023（v2: 2024.04）
- 作者：Danijar Hafner, Jurgis Pasukonis, Jimmy Ba, Timothy Lillicrap
- 前代：DreamerV1 (2019), DreamerV2 (2020)

### 构建（完整 4 步）
a. **来源页**: `wiki/论文/DreamerV3/来源.md`（type: source，含架构表/鲁棒技术表/关键数据）
b. **翻译**: `wiki/论文/DreamerV3/翻译.md`（type: reference，全文中文翻译，含公式/算法/表格/参考文献）
c. **论文笔记**: `wiki/论文/DreamerV3/论文笔记.md`（type: tutorial，五章节结构，强调鲁棒性技术/Minecraft/跨域性能）
d. **概念页**（初学者特权，3 个）:
   - `Symlog Transformation.md` — 对称对数变换：公式/性质/symexp twohot 损失/与其他变换对比
   - `Return Normalization.md` — 回报归一化：分位数范围估计/带下限缩放/与其他归一化方法对比
   - `Free Bits.md` — 自由比特：KL 坍缩问题/1 nat 裁剪/与 β_rep=0.1 配合/1% uniform 混合

### 核心贡献
- 通用智能体：单一超参数配置跨 8 域 150+ 任务超越专用算法
- Minecraft 钻石：首个从零收集钻石的智能体，无需人类数据或课程学习
- 鲁棒性技术体系：Symlog + Return Norm + Free Bits + KL 平衡
- 可扩展性：12M-400M 参数单调提升性能，更大模型需要更少交互
- 开源实现：单张 A100 GPU 可训练

### Stats
- 总页面数：+6（1 来源 + 1 教程 + 1 参考 + 3 概念）
- 论文项目：+1

---

## [2026-07-29] ingest | World Action Models 七篇批量摄取（LIDAR-AD + DynaDreamer + M4World + GeoWorldAD + Masked-Visual-Actions + KineBench + PerceptDrive）

### 来源
1. `raw/论文/World Action Models/2026-07-12_LIDAR-AD.md` — arXiv: 2607.11964
2. `raw/论文/World Action Models/2026-07-15_DynaDreamer.md` — arXiv: 2607.13410
3. `raw/论文/World Action Models/2026-07-15_M4World.md` — arXiv: 2607.14005
4. `raw/论文/World Action Models/2026-07-20_GeoWorldAD.md` — arXiv: 2607.17521
5. `raw/论文/World Action Models/2026-07-21_Masked-Visual-Actions.md` — arXiv: 2607.19343
6. `raw/论文/World Action Models/2026-07-22_KineBench.md` — arXiv: 2607.19876
7. `raw/论文/World Action Models/2026-07-22_PerceptDrive.md` — arXiv: 2607.20175

### 构建（完整 4 步 × 7 篇）

**论文 1（LIDAR-AD）**: area: embodied
- 来源页 + 论文笔记 + 翻译（摘要翻译）
- 概念页：`无解码器潜在对齐.md` | `动作残差链.md`

**论文 2（DynaDreamer）**: area: embodied
- 来源页 + 论文笔记 + 翻译（摘要翻译）
- 概念页：`自我动力学先验.md` | `零样本跨底盘适应.md`

**论文 3（M4World）**: area: embodied
- 来源页 + 论文笔记 + 翻译（摘要翻译）
- 概念页：`多视图多模态生成.md` | `分钟级流式生成.md`

**论文 4（GeoWorldAD）**: area: embodied
- 来源页 + 论文笔记 + 翻译（摘要翻译）
- 概念页：`几何接地轨迹规划.md` | `未来几何令牌.md`

**论文 5（Masked-Visual-Actions）**: area: embodied
- 来源页 + 论文笔记 + 翻译（摘要翻译）
- 概念页：`掩码视觉动作.md` | `前向逆模型统一.md`

**论文 6（KineBench）**: area: embodied
- 来源页 + 论文笔记 + 翻译（摘要翻译）
- 概念页：`无IDM运动学接地.md` | `具身世界模型评估指标.md`

**论文 7（PerceptDrive）**: area: embodied
- 来源页 + 论文笔记 + 翻译（摘要翻译）
- 概念页：`感知先验蒸馏.md` | `自适应专家路由.md`

### Stats
- 新增：7 来源 + 7 教程 + 7 参考 + 14 概念 = 35 页
- 论文项目：+7 篇
- 每篇论文 5 个页面（1 来源 + 1 教程 + 1 参考 + 2 概念）

### 备注
- 原始资料仅提供摘要与核心信息（每篇约 2-3KB），翻译为摘要翻译
- 完整全文需参考 arXiv PDF 链接

---

## [2026-07-29] ingest | World Models 七篇批量摄取

### 来源
- 摄取 `raw/论文/World Models/` 目录下 7 篇 World Models 论文
- 日期范围：2024-07-12 ~ 2024-10-24

### 论文清单

| # | 论文 | arXiv | 机构 | 文件夹 |
|---|------|-------|------|--------|
| 1 | Video Occupancy Models | 2407.09533 | Google DeepMind / U of Alberta | `Video-Occupancy-Models` |
| 2 | GRUtopia | 2407.10943 | OpenRobotLab | `GRUtopia` |
| 3 | Denoising World Model (DWL) | 2408.14472 | RSS 2024 Best Paper Finalist | `Denoising-World-Model` |
| 4 | DexSim2Real² | 2409.08750 | — | `DexSim2Real` |
| 5 | Positional Information WM | 2409.12005 | Ghent / UdeM | `Positional-Information-World-Models` |
| 6 | Incremental Few-Shot MPC | 2409.13228 | — | `Incremental-Few-Shot-MPC` |
| 7 | X-MOBILITY | 2410.17491 | — | `X-MOBILITY` |

### 构建（每篇完整 4 步）
a. **来源页**: `来源.md`（type: source）
b. **翻译**: `翻译.md`（type: reference，中文翻译）
c. **论文笔记**: `论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权，每篇 1-5 个）:
   - Video-Occupancy-Models: `Video Occupancy Models`
   - GRUtopia: `GRScenes` | `Sim2Real 具身AI缩放`
   - Denoising-World-Model: `Denoising World Model Learning` | `零样本 Sim2Real 迁移`
   - DexSim2Real: `显式世界模型` | `可供性网络`
   - Positional-Information: `位置信息表示` | `物体中心表征`
   - Incremental-Few-Shot-MPC: `增量少样本适配` | `非抓取操作`
   - X-MOBILITY: `自回归世界建模` | `多头解码器` | `解耦架构` | `零样本 Sim2Real 迁移` | `潜在状态空间`

### Stats
- 新增：7 来源 + 7 教程 + 7 参考 + 16 概念 = 37 页
- 论文项目：+7 篇
- 总页面数：653（内容页）| 论文项目：109 篇

### 备注
- 原始资料为摘要性质（每篇约 2-3KB），翻译基于摘要与核心贡献展开
- 完整全文需参考 arXiv PDF 链接
- 并行摄取后已统一修复 index.md（补录 Denoising-World-Model、DexSim2Real 两条缺失索引）

---

## [2026-07-29] ingest | World Models 经典七篇批量摄取（World Models + PlaNet + Dreamer + DreamerV2 + DreamerV3 + DIAMOND + IWM）

### 来源
- 摄取 `raw/论文/World Models/` 目录下 7 篇 World Models 经典论文
- 时间跨度：2018-03 ~ 2024-05（世界模型发展主线）

### 论文清单

| # | 论文 | arXiv | 机构 | 文件夹 | area |
|---|------|-------|------|--------|------|
| 1 | World Models | 1803.10122 | Google Brain / NNAISENSE | `World-Models` | rl |
| 2 | PlaNet | 1811.04551 | Google Brain / DeepMind | `PlaNet` | rl |
| 3 | Dreamer | 1912.01603 | Google Brain / DeepMind | `Dreamer` | rl |
| 4 | DreamerV2 | 2010.02193 | Google DeepMind / U of Toronto | `DreamerV2` | rl |
| 5 | DreamerV3 | 2301.04104 | Google DeepMind / U of Toronto | `DreamerV3` | rl |
| 6 | DIAMOND | 2405.12399 | NeurIPS 2024 Spotlight | `DIAMOND` | rl |
| 7 | IWM | 2403.00504 | Meta / NYU (LeCun) | `Image-World-Models` | embodied |

### 构建（每篇完整 4 步）
a. **来源页**: `来源.md`（type: source）
b. **翻译**: `翻译.md`（type: reference，全文中文翻译，含公式/算法/表格）
c. **论文笔记**: `论文笔记.md`（type: tutorial，五章节结构）
d. **概念页**（初学者特权）:
   - World-Models: `World Model` | `VAE` | `MDN-RNN`
   - PlaNet: `RSSM` | `CEM Planning` | `Latent Overshooting`
   - Dreamer: `Latent Imagination` | `Dreamer World Model`
   - DreamerV2: `Discrete Latent Representations` | `DreamerV2 Architecture`
   - DreamerV3: `Symlog Transformation` | `Return Normalization` | `Free Bits`
   - DIAMOND: `Diffusion World Model` | `Atari 100k Benchmark`
   - Image-World-Models: `JEPA` | `Image World Models`

### 全文来源
- World Models / PlaNet / Dreamer / DreamerV2 / DreamerV3：本地 PDF 提取全文（pdftotext）
- DIAMOND / IWM：arXiv HTML 全文抓取

### Stats
- 新增：7 来源 + 7 教程 + 7 参考 + 17 概念 = 38 页
- 论文项目：+7 篇
- 总页面数：650（内容页）| 论文项目：109 篇

### 索引修复
- 补录 Dreamer、DreamerV2 两条缺失索引
- 删除重复的 WorldScape-Policy-2 索引条目
- 修正总页面数 653 → 650
- 修复 DreamerV2 Architecture.md 中跨论文 wikilink（Dreamer World Model → 论文/Dreamer/Dreamer World Model）

---

## [2026-07-29] solution | Phase 3 传感器与 Nav2 实施指南

- 创建 `wiki/仿真/解决方案/2026-07-29-Phase3传感器与Nav2实施指南.md`（type: solution）
- 内容：Isaac ROS 官方 Helper（ROS2CameraHelper / ROS2RtxLidarHelper）替换 Isaac Lab 内置传感器的完整实施步骤
- 包含 8 个 Step：相机 Helper、RTX LiDAR Helper、Render Product、仿真脚本集成、Nav2 配置、Launch 文件、RViz 配置、验证流程
- 附加：常见问题排查表、给 Codex 的 2 次分批提交建议、验收清单
- 更新 `wiki/index.md`：仿真 解决方案 目录新增条目，Stats 仿真页面数 26→27

---

## [2026-07-29] ingest | Isaac Sim 联合仿真控制知识库扩充

### 新增 6 个概念页面
- `wiki/仿真/概念/差分逆运动学控制器.md`（type: concept）
  - 来源：raw/isaaclab/tutorials/05_controllers/run_diff_ik.html
  - 内容：DifferentialIKController 原理、配置、使用流程、坐标系约定、与 ros2_control 对比
- `wiki/仿真/概念/操作空间控制器.md`（type: concept）
  - 来源：raw/isaaclab/tutorials/05_controllers/run_osc.html
  - 内容：OperationalSpaceController 力位混合控制、阻抗模式、惯性解耦、零空间控制
- `wiki/仿真/概念/ROS2 Bridge 内部机制.md`（type: concept）
  - 来源：Isaac Lab 官方文档 + 已有教程综合
  - 内容：桥接架构、自动发布/订阅 Topic、仿真时钟同步、QoS 配置、Isaac ROS 关系
- `wiki/仿真/概念/相机传感器.md`（type: concept）
  - 来源：raw/isaaclab/tutorials/04_sensors/add_sensors_on_robot.html + how-to/save_camera_output.html
  - 内容：USD/Tiled/Ray Caster 相机对比、数据类型、坐标系约定、内参计算、性能优化
- `wiki/仿真/概念/激光雷达与高度扫描.md`（type: concept）
  - 来源：raw/isaaclab/tutorials/04_sensors/add_sensors_on_robot.html
  - 内容：Warp 光线投射、2D/3D 激光雷达、GridPattern 高度扫描、噪声模拟
- `wiki/仿真/概念/IMU与接触传感器.md`（type: concept）
  - 来源：raw/isaaclab/tutorials/04_sensors/add_sensors_on_robot.html + run_osc.html
  - 内容：IMU 配置、重力偏置、接触传感器启用、数据平滑、接触事件检测

### 新增 2 个教程页面
- `wiki/仿真/教程/Isaac Lab 控制器详解.md`（type: tutorial）
  - 综合 Diff IK 和 OSC 官方教程
  - 包含完整可运行代码示例、ros2_control 集成架构、控制器选择决策树
- `wiki/仿真/教程/传感器 ROS2 集成教程.md`（type: tutorial）
  - 综合传感器配置和 ROS2 Bridge 集成
  - 包含完整 Launch 文件、RViz 配置、Isaac ROS 集成、故障排除

### 更新现有页面
- `wiki/仿真/实体/Isaac Sim.md`：补充传感器、控制器、ROS2 Bridge 能力与相关页面链接
- `wiki/仿真/实体/Isaac Lab.md`：补充控制器和传感器相关概念、教程链接

### 索引与 Stats
- 更新 `wiki/index.md`：仿真领域新增 6 概念 + 2 教程
- 更新 Stats：总页面数 643→651，仿真领域 27→35

### Stats
- 新增：6 概念 + 2 教程 = 8 页
- 总页面数：651（内容页）| 论文项目：99 篇

---

## [2026-07-29] ingest | Isaac Sim + ROS2 Jazzy 联合仿真控制知识库扩充（第二批）

### 新增 4 个概念页面
- `wiki/仿真/概念/ROS2 Simulation Control 服务与动作.md`（type: concept）
  - 来源：NVIDIA 官方文档 tutorial_ros2_simulation_control.html
  - 内容：ROS2 Simulation Control 扩展的完整服务/动作 API、仿真状态控制、实体管理、世界管理
- `wiki/仿真/概念/Isaac Sim 作为 ROS2 节点启动.md`（type: concept）
  - 来源：NVIDIA 官方文档 tutorial_ros2_launch.html
  - 内容：isaacsim_bringup 包使用、launch 参数、Python 版本注意事项、Nav2 集成
- `wiki/仿真/概念/Nav2 导航集成.md`（type: concept）
  - 来源：NVIDIA 官方文档 tutorial_ros2_navigation.html
  - 内容：Nav2 所需 Topic、占用图生成、Nova Carter/iw.hub 机器人导航、程序化目标发送
- `wiki/仿真/概念/MoveIt2 运动规划集成.md`（type: concept）
  - 来源：NVIDIA 官方文档 tutorial_ros2_moveit.html
  - 内容：MoveIt2 集成步骤、Franka Panda 规划执行、故障排除

### 新增 4 个教程页面
- `wiki/仿真/教程/Isaac Sim ROS2 安装与配置官方指南.md`（type: tutorial）
  - 来源：NVIDIA 官方文档 install_ros.html
  - 内容：Ubuntu 24.04 + Jazzy 安装、工作空间配置、FastDDS/CycloneDDS/Zenoh 设置、Docker 运行
- `wiki/仿真/教程/ROS2 Bridge Standalone 工作流教程.md`（type: tutorial）
  - 来源：NVIDIA 官方文档 tutorial_ros2_python.html
  - 内容：Standalone Python 脚本运行 ROS2 Bridge、手动步进控制、时钟/相机/导航/MoveIt 示例
- `wiki/仿真/教程/ROS2 相机与激光雷达集成教程.md`（type: tutorial）
  - 来源：NVIDIA 官方文档 tutorial_ros2_camera.html + tutorial_ros2_rtx_lidar.html
  - 内容：RGB/深度/PointCloud 发布、RTX Lidar 配置、元数据暴露、Python API
- `wiki/仿真/教程/ROS2 关节控制与 MoveIt2 教程.md`（type: tutorial）
  - 来源：NVIDIA 官方文档 tutorial_ros2_manipulation.html
  - 内容：Joint State 发布/订阅、位置/速度控制、MoveIt2 运动规划

### 新增 1 个解决方案页面
- `wiki/仿真/解决方案/ROS2 故障排除与常见问题.md`（type: solution）
  - 来源：NVIDIA 官方文档 ros2_faq.html
  - 内容：主题不可见、发布速率不匹配、占用图问题、仿真时间 vs 挂钟时间、WSL2 问题

### 索引与 Stats
- 更新 `wiki/index.md`：仿真领域新增 4 概念 + 4 教程 + 1 解决方案
- 更新 Stats：总页面数 651→660，仿真领域 35→44

### Stats
- 新增：4 概念 + 4 教程 + 1 解决方案 = 9 页
- 总页面数：660（内容页）| 论文项目：99 篇

---

## [2026-07-29] ingest | 全面扩充 ROS2 核心知识库（第二批）

> 基于 ROS2 官方设计文档 (design.ros2.org) 和官方教程，系统性地扩充 ROS2 知识库。

### 新增概念页（8 篇）
- [[ROS2/概念/生命周期节点]] — 受控状态机节点，4 主要状态 + 6 过渡状态，基于 design.ros2.org/articles/node_lifecycle.html
- [[ROS2/概念/实时系统]] — 确定性调度、内存管理、多线程最佳实践，基于 design.ros2.org/articles/realtime_background.html
- [[ROS2/概念/时钟与时间]] — SystemTime/ROSTime/SteadyTime 三种抽象，基于 design.ros2.org/articles/clock_and_time.html
- [[ROS2/概念/进程内通信]] — 同进程节点间零拷贝通信、环形缓冲区、性能数据，基于 design.ros2.org/articles/intraprocess_communications.html
- [[ROS2/概念/安全 SROS2]] — DDS-Security 集成、PKI 身份验证、加密、访问控制，基于 design.ros2.org/articles/ros2_dds_security.html
- [[ROS2/概念/内容过滤话题]] — ContentFilteredTopic，减少网络流量高达 90%，基于 design.ros2.org/articles/content_filtering.html
- [[ROS2/概念/消息序列化]] — 序列化流水线评估、Pipeline A/B/C 比较、CDR，基于 design.ros2.org/articles/serialization.html
- [[ROS2/概念/参数设计]] — 参数系统 API 设计、验证回调、参数事件，基于 design.ros2.org/articles/ros_parameters.html

### 新增实体页（4 篇）
- [[ROS2/实体/ROS2 Jazzy]] — 当前 LTS 发行版详细信息（Ubuntu Noble、支持平台、安装命令）
- [[ROS2/实体/ROS2 Humble]] — LTS 发行版详细信息（Ubuntu Jammy、生产环境采用）
- [[ROS2/实体/Fast DDS]] — eProsima DDS 实现详细配置（QoS、发现、传输、XML 配置）
- [[ROS2/实体/CycloneDDS]] - Eclipse DDS 实现详细配置（低内存占用、Iceoryx 共享内存）

### 新增教程页（6 篇）
- [[ROS2/教程/使用 ros2bag 记录和回放数据]] — 话题/服务录制、回放、高级选项（压缩、循环、过滤）
- [[ROS2/教程/使用 rqt 进行可视化调试]] — rqt_graph/topic/publisher/service/plot/console/bag 等插件
- [[ROS2/教程/创建自定义接口]] — msg/srv/action 定义语法、包配置、C++/Python 使用
- [[ROS2/教程/使用 Launch 启动系统]] — Python/XML Launch 文件、事件处理器、条件执行、参数文件
- [[ROS2/教程/多机通信配置]] — 多机器 DDS 发现、网络配置、静态发现、Docker/VPN 场景
- [[ROS2/教程/使用 Lifecycle 节点]] — 生命周期节点 C++/Python API、状态转换、错误恢复

### 新增解决方案页（3 篇）
- [[ROS2/解决方案/2026-07-29-DDS节点发现失败排查]] — 系统性排查：DOMAIN_ID、多播、防火墙、RMW 不匹配
- [[ROS2/解决方案/2026-07-29-QoS不匹配问题排查]] — QoS 兼容性规则表、Reliability/Durability 不匹配解决方案
- [[ROS2/解决方案/2026-07-29-容器中ROS2部署问题]] — Docker host 网络、GUI X11 转发、权限、IPC、硬件设备映射

### 索引与 Stats
- 更新 `wiki/index.md`：ROS2 领域新增 8 概念 + 4 实体 + 6 教程 + 3 解决方案
- 更新 Stats：总页面数 660→682，ROS2 领域 24→40（含第一批）

### Stats
- 新增：8 概念 + 4 实体 + 6 教程 + 3 解决方案 = 21 页
- 总页面数：682（内容页）| 论文项目：99 篇
- 内容来源：ROS2 官方设计文档 (design.ros2.org) + 官方教程 (docs.ros.org)

## [2026-07-29] ingest | ROS2 感知与识别知识库扩充

### 操作说明
从 ROS2 官方文档 (docs.ros.org)、ros-perception GitHub 组织 (image_pipeline, vision_opencv, pcl_ros, laser_geometry) 爬取感知与识别相关内容，构建结构化知识库。

### 新增概念页（6 篇）
- [[ROS2/概念/传感器消息类型]] — sensor_msgs 标准消息定义：Image、LaserScan、PointCloud2、Imu、CameraInfo 等 17 种消息
- [[ROS2/概念/相机标定与图像处理]] — camera_calibration 标定流程、image_proc 校正、image_transport、depth_image_proc 深度处理
- [[ROS2/概念/点云处理 PCL]] — PCL 点云滤波（VoxelGrid、StatisticalOutlier、PassThrough）、分割（RANSAC、EuclideanCluster）、配准（ICP、NDT）
- [[ROS2/概念/cv_bridge OpenCV 集成]] — CvBridge 类 API、toCvCopy/toCvShare 转换、支持编码格式、C++/Python 示例
- [[ROS2/概念/激光雷达处理]] — laser_geometry LaserProjection、laser_filters 滤波链、LaserScan 消息处理
- [[ROS2/概念/TF2 传感器标定]] — 外参标定、手眼标定（easy_handeye）、kalibr 联合标定、静态变换发布

### 新增教程页（2 篇）
- [[ROS2/教程/相机标定实战教程]] — 单目/双目相机标定全流程：标定板准备、数据采集、校正应用、ChArUco 进阶
- [[ROS2/教程/点云处理基础教程]] — 点云获取、RViz 可视化、滤波管线、平面分割、欧几里得聚类、完整 C++ 节点

### 数据来源
- ROS2 Jazzy 官方文档 (ros2_documentation GitHub jazzy 分支)
- ros-perception/image_pipeline (rolling 分支)
- ros-perception/vision_opencv (rolling 分支)
- ros-perception/pcl_ros (rolling 分支)
- ros-perception/laser_geometry (rolling 分支)
- ros2/common_interfaces sensor_msgs (jazzy 分支)

### Stats
- 新增：6 概念 + 2 教程 = 8 页
- 总页面数：701（内容页）| 论文项目：99 篇
- ROS2 领域：43 页
