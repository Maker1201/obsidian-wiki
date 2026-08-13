---
type: concept
area: ros2
tags:
  - amcl
  - localization
  - particle-filter
  - monte-carlo
  - probabilistic
sources:
  - https://github.com/ros-planning/navigation2/tree/main/nav2_amcl
  - https://docs.nav2.org/
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/NhNmdj1lnoe1lKx4YUSceI20nNU
---

# AMCL 自适应蒙特卡洛定位

AMCL（Adaptive Monte Carlo Localization）是 Nav2 中用于**已知地图下概率定位**的核心算法，通过粒子滤波估计机器人在地图中的位姿。

## 算法概述

### 基本原理

AMCL 使用**粒子滤波（Particle Filter）**实现定位：

1. **粒子表示**：用一组加权粒子表示机器人可能位姿的概率分布
2. **预测（Prediction）**：根据里程计运动模型预测粒子新位置
3. **更新（Update）**：根据激光扫描与地图的匹配度更新粒子权重
4. **重采样（Resampling）**：根据权重重新采样粒子集
5. **估计（Estimation）**：加权平均得到最终位姿估计

### 自适应机制

AMCL 的"自适应"体现在：

- **KLD 采样**：根据粒子分布的自适应采样数量（Kullback-Leibler Divergence）
- **动态粒子数**：定位不确定时使用更多粒子，收敛后减少粒子数
- **随机注入**：在重采样时注入少量随机粒子，应对绑架问题（kidnapped robot）

### 算法来源

Nav2 中的 AMCL 是 ROS 1 版本的**重构移植**，算法本身无变化。

---

## 粒子滤波详解

### 粒子表示

每个粒子代表一个假设的机器人位姿：

```
particle_i = {x_i, y_i, θ_i, w_i}
```

其中 `(x, y, θ)` 是位姿，`w` 是权重。

### 算法流程

```
初始化：在地图中随机撒 N 个粒子

循环：
  1. 运动更新（Motion Update）
     - 根据里程计数据，按运动模型移动每个粒子
     - 添加随机噪声模拟不确定性
  
  2. 观测更新（Sensor Update）
     - 将激光扫描与地图进行匹配
     - 计算每个粒子的权重（匹配度越高权重越大）
  
  3. 重采样（Resampling）
     - 按权重比例重新采样粒子
     - 高权重粒子被多次复制
     - 低权重粒子被淘汰
  
  4. 位姿估计
     - 加权平均所有粒子得到最终估计
  
  5. KLD 自适应
     - 根据粒子分布计算所需粒子数
     - 动态调整粒子数量
```

### 运动模型

AMCL 支持两种运动模型：

| 模型 | 说明 | 适用 |
|------|------|------|
| **Omni Model** | 全向运动模型 | 全向移动机器人 |
| **Diff Model** | 差速运动模型 | 差速驱动机器人 |

### 观测模型（似然场）

AMCL 使用**似然场模型（Likelihood Field Model）**：

1. 将地图转换为似然场（每个栅格到最近障碍物的距离）
2. 对每个粒子，将激光端点投影到地图
3. 根据似然场计算匹配概率

---

## 配置参数

### 基础参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `min_particles` | int | 500 | 最小粒子数 |
| `max_particles` | int | 2000 | 最大粒子数 |
| `kld_err` | double | 0.05 | KLD 误差上限 |
| `kld_z` | double | 0.99 | KLD z 值（置信度） |
| `update_min_d` | double | 0.2 | 最小移动距离才更新（m） |
| `update_min_a` | double | 0.5235987755982988 | 最小旋转角度才更新（rad，约 30°） |
| `resample_interval` | int | 2 | 重采样间隔（每 N 次更新） |
| `transform_tolerance` | double | 1.0 | TF 变换容差（秒） |
| `recovery_alpha_slow` | double | 0.001 | 慢恢复率（随机粒子注入） |
| `recovery_alpha_fast` | double | 0.1 | 快恢复率（随机粒子注入） |
| `do_beamskip` | bool | True | 启用光束跳过 |
| `beam_skip_distance` | double | 0.5 | 光束跳过距离 |
| `beam_skip_error_threshold` | double | 0.9 | 光束跳过错误阈值 |
| `beam_skip_threshold` | double | 0.3 | 光束跳过阈值 |
| `tf_broadcast` | bool | True | 是否广播 map→odom TF |
| `force_update_after_initialpose` | bool | False | initialpose 后强制更新 |
| `set_map_topic` | string | map | 地图话题 |
| `scan_topic` | string | scan | 激光扫描话题 |
| `robot_model_type` | string | "nav2_amcl::DifferentialMotionModel" | 运动模型类型 |
| `alpha1` | double | 0.2 | 里程计旋转噪声（旋转相关） |
| `alpha2` | double | 0.2 | 里程计旋转噪声（平移相关） |
| `alpha3` | double | 0.2 | 里程计平移噪声（平移相关） |
| `alpha4` | double | 0.2 | 里程计平移噪声（旋转相关） |
| `alpha5` | double | 0.2 | 里程计平移噪声（全向模型） |
| `base_frame_id` | string | "base_footprint" | 基坐标系 |
| `odom_frame_id` | string | "odom" | 里程计坐标系 |
| `global_frame_id` | string | "map" | 全局坐标系 |
| `random_seed` | int | -1 | 随机种子（<0 表示使用时间种子） |
| `max_beams` | int | 60 | 每次扫描使用的光束数 |
| `laser_likelihood_max_dist` | double | 2.0 | 激光似然场最大距离 |
| `laser_max_range` | double | 100.0 | 激光最大范围 |
| `laser_min_range` | double | -1.0 | 激光最小范围（-1 表示无限制） |
| `laser_model_type` | string | "likelihood_field" | 激光模型类型 |
| `sigma_hit` | double | 0.2 | 命中标准差 |
| `z_hit` | double | 0.5 | 命中混合参数 |
| `z_rand` | double | 0.5 | 随机测量混合参数 |
| `z_max` | double | 0.05 | 最大范围混合参数 |
| `z_short` | double | 0.05 | 短距离混合参数 |
| `simple_model` | bool | False | 使用简单模型 |

### 参数说明

#### 粒子数量

| 参数 | 说明 | 调优建议 |
|------|------|---------|
| `min_particles` | 最小粒子数 | 简单环境 100-500，复杂环境 500-1000 |
| `max_particles` | 最大粒子数 | 通常 2000-5000，过大影响实时性 |

#### 里程计噪声参数

| 参数 | 说明 | 调优建议 |
|------|------|---------|
| `alpha1` | 旋转→旋转噪声 | 里程计精度高时减小 |
| `alpha2` | 旋转→平移噪声 | 通常较小 |
| `alpha3` | 平移→平移噪声 | 主要调节参数 |
| `alpha4` | 平移→旋转噪声 | 轮径不准确时增大 |

#### 激光模型参数

| 参数 | 说明 |
|------|------|
| `z_hit` | 正确测量权重（高斯分布） |
| `z_rand` | 随机测量权重（均匀分布） |
| `z_max` | 最大范围测量权重 |
| `z_short` | 短距离测量权重 |
| `sigma_hit` | 命中高斯标准差 |

---

## 配置示例

### 基础配置

```yaml
amcl:
  ros__parameters:
    use_sim_time: True
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    alpha5: 0.2
    base_frame_id: "base_footprint"
    beam_skip_distance: 0.5
    beam_skip_error_threshold: 0.9
    beam_skip_threshold: 0.3
    do_beamskip: True
    global_frame_id: "map"
    lambda_short: 0.1
    laser_likelihood_max_dist: 2.0
    laser_max_range: 100.0
    laser_min_range: -1.0
    laser_model_type: "likelihood_field"
    max_beams: 60
    max_particles: 2000
    min_particles: 500
    odom_frame_id: "odom"
    pf_err: 0.05
    pf_z: 0.99
    recovery_alpha_fast: 0.0
    recovery_alpha_slow: 0.0
    resample_interval: 1
    robot_model_type: "nav2_amcl::DifferentialMotionModel"
    save_pose_rate: 0.5
    sigma_hit: 0.2
    tf_broadcast: True
    transform_tolerance: 1.0
    update_min_a: 0.2
    update_min_d: 0.25
    z_hit: 0.5
    z_max: 0.05
    z_rand: 0.5
    z_short: 0.05
    scan_topic: scan
    set_map_topic: map
    always_reset_initial_pose: False
    first_map_only: False
    initial_pose:
      x: 0.0
      y: 0.0
      z: 0.0
      yaw: 0.0
```

---

## 话题与服务

### 订阅话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/scan` | `sensor_msgs/LaserScan` | 激光扫描数据 |
| `/map` | `nav_msgs/OccupancyGrid` | 已知地图 |
| `tf` | - | odom→base_link 变换 |

### 发布话题

| 话题 | 类型 | 说明 |
|------|------|------|
| `/amcl_pose` | `geometry_msgs/PoseWithCovarianceStamped` | 估计位姿 |
| `/particle_cloud` | `nav_msgs/PoseArray` | 粒子云（可视化） |
| `/tf` | `tf2_msgs/TFMessage` | map→odom 变换 |

### 服务

| 服务 | 类型 | 说明 |
|------|------|------|
| `/amcl` (initialpose) | `geometry_msgs/PoseWithCovarianceStamped` | 设置初始位姿 |
| `/reinitialize_global_localization` | `std_srvs/Empty` | 全局重定位 |

### Action

| Action | 说明 |
|--------|------|
| `GlobalLocalization` | 全局定位（在地图中随机撒粒子） |

---

## 启动与初始化

### 启动 AMCL

```bash
ros2 launch nav2_bringup bringup_launch.py \
  map:=/path/to/map.yaml \
  params_file:=/path/to/nav2_params.yaml
```

### 初始位姿设置

AMCL 需要**初始位姿**才能开始定位：

1. **配置文件预设**：在 `initial_pose` 中设置初始位姿
2. **RVIZ 设置**：使用 "2D Pose Estimate" 工具发布初始位姿
3. **Topic 发布**：

```bash
ros2 topic pub --once /initialpose geometry_msgs/PoseWithCovarianceStamped "{
  header: {frame_id: 'map'},
  pose: {
    pose: {position: {x: 1.0, y: 2.0, z: 0.0}, orientation: {x: 0.0, y: 0.0, z: 0.0, w: 1.0}},
    covariance: [0.25, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.25, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.6853891909122467]
  }
}"
```

### 全局重定位

当机器人位置完全未知时（绑架问题）：

```bash
ros2 service call /reinitialize_global_localization std_srvs/srv/Empty
```

---

## 调优指南

### 定位不稳定（粒子发散）

| 问题 | 解决方案 |
|------|---------|
| 粒子数不足 | 增大 `max_particles` |
| 里程计噪声低估 | 增大 `alpha1` - `alpha4` |
| 激光噪声低估 | 增大 `sigma_hit`，调整 `z_hit/z_rand` 比例 |
| 更新频率过低 | 减小 `update_min_d` 和 `update_min_a` |

### 定位延迟

| 问题 | 解决方案 |
|------|---------|
| 粒子收敛慢 | 增大 `min_particles`，减小 `kld_err` |
| 运动模型不匹配 | 调整 `alpha` 参数匹配实际里程计精度 |
| 激光范围不匹配 | 调整 `laser_max_range` 和 `laser_min_range` |

### 绑架恢复

| 问题 | 解决方案 |
|------|---------|
| 无法从绑架中恢复 | 增大 `recovery_alpha_slow`（如 0.01） |
| 恢复过慢 | 增大 `recovery_alpha_fast`（如 0.3） |

### 参数调优流程

```
1. 确认地图和激光数据正确
2. 设置合理的初始位姿
3. 调整 alpha 参数匹配里程计精度
4. 调整激光模型参数（sigma_hit, z_hit, z_rand）
5. 设置合适的粒子数量（min/max_particles）
6. 测试绑架恢复（调整 recovery_alpha）
```

---

## AMCL 与其他定位方案对比

| 方案 | 适用场景 | 优点 | 缺点 |
|------|---------|------|------|
| **AMCL** | 已知 2D 地图 | 成熟稳定，计算效率高 | 仅 2D，需要已知地图 |
| **SLAM Toolbox 定位模式** | 无 .pgm 地图 | 无需地图文件，弹性定位 | 需要高质量里程计 |
| **GPS** | 室外 | 全球定位 | 室内不可用，精度有限 |
| **视觉定位** | 有视觉特征 | 不受激光限制 | 光照敏感 |

---

## 常见问题

### Q: AMCL 不发布 map→odom TF？
- 检查 `tf_broadcast` 是否为 True
- 确认 AMCL 已收到地图和扫描数据
- 检查 `global_frame_id` 和 `odom_frame_id` 设置

### Q: 粒子云不显示在 RVIZ？
- 确认 `/particle_cloud` 话题有数据
- 在 RViz 中添加 PoseArray 显示，话题设为 `/particle_cloud`

### Q: 定位漂移严重？
- 提高里程计精度
- 调整 `alpha` 参数
- 减小 `update_min_d` 和 `update_min_a`

---

## 相关概念

- [[Nav2 导航栈架构]] - AMCL 在导航系统中的角色
- [[SLAM 同步定位与建图]] - 未知环境下的定位与建图
- [[Nav2 路径规划器]] - 使用 AMCL 提供的位姿进行规划
- [[Nav2 控制器]] - 使用 AMCL 提供的位姿进行控制
- [[Nav2 Costmap 代价地图]] - AMCL 使用地图初始化 costmap
     