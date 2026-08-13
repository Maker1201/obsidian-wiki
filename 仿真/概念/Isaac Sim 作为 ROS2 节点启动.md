---
type: concept
area: simulation
tags:
  - isaac-sim
  - ros2
  - launch
  - isaacsim-bringup
  - nav2-integration
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_launch.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/URn0dLmTyo3BeJxwnyjcP7CMnWh
---

# Isaac Sim 作为 ROS2 节点启动

> 使用 `isaacsim_bringup` 包将 Isaac Sim 作为 ROS2 节点启动，实现与 Nav2 等 ROS2 系统的深度集成。

## 概述

Isaac Sim 可以通过 ROS2 launch 文件启动，使其成为 ROS2 系统的一部分。这使得 Isaac Sim 能够：

- 通过 ROS2 launch 系统与其他节点一起启动
- 自动加载场景并开始仿真
- 与 Nav2、MoveIt 等 ROS2 包无缝集成

## 前提条件

- Linux 或 Windows（仅 Pixi 安装，不支持 WSL2）
- ROS2 Nav2 已安装
- ROS2 Bridge 已启用
- 所需包：`carter_navigation`、`isaac_ros_navigation_goal`、`isaacsim_bringup`

## Launch 参数

| 参数 | 说明 | 默认值 |
|-----|------|-------|
| `version` | Isaac Sim 版本 | `"6.0.1"` |
| `install_path` | 自定义安装路径 | `""` |
| `use_internal_libs` | 使用内部 ROS 库 | Humble:`true`, Jazzy:`false` |
| `dds_type` | DDS 实现（fastdds/cyclonedds） | `"fastdds"` |
| `gui` | GUI 模式下加载的 USD 文件路径 | `""` |
| `standalone` | Standalone 工作流的 Python 文件路径 | `""` |
| `play_sim_on_start` | 加载后自动播放（仅 GUI 模式） | `"false"` |
| `ros_distro` | ROS 版本（Jazzy 或 Humble） | `"humble"` |
| `ros_installation_path` | 自定义 ROS setup.bash 路径 | `""` |
| `headless` | WebRTC 无头模式 | `""` |
| `custom_args` | 传递给 isaac-sim.sh 的额外参数 | `""` |
| `exclude_install_path` | 从 LD_LIBRARY_PATH/PYTHONPATH/PATH 排除的路径 | `""` |

## Python 版本注意事项

Isaac Sim 仅支持 Python 3.12。关键配置：

- **Humble**：`use_internal_libs` 默认为 `true`，因为系统 ROS 库使用 Python 3.10，与 Isaac Sim 的 Python 3.12 不兼容
- **Jazzy**：`use_internal_libs` 默认为 `false`，因为 Jazzy 提供 Python 3.12 兼容库

## 启动示例

### 1. 默认配置

```bash
ros2 launch isaacsim_bringup run_isaacsim.launch.py
```

### 2. 加载 USD 并自动播放

```bash
ros2 launch isaacsim_bringup run_isaacsim.launch.py \
  gui:=https://omniverse-content-production.s3-us-west-2.amazonaws.com/Assets/Isaac/6.0/Isaac/Samples/ROS2/Robots/Nova_Carter_ROS.usd \
  play_sim_on_start:=true
```

### 3. Standalone 工作流

```bash
ros2 launch isaacsim_bringup run_isaacsim.launch.py \
  standalone:=$HOME/isaacsim/standalone_examples/api/isaacsim.ros2.bridge/moveit.py
```

### 4. 自定义 ROS 包（Jazzy）

```bash
ros2 launch isaacsim_bringup run_isaacsim.launch.py \
  exclude_install_path:=/home/user/IsaacSim-ros_workspaces/jazzy_ws/install \
  ros_installation_path:=/home/user/IsaacSim-ros_workspaces/build_ws/jazzy/jazzy_ws/install/local_setup.bash
```

### 5. 自定义 ROS 包（Humble）

```bash
ros2 launch isaacsim_bringup run_isaacsim.launch.py \
  exclude_install_path:=/home/user/IsaacSim-ros_workspaces/humble_ws/install \
  ros_installation_path:=/home/user/IsaacSim-ros_workspaces/build_ws/humble/humble_ws/install/local_setup.bash
```

## 与 Nav2 集成

### 集成启动文件

Isaac Sim 的启动文件可以集成到其他 ROS2 启动文件中。系统等待控制台输出 `"Stage loaded and simulation is playing."`。

```bash
# 运行集成演示
ros2 launch carter_navigation carter_navigation_isaacsim.launch.py
```

### 其他机器人场景

```bash
ros2 launch iw_hub_navigation iw_hub_navigation_isaacsim.launch.py
```

### 故障排除

如果自动目标激活失败，Nav2 可能尚未初始化。解决方法：在启动文件中 `isaac_ros_navigation_goal` 包之前添加延迟，修改 `execute_second_node_if_condition_met` 函数。

## 启动流程

```
ros2 launch isaacsim_bringup run_isaacsim.launch.py
    │
    ├─ 设置环境变量（ROS_DISTRO, RMW_IMPLEMENTATION, LD_LIBRARY_PATH）
    ├─ 启动 Isaac Sim 进程
    ├─ 加载 ROS2 Bridge 扩展
    ├─ 等待 "Stage loaded and simulation is playing."
    └─ 触发后续节点（如 Nav2、navigation_goal）
```

## 相关页面

- [[仿真/概念/ROS2 Simulation Control 服务与动作]]
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
- [[仿真/概念/Nav2 导航集成]]
