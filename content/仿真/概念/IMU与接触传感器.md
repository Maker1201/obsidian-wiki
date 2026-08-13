---
type: concept
area: simulation
tags:
  - isaac-lab
  - sensor
  - imu
  - contact-sensor
  - force-sensor
  - physx
sources:
  - raw/isaaclab/tutorials/04_sensors/add_sensors_on_robot.html
  - raw/isaaclab/tutorials/05_controllers/run_osc.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/T00MdLxjGo0vVUxfnqmck26dnsb
---

# IMU 与接触传感器

> Isaac Lab 通过 PhysX 引擎提供 IMU（惯性测量单元）和接触/力传感器，用于本体感知和接触力测量。

## IMU 传感器

### 概述

IMU 传感器模拟真实的惯性测量单元，提供：
- **线性加速度**（3 轴）
- **角速度**（3 轴）
- **方向估计**（四元数，可选）

```
┌─────────────────────────────────────────────────────────────┐
│                      IMU 传感器结构                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  输入:                                                       │
│  ├── 刚体在世界坐标系中的加速度                               │
│  ├── 刚体在世界坐标系中的角速度                               │
│  └── 重力向量                                                │
│                                                              │
│  输出:                                                       │
│  ├── linear_acceleration (x, y, z)                          │
│  ├── angular_velocity (x, y, z)                             │
│  └── orientation (qx, qy, qz, qw) - 可选                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 配置

```python
from isaaclab.sensors import ImuCfg
import isaaclab.sim as sim_utils

imu = ImuCfg(
    prim_path="{ENV_REGEX_NS}/Robot/imu_link/imu",
    update_period=1/100,  # 100 Hz
    gravity_bias=(0.0, 0.0, -9.81),  # 重力偏置（减去重力）
)
```

### 参数说明

| 参数 | 类型 | 说明 |
|------|------|------|
| `update_period` | float | 更新周期（秒） |
| `gravity_bias` | tuple | 重力偏置向量，从测量中减去 |
| `offset` | OffsetCfg | 传感器相对于父连杆的偏移 |

### 重力偏置说明

| 配置 | 效果 |
|------|------|
| `gravity_bias=(0, 0, -9.81)` | 静止时加速度读数为 0（已补偿重力） |
| `gravity_bias=(0, 0, 0)` | 静止时加速度读数为 +9.81 m/s² 向上 |

### 数据访问

```python
# 获取 IMU 数据
imu_data = scene["imu"].data

# 线性加速度 (num_envs, 3)
linear_acc = imu_data.linear_acceleration

# 角速度 (num_envs, 3)
angular_vel = imu_data.angular_velocity

# 方向 (num_envs, 4) - 如果启用
orientation = imu_data.orientation
```

### 与 ROS2 Bridge 集成

启用 ROS2 Bridge 后，IMU 数据自动发布到 `/imu`：

| Topic | 类型 | 帧 ID |
|-------|------|-------|
| `/imu` | `sensor_msgs/Imu` | `imu_link` |

**注意**：IMU 数据需要启用 `--enable_cameras` 参数（因为传感器发布机制共享）。

## 接触传感器

### 概述

接触传感器包装 PhysX 接触报告 API，提供：
- **接触力**（法向力 + 摩擦力）
- **接触状态**（是否接触）
- **接触点位置**

```
┌─────────────────────────────────────────────────────────────┐
│                     接触传感器结构                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  前提条件:                                                   │
│  ├── 刚体 prim 启用接触报告                                  │
│  └── activate_contact_sensors = True                        │
│                                                              │
│  输出:                                                       │
│  ├── net_forces_w: 净力 (num_envs, num_bodies, 3)          │
│  ├── net_forces_w_history: 历史净力 (用于平滑)               │
│  └── contact_time: 接触持续时间                              │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 配置

```python
from isaaclab.sensors import ContactSensorCfg

# 单个连杆
contact_sensor = ContactSensorCfg(
    prim_path="{ENV_REGEX_NS}/Robot/foot_link",
    update_period=0.0,        # 与仿真同频更新
    history_length=6,         # 存储最近 6 步
    debug_vis=True,           # 可视化接触力
)

# 多个连杆（正则表达式匹配）
contact_forces = ContactSensorCfg(
    prim_path="{ENV_REGEX_NS}/Robot/.*_FOOT",  # 匹配所有足端
    update_period=0.0,
    history_length=6,
    debug_vis=True,
)
```

### 启用接触报告

**关键**：接触传感器要求刚体 prim 启用接触报告。在机器人资产配置中：

```python
from isaaclab.assets import ArticulationCfg
import isaaclab.sim as sim_utils

robot = ArticulationCfg(
    spawn=sim_utils.UsdFileCfg(
        usd_path="path/to/robot.usd",
        rigid_props=sim_utils.RigidBodyPropertiesCfg(
            disable_gravity=False,
        ),
        articulation_props=sim_utils.ArticulationRootPropertiesCfg(...),
        activate_contact_sensors=True,  # ← 启用接触报告
    ),
)
```

或者在已有配置上修改：

```python
robot.spawn.rigid_props.activate_contact_sensors = True
```

### 参数说明

| 参数 | 类型 | 说明 |
|------|------|------|
| `update_period` | float | 更新周期（0 = 与仿真同频） |
| `history_length` | int | 历史数据长度（用于平滑/滤波） |
| `debug_vis` | bool | 是否可视化接触力 |
| `filter_prim_paths_expr` | list | 过滤特定 prim 间的接触 |

### 数据访问

```python
contact_data = scene["contact_forces"].data

# 净力（世界坐标系）
net_forces = contact_data.net_forces_w  # (num_envs, num_bodies, 3)

# 历史净力（用于平滑）
forces_history = contact_data.net_forces_w_history  # (num_envs, history, num_bodies, 3)

# 计算平均力（平滑噪声）
avg_force = torch.mean(forces_history, dim=1)  # (num_envs, num_bodies, 3)

# 获取最大接触力
max_force = torch.max(net_forces).item()

# 检测接触状态
is_contact = torch.norm(net_forces, dim=-1) > 1.0  # 力大于 1N 认为接触
```

## 高级用法：平滑与滤波

### 力信号平滑

接触力通常有噪声，需要平滑处理：

```python
# 方法 1: 历史平均（推荐）
forces_history = contact_data.net_forces_w_history  # (num_envs, 6, num_bodies, 3)
smoothed_force = torch.mean(forces_history, dim=1)

# 方法 2: 取最大值（多表面接触）
max_force, _ = torch.max(torch.mean(forces_history, dim=1), dim=1)

# 方法 3: 指数移动平均
alpha = 0.3
smoothed = torch.zeros_like(current_force)
smoothed = alpha * current_force + (1 - alpha) * smoothed
```

### 接触事件检测

```python
# 检测接触开始/结束
contact_state = torch.norm(net_forces, dim=-1) > threshold

# 使用历史检测状态变化
prev_state = contact_state_history[:, -2]  # 上一步
curr_state = contact_state_history[:, -1]  # 当前步

contact_start = (~prev_state) & curr_state  # 接触开始
contact_end = prev_state & (~curr_state)    # 接触结束
```

## 与 ROS2 Bridge 集成

接触传感器**不直接**通过 ROS2 Bridge 发布 Topic。如果需要发布接触力数据到 ROS2，需要：

1. **自定义 ROS2 节点**：订阅 Isaac Sim 数据并发布
2. **使用 ros2_control 的 ForceTorqueSensor**：通过 HardwareInterface 暴露

```python
# 自定义 ROS2 节点发布接触力
import rclpy
from geometry_msgs.msg import WrenchStamped

class ContactForcePublisher(Node):
    def __init__(self):
        super().__init__('contact_force_publisher')
        self.pub = self.create_publisher(WrenchStamped, '/contact_force', 10)

    def publish_force(self, force_vector):
        msg = WrenchStamped()
        msg.wrench.force.x = force_vector[0]
        msg.wrench.force.y = force_vector[1]
        msg.wrench.force.z = force_vector[2]
        self.pub.publish(msg)
```

## IMU 与接触传感器的联合应用

### 四足机器人步态控制

```
┌─────────────────────────────────────────────────────────────┐
│              四足机器人传感器布局                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │                    机身                               │    │
│  │                 ┌──────────┐                         │    │
│  │                 │   IMU    │ ← 本体感知               │    │
│  │                 └──────────┘                         │    │
│  │                                                      │    │
│  │    ┌───┐                          ┌───┐             │    │
│  │    │LF │← 接触传感器              │RF │← 接触传感器  │    │
│  │    └───┘                          └───┘             │    │
│  │                                                      │    │
│  │    ┌───┐                          ┌───┐             │    │
│  │    │LH │← 接触传感器              │RH │← 接触传感器  │    │
│  │    └───┘                          └───┘             │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 接触力控制（OSC 示例）

在 [[仿真/概念/操作空间控制器]] 中，接触力用于力控制：

```python
# 更新接触力（OSC 需要）
contact_forces.update(sim_dt)
ee_force_w, _ = torch.max(
    torch.mean(contact_forces.data.net_forces_w_history, dim=1),
    dim=1
)

# 传递给 OSC
joint_efforts = osc.compute(
    ...,
    current_ee_force_b=ee_force_b,
    ...
)
```

## 相关概念

- [[仿真/概念/操作空间控制器]] — 使用接触力进行力控制
- [[仿真/概念/ROS2 Bridge 内部机制]] — IMU 数据如何发布
- [[仿真/教程/传感器 ROS2 集成教程]] — 完整配置教程
