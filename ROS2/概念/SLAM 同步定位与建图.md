---
type: concept
area: ros2
tags:
  - slam
  - mapping
  - localization
  - pose-graph
  - scan-matching
  - slam-toolbox
sources:
  - https://github.com/SteveMacenski/slam_toolbox
  - https://docs.nav2.org/
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/KN2jdNJ8So1g8KxchxBcvJRQnkc
---

# SLAM 同步定位与建图

SLAM（Simultaneous Localization and Localization）是机器人在**未知环境中同时构建地图并确定自身位置**的核心技术。在 ROS 2 生态中，**SLAM Toolbox** 是官方推荐的 SLAM 解决方案。

## SLAM 基础概念

### 核心问题

SLAM 解决两个相互依赖的问题：

1. **建图（Mapping）**：根据传感器数据构建环境地图
2. **定位（Localization）**：在已构建/正在构建的地图中确定机器人位姿

这两个问题互为因果——精确建图需要精确位姿，精确定位需要精确地图。

### SLAM 分类

| 类型 | 说明 | 适用场景 |
|------|------|---------|
| **Online SLAM** | 实时处理，逐步建图 | 导航中实时建图 |
| **Full SLAM** | 离线处理，优化完整轨迹 | 事后建图优化 |
| **Graph-based SLAM** | 基于图优化 | 大规模环境 |
| **Filter-based SLAM** | 基于粒子滤波 | 小规模环境 |

### 传感器输入

| 传感器 | 数据类型 | 说明 |
|--------|---------|------|
| **2D 激光雷达** | `sensor_msgs/LaserScan` | 最常用，精度高 |
| **3D 激光雷达** | `sensor_msgs/PointCloud2` | 3D 建图 |
| **RGB-D 相机** | `sensor_msgs/Image` + `CameraInfo` | 语义建图 |
| **里程计** | `nav_msgs/Odometry` | 运动估计 |

---

## SLAM Toolbox

### 概述

SLAM Toolbox 是 ROS 2 中**官方支持的 SLAM 库**，由 Steve Macenski 创建和维护。基于高度修改的 `open_karto` 库。

**引用**：
- Macenski, S., Jambrecic I., "SLAM Toolbox: SLAM for the dynamic world", Journal of Open Source Software, 6(61), 2783, 2021.

### 核心能力

| 能力 | 说明 |
|------|------|
| **标准 2D SLAM** | 点按式建图，PGM 地图输出 |
| **地图续建** | 加载已保存的 pose-graph 继续建图 |
| **LifeLong 建图** | 长期运行，动态更新地图 |
| **定位模式** | 在已建地图中定位（AMCL 替代方案） |
| **同步/异步模式** | 支持同步和异步建图 |
| **地图合并** | 多子地图合并 |
| **多机器人 SLAM** | 分布式多机器人建图 |

### 性能数据

| 环境规模 | 性能 |
|---------|------|
| ~30,000 sq. ft. | 5x+ 实时 |
| ~60,000 sq. ft. | 3x 实时 |
| 最大测试 | 200,000 sq. ft.（同步模式） |

---

## 算法架构

### 同步模式工作流程

```
1. 激光扫描回调 → 生成 PosedScan（位姿 + 扫描）
2. PosedScan 队列 → 构建 Pose Graph
3. 扫描匹配 → 优化里程计位姿
4. 回环检测 → 触发 Pose Graph 优化
5. 地图构建 → 根据优化后的位姿生成 Occupancy Grid
```

### Pose Graph 优化

SLAM Toolbox 使用**图优化**方法：

- **节点（Node）**：每个扫描位姿
- **边（Edge）**：位姿之间的约束（里程计 + 扫描匹配）
- **回环（Loop Closure）**：检测到访问过的位置时添加约束
- **优化器**：最小化所有约束的误差

### 优化器插件

| 优化器 | 说明 | 推荐 |
|--------|------|------|
| **Ceres** | Google Ceres Solver | 默认推荐 |
| **G2O** | 通用图优化 | 代码存在但不编译 |
| **SPA** | Sparse Pose Adjustment | 代码存在但不编译 |
| **GTSAM** | 因子图优化 | 代码存在但不编译 |

### Ceres 推荐配置

```yaml
solver_plugin: "solver_plugins::CeresSolver"
ceres_linear_solver: "SPARSE_NORMAL_CHOLESKY"
ceres_preconditioner: "SCHUR_JACOBI"
ceres_trust_strategy: "LEVENBERG_MARQUARDT"
ceres_loss_function: "None"           # 好里程计用 None，打滑用 HuberLoss
```

---

## 运行模式

### Mapping 模式（建图模式）

默认模式，实时构建地图：

```yaml
slam_toolbox:
  ros__parameters:
    mode: mapping                    # 建图模式
    map_update_interval: 1.0         # 地图更新间隔（秒）
    resolution: 0.05                 # 地图分辨率（m/cell）
    max_laser_range: 20.0            # 激光最大范围
    minimum_time_interval: 0.5       # 最小扫描间隔
    transform_publish_period: 0.02   # TF 发布周期
    scan_queue_size: 1               # 异步模式设为 1
```

### Localization 模式（定位模式）

在已建地图中定位，可作为 AMCL 的替代：

```yaml
slam_toolbox:
  ros__parameters:
    mode: localization                # 定位模式
    map_file_name: /path/to/posegraph # 已保存的 pose-graph
    enable_interactive_mode: False    # 定位模式禁用交互
```

**特点**：
- 不需要 `.pgm` 地图文件
- 使用滚动窗口扫描缓冲区
- 支持 `/initialpose` 重定位（兼容 RVIZ 2D Pose Estimation）
- 需要高质量里程计

### LifeLong 模式（终身建图）

长期运行，动态更新地图：

```yaml
slam_toolbox:
  ros__parameters:
    mode: mapping
    # LifeLong 特定参数
    experimental: True               # 启用实验性功能
```

**特点**：
- 支持添加和删除节点以限制计算量
- 适合大规模长期运行
- 支持云分布式建图

---

## 配置参数详解

### 基础参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `mode` | string | mapping | mapping / localization |
| `odom_frame` | string | odom | 里程计坐标系 |
| `map_frame` | string | map | 地图坐标系 |
| `base_frame` | string | base_link | 机器人基坐标系 |
| `scan_topic` | string | /scan | 激光扫描话题（绝对路径） |
| `resolution` | double | 0.05 | 地图分辨率（m/cell） |
| `min_laser_range` | double | 0.0 | 激光最小范围 |
| `max_laser_range` | double | 20.0 | 激光最大范围 |
| `map_update_interval` | double | 1.0 | 地图更新间隔（秒） |
| `transform_publish_period` | double | 0.02 | map→odom TF 发布周期 |
| `scan_queue_size` | int | 1 | 扫描队列大小（异步=1） |
| `minimum_time_interval` | double | 0.5 | 最小扫描时间间隔 |
| `minimum_travel_distance` | double | 0.5 | 最小移动距离才添加新扫描 |
| `minimum_travel_heading` | double | 0.5 | 最小转向角度才添加新扫描 |
| `debug_logging` | bool | False | 调试日志 |
| `throttle_scans` | int | 1 | 扫描节流（同步模式） |
| `use_map_saver` | bool | True | 自动保存地图 |
| `map_start_at_dock` | bool | False | 从充电桩位置开始 |
| `enable_interactive_mode` | bool | False | 交互模式（RVIZ 操作） |

### 扫描匹配参数

| 参数 | 说明 | 典型值 |
|------|------|--------|
| `use_scan_matching` | 启用扫描匹配 | True |
| `use_scan_barycenter` | 使用重心代替扫描位姿 | True |
| `scan_buffer_size` | 扫描缓冲区大小 | 10 |
| `link_match_minimum_response_fine` | 精细链接匹配阈值 | 0.1 |
| `link_scan_maximum_distance` | 最大链接距离 | 10.0 |
| `loop_search_maximum_distance` | 回环搜索最大距离 | 4.0 |
| `do_loop_closing` | 启用回环检测 | True |
| `loop_match_minimum_chain_size` | 回环最小链长度 | 10 |
| `loop_match_maximum_variance_coarse` | 粗搜索最大方差 | 0.4 |
| `loop_match_minimum_response_coarse` | 粗搜索最小响应 | 0.7 |
| `loop_match_minimum_response_fine` | 精细搜索最小响应 | 0.5 |

### 回环搜索参数

| 参数 | 说明 |
|------|------|
| `correlation_search_space_dimension` | 相关搜索空间维度 |
| `correlation_search_space_resolution` | 相关搜索空间分辨率 |
| `correlation_search_space_smear_deviation` | 多模态涂抹偏差 |
| `loop_search_space_dimension` | 回环搜索空间维度 |
| `loop_search_space_resolution` | 回环搜索空间分辨率 |
| `loop_search_space_smear_deviation` | 回环涂抹偏差 |
| `distance_variance_penalty` | 距离方差惩罚 |
| `angle_variance_penalty` | 角度方差惩罚 |
| `fine_search_angle_offset` | 精细角度搜索偏移 |
| `coarse_search_angle_offset` | 粗角度搜索偏移 |
| `coarse_angle_resolution` | 粗角度分辨率 |
| `minimum_angle_penalty` | 最小角度惩罚 |
| `minimum_distance_penalty` | 最小距离惩罚 |
| `use_response_expansion` | 自动扩展搜索网格 |

---

## 话题与服务

### 订阅话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/scan` | `sensor_msgs/LaserScan` | 激光扫描数据 |
| `tf` | - | odom→base_link 变换 |

### 发布话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/map` | `nav_msgs/OccupancyGrid` | 占据栅格地图 |
| `/pose` | `geometry_msgs/PoseWithCovarianceStamped` | 机器人在地图中的位姿 |
| `/slam_toolbox/pose_graph` | `slam_toolbox/PoseGraph` | 完整 pose graph |
| `/slam_toolbox/new_node_event` | `slam_toolbox/NewNodeEvent` | 新节点事件 |
| `/slam_toolbox/loop_closure_event` | `slam_toolbox/LoopClosureEvent` | 回环事件 |

### 服务

| 服务 | 类型 | 说明 |
|------|------|------|
| `/slam_toolbox/save_map` | `slam_toolbox/SaveMap` | 保存地图图像 |
| `/slam_toolbox/serialize_map` | `slam_toolbox/SerializePoseGraph` | 序列化 pose graph |
| `/slam_toolbox/deserialize_map` | `slam_toolbox/DeserializePoseGraph` | 反序列化 pose graph |
| `/slam_toolbox/dynamic_map` | `nav_msgs/OccupancyGrid` | 请求当前地图 |
| `/slam_toolbox/manual_loop_closure` | `slam_toolbox/LoopClosure` | 手动回环闭合 |
| `/slam_toolbox/clear_changes` | `slam_toolbox/Clear` | 清除手动修改 |
| `/slam_toolbox/pause_new_measurements` | `slam_toolbox/Pause` | 暂停新扫描处理 |
| `/slam_toolbox/toggle_interactive_mode` | `slam_toolbox/ToggleInteractive` | 切换交互模式 |
| `/slam_toolbox/reset` | `slam_toolbox/Reset` | 重置地图 |

---

## 启动与使用

### 安装

```bash
# 通过 apt 安装
sudo apt install ros-jazzy-slam-toolbox

# 或通过 rosdep
rosdep install -q -y -r --from-paths src --ignore-src
```

### 启动 SLAM

```bash
# 同步模式
ros2 launch slam_toolbox online_sync_launch.py

# 异步模式
ros2 launch slam_toolbox online_async_launch.py

# 定位模式
ros2 launch slam_toolbox localization_slam_launch.py \
  posegraph_file_path:=/path/to/posegraph \
  map_file_name:=/path/to/map.yaml
```

### 保存地图

```bash
# 通过服务调用
ros2 service call /slam_toolbox/save_map slam_toolbox/srv/SaveMap "{name: '/tmp/my_map'}"

# 通过命令行
ros2 run nav2_map_server map_saver_cli -f /tmp/my_map
```

### 与 Nav2 集成

```bash
# 启动机器人
ros2 launch turtlebot3_bringup robot.launch.py

# 启动 Nav2（使用 SLAM 作为定位源）
ros2 launch nav2_bringup bringup_launch.py \
  map:=/tmp/my_map.yaml \
  params_file:=/path/to/nav2_params.yaml

# 启动 SLAM Toolbox
ros2 launch slam_toolbox online_sync_launch.py
```

---

## RVIZ 交互工具

SLAM Toolbox 提供 RVIZ 插件，支持：

| 工具 | 功能 |
|------|------|
| **手动回环闭合** | 在 RVIZ 中手动指定回环 |
| **交互模式** | 拖动节点调整 pose graph |
| **暂停/恢复** | 暂停新扫描处理 |
| **序列化/反序列化** | 保存/加载 pose graph |
| **2D Pose Estimation** | 定位模式下的重定位 |
| **地图合并** | 加载多个子地图并合并 |

---

## 多机器人 SLAM

SLAM Toolbox 支持分布式多机器人建图：

- 每个机器人运行独立的 SLAM Toolbox 实例
- 通过唯一命名空间隔离
- 交换局部扫描以对齐 peer pose graph
- 在共享全局坐标系下合并地图

---

## 调优建议

| 问题 | 调优方法 |
|------|---------|
| 回环检测失败 | 增大 `loop_search_maximum_distance`，降低 `loop_match_minimum_response_coarse` |
| 地图漂移 | 提高里程计质量，减小 `minimum_travel_distance` |
| 计算过载 | 增大 `minimum_time_interval`，启用 `throttle_scans` |
| 定位抖动 | 增大 `scan_buffer_size`，使用 `HuberLoss` |
| 地图不清晰 | 调整 `min/max_laser_range`，减小 `resolution` |

---

## 相关概念

- [[Nav2 导航栈架构]] - SLAM 在导航系统中的角色
- [[AMCL 自适应蒙特卡洛定位]] - 已知地图下的定位方案
- [[Nav2 Costmap 代价地图]] - SLAM 生成的地图用于 costmap
- [[Nav2 路径规划器]] - 使用 SLAM 构建的地图进行规划
