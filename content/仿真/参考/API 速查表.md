---
type: reference
area: simulation
tags:
  - api-reference
  - cheatsheet
  - isaaclab-modules
sources:
  - raw/isaaclab/api/index.html
created: 2026-07-28
updated: 2026-07-28
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Y1k0d9TBZoNtQmxG70BcLEMVnsb
---

# API 速查表

> Isaac Lab 核心模块的 API 速查表，快速查找常用类和函数。

## 模块概览

| 模块 | 用途 |
|------|------|
| `isaaclab.app` | 应用启动器 |
| `isaaclab.actuators` | 执行器模型 |
| `isaaclab.assets` | 资产（机器人、物体） |
| `isaaclab.controllers` | 控制器 |
| `isaaclab.devices` | 输入设备 |
| `isaaclab.envs` | 环境定义 |
| `isaaclab.managers` | 管理器 |
| `isaaclab.markers` | 可视化标记 |
| `isaaclab.scene` | 场景管理 |
| `isaaclab.sensors` | 传感器 |
| `isaaclab.sim` | 仿真接口 |
| `isaaclab.terrains` | 地形生成 |
| `isaaclab.utils` | 工具函数 |

---

## app 模块

```python
from isaaclab.app import AppLauncher

# 启动应用
app_launcher = AppLauncher(args_cli)
simulation_app = app_launcher.app
```

| 类/函数 | 用途 |
|---------|------|
| `AppLauncher` | 启动 Isaac Sim 应用 |
| `AppLauncher.add_app_launcher_args()` | 添加 CLI 参数 |

---

## actuators 模块

```python
from isaaclab.actuators import ImplicitActuatorCfg, ExplicitActuatorCfg, DelPDActuatorCfg
```

| 类 | 用途 |
|---|------|
| `ImplicitActuatorCfg` | 隐式执行器（PD 控制） |
| `ExplicitActuatorCfg` | 显式执行器（直接力矩） |
| `DelPDActuatorCfg` | 延迟 PD 执行器 |
| `ActuatorBase` | 执行器基类 |
| `ActuatorGroup` | 执行器组 |

---

## assets 模块

```python
from isaaclab.assets import Articulation, ArticulationCfg, RigidObject, RigidObjectCfg
```

| 类 | 用途 |
|---|------|
| `Articulation` | 关节物体（机器人） |
| `ArticulationCfg` | 关节物体配置 |
| `RigidObject` | 刚体物体 |
| `RigidObjectCfg` | 刚体配置 |
| `DeformableObject` | 可变形物体 |
| `DeformableObjectCfg` | 可变形物体配置 |

### Articulation 常用属性

```python
robot.data.joint_pos      # 关节位置 (N, J)
robot.data.joint_vel      # 关节速度 (N, J)
robot.data.root_pos_w     # 根位置 (N, 3)
robot.data.root_quat_w    # 根姿态 (N, 4)
robot.data.root_vel_w     # 根速度 (N, 3)
robot.data.jacobian_w     # 雅可比矩阵 (N, 6, J)
robot.data.mass_matrix_w  # 质量矩阵 (N, J, J)
```

---

## controllers 模块

```python
from isaaclab.controllers import DifferentialInverseKinematicsCfg, OperationalSpaceControllerCfg
```

| 类 | 用途 |
|---|------|
| `DifferentialInverseKinematics` | 差分逆运动学 |
| `DifferentialInverseKinematicsCfg` | Diff IK 配置 |
| `OperationalSpaceController` | 操作空间控制 |
| `OperationalSpaceControllerCfg` | OSC 配置 |

---

## envs 模块

```python
from isaaclab.envs import ManagerBasedEnv, ManagerBasedRLEnv, DirectRLEnv
```

| 类 | 用途 |
|---|------|
| `ManagerBasedEnv` | 基于管理器的环境 |
| `ManagerBasedEnvCfg` | 管理器环境配置 |
| `ManagerBasedRLEnv` | 基于管理器的 RL 环境 |
| `ManagerBasedRLEnvCfg` | 管理器 RL 环境配置 |
| `DirectRLEnv` | 直接 RL 环境 |
| `DirectRLEnvCfg` | 直接 RL 环境配置 |

---

## managers 模块

```python
from isaaclab.managers import (
    ActionManager, ObservationManager, RewardManager,
    TerminationManager, EventManager, CommandManager
)
```

| 类 | 用途 |
|---|------|
| `ActionManager` | 管理动作应用 |
| `ObservationManager` | 管理观测计算 |
| `RewardManager` | 管理奖励计算 |
| `TerminationManager` | 管理终止条件 |
| `EventManager` | 管理事件（域随机化） |
| `CommandManager` | 管理命令生成 |

---

## sensors 模块

```python
from isaaclab.sensors import Camera, ContactSensor, Imu, RayCaster, FrameTransformer
```

| 类 | 用途 |
|---|------|
| `Camera` | 相机传感器 |
| `CameraCfg` | 相机配置 |
| `ContactSensor` | 接触传感器 |
| `ContactSensorCfg` | 接触传感器配置 |
| `Imu` | IMU 传感器 |
| `ImuCfg` | IMU 配置 |
| `RayCaster` | 射线投射器 |
| `RayCasterCfg` | 射线投射器配置 |
| `FrameTransformer` | 坐标变换器 |
| `FrameTransformerCfg` | 坐标变换器配置 |

---

## sim 模块

```python
from isaaclab.sim import SimulationContext, SimulationCfg
from isaaclab.sim.spawners import *
```

| 类/函数 | 用途 |
|---------|------|
| `SimulationContext` | 仿真上下文 |
| `SimulationCfg` | 仿真配置 |
| `SimulationContext.set_camera_view()` | 设置相机视角 |
| `SimulationContext.step()` | 仿真步进 |
| `SimulationContext.render()` | 渲染 |

---

## scene 模块

```python
from isaaclab.scene import InteractiveScene, InteractiveSceneCfg
```

| 类 | 用途 |
|---|------|
| `InteractiveScene` | 交互式场景 |
| `InteractiveSceneCfg` | 交互式场景配置 |

---

## terrains 模块

```python
from isaaclab.terrains import TerrainImporterCfg
```

| 类 | 用途 |
|---|------|
| `TerrainImporterCfg` | 地形导入器 |
| `HfRandomUniformTerrainCfg` | 随机高度场地形 |
| `GridTerrainCfg` | 网格地形 |

---

## utils 模块

```python
from isaaclab.utils import configclass
from isaaclab.utils.math import *
from isaaclab.utils.assets import ISAAC_NUCLEUS_DIR
```

| 函数/装饰器 | 用途 |
|------------|------|
| `@configclass` | 配置类装饰器 |
| `quat_from_euler_xyz()` | 欧拉角转四元数 |
| `quat_mul()` | 四元数乘法 |
| `matrix_from_quat()` | 四元数转旋转矩阵 |
| `ISAAC_NUCLEUS_DIR` | Nucleus 资产目录路径 |

---

## 完整 API 文档

详见 Isaac Lab 官方 API 文档：

- `isaaclab.app`: https://docs.robotsfan.com/isaaclab/source/api/lab/isaaclab.app.html
- `isaaclab.envs`: https://docs.robotsfan.com/isaaclab/source/api/lab/isaaclab.envs.html
- `isaaclab.sensors`: https://docs.robotsfan.com/isaaclab/source/api/lab/isaaclab.sensors.html

## 相关页面

- [[仿真/来源/2026-07-28 Isaac Lab 官方文档]] — 主来源页
- [[仿真/实体/Isaac Lab]] — 框架实体页
