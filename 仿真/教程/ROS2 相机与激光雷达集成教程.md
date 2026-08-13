---
type: tutorial
area: simulation
tags:
  - isaac-sim
  - ros2
  - camera
  - rtx-lidar
  - sensors
  - point-cloud
  - omnigraph
  - rviz
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_camera.html
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_rtx_lidar.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JfTgd99W3oSF4dx5TTVcpW8LnVe
---

# ROS2 相机与激光雷达集成教程

> Isaac Sim 中相机和 RTX 激光雷达的 ROS2 集成，包括 RGB、深度、点云数据的发布和可视化。

## 相机集成

### 学习目标

- 在场景和机器人上添加相机
- 在 OmniGraph 中添加相机发布器
- 使用菜单快捷方式创建相机发布器
- 通过 rostopics 发送地面真实合成感知数据

### 前提条件

- 完成 ROS2 安装（默认），启用 ROS2 扩展并构建工作空间
- 了解 ROS topic 和发布器/订阅器机制
- 完成 Isaac Sim OmniGraph 教程和添加相机/传感器教程
- 完成 URDF 导入：Turtlebot 教程

> **Isaac Sim 6.0 注意**：相机 helper 节点上的 `frameSkipCount` 输入已弃用。改用相机 prim 上的 `omni:sensor:tickRate`。

### 设置相机

默认视口使用透视相机。本教程在 `/World` 下添加两个静止相机 `/World/Camera_1` 和 `/World/Camera_2`，使 prim 路径与后续 OmniGraph 节点和脚本匹配。

要打开多个视口：转到 **Window > Viewports > Viewport 2**，然后从视口左上角的 Cameras 按钮选择所需相机。

### 构建 RGB 发布器图

1. 在 Stage 面板中选择 `/World/Camera_1`，使 Action Graph 创建在相机 prim 旁边
2. 打开 **Window > Graph Editors > Action Graph**
3. 点击 **New Action Graph** 并命名为 `Camera_1_Graph`（路径：`/World/Camera_1/Camera_1_Graph`）
4. 使用以下节点参数构建图：

| 节点 | 输入字段 | 值 |
|------|---------|---|
| Isaac Create Render Product | cameraPrim | /World/Camera_1 |
| Isaac Create Render Product | enabled | True |
| ROS 2 Camera Helper | type | rgb |
| ROS 2 Camera Helper | topicName | rgb |
| ROS 2 Camera Helper | frameId | turtle |

### 图组件说明

- **On Playback Tick 节点**：仿真期间产生 tick，连接的节点在每个仿真步执行
- **ROS 2 Context 节点**：创建带 Domain ID 的 DDS 上下文（默认 0）；同一 domain 上的节点可以相互发现
- **Isaac Create Render Product**：创建从相机 prim 获取渲染数据的渲染产品 prim
- **Isaac Run One Simulation Frame**：确保管道在启动时运行一次
- **ROS 2 Camera Helper**：指定数据类型和 rostopic 发布

Camera Helper 节点抽象了复杂的后处理网络。按下 Play 后，新图出现在 `/Render/PostProcessing/SDGPipeline`，这是每个会话自动创建的，不会随资产保存。

### 深度和其他感知数据

可用的合成传感器数据包括：Depth、PointCloud、BoundingBox 2D Tight、BoundingBox 2D Loose、BoundingBox 3D、Semantic labels、Instance Labels。

每个 Camera Helper 节点仅检索一种数据类型。激活后，同一节点上无法更改类型——使用新节点或重新加载阶段。

### Camera Info Helper 节点

使用以下公式计算相机内参矩阵：

```
fx = width * focalLength / horizontalAperture
fy = height * focalLength / verticalAperture
cx = width * 0.5
cy = height * 0.5
```

K 矩阵为 3x3，P 矩阵为 3x4（具有立体偏移 Tx, Ty；单目为零），R 矩阵为 3x3，仅用于立体校正。

### 图快捷方式

导航到 **Tools > Robotics > ROS 2 OmniGraphs > Camera** 通过弹出窗口构建多个传感器图。提供 Graph Path、Camera Prim、frameId、可选的 Node Namespaces，并勾选所需数据类型。勾选"Add to an existing graph?"追加到现有图。

### 验证 ROS 连接

- 使用 `ros2 topic echo /<topic>` 查看原始数据
- 使用以下命令可视化深度：`ros2 run rqt_image_view rqt_image_view /depth`
- 在 RViz2 中添加 Image 显示并将主题设置为 `rgb`

### 故障排除

如果深度图像仅显示黑白，视场可能具有"无限"深度，扭曲对比度。调整视场以限制深度范围。

## RTX 激光雷达集成

### 概述

Isaac Sim RTX（光线追踪）激光雷达支持固态和旋转激光雷达配置。每个 RTX 传感器必须连接到自己的视口才能正确仿真。

> **警告**：在 RTX 激光雷达仿真停靠窗口可能导致崩溃。暂停仿真后再停靠窗口。

> **Isaac Sim 6.0**：RTX 激光雷达发布速率由 `OmniLidar` prim 上的 `omni:sensor:tickRate` 属性控制，而非 helper 节点上的 `frameSkipCount`。

### 前提条件

- 从终端正确 source ROS2
- 完成 ROS2 相机教程
- 在启动 Isaac Sim 前设置 `FASTRTPS_DEFAULT_PROFILES_FILE` 环境变量并启用 ROS2 bridge
- 完成 URDF 导入：Turtlebot 教程

> **Windows 11 注意**：RViz2 可能无法正常打开。某些高带宽主题可能无法在 WSL 的 RViz2 中可视化。

### 添加 RTX 激光雷达 ROS2 Bridge

1. **添加 2D 激光雷达传感器**：导航到 **Create > Sensors > RTX Lidar > NVIDIA > Example Rotary 2D**
2. **定位 2D 传感器**：将 Lidar prim 拖到 `/World/tb3_burger_processed/Geometry/base_footprint/base_link/base_scan` 下，并将 Transform 字段中的位移归零
3. **添加 3D 激光雷达传感器**：导航到 **Create > Sensors > RTX Lidar > NVIDIA > Example Rotary**
4. **定位 3D 传感器**：同上
5. **通过 OmniGraph 连接 ROS2 bridge**：
   - 在 Stage 面板中选择 base_scan 路径
   - 打开 **Window > Graph Editors > Action Graph**，点击 **New Action Graph**，命名为 `ROS_LidarRTX`
   - 添加以下节点：
     1. **On Playback Tick** — 在 Play 时触发下游节点
     2. **ROS 2 Context 节点** — 设置 Domain ID（默认 0；勾选 `Use Domain ID Env Var` 继承环境变量）
     3. **Isaac Run One Simulation Frame** — 在启动时运行一次渲染产品管道
     4. **Isaac Create Render Product** — 将 `cameraPrim` 设置为 2D Lidar
     5. **Isaac Create Render Product**（第二个）— 将 `cameraPrim` 设置为 3D Lidar
     6. **ROS 2 RTX Lidar Helper** — 连接 2D 渲染产品；将 `topicName` 设置为 `scan`，`frameId` 设置为 `base_scan`
     7. **ROS 2 RTX Lidar Helper**（第二个）— 连接 3D 渲染产品；将 `type` 设置为 `point_cloud`，`topicName` 设置为 `point_cloud`，`frameId` 设置为 `base_scan`，勾选 **Publish Full Scan**

**消息发布行为**：
- LaserScan 消息仅在完成完整扫描后发布（旋转 360°，固态完整方位角）
- 对于渲染步 1/60s 和 10Hz 旋转激光雷达，完整扫描需要六帧，因此 LaserScan 每六帧发布一次
- 固态激光雷达在单帧内完成完整扫描，每帧发布
- PointCloud 消息每帧发布或在完整扫描累积后发布，取决于 Publish Full Scan 设置

### RViz 可视化

```bash
# 1. 运行 rviz2
rviz2

# 2. 设置 fixed frame 为 base_scan
# 3. 添加 LaserScan 可视化，主题 /scan
# 4. 添加 PointCloud2 可视化，主题 /point_cloud
```

### 图快捷方式

转到 **Tools > Robotics > ROS 2 OmniGraphs > RTX Lidar** 构建多个激光雷达传感器图。如果未出现图，启用 ROS2 bridge。弹出窗口请求：Graph Path、Lidar Prim、frameId、Node Namespaces（可选）和要发布的数据的复选框。勾选 **Add to an existing graph?** 追加节点到现有图。

### 运行示例

```bash
# 在 source ROS2 的终端中
rviz2 -d <ros2_ws>/src/isaac_tutorials/rviz2/rtx_lidar.rviz

# 运行示例脚本
./python.sh standalone_examples/api/isaacsim.ros2.bridge/rtx_lidar.py
```

### RTX 激光雷达 Python API

```python
from isaacsim.sensors.experimental.rtx import Lidar

# 创建 3D RTX 激光雷达
lidar = Lidar.create(
    path="/sensor",
    config="Example_Rotary",
    tick_rate=10.0,
    translations=[[0.0, 0.0, 1.0]],
)

# 创建渲染产品
import omni.replicator.core as rep
hydra_texture = rep.create.render_product(lidar.paths[0], [1, 1], name="Isaac")

# 发布 PointCloud2
writer = rep.writers.get("RtxLidarROS2PublishPointCloud")
writer.initialize(topicName="point_cloud", frameId="base_scan")
writer.attach([hydra_texture])

# 创建 2D RTX 激光雷达
lidar_2D = Lidar.create(
    path="/sensor_2D",
    config="Example_Rotary_2D",
    tick_rate=10.0,
    translations=[[0.0, 0.0, 1.0]],
)

# 发布 LaserScan
hydra_texture_2D = rep.create.render_product(lidar_2D.paths[0], [1, 1], name="Isaac")
writer = rep.writers.get("RtxLidarROS2PublishLaserScan")
writer.initialize(topicName="scan", frameId="base_scan")
writer.attach([hydra_texture_2D])
```

### 暴露 RTX 激光雷达元数据

RTX 激光雷达可以暴露元数据，包括回波强度、时间戳、材质和 prim 路径。

```python
import omni.replicator.core as rep
from isaacsim.sensors.experimental.rtx import Lidar

lidar = Lidar.create(
    path="/World/sensor_with_metadata",
    config="Example_Rotary",
    tick_rate=10.0,
    aux_output_level="FULL",
    translations=[[0.0, 0.0, 1.0]],
)

hydra_texture = rep.create.render_product(lidar.paths[0], [1, 1], name="Isaac")

writer = rep.writers.get("RtxLidarROS2PublishPointCloud")
writer.initialize(
    topicName="point_cloud",
    frameId="base_scan",
    outputIntensity=True,
    outputObjectId=True,
)
writer.attach([hydra_texture])

# 发布 Object ID 地图
object_id_map_writer = rep.writers.get("ROS2PublishObjectIdMap")
object_id_map_writer.initialize(topicName="object_id_map")
object_id_map_writer.attach([hydra_texture])
```

启动时添加参数启用稳定 IDs：

```python
from isaacsim import SimulationApp
simulation_app = SimulationApp({"headless": False, "extra_args": ["--/rtx-transient/stableIds/enabled=true"]})
```

### 时间戳元数据解释

如果包含 Timestamp，PointCloud2 包含两个 `uint32` 字段：`timestamp_0`（低 32 位）和 `timestamp_1`（高 32 位），组成 `uint64` 纳秒时间戳（自仿真开始）。重构方法：

```python
ts_uint64_ns = (int(timestamp_1) << 32) | int(timestamp_0)
```

> **注意**：此编码在 Isaac Sim 6.0 中引入；早期版本使用单个 `float32` 字段。

### Object ID 元数据解释

Object ID 是一个稳定的 128 位无符号整数，映射到产生每个回波的物体的 prim 路径，用于语义分割。如果包含 ObjectId，PointCloud2 包含四个 `uint32` 字段：`object_id_0` 到 `object_id_3`。

验证方法：

```bash
ros2 run isaac_tutorials ros2_object_id_subscriber.py
```

订阅器从小端序四个 `uint32` 值重构 128 位 ID，然后从 `/object_id_map` 主题查找 prim 路径。

## 相关页面

- [[仿真/概念/ROS2 Bridge 内部机制]]
- [[仿真/教程/Isaac Sim ROS2 安装与配置官方指南]]
- [[仿真/教程/传感器 ROS2 集成教程]]
