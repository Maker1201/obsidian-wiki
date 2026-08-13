---
type: tutorial
area: simulation
tags:
  - isaac-sim
  - ros2
  - standalone
  - python
  - omnigraph
  - action-graph
  - clock
  - camera
  - moveit
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_python.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/LyIZdBXruoCaZ0xraWGcdijZnjf
---

# ROS2 Bridge Standalone 工作流教程

> 使用 Standalone Python 脚本运行 ROS2 Bridge，手动控制仿真步进和 ROS2 组件触发。

## 学习目标

- 运行 Standalone ROS2 Python 示例
- 手动步进 ROS2 组件

## 前提条件

1. 完成 [Workflows](https://docs.isaacsim.omniverse.nvidia.com/latest/introduction/workflows.html) 和 [Hello World](https://docs.isaacsim.omniverse.nvidia.com/latest/core_api_tutorials/tutorial_core_hello_world.html) 教程，了解 Standalone 和 Extension 两种工作流
2. 完成 [ROS2 安装](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_ros.html) 中设置 Standalone Python 脚本环境变量的步骤

## 平台特定启动命令

### Linux

```bash
./python.sh standalone_examples/api/isaacsim.ros2.bridge/<script_name>.py
```

### Windows

```bash
pixi run python C:\isaacsim\standalone_examples\api\isaacsim.ros2.bridge\<script_name>.py
```

> **Windows 注意**：根据机器配置，RViz2 可能无法正常打开。

## 手动步进 ROS2 组件

Standalone 脚本通常适合手动控制仿真步进。OnImpulseEvent OmniGraph 节点可以连接到任何 ROS2 OmniGraph 节点，以精确控制发布器和订阅器的频率。

### 示例：设置带 ROS2 发布时钟的动作图（Domain ID = 1）

```python
import omni.graph.core as og

# 创建新图，路径为 /ActionGraph
og.Controller.edit(
    {"graph_path": "/ActionGraph", "evaluator_name": "execution"},
    {
        og.Controller.Keys.CREATE_NODES: [
            ("ReadSimTime", "isaacsim.core.nodes.IsaacReadSimulationTime"),
            ("Context", "isaacsim.ros2.bridge.ROS2Context"),
            ("PublishClock", "isaacsim.ros2.bridge.ROS2PublishClock"),
            ("OnImpulseEvent", "omni.graph.action.OnImpulseEvent"),
        ],
        og.Controller.Keys.CONNECT: [
            # 将 OnImpulseEvent 节点执行连接到 PublishClock，使其仅在脉冲事件触发时发布
            ("OnImpulseEvent.outputs:execOut", "PublishClock.inputs:execIn"),
            # 将 ReadSimTime 的 simulationTime 数据连接到时钟发布器节点
            ("ReadSimTime.outputs:simulationTime", "PublishClock.inputs:timeStamp"),
            # 将 ROS2 Context 连接到时钟发布器节点，使其在指定 ROS2 Domain ID 下运行
            ("Context.outputs:context", "PublishClock.inputs:context"),
        ],
        og.Controller.Keys.SET_VALUES: [
            # 为时钟发布器分配主题名称
            ("PublishClock.inputs:topicName", "/clock"),
            # 为 Context 节点分配 Domain ID 1
            ("Context.inputs:domain_id", 1),
            # 禁用 useDomainIDEnvVar 以确保使用上面设置的 Domain ID
            ("Context.inputs:useDomainIDEnvVar", False),
        ],
    },
)
```

### 触发脉冲事件

在任何帧上，运行以下代码设置脉冲事件，这将触发时钟发布器一次：

```python
og.Controller.set(og.Controller.attribute("/ActionGraph/OnImpulseEvent.state:enableImpulse"), True)
```

> **重要提示**：由于在 Standalone 脚本中显式控制渲染和物理仿真步进，完成每一步所需时间将取决于计算负载，可能无法匹配实时。这可能导致使用 Standalone 脚本与 GUI 运行相同应用程序时观察到动作速度不一致。此时，使用仿真时钟作为参考。

## 示例脚本

### ROS2 时钟

演示如何创建带 ROS2 组件节点的动作图，然后以不同频率触发它们。

```bash
# Linux
./python.sh standalone_examples/api/isaacsim.ros2.bridge/clock.py

# Windows
pixi run python C:\isaacsim\standalone_examples\api\isaacsim.ros2.bridge\clock.py
```

回显以下主题观察消息发布：

```bash
ros2 topic echo /sim_time
ros2 topic echo /manual_time
```

### ROS2 相机

两个示例演示如何创建带 ROS2 Camera Helper 和 Camera Info Helper OmniGraph 节点的动作图，设置 ROS2 RGB 图像、深度图像和相机信息发布器。

**发布调度**：
- 每帧：发布 Camera Info
- 每 5 帧：发布 RGB 图像
- 每 60 帧：发布深度图像

#### 周期性图像发布

```bash
./python.sh standalone_examples/api/isaacsim.ros2.bridge/camera_periodic.py
```

#### 手动图像发布

```bash
./python.sh standalone_examples/api/isaacsim.ros2.bridge/camera_manual.py
```

#### 可视化结果

```bash
rviz2 -d <ros2_ws>/src/isaac_tutorials/rviz2/camera_manual.rviz
```

> **RViz2 深度问题**：由于 RViz2 的问题，深度图像显示可能出现黑帧。要验证 Isaac Sim 是否正确发布深度图像，运行 `ros2 run rqt_image_view rqt_image_view` 并将主题设置为 `/depth`。

### Carter 立体相机

演示如何获取包含带 ROS2 组件节点动作图的现有 USD 阶段并修改默认设置。

**发布调度**：
- 每帧：ROS2 时钟、PointCloud2（RTX Lidar）、里程计、Twist 订阅器、TF 消息、左右相机
- 每两帧：Twist 命令消息

```bash
./python.sh standalone_examples/api/isaacsim.ros2.bridge/carter_stereo.py
```

可视化：

```bash
rviz2 -d <ros2_ws>/src/isaac_tutorials/rviz2/carter_stereo.rviz
```

> **提示**：如果某些图像未在 RViz2 上显示，请在模拟器中按 `Stop` 和 `Play` 以使图像显示。

### 多机器人 ROS2 导航

```bash
# 医院环境
./python.sh standalone_examples/api/isaacsim.ros2.bridge/carter_multiple_robot_navigation.py --environment hospital

# 办公室环境
./python.sh standalone_examples/api/isaacsim.ros2.bridge/carter_multiple_robot_navigation.py --environment office
```

### MoveIt2

演示如何添加多个 USD 阶段，以及如何手动创建带 ROS2 组件节点的动作图并自动触发。

**发布调度**：
- 每帧：ROS2 时钟、Joint State 消息、Joint State 订阅器、TF 消息

```bash
./python.sh standalone_examples/api/isaacsim.ros2.bridge/moveit.py
```

### 接收 ROS2 消息

基础订阅器示例：接收到空 ROS2 消息时，场景中的立方体传送到随机位置。

```bash
./python.sh standalone_examples/api/isaacsim.ros2.bridge/subscriber.py
```

加载立方体场景后，在另一个终端以 1Hz 手动发布空消息：

```bash
ros2 topic pub -r 1 /move_cube std_msgs/msg/Empty
```

## 快速参考

| 平台 | 启动前缀 |
|------|---------|
| Linux | `./python.sh` |
| Windows (Pixi) | `pixi run python C:\isaacsim\` |

**所有示例的路径前缀**：`standalone_examples/api/isaacsim.ros2.bridge/`

**可用脚本**：
- `clock.py` - ROS2 时钟
- `camera_periodic.py` - 周期性相机发布
- `camera_manual.py` - 手动相机发布
- `carter_stereo.py` - Carter 立体相机
- `carter_multiple_robot_navigation.py` - 多机器人导航
- `moveit.py` - MoveIt2 集成
- `subscriber.py` - 消息订阅

## 相关页面

- [[仿真/概念/ROS2 Bridge 内部机制]]
- [[仿真/教程/Isaac Sim ROS2 安装与配置官方指南]]
- [[仿真/教程/传感器 ROS2 集成教程]]
