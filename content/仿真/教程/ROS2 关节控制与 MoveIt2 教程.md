---
type: tutorial
area: simulation
tags:
  - isaac-sim
  - ros2
  - joint-control
  - moveit2
  - manipulation
  - franka
  - articulation
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_manipulation.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/VIuEdZjUBoIoQvxMHxDcrzrlnBc
---

# ROS2 关节控制与 MoveIt2 教程

> 使用 Isaac Sim 进行 ROS2 关节状态发布/订阅、位置/速度控制，以及 MoveIt2 运动规划集成。

## 学习目标

- 通过 OmniGraph UI 添加 ROS2 Joint State 发布器/订阅器
- 使用菜单快捷方式构建图
- 通过脚本编辑器使用 OmniGraph Python API
- 理解 `isaac:nameOverride` prim 属性

## 前提条件

- 完成 Workflows 教程了解 Extension 工作流
- 在运行 Python 的终端 source 适当的 `ros2_ws`
- 在启动 Isaac Sim 前设置 `FASTRTPS_DEFAULT_PROFILES_FILE` 环境变量并启用 ROS2 bridge

## 在 UI 中添加 Joint States

### 步骤

1. 通过 Isaac Sim Content 浏览器打开资产：**Isaac Sim > Robots > FrankaRobotics > FrankaPanda > franka.usd**
2. 导航到 **Window > Graph Editors > Action Graph** 创建 Action 图
3. 添加以下 OmniGraph 节点：
   - **On Playback Tick** — 每个仿真帧执行图节点
   - **Isaac Read Simulation Time** — 获取当前仿真时间
   - **ROS2 Publish Joint State** — 发布到 `/joint_states` 主题
   - **ROS2 Subscribe Joint State** — 订阅 `/joint_command` 主题
   - **Articulation Controller** — 根据订阅器命令移动机器人关节
4. 选择 ROS2 Publish Joint State 节点，将 `/panda` 添加到 targetPrim
5. 选择 Articulation Controller，将 `/panda` 添加到 targetPrim 或在 robotPath 字段中输入
6. 将 On Playback Tick 的 Tick 输出连接到所有三个 ROS2/Controller 节点的 Execution 输入
7. 将 Simulation Time 输出连接到 Publish Joint State 节点的 Timestamp 输入；完成剩余连接
8. 按 **Play** 开始发布/订阅
9. 在 ROS2 source 的终端运行以下命令测试 bridge：
   ```bash
   ros2 run isaac_tutorials ros2_publisher.py
   ```
10. 移动时，使用以下命令验证主题：
    ```bash
    ros2 topic echo /joint_states
    ```

> **注意**：对于固定底座机器人（如 Franka），关节根位于根关节到世界；对于移动对象，位于具有最深树的刚体（通常是躯干或 chassis_link）。

## 图快捷方式

使用 **Tools > Robotics > ROS 2 OmniGraphs > JointStates** 快速构建发布器/订阅器图。如果未出现 ROS2 图，启用 ROS2 bridge。弹出窗口请求：Graph Path、Node Namespace（如果需要）和包含 Articulation Root API 的 prim。对于订阅器，可以选择添加 Articulation Controller 节点。

## 在 Extension 中添加 Joint States（Python 脚本）

1. 打开相同的 Franka 资产
2. 打开 **Window > Script Editor** 并粘贴以下代码（如果机器人路径与 `/panda` 不同，请调整第 29-30 行）：

```python
import omni.graph.core as og

og.Controller.edit(
    {"graph_path": "/ActionGraph", "evaluator_name": "execution"},
    {
        og.Controller.Keys.CREATE_NODES: [
            ("OnPlaybackTick", "omni.graph.action.OnPlaybackTick"),
            ("PublishJointState", "isaacsim.ros2.bridge.ROS2PublishJointState"),
            ("SubscribeJointState", "isaacsim.ros2.bridge.ROS2SubscribeJointState"),
            ("ArticulationController", "isaacsim.core.nodes.IsaacArticulationController"),
            ("ReadSimTime", "isaacsim.core.nodes.IsaacReadSimulationTime"),
        ],
        og.Controller.Keys.CONNECT: [
            ("OnPlaybackTick.outputs:tick", "PublishJointState.inputs:execIn"),
            ("OnPlaybackTick.outputs:tick", "SubscribeJointState.inputs:execIn"),
            ("OnPlaybackTick.outputs:tick", "ArticulationController.inputs:execIn"),
            ("ReadSimTime.outputs:simulationTime", "PublishJointState.inputs:timeStamp"),
            ("SubscribeJointState.outputs:jointNames", "ArticulationController.inputs:jointNames"),
            ("SubscribeJointState.outputs:positionCommand", "ArticulationController.inputs:positionCommand"),
            ("SubscribeJointState.outputs:velocityCommand", "ArticulationController.inputs:velocityCommand"),
            ("SubscribeJointState.outputs:effortCommand", "ArticulationController.inputs:effortCommand"),
        ],
        og.Controller.Keys.SET_VALUES: [
            ("ArticulationController.inputs:robotPath", "/panda"),
            ("PublishJointState.inputs:targetPrim", "/panda"),
        ],
    },
)
```

3. 在 Script Editor 中按 **Run** — Action Graph 出现在 Stage 树中

> **注意**：仅运行此脚本一次；它假设没有现有 ActionGraph。开始新阶段重新运行。

4. 使用与上面相同的 ROS2 publisher 命令测试
5. 使用 `ros2 topic echo /joint_states` 验证

## 位置和速度控制模式

订阅器同时支持位置和速度控制。每个关节一次使用一种模式，但同一关节上的不同关节可以使用不同模式。适当配置刚度/阻尼：

- **位置控制**：刚度 >> 阻尼
- **速度控制**：刚度 = 0

### 按控制模式分离消息

```python
import threading
import rclpy
from sensor_msgs.msg import JointState

rclpy.init()
node = rclpy.create_node("position_velocity_publisher")
pub = node.create_publisher(JointState, "joint_command", 10)

thread = threading.Thread(target=rclpy.spin, args=(node,), daemon=True)
thread.start()

joint_state_position = JointState()
joint_state_velocity = JointState()

joint_state_position.name = ["joint1", "joint2", "joint3"]
joint_state_velocity.name = ["wheel_left_joint", "wheel_right_joint"]
joint_state_position.position = [0.2, 0.2, 0.2]
joint_state_velocity.velocity = [20.0, -20.0]

rate = node.create_rate(10)
try:
    while rclpy.ok():
        pub.publish(joint_state_position)
        pub.publish(joint_state_velocity)
        rate.sleep()
except KeyboardInterrupt:
    pass
rclpy.shutdown()
thread.join()
```

### 使用 nan 非活动模式的组合消息

```python
joint_state = JointState()
joint_state.name = ["joint1", "joint2", "joint3", "wheel_left_joint", "wheel_right_joint"]
joint_state.position = [0.2, 0.2, 0.2, float("nan"), float("nan")]
joint_state.velocity = [float("nan"), float("nan"), float("nan"), 20.0, -20.0]
```

## MoveIt2 集成

### 步骤 1：加载环境

1. 导航到 **Window > Examples > Robotics Examples**
2. 点击 **Robotics Examples** 标签
3. 展开左侧部分
4. 打开：**ROS2 > MoveIt > Franka MoveIt**
5. 按 **Play** 开始仿真

### 步骤 2：启动 MoveIt2

```bash
ros2 launch isaac_moveit isaac_moveit.launch.py
```

### 步骤 3：规划并执行手部运动

RViz 启动后：
- 在 **Planning Group** 下选择 `hand`
- 在 **Goal State** 下选择 `open`
- 点击 **Plan** — 规划的手部运动将被可视化
- 点击 **Execute** — 手部按规划移动

### 步骤 4：规划并执行手臂运动

- 在 **Planning Group** 下选择 `panda_arm`
- 使用显示的箭头和旋转盘设置目标位置，或在 **Goal State** 下选择 `<random_valid>`
- 点击 **Plan** 然后点击 **Execute** 可视化和执行手臂运动

## 故障排除

### RViz 黑屏

如果机器人不出现，更新 mesa 驱动：

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:kisak/kisak-mesa
sudo apt install -y mesa-utils
sudo apt -y upgrade
```

### Humble 性能问题

> **注意**：在 **ROS2 Humble** 上，规划或执行过程中可能因性能问题间歇性失败。

如果故障持续，切换到 **ROS2 Jazzy**。

## 进一步学习

- [MoveIt2 文档](https://moveit.picknik.ai/humble/index.html)
- [[仿真/概念/MoveIt2 运动规划集成]]
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
