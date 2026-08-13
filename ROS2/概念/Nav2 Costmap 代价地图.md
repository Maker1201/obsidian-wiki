---
type: concept
area: ros2
tags:
  - nav2
  - costmap
  - layers
  - inflation
  - footprint
  - obstacle
sources:
  - https://docs.nav2.org/
  - https://github.com/ros-planning/navigation2/tree/main/nav2_costmap_2d
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/NgqCdaG3ToZejyx55pQcG3sNn9b
---

# Nav2 Costmap 代价地图

Costmap 2D 是 Nav2 中**环境表示的核心数据结构**，将传感器数据转换为机器人可理解的代价栅格地图，供规划器和控制器使用。

## 基本概念

### 什么是 Costmap？

Costmap 是一个**二维栅格地图**，每个栅格存储一个代价值（cost），表示机器人占据该位置的"代价"或"风险"：

| 代价值 | 含义 |
|--------|------|
| **0** | 自由空间（可通行） |
| **1-127** | 低代价区域（可通过但有一定风险） |
| **128-253** | 代价区域（越近代价越高） |
| **254** | 致命障碍物（lethal obstacle，不可通过） |
| **255** | 未知空间（unknown） |
| **253** | 内切障碍物（inscribed obstacle） |

### 两种 Costmap

| 类型 | 用途 | 更新频率 | 范围 |
|------|------|---------|------|
| **Global Costmap** | 全局路径规划 | 低（1-2 Hz） | 覆盖整个地图 |
| **Local Costmap** | 局部避障与轨迹跟踪 | 高（5-20 Hz） | 局部窗口（如 3m × 3m） |

## 分层架构（Layered Costmap）

Costmap 采用**分层设计**，每层负责不同类型的数据输入，最终叠加合成完整代价地图。

### 核心图层

| 图层 | 功能 | 输入 | 说明 |
|------|------|------|------|
| **Static Layer** | 静态地图层 | `/map` 话题 | 加载预建地图（SLAM/AMCL 的地图） |
| **Obstacle Layer** | 障碍物层 | 传感器数据（激光/点云） | 标记实时检测到的障碍物 |
| **Voxel Layer** | 体素层 | 3D 点云数据 | 支持 3D 环境表示（高度维度） |
| **Inflation Layer** | 膨胀层 | 其他层的障碍物 | 根据机器人尺寸膨胀障碍物 |

### 可选图层

| 图层 | 功能 |
|------|------|
| **Denoise Layer** | 去除噪声点（孤立像素） |
| **Plugin Container** | 插件容器层 |
| **Ground Consistency Layer** | 地面一致性检测 |
| **Semantic Segmentation Layer** | 语义分割层 |
| **Gradient Layer** | 梯度层（自定义代价梯度） |

### 图层叠加顺序

```
Static Layer (底层)
    ↓
Obstacle Layer / Voxel Layer
    ↓
Inflation Layer (顶层，对前面所有层的结果进行膨胀)
```

## 膨胀机制（Inflation）

膨胀层是 Costmap 中最关键的图层之一，它根据机器人尺寸对障碍物进行"膨胀"，确保规划路径与障碍物保持安全距离。

### 膨胀参数

| 参数 | 说明 | 典型值 |
|------|------|--------|
| `inflation_radius` | 膨胀半径（从障碍物到零代价的距离） | 0.5 - 1.0 m |
| `cost_scaling_factor` | 代价缩放因子（控制衰减速度） | 3.0 - 10.0 |
| `inflation_radius` | 必须 ≥ 机器人外接圆半径 | - |

### 膨胀代价计算

膨胀层使用指数衰减函数计算代价：

```
cost = LETHAL_COST × exp(-1.0 × cost_scaling_factor × (dist_to_obstacle - inscribed_radius))
```

其中：
- `LETHAL_COST` = 254
- `inscribed_radius` = 机器人内切圆半径
- `dist_to_obstacle` = 到最近障碍物的距离

### 势场（Potential Fields）

> **重要提示**：膨胀层的真正价值是在整个地图上创建**一致的势场**，而不仅仅是膨胀墙壁。

- 没有势场的路径规划是次优的——路径会贴着墙壁走
- 有平滑势场的路径会自然居中，更好地处理附近移动障碍物
- 建议增加 `cost_scaling_factor` 以产生平滑势场

## 机器人足迹（Footprint）

### Footprint vs Radius

| 方式 | 适用场景 | 说明 |
|------|---------|------|
| **Radius** | 圆形机器人 | 简单高效，只需一个参数 |
| **Footprint** | 非圆形机器人 | 精确描述机器人轮廓，多边形顶点列表 |

### Footprint 配置示例

```yaml
# 圆形机器人
global_costmap:
  robot_base_frame: base_link
  robot_radius: 0.2

# 多边形机器人
local_costmap:
  robot_base_frame: base_link
  footprint: "[[0.3, 0.25], [0.3, -0.25], [-0.3, -0.25], [-0.3, 0.25]]"
```

## Costmap Filters（代价地图过滤器）

Costmap Filters 是基于图层的机制，提供**空间相关的栅格特征**，影响机器人在特定区域的行为。

### 过滤器类型

| 过滤器 | 功能 | 说明 |
|--------|------|------|
| **Keepout Filter** | 禁区过滤 | 标记机器人不可进入的区域 |
| **Speed Limit Filter** | 限速过滤 | 在特定区域限制机器人速度 |
| **Binary Filter** | 二值过滤 | 二值化代价（通过/不通过） |

### 过滤器工作原理

1. 通过 `filter_info` 话题接收过滤掩码（mask）
2. 将掩码叠加到对应区域的 costmap 上
3. 规划器和控制器根据修改后的代价调整行为

### 禁区配置示例

```yaml
filters:
  - name: keepout_filter
    type: "nav2_costmap_2D::KeepoutFilter"
    keepout_filter:
      filter_info_topic: "/filter_info"
      enabled: True
```

## 完整配置示例

### Global Costmap 配置

```yaml
global_costmap:
  global_frame: map
  robot_base_frame: base_link
  update_frequency: 1.0        # 更新频率 (Hz)
  publish_frequency: 1.0       # 发布频率 (Hz)
  width: 20.0                  # 地图宽度 (m)
  height: 20.0                 # 地图高度 (m)
  resolution: 0.05             # 分辨率 (m/cell)
  origin_x: -10.0
  origin_y: -10.0
  robot_radius: 0.2            # 机器人半径
  footprint: ""                # 多边形足迹（优先于 radius）
  
  plugins: ["static_layer", "obstacle_layer", "inflation_layer"]
  
  static_layer:
    plugin: "nav2_costmap_2d::StaticLayer"
    map_subscribe_transient_local: True
    enabled: True
  
  obstacle_layer:
    plugin: "nav2_costmap_2d::ObstacleLayer"
    enabled: True
    observation_sources: scan
    scan:
      topic: /scan
      data_type: "LaserScan"
      marking: True
      clearing: True
      obstacle_max_range: 2.5
      obstacle_min_range: 0.0
      raytrace_max_range: 3.0
      raytrace_min_range: 0.0
  
  inflation_layer:
    plugin: "nav2_costmap_2d::InflationLayer"
    enabled: True
    inflation_radius: 0.55
    cost_scaling_factor: 3.0
```

### Local Costmap 配置

```yaml
local_costmap:
  global_frame: odom
  robot_base_frame: base_link
  update_frequency: 5.0
  publish_frequency: 5.0
  rolling_window: True         # 滚动窗口模式
  width: 3.0
  height: 3.0
  resolution: 0.05
  
  plugins: ["obstacle_layer", "inflation_layer"]
  
  obstacle_layer:
    plugin: "nav2_costmap_2d::ObstacleLayer"
    enabled: True
    observation_sources: scan
    scan:
      topic: /scan
      data_type: "LaserScan"
      marking: True
      clearing: True
  
  inflation_layer:
    plugin: "nav2_costmap_2d::InflationLayer"
    enabled: True
    inflation_radius: 0.3
    cost_scaling_factor: 5.0
```

## 可视化

### RViz 显示

在 RViz 中添加以下显示：

| 显示类型 | 话题 | 说明 |
|---------|------|------|
| Map | `/global_costmap/costmap` | 全局代价地图 |
| Map | `/local_costmap/costmap` | 局部代价地图 |
| Map | `/global_costmap/voxel_map` | 体素地图（3D） |

### 命令行可视化

```bash
# 体素地图可视化
ros2 run nav2_costmap_2d nav2_costmap_2d_markers \
  voxel_grid:=/local_costmap/voxel_grid \
  visualization_marker:=/my_marker
```

## 性能优化建议

| 优化项 | 建议 |
|--------|------|
| **分辨率** | 全局 costmap 可用较低分辨率（0.1m），局部用较高（0.05m） |
| **更新频率** | 全局 1-2 Hz 足够，局部 5-20 Hz |
| **窗口大小** | 局部 costmap 不宜过大，3-5m 足够 |
| **传感器范围** | 限制 `obstacle_max_range` 避免处理过远数据 |
| **图层数量** | 只启用必要的图层 |

## 相关概念

- [[Nav2 导航栈架构]] - 整体导航框架
- [[Nav2 路径规划器]] - 使用 costmap 进行路径规划
- [[Nav2 控制器]] - 使用 costmap 进行局部避障
- [[SLAM 同步定位与建图]] - 生成静态地图供 costmap 使用
