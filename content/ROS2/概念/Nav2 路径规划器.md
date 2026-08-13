---
type: concept
area: ros2
tags:
  - nav2
  - planner
  - path-planning
  - a-star
  - hybrid-a-star
  - theta-star
  - smac
sources:
  - https://docs.nav2.org/
  - https://github.com/ros-planning/navigation2/tree/main/nav2_smac_planner
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/MtD8dI0Gzo6r7KxWYk4czt1NnDb
---

# Nav2 路径路径规划器

Nav2 的路径规划器（Planner）负责在已知地图上计算从起点到终点的**全局最优路径**。规划器以插件形式实现，可通过配置文件灵活切换。

## 规划器架构

### Planner Server

规划器封装在 **Planner Server** 中，通过 `ComputePathToPose` Action 对外提供服务：

```
Client → ComputePathToPose Action → Planner Server → 加载插件 → 计算路径 → 返回 Path
```

### 插件接口

所有规划器继承自 `nav2_core::GlobalPlanner` 接口：

```cpp
class GlobalPlanner {
public:
  virtual void configure(...);
  virtual void activate();
  virtual void deactivate();
  virtual nav_msgs::msg::Path createPath(
    const geometry_msgs::msg::PoseStamped& start,
    const geometry_msgs::msg::PoseStamped& goal) = 0;
};
```

## 可用规划器插件

### 规划器对比总览

| 规划器 | 算法 | 适用机器人 | 路径质量 | 计算速度 |
|--------|------|-----------|---------|---------|
| **NavFn** | Dijkstra / A* | 圆形差速/全向 | 中等（锯齿状） | 快 |
| **Smac Planner 2D** | A* (8-connected) | 圆形差速/全向 | 良好 | 较快 |
| **Smac Planner Hybrid** | Hybrid-A* | 阿克曼/腿式/车式 | 优秀（运动学可行） | 中等 |
| **Smac Planner Lattice** | State Lattice | 任意（SE2 碰撞检查） | 优秀（运动学可行） | 中等 |
| **Theta Star** | Lazy Theta* | 差速/全向 | 良好（任意角） | 较快 |

---

## NavFn Planner

### 算法原理

NavFn 使用**势场法（Potential Field）**结合 Dijkstra 或 A* 搜索：

1. 从目标点开始进行 Dijkstra/A* 扩展
2. 计算每个栅格的势值（到目标的距离 + 障碍物代价）
3. 从起点沿势场梯度下降得到路径

### 特点

- **优点**：稳定可靠（10+ 年验证），计算快速
- **缺点**：路径呈锯齿状（grid-aligned），不适合非圆形机器人
- **适用**：圆形差速/全向机器人，对路径质量要求不高的场景

### 配置示例

```yaml
planner_server:
  ros__parameters:
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_navfn_planner/NavFnPlanner"
      tolerance: 0.5            # 容差（无法到达精确位姿时）
      use_astar: True           # 使用 A*（False 则用 Dijkstra）
      allow_unknown: True       # 允许在未知区域规划
```

---

## Smac Planner（SmacPlanner）

Smac Planner 是 Nav2 中**功能最丰富的规划器集合**，包含三个独立插件。

### SmacPlanner2D

#### 算法原理

- 基于**高度优化的 A* 算法**
- 支持 **8-connected** 邻域搜索
- 内置**代价感知惩罚函数**，使路径远离高代价区域
- 包含**梯度下降平滑器**，输出平滑路径

#### 性能数据

| 地图大小 | 角分辨率 | 规划时间 |
|---------|---------|---------|
| 147,456 cells | 72 bins | 2-20 ms |
| 344,128 cells | 72 bins | 30-200 ms |

#### 配置示例

```yaml
planner_server:
  ros__parameters:
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_smac_planner/SmacPlanner2D"
      tolerance: 0.125
      downsample_costmap: True       # 是否降采样
      downsampling_factor: 2         # 降采样因子
      allow_unknown: True
      max_iterations: 1000000        # 最大迭代次数（-1 禁用）
      max_on_approach_iterations: 1000
      max_planning_time: 2.0         # 最大规划时间（秒）
      cost_travel_multiplier: 2.0    # 代价乘数（1.0 速度优先，2.0 平衡）
      smoother:
        max_iterations: 1000
        w_smooth: 0.3
        w_data: 0.2
```

### SmacPlannerHybrid（Hybrid-A*）

#### 算法原理

基于 Dolgov 等人的 **Hybrid-A* 算法**，核心思想：

1. **连续状态离散化**：在 SE2（X, Y, θ）空间搜索
2. **运动基元（Motion Primitives）**：预计算转向角度对应的运动轨迹
3. **解析扩展（Analytic Expansion）**：使用 Reeds-Shepp/Dubin 曲线直接连接到目标
4. **多分辨率搜索**：在开阔区域使用粗分辨率加速

#### 运动模型

| 模型 | 说明 | 适用 |
|------|------|------|
| **Dubin** | 只能前进，最小转弯半径约束 | 车式机器人 |
| **Reeds-Shepp** | 可前进+后退 | 停车场景、阿克曼 |

#### 配置示例

```yaml
planner_server:
  ros__parameters:
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_smac_planner/SmacPlannerHybrid"
      minimum_turning_radius: 0.4      # 最小转弯半径（m）
      motion_model_for_search: "DUBIN" # DUBIN 或 REEDS_SHEPP
      lookup_table_size: 20.0          # 查找表大小
      cache_obstacle_heuristic: True   # 缓存障碍物启发式
      reverse_penalty: 2.0             # 后退惩罚（≥1）
      change_penalty: 0.3              # 换向惩罚（≥0）
      non_straight_penalty: 1.25       # 非直线惩罚（≥1）
      cost_penalty: 2.0                # 代价惩罚（1.3-3.5 合理）
      analytic_expansion_ratio: 3.5    # 解析扩展比率（2.0-5.0）
      analytic_expansion_max_length: 3.0
      max_planning_time: 5.0
      allow_unknown: True
      smooth_path: True
      smoother:
        max_iterations: 1000
        w_smooth: 0.3
        w_data: 0.2
        do_refinement: True            # 递归平滑 3 次
```

#### 参数调优指南

| 参数 | 调优建议 |
|------|---------|
| `minimum_turning_radius` | 不应低于物理限制；增大可提高 CPU 性能并使路径更直 |
| `reverse_penalty` | 2.0-3.0 可有效抑制不必要的后退 |
| `non_straight_penalty` | 增大可产生更直的路径 |
| `cost_penalty` | 1.7-6.0 范围，增大可更好避障 |
| `analytic_expansion_ratio` | 3.0-5.0 帮助更快到达目标 |

### SmacPlannerLattice（State Lattice）

#### 算法原理

基于 **State Lattice** 方法：

1. 使用**可配置的最小控制集（Minimum Control Set）**
2. 支持多种预定义模型：阿克曼、腿式、差速、全向
3. 与 Hybrid-A* 共享解析扩展和启发式优化

#### 配置示例

```yaml
planner_server:
  ros__parameters:
    planner_plugins: ["GridBased"]
    GridBased:
      plugin: "nav2_smac_planner/SmacPlannerLattice"
      minimum_turning_radius: 0.4
      reverse_penalty: 2.0
      change_penalty: 0.3
      non_straight_penalty: 1.25
      cost_penalty: 2.0
      analytic_expansion_ratio: 3.5
      allow_reverse_expansion: False  # 是否允许反向扩展（分支因子翻倍）
      rotation_penalty: 5.0           # 原地旋转惩罚
      max_planning_time: 5.0
```

---

## Theta Star Planner

### 算法原理

Theta* 是 A* 的**任意角（any-angle）**变体：

1. 执行标准 A* 搜索
2. 对每个扩展节点进行**视线检查（Line of Sight, LOS）**
3. 如果当前节点与祖父节点有视线连接，则跳过中间节点
4. 产生更直、更短的路径

### 代价函数

```
g(neigh) = g(curr) + w_euc_cost × euc_cost(curr, neigh) 
         + w_traversal_cost × (costmap_cost / LETHAL_COST)²

h(neigh) = w_heuristic_cost × euc_cost(neigh, goal)

f(neigh) = g(neigh) + h(neigh)
```

### 配置示例

```yaml
planner_server:
  ros__parameters:
    planner_plugin_types: ["nav2_theta_star_planner::ThetaStarPlanner"]
    planner_plugin_ids: ["GridBased"]
    GridBased:
      how_many_corners: 8          # 4 或 8 连接
      w_euc_cost: 1.0              # 路径长度权重
      w_traversal_cost: 2.0        # 穿越代价权重
      w_heuristic_cost: 1.0        # 启发式权重（通常不改）
```

### 调优建议

| 场景 | 建议 |
|------|------|
| 开放空间对角穿越 | 使用 `w_traversal_cost: 5.0` + 平滑势场 |
| 走廊环境 | 增大 `w_euc_cost` 使路径更直 |
| 计算速度优先 | 降低 `w_traversal_cost` |

---

## 规划器选择指南

### 按机器人类型选择

| 机器人类型 | 推荐规划器 | 原因 |
|-----------|-----------|------|
| 圆形差速（TurtleBot3） | SmacPlanner2D 或 NavFn | 简单高效 |
| 阿克曼转向（Car-like） | SmacPlannerHybrid (Dubin) | 运动学可行路径 |
| 可倒车阿克曼 | SmacPlannerHybrid (Reeds-Shepp) | 支持后退运动 |
| 腿式机器人 | SmacPlannerHybrid | SE2 碰撞检查 |
| 全向移动 | SmacPlanner2D 或 Lattice | 支持全向运动 |
| 高速车式 | SmacPlannerHybrid | 曲率约束防止侧翻 |

### 按场景选择

| 场景 | 推荐规划器 |
|------|-----------|
| 狭窄走廊 | SmacPlannerHybrid |
| 开阔仓库 | SmacPlanner2D + 降采样 |
| 停车场 | SmacPlannerHybrid (Reeds-Shepp) |
| 室内办公 | Theta Star 或 SmacPlanner2D |

---

## 性能优化

### 降采样（Downsampling）

对大型地图使用 Costmap Downsampler 可显著加速：

```yaml
GridBased:
  downsample_costmap: True
  downsampling_factor: 2    # 2x 降采样可减少 4x 扩展
```

> **注意**：降采样会使小障碍物显得更大，降低接近精度。

### 启发式缓存

```yaml
GridBased:
  cache_obstacle_heuristic: True   # 相同目标重复规划加速 ~40x
```

### 调试可视化

```yaml
GridBased:
  debug_visualizations: True       # 发布扩展到 /expansions（CPU 密集）
```

---

## 相关概念

- [[Nav2 导航栈架构]] - 规划器在整体架构中的位置
- [[Nav2 Costmap 代价地图]] - 规划器的输入数据
- [[Nav2 控制器]] - 执行规划器输出的路径
- [[SLAM 同步定位与建图]] - 生成规划器使用的地图
