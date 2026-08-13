---
type: concept
area: simulation
tags:
  - isaac-sim
  - ros2
  - simulation-control
  - services
  - actions
  - spawn
  - world-management
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/tutorial_ros2_simulation_control.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/FbkjdVwKjoeXwaxiNrLckmORnkf
---

# ROS2 Simulation Control 服务与动作

> Isaac Sim 的 ROS2 Simulation Control 扩展使用 ROS2 Simulation Interfaces 标准，通过 ROS2 服务和动作控制仿真状态、实体管理和世界加载。

## 概述

ROS2 Simulation Control 扩展提供了一套标准化的 ROS2 接口，用于：

- **仿真状态控制**：播放、暂停、停止、步进仿真
- **实体管理**：生成、删除、操纵仿真实体（prims）
- **世界管理**：加载、卸载、查询仿真世界（USD 文件）
- **状态查询**：获取实体、仿真状态和资源信息

## 启用方式

### 命令行启用

```bash
./isaac-sim.sh --/isaac/startup/ros_sim_control_extension=True
```

### 手动启用

1. 打开 Isaac Sim
2. 从扩展管理器启用：`isaacsim.ros2.sim_control`

## 依赖安装

```bash
# Jazzy
sudo apt install ros-jazzy-simulation-interfaces

# Humble
sudo apt install ros-humble-simulation-interfaces
```

> **版本要求**：需要 `simulation_interfaces` >= 1.5.0（Jazzy）或 >= 1.4.0（Humble）。缺失的服务将在启动时跳过注册并记录警告。

## 可用服务

| 服务名称 | 功能 | 消息类型 |
|---------|------|---------|
| `/get_simulator_features` | 列出支持的功能 | `simulation_interfaces/srv/GetSimulatorFeatures` |
| `/set_simulation_state` | 设置仿真状态（播放/暂停/停止/退出） | `simulation_interfaces/srv/SetSimulationState` |
| `/get_simulation_state` | 获取当前仿真状态 | `simulation_interfaces/srv/GetSimulationState` |
| `/get_entities` | 获取所有实体列表（支持正则过滤） | `simulation_interfaces/srv/GetEntities` |
| `/get_entity_info` | 获取特定实体详细信息 | `simulation_interfaces/srv/GetEntityInfo` |
| `/get_entity_state` | 获取实体位姿、速度、加速度 | `simulation_interfaces/srv/GetEntityState` |
| `/get_entities_states` | 批量获取多个实体状态 | `simulation_interfaces/srv/GetEntitiesStates` |
| `/delete_entity` | 删除特定实体 | `simulation_interfaces/srv/DeleteEntity` |
| `/spawn_entity` | 生成新实体（已弃用，使用 spawn_entities） | `simulation_interfaces/srv/SpawnEntity` |
| `/spawn_entities` | 批量生成多个实体 | `simulation_interfaces/srv/SpawnEntities` |
| `/reset_simulation` | 重置仿真到初始状态 | `simulation_interfaces/srv/ResetSimulation` |
| `/set_entity_state` | 设置实体状态（位姿、速度） | `simulation_interfaces/srv/SetEntityState` |
| `/step_simulation` | 步进仿真指定帧数 | `simulation_interfaces/srv/StepSimulation` |
| `/load_world` | 加载世界/环境文件 | `simulation_interfaces/srv/LoadWorld` |
| `/unload_world` | 卸载当前世界 | `simulation_interfaces/srv/UnloadWorld` |
| `/get_current_world` | 获取当前世界信息 | `simulation_interfaces/srv/GetCurrentWorld` |
| `/get_available_worlds` | 获取可用世界文件列表 | `simulation_interfaces/srv/GetAvailableWorlds` |
| `/get_spawnables` | 发现可生成的 USD 资产 | `simulation_interfaces/srv/GetSpawnables` |
| `/get_entity_bounds` | 获取实体世界空间 AABB | `simulation_interfaces/srv/GetEntityBounds` |

## 可用动作

| 动作名称 | 功能 | 消息类型 |
|---------|------|---------|
| `/simulate_steps` | 带进度反馈的步进仿真 | `simulation_interfaces/action/SimulateSteps` |

## 仿真状态枚举

| 状态 | 枚举值 | 说明 |
|-----|-------|-----|
| STATE_STOPPED | 0 | 暂停并重置时间线 |
| STATE_PLAYING | 1 | 开始仿真时间线 |
| STATE_PAUSED | 2 | 在当前时间暂停 |
| STATE_QUITTING | 3 | 关闭 Isaac Sim |

## 使用示例

### 控制仿真状态

```bash
# 开始播放
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 1}}"

# 暂停
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 2}}"

# 停止（重置）
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 0}}"

# 退出
ros2 service call /set_simulation_state simulation_interfaces/srv/SetSimulationState "{state: {state: 3}}"
```

### 查询仿真状态

```bash
ros2 service call /get_simulation_state simulation_interfaces/srv/GetSimulationState
```

### 实体管理

```bash
# 获取所有实体
ros2 service call /get_entities simulation_interfaces/srv/GetEntities "{filters: {filter: ''}}"

# 过滤包含 'camera' 的实体
ros2 service call /get_entities simulation_interfaces/srv/GetEntities "{filters: {filter: 'camera'}}"

# 获取实体状态
ros2 service call /get_entity_state simulation_interfaces/srv/GetEntityState "{entity: '/World/robot'}"

# 删除实体
ros2 service call /delete_entity simulation_interfaces/srv/DeleteEntity "{entity: '/World/robot'}"
```

### 生成实体

```bash
# 单个生成（已弃用）
ros2 service call /spawn_entity simulation_interfaces/srv/SpawnEntity "{name: 'MyEntity', allow_renaming: false, uri: '/path/to/model.usd'}"

# 批量生成（推荐）
ros2 service call /spawn_entities simulation_interfaces/srv/SpawnEntities "{
  spawn_requests: [
    {
      name: 'Robot1',
      allow_renaming: false,
      entity_resource: {uri: '/path/to/robot.usd'},
      initial_pose: {pose: {position: {x: 0.0, y: 0.0, z: 0.0}, orientation: {w: 1.0, x: 0.0, y: 0.0, z: 0.0}}}
    }
  ]
}"
```

### 世界管理

```bash
# 加载世界
ros2 service call /load_world simulation_interfaces/srv/LoadWorld "{uri: '/path/to/world.usd'}"

# 加载示例环境
ros2 service call /load_world simulation_interfaces/srv/LoadWorld "{uri: 'https://omniverse-content-production.s3-us-west-2.amazonaws.com/Assets/Isaac/6.0/Isaac/Environments/Simple_Room/simple_room.usd'}"

# 卸载世界
ros2 service call /unload_world simulation_interfaces/srv/UnloadWorld

# 获取可用世界
ros2 service call /get_available_worlds simulation_interfaces/srv/GetAvailableWorlds
```

### 步进仿真

```bash
# 步进 1 帧
ros2 service call /step_simulation simulation_interfaces/srv/StepSimulation "{steps: 1}"

# 步进 10 帧
ros2 service call /step_simulation simulation_interfaces/srv/StepSimulation "{steps: 10}"

# 带反馈的步进
ros2 action send_goal /simulate_steps simulation_interfaces/action/SimulateSteps "{steps: 20}" --feedback
```

## 技术实现

扩展使用 `omni.timeline` 接口控制仿真状态，实现包括：

- **ROS2ServiceManager**：单例节点管理器，处理所有 ROS2 服务
- **SimulationControl**：与 Isaac Sim 时间线接口的类
- **线程安全**：ROS2 spinning 独立于 Action Graph 接口

## 与 Isaac Lab 的关系

Isaac Lab 通过 `SimulationContext` 和 `SimulationApp` 封装了仿真控制。当使用 Isaac Sim 的 ROS2 Simulation Control 扩展时：

- Isaac Lab 的向量化环境层管理多个并行仿真
- ROS2 Simulation Control 提供外部 ROS2 节点与 Isaac Sim 的接口
- 两者可以协同工作：Isaac Lab 做 RL 训练，ROS2 做上层规划控制

## 相关页面

- [[仿真/概念/ROS2 Bridge 内部机制]]
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
- [[仿真/教程/传感器 ROS2 集成教程]]
