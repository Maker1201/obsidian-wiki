---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/RUwmdrD5Joq9dHxliZ7cdUvxnjd
---
# 教程五：通过 C++ 启动 ROS 2 Bridge，避开 Isaac Sim 与 ROS 2 Jazzy 的 Python 版本冲突

> 本教程说明本项目为什么不在 Isaac Sim Python 进程中直接导入 `rclpy`，以及如何用 Isaac Sim 官方 C++ ROS 2 Bridge + ROS 2 Jazzy 侧 `rclcpp` 适配节点完成通信和控制。

---

## 1. 问题背景

Isaac Sim 5.1 / IsaacLab 使用 Python 3.11，而系统 ROS 2 Jazzy 的 `rclpy` 通常绑定 Python 3.12。如果在 Isaac Sim 的 Python 3.11 进程里直接执行：

```python
import rclpy
```

很容易遇到 Python ABI 不匹配、动态库加载失败、`PYTHONPATH` 污染、`ament` 包路径异常等问题。这个问题的本质不是 ROS topic 配错，而是把两个不同 Python 运行时强行塞进了同一个进程。

本项目采用的解决办法是：

1. Isaac Sim 进程只运行 Isaac 自己的 Python 3.11。
2. Isaac Sim 端启用 NVIDIA 官方 `isaacsim.ros2.bridge` 扩展。
3. ROS 消息序列化和 DDS 通信由官方 C++ Bridge OmniGraph 节点完成。
4. ROS 2 Jazzy 侧使用本项目的 `ros2_bridge` C++ 节点做 topic 适配和健康检查。
5. 业务控制、导航、感知、任务规划继续运行在独立的 ROS 2 Jazzy 工作空间中。

换句话说：Isaac 端不导入 `rclpy`，Jazzy 端不嵌进 Isaac Python。两边只通过 DDS topic 通信。

---

## 2. 项目中的分工

```text
Isaac Sim 5.1 / IsaacLab, Python 3.11
  simulated_world/run_official_bridge.sh
    - 启动 Isaac Sim，并隔离 PYTHONPATH
  simulated_world/isaac_sim_core.py
    - 加载场景、机器人、物理和主循环
  src/ros2_bridge/isaac_graph.py
    - 启用官方 isaacsim.ros2.bridge
    - 创建 /R1ProRos2Graph
    - 官方 C++ 节点发布 /clock、/joint_states、/odom
    - 官方 C++ 节点订阅 /r1_pro/joint_command 等命令 topic

DDS: ROS_DOMAIN_ID=6

ROS 2 Jazzy, Python 3.12 / C++
  src/ros2_bridge/src/isaac_bridge_adapter.cpp
    - rclcpp 节点，不依赖 rclpy
    - 转发 /r1_pro/control/* 到 Isaac 官方 Bridge 监听的 topic
    - 监控 /clock、/joint_states、/odom、/scan
    - 发布 /r1_pro/bridge/health
  src/r1_pro_control
    - 订阅 /cmd_vel，输出舵轮关节命令
```

核心原则是：Isaac Python 只负责仿真和写 Fabric 图输入，不负责 ROS 2 Python 通信。

---

## 3. 启动前准备

确认系统中有 ROS 2 Jazzy：

```bash
source /opt/ros/jazzy/setup.bash
ros2 --version
```

确认本项目在固定路径：

```bash
cd /home/robot/LLM-as-BT-Planner
```

后续所有 ROS 2 终端都使用相同 DDS 配置：

```bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

`ROS_DOMAIN_ID` 必须和 Isaac 启动脚本一致，否则 ROS 2 CLI 能启动但看不到 Isaac 端 topic。

---

## 4. 编译 Jazzy 侧 C++ Bridge

在 ROS 2 Jazzy 终端中执行：

```bash
cd /home/robot/LLM-as-BT-Planner
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp

colcon build --base-paths src --symlink-install --packages-select ros2_bridge r1_pro_control r1_bringup
source install/setup.bash
```

如果只想验证 C++ 适配节点是否能启动，可以单独构建 `ros2_bridge`：

```bash
colcon build --base-paths src --symlink-install --packages-select ros2_bridge
source install/setup.bash
ros2 run ros2_bridge isaac_bridge_adapter
```

看到以下日志表示 C++ adapter 已启动：

```text
Isaac official ROS 2 Bridge adapter is ready
```

这个节点本身不会启动 Isaac Sim，它只在 Jazzy 侧做 topic 转发和健康监控。

---

## 5. 启动 Isaac Sim 官方 C++ Bridge

打开一个新的 Isaac Sim 终端。这个终端不要 source `/opt/ros/jazzy/setup.bash`。

推荐使用项目脚本启动：

```bash
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh --headless --disable-rgbd --disable-lidar
```

需要界面时去掉 `--headless`：

```bash
./simulated_world/run_official_bridge.sh --disable-rgbd --disable-lidar
```

这个脚本负责做几件关键的隔离工作：

1. 设置 `ROS_DISTRO=jazzy`。
2. 设置 `ROS_DOMAIN_ID=6`。
3. 设置 `RMW_IMPLEMENTATION=rmw_fastrtps_cpp`。
4. 使用 Isaac Sim 自带的 ROS 2 Bridge C++ 库路径。
5. 清理会污染 Isaac Python 3.11 的 `PYTHONPATH`。

因此不要在 Isaac 终端里手动 source Jazzy，也不要手动把 `/opt/ros/jazzy/lib/python3.12/site-packages` 塞进 Isaac 的 `PYTHONPATH`。

---

## 6. 启动 Jazzy 侧 C++ 适配与控制

再打开一个 ROS 2 Jazzy 终端：

```bash
cd /home/robot/LLM-as-BT-Planner
source /opt/ros/jazzy/setup.bash
source install/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

只启动 C++ adapter：

```bash
ros2 launch ros2_bridge bringup.launch.py
```

如果要同时启动底盘控制、TF 和系统 bringup，使用：

```bash
ros2 launch r1_bringup system.launch.py publish_odom_tf:=true
```

当前项目中，Isaac 官方 Bridge 发布 `/odom`，但不直接发布 `odom -> base_link` TF，所以 `publish_odom_tf:=true` 应保持开启。`robot_state_publisher` 会根据 `/joint_states` 发布 `base_link` 以下的机器人关节 TF。

---

## 7. 验证 Bridge 是否正常

打开第三个 ROS 2 Jazzy 终端：

```bash
source /opt/ros/jazzy/setup.bash
source /home/robot/LLM-as-BT-Planner/install/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

检查 Isaac 官方 Bridge 发布的数据：

```bash
ros2 topic list -t
ros2 topic echo --once /clock
ros2 topic echo --once /joint_states
ros2 topic echo --once /odom
```

检查 C++ adapter 健康状态：

```bash
ros2 topic echo --once /r1_pro/bridge/health
```

健康消息是一个 JSON 字符串，常见字段如下：

```json
{"clock":true,"joint_states":true,"odom":true,"scan":false}
```

其中 `/scan` 当前可能是 `false`，因为本项目现阶段还没有接 RTX LiDAR 官方发布链路；这不影响 `/clock`、`/joint_states`、`/odom` 和底盘控制验证。

检查 topic 转发关系：

```bash
ros2 topic info -v /r1_pro/control/cmd_vel
ros2 topic info -v /cmd_vel
ros2 topic info -v /r1_pro/control/wheel_joint_command
ros2 topic info -v /r1_pro/wheel_joint_command
```

预期关系是：

| 输入 topic | C++ adapter 转发到 |
| --- | --- |
| `/r1_pro/control/cmd_vel` | `/cmd_vel` |
| `/r1_pro/control/joint_command` | `/r1_pro/joint_command` |
| `/r1_pro/control/steering_joint_command` | `/r1_pro/steering_joint_command` |
| `/r1_pro/control/wheel_joint_command` | `/r1_pro/wheel_joint_command` |
| `/r1_pro/control/posture/command` | `/r1_pro/posture/command` |
| `/r1_pro/control/joint_trajectory` | `/r1_pro/joint_trajectory` |

---

## 8. 底盘控制验证

确认 Isaac Sim 和 `r1_bringup system.launch.py` 都已经启动后，执行只读接口检查：

```bash
cd /home/robot/LLM-as-BT-Planner
./scripts/check_phase2_interfaces.sh
```

发送一个带 `timeout` 的短时前进命令：

```bash
timeout 2 ros2 topic pub -r 20 /cmd_vel geometry_msgs/msg/Twist \
  '{linear: {x: 0.1}, angular: {z: 0.0}}'
```

检查里程计：

```bash
ros2 topic echo --once /odom --field twist.twist
ros2 topic echo --once /odom --field pose.pose.position
```

不要使用没有 `timeout` 的持续发布命令作为临时测试。如果机器人在你没有发送新命令时仍然前进，优先检查是否还有残留发布者：

```bash
ros2 topic info -v /cmd_vel
ros2 topic info -v /r1_pro/control/cmd_vel
```

然后停止对应终端或进程。`r1_pro_control` 和 `isaac_bridge_adapter` 都带有超时停车逻辑，但持续运行的 `ros2 topic pub -r ...` 会不断刷新命令时间，机器人就会继续运动。

---

## 9. 常见问题

### 9.1 Isaac 端报 `rclpy` 或 Python ABI 错误

说明 Isaac 终端环境被 ROS 2 Jazzy Python 路径污染了。重新开一个干净终端，不要 source Jazzy，然后只执行：

```bash
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh --headless --disable-rgbd --disable-lidar
```

### 9.2 ROS 2 看不到 `/clock`、`/joint_states`、`/odom`

依次检查：

```bash
echo $ROS_DOMAIN_ID
echo $RMW_IMPLEMENTATION
ros2 daemon stop
ros2 daemon start
ros2 topic list -t
```

两边必须同为：

```text
ROS_DOMAIN_ID=6
RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

### 9.3 `/r1_pro/bridge/health` 里 `clock=false`

通常表示 Isaac Sim 没有启动、仿真没有播放，或者 DDS domain 不一致。先确认 Isaac 终端没有报错，再检查 `ROS_DOMAIN_ID`。

### 9.4 `/joint_states` 有数据，但控制命令没有效果

检查命令链路的发布者和订阅者：

```bash
ros2 topic info -v /r1_pro/control/wheel_joint_command
ros2 topic info -v /r1_pro/wheel_joint_command
ros2 topic info -v /r1_pro/control/steering_joint_command
ros2 topic info -v /r1_pro/steering_joint_command
```

如果 `/r1_pro/control/*` 有发布者，但 `/r1_pro/*` 没有对应数据，说明 `isaac_bridge_adapter` 没启动。重新执行：

```bash
ros2 launch ros2_bridge bringup.launch.py
```

### 9.5 机器人不发命令也一直走

查看是否有残留速度发布器：

```bash
ros2 topic info -v /cmd_vel
ros2 topic info -v /r1_pro/control/cmd_vel
```

临时测试建议始终使用：

```bash
timeout 2 ros2 topic pub -r 20 /cmd_vel geometry_msgs/msg/Twist \
  '{linear: {x: 0.1}, angular: {z: 0.0}}'
```

---

## 10. 关键文件速查

| 文件 | 作用 |
| --- | --- |
| `simulated_world/run_official_bridge.sh` | Isaac Sim 官方 Bridge 推荐启动入口，负责环境隔离 |
| `simulated_world/isaac_sim_core.py` | Isaac Sim / IsaacLab 主仿真进程 |
| `src/ros2_bridge/isaac_graph.py` | 创建官方 C++ ROS 2 Bridge OmniGraph |
| `src/ros2_bridge/src/isaac_bridge_adapter.cpp` | Jazzy 侧 `rclcpp` topic adapter 和健康检查 |
| `src/ros2_bridge/launch/bringup.launch.py` | 启动 `isaac_bridge_adapter` |
| `src/r1_bringup/launch/system.launch.py` | 启动完整 ROS 2 控制、TF 和 Bridge 系统 |
| `scripts/check_phase2_interfaces.sh` | 底盘控制阶段只读检查脚本 |

---

## 11. 最小推荐启动顺序

终端一，Isaac Sim：

```bash
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh --headless --disable-rgbd --disable-lidar
```

终端二，ROS 2 Jazzy 系统：

```bash
cd /home/robot/LLM-as-BT-Planner
source /opt/ros/jazzy/setup.bash
colcon build --base-paths src --symlink-install --packages-select ros2_bridge r1_pro_control r1_bringup
source install/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
ros2 launch r1_bringup system.launch.py publish_odom_tf:=true
```

终端三，验证：

```bash
source /opt/ros/jazzy/setup.bash
source /home/robot/LLM-as-BT-Planner/install/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
ros2 topic echo --once /r1_pro/bridge/health
ros2 topic echo --once /joint_states
ros2 topic echo --once /odom
```

只要这三类数据正常，就说明你已经通过 C++ Bridge 打通了 Isaac Sim 与 ROS 2 Jazzy，而且没有把 Jazzy 的 Python 3.12 混进 Isaac Sim 的 Python 3.11 进程。
