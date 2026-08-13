---
type: concept
area: ros2
tags:
  - ompl
  - motion-planning
  - sampling-based
  - optimization
  - ros2
  - moveit2
sources:
  - https://moveit.github.io/moveit_tutorials/doc/ompl_interface/ompl_interface_tutorial.html
  - https://moveit.ai/documentation/concepts/
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/PYMAdplS1ojZZ0xSNkncU26Un4d
---

# 运动规划算法 OMPL

> OMPL (Open Motion Planning Library) 是 MoveIt 2 默认的运动规划库，提供先进的采样-based 运动规划算法。

## 1. OMPL 概述

OMPL 是一个开源的运动规划库，提供大量先进的采样-based 算法。其核心特点：

- **机器人无关性**：OMPL 本身没有机器人概念，MoveIt 提供机器人学后端
- **概率完备性**：如果解存在，最终一定能找到（但不能报告解不存在）
- **多种算法**：RRT、PRM、EST、KPIECE 等数十种规划器
- **可扩展**：支持自定义优化目标和终止条件

## 2. 配置 (ompl_planning.yaml)

OMPL 配置通常在机器人的 `moveit_config` 包的 `ompl_planning.yaml` 文件中定义：

```yaml
planning_plugin: ompl_interface/OMPLPlannerManager
request_adapters: >-
  default_planner_request_adapters/AddTimeParameterization
  default_planner_request_adapters/ResolveConstraintFrames
start_state_max_bounds_error: 0.1
planner_configs:
  SBLkConfigDefault:
    type: geometric::SBL
    range: 0.0  # Max motion added to tree. ==> maxDistance_ default: 0.0, if 0.0, set on setup()
  ESTkConfigDefault:
    type: geometric::EST
    range: 0.0
    goal_bias: 0.05
  LBKPIECEkConfigDefault:
    type: geometric::LBKPIECE
    range: 0.0
    border_fraction: 0.9
    min_valid_path_fraction: 0.5
  BKPIECEkConfigDefault:
    type: geometric::BKPIECE
    range: 0.0
    border_fraction: 0.9
    failed_expansion_score_factor: 0.5
    min_valid_path_fraction: 0.5
  KPIECEkConfigDefault:
    type: geometric::KPIECE
    range: 0.0
    goal_bias: 0.05
    border_fraction: 0.9
    failed_expansion_score_factor: 0.5
    min_valid_path_fraction: 0.5
  RRTkConfigDefault:
    type: geometric::RRT
    range: 0.0
    goal_bias: 0.05
  RRTConnectkConfigDefault:
    type: geometric::RRTConnect
    range: 0.0
  RRTstarkConfigDefault:
    type: geometric::RRTstar
    range: 0.0
    goal_bias: 0.05
    optimization_objective: PathLengthOptimizationObjective
  TRRTkConfigDefault:
    type: geometric::TRRT
    range: 0.0
    goal_bias: 0.05
    max_states_failed: 10
    temp_change_factor: 2.0
    min_temperature: 10e-10
    init_temperature: 10e-6
    frountier_threshold: 0.0
    frountier_node_ratio: 0.1
    k_constant: 0.0
  PRMkConfigDefault:
    type: geometric::PRM
    max_nearest_neighbors: 10
  PRMstarkConfigDefault:
    type: geometric::PRMstar
arm:
  default_planner_config: RRTConnectkConfigDefault
  planner_configs:
    - SBLkConfigDefault
    - ESTkConfigDefault
    - LBKPIECEkConfigDefault
    - BKPIECEkConfigDefault
    - KPIECEkConfigDefault
    - RRTkConfigDefault
    - RRTConnectkConfigDefault
    - RRTstarkConfigDefault
    - TRRTkConfigDefault
    - PRMkConfigDefault
    - PRMstarkConfigDefault
```

## 3. 关键配置参数

### 3.1 Longest Valid Segment Fraction

定义机器人运动在碰撞检查时的离散化方式，显著影响性能和可靠性：

| 参数 | 说明 | 权衡 |
|---|---|---|
| `longest_valid_segment_fraction` | 状态空间的分数，假设机器人可无碰撞通过 | 值过低→规划慢；值过高→可能漏检碰撞 |
| `maximum_waypoint_distance` | 绝对距离的离散化（与分数互斥） | 两者都设时取更保守的值 |

### 3.2 投影评估器 (Projection Evaluator)

接受关节或连杆列表来近似配置空间覆盖，被以下规划器使用：

- KPIECE、BKPIECE、LBPIECE、PDST

### 3.3 关节空间规划

参数 `enforce_joint_model_state_space` 强制所有规划使用关节空间：

| 模式 | 采样方式 | 性能影响 |
|---|---|---|
| 默认（笛卡尔空间） | IK 作为生成采样器 | 较快 |
| 强制关节空间 | 拒绝采样 | 可能显著增加规划时间 |

## 4. 规划器分类

### 4.1 基础规划器

| 规划器 | 类型 | 特点 |
|---|---|---|
| SBL | 单查询双向 | 快速，适合简单环境 |
| EST | 单查询 | 适合狭窄通道 |
| LBKPIECE / BKPIECE / KPIECE | 单查询 | 基于网格，适合高维 |
| RRT | 单查询 | 快速探索随机树 |
| RRTConnect | 单查询 | 双向 RRT，最常用 |

### 4.2 渐近最优规划器

| 规划器 | 优化目标 | 说明 |
|---|---|---|
| RRT* | 路径长度 | 渐近最优 |
| PRM* | 路径长度 | 渐近最优 |
| LazyPRM* | 路径长度 | 延迟验证 |
| BFMT | 多目标 | 双向 FMT |
| FMT | 单查询 | 快速行进树 |
| LBTRRT | 约束 | 渐近最优 |
| SPARS / SPARS2 | 稀疏 | 高质量路径 |
| T-RRT | 过渡 | 成本感知 |
| AIT* / BIT* / ABIT* | 启发式 | 增量搜索 |

### 4.3 优化目标

| 优化目标 | 说明 |
|---|---|
| `PathLengthOptimizationObjective` | 路径长度（默认） |
| `MechanicalWorkOptimizationObjective` | 机械功 |
| `MaximizeMinClearanceObjective` | 最大化最小间隙 |
| `StateCostIntegralObjective` | 状态成本积分 |
| `MinimaxObjective` | 最小化最大成本 |

## 5. 规划器终止条件

除默认时间限制外，规划器可基于以下条件终止：

| 终止条件 | 语法 | 说明 |
|---|---|---|
| 迭代次数 | `Iteration[num]` | 达到指定迭代次数 |
| 成本收敛 | `CostConvergence[solutionsWindow,epsilon]` | 成本收敛（需 OMPL 1.5.0+） |
| 精确解 | `ExactSolution` | 找到第一个可行解 |

## 6. 后处理平滑

找到初始规划后、`allowed_planning_time` 到期前的时间用于平滑：

- **路径简化**：`simplifyMax()` 函数
- **路径混合**：组合多次规划运行的最优段
- `num_planning_attempts` 影响最终路径质量

## 7. 持久化路线图

对于静态环境，跨请求重用路线图可提高性能：

| 规划器 | 类型 | 适用场景 |
|---|---|---|
| PRM | 非 Lazy | 静态环境 |
| PRM* | 非 Lazy | 静态环境 |
| LazyPRM | Lazy | 环境微小变化 |
| LazyPRM* | Lazy | 环境微小变化 |

配置参数：
- `multi_query_planning_enabled`
- `store_planner_data` / `load_planner_data`
- `planner_data_path`（需 OMPL 1.5.0+）

## 8. CHOMP 规划器

> CHOMP (Covariant Hamiltonian Optimization for Motion Planning) 是基于梯度的轨迹优化规划器。

### 8.1 核心特点

- **梯度优化**：使用协变梯度和泛函梯度
- **初始轨迹依赖**：需要初始轨迹（可以是不可行的）
- **局部最优**：快速收敛到局部最优轨迹
- **碰撞避免**：通过障碍物代价将轨迹拉出碰撞

### 8.2 关键参数 (chomp_planning.yaml)

```yaml
planning_time_limit: 10.0
max_iterations: 200
max_iterations_after_collision_free: 5
smoothness_cost_weight: 0.1
obstacle_cost_weight: 1.0
learning_rate: 0.01
smoothness_cost_velocity: 0.0
smoothness_cost_acceleration: 1.0
smoothness_cost_jerk: 0.0
ridge_factor: 0.001
use_pseudo_inverse: false
pseudo_inverse_ridge_factor: 0.001
joint_update_limit: 0.1
collision_clearance: 0.2
collision_threshold: 0.07
use_stochastic_descent: true
enable_failure_recovery: false
max_recovery_attempts: 5
trajectory_initialization_method: "quintic-spline"
```

### 8.3 CHOMP vs OMPL

| 特性 | OMPL | CHOMP |
|---|---|---|
| 类型 | 采样-based | 梯度-based |
| 完备性 | 概率完备 | 局部最优 |
| 初始轨迹 | 不需要 | 必需 |
| 碰撞处理 | 硬约束 | 软约束（代价函数） |
| 适用场景 | 复杂环境 | 轨迹优化 |

### 8.4 CHOMP 作为 OMPL 后处理

OMPL 提供无碰撞初始轨迹，CHOMP 进行优化：

```xml
<!-- ompl_chomp_planning_pipeline.launch -->
<launch>
  <include file="$(find panda_moveit_config)/launch/ompl_planning_pipeline.launch.xml"/>
  <node pkg="moveit_ros_planning" type="chomp_optimizer_adapter" name="chomp_optimizer_adapter">
    <rosparam command="load" file="$(find panda_moveit_config)/config/chomp_planning.yaml"/>
    <param name="trajectory_initialization_method" value="fillTrajectory"/>
  </node>
</launch>
```

## 9. STOMP 规划器

> STOMP (Stochastic Trajectory Optimization for Motion Planning) 是随机轨迹优化规划器。

- 基于概率的轨迹优化
- 不需要梯度信息
- 适合高维空间和非光滑代价函数
- 可处理噪声和不确定性

## 10. Pilz Industrial Motion Planner

工业级运动规划器，支持标准运动原语：

| 运动类型 | 说明 |
|---|---|
| PTP (Point-to-Point) | 点到点运动 |
| LIN (Linear) | 直线运动 |
| CIRC (Circular) | 圆弧运动 |
| Blend | 混合运动（平滑过渡） |

## 11. 相关概念

- [[MoveIt2 运动规划架构]]
- [[逆运动学求解器]]
- [[轨迹处理与优化]]
- [[碰撞检测 FCL]]
