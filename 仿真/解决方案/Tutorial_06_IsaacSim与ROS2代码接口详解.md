---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Cg97dzIUWooldGxkvincJSQ1n4g
---
# 教程六：Isaac Sim 与 ROS 2 代码、接口和库详解

> 适合对象：已经看过新手总教程，但看到 `isaac_sim_core.py`、OmniGraph、`rclcpp`、`rclpy`、topic、action 和 TF 时仍然不知道代码为什么这样写的同学。
>
> 本文只讲本项目实际使用的接口，不把 Isaac Sim 和 ROS 2 的所有 API 无差别罗列一遍。代码和路径对应当前仓库的 Isaac Sim 5.1 / ROS 2 Jazzy 实现。

## 0. 学完这一篇应该能做什么

学完后，你应该能回答：

1. 为什么 Isaac 程序必须先创建 `AppLauncher`，再导入大部分 Isaac 库？
2. `SimulationContext`、`Articulation`、`UsdFileCfg`、`ImplicitActuatorCfg` 分别管理什么？
3. `omni.usd`、`pxr`、`omni.graph.core` 与 IsaacLab 有什么区别？
4. 官方 ROS 2 Bridge 的 OmniGraph 节点如何收发 ROS 消息？
5. 为什么 Isaac Python 不使用 `rclpy`？
6. ROS 2 的 topic、action、parameter、TF、clock、QoS 各自解决什么问题？
7. 如何写一个 `rclcpp` 控制节点和一个 `rclpy` action server？
8. 如何增加一个新传感器或一条新控制命令，并完成端到端验证？

本文涉及的主要文件：

| 文件 | 用途 |
| --- | --- |
| `simulated_world/isaac_sim_core.py` | Isaac 应用入口、场景、机器人、传感器、仿真循环 |
| `simulated_world/r1_pro_bridge_config.py` | Prim、关节名、物理参数和纯运动学常量 |
| `src/ros2_bridge/isaac_graph.py` | Isaac 官方 ROS Bridge OmniGraph |
| `src/ros2_bridge/src/isaac_bridge_adapter.cpp` | ROS 侧命令转发和健康监控 |
| `src/r1_pro_control/src/r1_pro_control_node.cpp` | 底盘控制节点 |
| `src/r1_pro_control/include/.../swerve_kinematics.hpp` | 三舵轮纯运动学函数 |
| `src/r1_bringup/scripts/odom_tf_broadcaster.py` | `/odom` 转 TF |
| `src/r1_bringup/scripts/scan_sanitizer.py` | LiDAR 数据清洗 |
| `src/r1_perception/.../detection_server.py` | 检测 action server |
| `src/r1_manipulation/.../manipulation_server.py` | 抓取/放置 action 网关 |
| `src/r1_task_manager/.../task_server.py` | 多 action 顺序编排 |

## 1. 先理解“接口”到底是什么

机器人软件不是一个大脚本。场景、控制、导航、识别和抓取运行在不同模块甚至不同进程中，它们通过接口交换数据。

### 1.1 Python/C++ 函数接口

例如：

```python
robot = create_robot(robot_usd, robot_prim_path)
```

这是同一 Python 进程内的普通函数调用。输入是路径，返回值是 `Articulation` 对象。调用方和被调用方共享内存，速度快，但无法直接跨进程。

### 1.2 Isaac 对象接口

例如：

```python
robot.data.joint_pos
robot.set_joint_position_target(target)
robot.write_data_to_sim()
```

这些是 IsaacLab 对机器人 articulation 的对象接口。它们把上层 Python 代码连接到 PhysX 仿真状态。

### 1.3 ROS 2 topic

topic 是持续的数据流，适合传感器和状态：

```text
/joint_states    持续发布关节状态
/odom            持续发布里程计
/scan            持续发布激光雷达
/cmd_vel         持续发布速度命令
```

topic 是异步的。发布者不等待订阅者处理完，也不天然返回成功或失败。

### 1.4 ROS 2 service

service 是一次请求、一次响应，适合快速查询或配置。例如“清空地图”“查询某个状态”。本项目当前主链路很少使用 service，因为导航和抓取是长耗时任务，更适合 action。

### 1.5 ROS 2 action

action 适合持续数秒或数分钟的任务：

```text
发送 goal
  -> 周期性 feedback
  -> result
  -> 可取消
```

本项目使用 action 完成：

- 语义地点导航；
- 目标检测请求；
- 抓取；
- 放置；
- 整体任务执行。

### 1.6 ROS parameter

parameter 是节点运行参数，例如：

```yaml
wheel_radius: 0.07
command_timeout: 0.5
use_sim_time: true
```

代码中用 `declare_parameter()` 声明，再用 `get_parameter()` 读取。参数适合调节行为，不应该用来传输每一帧传感器数据。

### 1.7 TF

TF 表示坐标系关系：

```text
map -> odom -> base_link -> torso_link4 -> camera optical frame
```

目标检测得到“物体在相机前方 1 米”，抓取规划需要“物体在 base_link 或机械臂基座坐标系中的位置”，这一步依赖 TF。

### 1.8 `/clock` 和仿真时间

仿真可以暂停、加速或重置，不能直接把系统墙上时间当作仿真时间。Isaac 发布 `/clock`，ROS 节点设置：

```yaml
use_sim_time: true
```

此后节点的 `now()` 跟随 Isaac 仿真时间。Nav2、SLAM、TF 和传感器时间戳必须使用同一时间源。

### 1.9 QoS

QoS 决定 ROS 2 消息可靠性、缓存和历史策略。

常见选择：

| 场景 | 建议 |
| --- | --- |
| 高频相机、LiDAR | best effort、keep last、小队列 |
| 控制命令 | reliable、短队列，配合超时停车 |
| 低频配置状态 | reliable |
| 新订阅者需要立刻得到最后状态 | transient local |

本项目的 `/r1_pro/control/status` 和 `/r1_pro/bridge/health` 使用 transient local，使后启动的观察者也能获得最近状态。传感器订阅通常使用 `SensorDataQoS` 或 `qos_profile_sensor_data`。

## 2. 两个进程和三层 API

### 2.1 进程边界

```text
进程 A：Isaac Sim / IsaacLab / Python 3.11
  Python 控制仿真对象
  C++ Bridge OmniGraph 负责 ROS 序列化和 DDS

进程 B：ROS 2 Jazzy / Python 3.12 / C++
  rclcpp、rclpy、Nav2、SLAM、TF、action
```

Isaac Python 不导入 Jazzy `rclpy`。这不是风格选择，而是 Python 3.11 与 3.12 ABI 边界。

### 2.2 Isaac 侧三层 API

| 层次        | 主要库                                      | 用途                        |
| --------- | ---------------------------------------- | ------------------------- |
| 高层机器人层    | `isaaclab.*`                             | 仿真上下文、机器人、执行器、相机          |
| USD/Kit 层 | `omni.usd`、`pxr.*`、`omni.kit.commands`   | Stage、Prim、物理 schema、命令系统 |
| 图和通信层     | `omni.graph.core`、`isaacsim.ros2.bridge` | 构建执行图、ROS 消息收发            |

高层 API 更容易使用；底层 API 更灵活。项目两者都用：机器人和相机用 IsaacLab，碰撞 Prim、RTX LiDAR 和 Bridge 图使用 USD/Kit/OmniGraph。

## 3. Isaac Sim / IsaacLab 库字典

### 3.1 `isaaclab.app.AppLauncher`

用途：创建并持有 Isaac Sim Kit 应用。

```python
from isaaclab.app import AppLauncher

AppLauncher.add_app_launcher_args(parser)
args_cli = parser.parse_args()
app_launcher = AppLauncher(args_cli)
simulation_app = app_launcher.app
```

它会处理 `--headless`、`--device`、`--enable_cameras` 等启动参数。

为什么必须先创建它：许多 `omni.*` 和 Isaac 扩展依赖 Kit 应用已经初始化。如果在 `AppLauncher` 之前导入，会遇到扩展未注册、模块不存在或插件初始化失败。

正确顺序：

```python
from isaaclab.app import AppLauncher
simulation_app = AppLauncher(args).app

# 之后再导入
import omni.usd
import isaaclab.sim as sim_utils
```

### 3.2 `isaaclab.sim.SimulationContext`

用途：管理物理仿真时钟、步进、重置、设备和渲染。

项目代码：

```python
sim = SimulationContext(
    sim_utils.SimulationCfg(
        device=args_cli.device,
        physx=sim_utils.PhysxCfg(
            min_position_iteration_count=8,
            min_velocity_iteration_count=4,
            enable_external_forces_every_iteration=True,
        ),
    )
)
```

常用方法：

| 方法 | 用途 |
| --- | --- |
| `sim.reset()` | 初始化 PhysX、创建 tensor view、同步默认状态 |
| `sim.step()` | 推进一步物理和渲染 |
| `sim.get_physics_dt()` | 获取物理步长 |
| `sim.set_camera_view()` | 设置 Isaac GUI 观察相机 |

`sim.step()` 是主循环的心跳。不调用它，物理、传感器和 OmniGraph 都不会持续更新。

### 3.3 `isaaclab.sim` 配置类

项目以 `import isaaclab.sim as sim_utils` 使用大量配置对象：

| API | 用途 |
| --- | --- |
| `SimulationCfg` | 全局仿真配置 |
| `PhysxCfg` | PhysX solver 和物理参数 |
| `UsdFileCfg` | 从外部 USD spawn 资产 |
| `RigidBodyPropertiesCfg` | 重力、阻尼、速度等刚体属性 |
| `ArticulationRootPropertiesCfg` | articulation 自碰撞、solver 迭代等 |
| `GroundPlaneCfg` | 创建解析地面 |
| `RigidBodyMaterialCfg` | 摩擦、恢复系数 |
| `JointDrivePropertiesCfg` | 修改 USD joint drive |
| `CollisionPropertiesCfg` | 配置碰撞开关 |
| `CylinderCfg` | 创建圆柱几何和碰撞体 |
| `PinholeCameraCfg` | 针孔相机参数 |

这些多数是“配置对象 + `.func()`”模式：

```python
ground_cfg = sim_utils.GroundPlaneCfg(...)
ground_cfg.func("/World/defaultGroundPlane", ground_cfg)
```

第一参数是写入 Stage 的 Prim 路径，第二参数是配置本身。

### 3.4 `Articulation` 和 `ArticulationCfg`

articulation 是由多个刚体和关节组成的一棵机器人结构。

```python
robot_cfg = ArticulationCfg(
    prim_path="/R1_Pro",
    spawn=spawn_cfg,
    init_state=ArticulationCfg.InitialStateCfg(...),
    actuators={...},
)
robot = Articulation(cfg=robot_cfg)
```

`ArticulationCfg` 描述如何创建机器人；`Articulation` 是运行时对象。

常用运行时属性和方法：

| API | 含义 |
| --- | --- |
| `robot.joint_names` | 关节名列表 |
| `robot.data.joint_pos` | 当前关节位置 tensor |
| `robot.data.joint_vel` | 当前关节速度 tensor |
| `robot.data.applied_torque` | 已施加关节力矩 |
| `robot.data.root_pos_w` | 世界坐标中的根位置 |
| `robot.data.root_quat_w` | 世界坐标中的根四元数，IsaacLab 顺序 wxyz |
| `robot.data.root_lin_vel_w` | 世界坐标根线速度 |
| `robot.update(dt)` | 从仿真刷新数据 buffer |
| `robot.reset()` | 重置内部状态 |
| `robot.write_joint_state_to_sim()` | 直接写初始关节状态 |
| `robot.set_joint_position_target()` | 设置位置目标 |
| `robot.set_joint_velocity_target()` | 设置速度目标 |
| `robot.write_data_to_sim()` | 把目标写入仿真 |

### 3.5 `UsdFileCfg`

用途：把独立 USD 资产引用或复制到当前 Stage。

```python
spawn_cfg = sim_utils.UsdFileCfg(
    usd_path=robot_usd,
    rigid_props=...,
    articulation_props=...,
    copy_from_source=True,
)
```

`usd_path` 是磁盘文件；`ArticulationCfg.prim_path` 是加载进 Stage 后的 Prim 路径。这两个“路径”不是一回事。

R1 Pro 的关系：

```text
文件：simulated_world/robot/r1_pro/r1_pro.usd
default prim：/R1_Pro
articulation root：/R1_Pro/base_link
```

### 3.6 `ImplicitActuatorCfg`

用途：配置 IsaacLab 隐式关节执行器。

```python
"wheels": ImplicitActuatorCfg(
    joint_names_expr=["wheel_joint1", "wheel_joint2", "wheel_joint3"],
    effort_limit_sim=1000.0,
    velocity_limit_sim=200.0,
    stiffness=0.0,
    damping=800.0,
)
```

简化理解：

- 位置控制主要依赖 stiffness 和 damping；
- 速度控制通常设置 `stiffness=0`，把 damping 当作速度误差增益；
- `effort_limit_sim` 是最大可施加力矩；
- `velocity_limit_sim` 是仿真速度限制；
- `joint_names_expr` 决定该 actuator 管哪些关节。

如果关节名正则没有匹配，控制器不会神奇地找到轮子，所以启动后要打印或检查 `robot.joint_names`。

### 3.7 `Camera` 和 `CameraCfg`

用途：在机器人 link 下创建相机并生成渲染产品。

```python
camera = Camera(
    cfg=CameraCfg(
        prim_path="/R1_Pro/torso_link4/ros_camera",
        update_period=1.0 / sensor_rate,
        height=240,
        width=320,
        data_types=["rgb"],
        spawn=sim_utils.PinholeCameraCfg(...),
        offset=CameraCfg.OffsetCfg(..., convention="ros"),
    )
)
```

关键字段：

| 字段 | 作用 |
| --- | --- |
| `prim_path` | 相机在 USD 层级中的位置 |
| `update_period` | 传感器更新周期 |
| `height/width` | 分辨率 |
| `data_types` | 需要生成的 annotator 数据，当前只有 RGB |
| `spawn` | 相机光学参数 |
| `offset` | 相对父 link 的位姿 |
| `convention="ros"` | 使用 ROS 相机坐标约定解释 offset |

主循环中需要：

```python
camera.update(dt)
```

相机 ROS helper 使用 `camera.render_product_paths[0]`，而不是直接读取 Python RGB 数组后用 `rclpy` 发布。

### 3.8 `torch`

IsaacLab 状态通常是 PyTorch tensor：

```python
robot.data.joint_pos[0].detach().cpu().tolist()
```

每一步含义：

- `[0]`：取第一个仿真环境；
- `detach()`：不参与梯度计算；
- `cpu()`：移动到 CPU；
- `tolist()`：转换为 OmniGraph 可接受的 Python list。

项目当前默认 `device="cpu"`，因为官方 articulation controller 使用 NumPy/SingleArticulation 路径。以后改成 GPU pipeline 时，必须重新检查 Bridge 数据转换开销和兼容性。

## 4. USD、Kit 和 PhysX 底层库

### 4.1 `omni.usd`

用途：访问当前 USD Stage。

```python
import omni.usd

context = omni.usd.get_context()
context.open_stage(str(usd_path))
stage = context.get_stage()
prim = stage.GetPrimAtPath("/R1_Pro/base_link")
```

核心概念：

- Stage：整个 USD 世界；
- Prim：Stage 中的一个对象节点；
- Path：Prim 的绝对路径；
- Attribute：数值属性；
- Relationship：指向其他 Prim 的关系。

判断 Prim 是否存在：

```python
if not prim.IsValid():
    raise ValueError("prim does not exist")
```

### 4.2 `pxr.Sdf`

项目用 `Sdf.Path.IsValidPathString()` 检查 Prim 路径语法：

```python
if not Sdf.Path.IsValidPathString(prim_path):
    raise ValueError(...)
```

它只保证路径字符串合法，不保证 Prim 真实存在；存在性还要用 Stage 查询。

### 4.3 `pxr.UsdGeom`

用途：修改几何和变换。

LiDAR 安装座：

```python
stage.DefinePrim(sensor_mount_path, "Xform")
UsdGeom.XformCommonAPI(stage.GetPrimAtPath(sensor_mount_path)).SetTranslate(
    (0.0, 0.0, 0.35)
)
```

`Xform` 可以理解为只负责位置、旋转、缩放的容器 Prim。

### 4.4 `pxr.UsdPhysics`

用途：读取或修改 USD 物理 schema。

项目用它检测和关闭旧碰撞：

```python
if descendant.HasAPI(UsdPhysics.CollisionAPI):
    UsdPhysics.CollisionAPI(descendant).GetCollisionEnabledAttr().Set(False)
```

这比仅隐藏 visual 更彻底。视觉不可见不等于碰撞关闭。

### 4.5 `omni.kit.commands`

用途：调用 Isaac/Kit 已注册的命令。项目用它创建 RTX LiDAR：

```python
created, sensor = omni.kit.commands.execute(
    "IsaacSensorCreateRtxLidar",
    path=sensor_path,
    config="SICK_picoScan150",
)
```

命令返回后要检查：

```python
if not created or sensor is None or sensor.GetTypeName() != "OmniLidar":
    raise RuntimeError(...)
```

### 4.6 `omni.replicator.core`

用途：创建 render product，把 RTX 传感器输出交给渲染/annotator/Bridge pipeline。

```python
render_product = rep.create.render_product(
    sensor.GetPath(),
    resolution=(128, 128),
    render_vars=["GenericModelOutput", "RtxSensorMetadata"],
)
```

Bridge 的 `ROS2RtxLidarHelper` 接收的是 `render_product.path`。

## 5. Isaac 主程序应该按什么顺序写

### 5.1 第 1 步：只导入启动器和标准库

```python
import argparse
from isaaclab.app import AppLauncher

parser = argparse.ArgumentParser()
AppLauncher.add_app_launcher_args(parser)
args_cli = parser.parse_args()
simulation_app = AppLauncher(args_cli).app
```

不要提前导入 `omni.usd`、`isaaclab.sim` 或传感器扩展。

### 5.2 第 2 步：启动后导入 Isaac 库

```python
import torch
from pxr import Sdf, UsdGeom, UsdPhysics
import isaaclab.sim as sim_utils
from isaaclab.assets import Articulation, ArticulationCfg
from isaaclab.sensors import Camera, CameraCfg
from isaaclab.sim import SimulationContext
from isaacsim.core.utils.extensions import enable_extension
```

### 5.3 第 3 步：启用 Bridge 扩展

```python
enable_extension("isaacsim.ros2.bridge")
for _ in range(20):
    simulation_app.update()
```

`enable_extension()` 请求加载扩展；后续若干次 `update()` 给 Kit 时间完成扩展初始化。没有初始化完成就创建 Bridge 节点，可能出现节点类型未注册。

### 5.4 第 4 步：打开纯环境 Stage

```python
context = omni.usd.get_context()
if context.open_stage(str(world_path)) is False:
    raise RuntimeError("failed to open stage")
```

当前项目是打开 `warehouse.usda`，不是在一个空 Stage 里逐个 spawn 所有货架。

### 5.5 第 5 步：创建地面和 SimulationContext

```python
ground_cfg = sim_utils.GroundPlaneCfg(
    physics_material=sim_utils.RigidBodyMaterialCfg(
        static_friction=1.0,
        dynamic_friction=0.95,
        friction_combine_mode="max",
    )
)
ground_cfg.func("/World/defaultGroundPlane", ground_cfg)

sim = SimulationContext(sim_utils.SimulationCfg(...))
```

地面必须在 Stage 中有碰撞。场景里“画了一块地板”不等于存在 PhysX 地面。

### 5.6 第 6 步：spawn 机器人

```python
robot = create_robot(args_cli.robot_usd, args_cli.robot_prim_path)
```

此时配置对象已经创建机器人 Prim，但 PhysX tensor view 还没有完全初始化。

### 5.7 第 7 步：配置依赖 Prim 的物理属性

```python
configure_wheel_ground_contact(args_cli.robot_prim_path)
configure_steering_drives(args_cli.robot_prim_path)
```

这两个函数必须在 spawn 后调用，因为它们按绝对路径访问 wheel link 和 joint Prim。

### 5.8 第 8 步：创建传感器

```python
camera = create_camera(args_cli.robot_prim_path)
lidar_render_product = create_lidar(args_cli.robot_prim_path)
```

传感器父 link 必须存在。项目使用 `require_prim()` 早失败，避免运行到几百帧后才发现 topic 没数据。

### 5.9 第 9 步：reset 和初始化状态

```python
sim.reset()
robot.reset()
initialize_robot(robot)
```

为什么不能省略 `sim.reset()`：IsaacLab 通常在 reset 时初始化 PhysX view、默认状态和 buffer。过早访问 `robot.data` 可能为空或未同步。

`initialize_robot()` 的逻辑：

```python
positions = robot.data.default_joint_pos.clone()
velocities = torch.zeros_like(robot.data.default_joint_vel)
robot.write_joint_state_to_sim(positions, velocities)
robot.set_joint_position_target(positions)
robot.set_joint_velocity_target(velocities)
robot.write_data_to_sim()
```

既写当前状态，也写目标值，是为了避免下一帧 actuator 又把机器人拉回旧目标。

### 5.10 第 10 步：创建 ROS Bridge 图

```python
build_r1_pro_ros2_graph(args_cli.robot_prim_path)
build_r1_pro_sensor_graph(
    camera_render_product_path=...,
    lidar_render_product_path=...,
)
```

Bridge 图在机器人和传感器存在后创建，这样 `robotPath` 和 render product 都可验证。

### 5.11 第 11 步：主循环

```python
dt = sim.get_physics_dt()
try:
    while simulation_app.is_running():
        sim.step()
        robot.update(dt)
        write_r1_pro_state(robot)
        if camera is not None:
            camera.update(dt)
finally:
    simulation_app.close()
```

顺序的含义：

1. `sim.step()` 得到新物理状态；
2. `robot.update(dt)` 刷新 IsaacLab buffer；
3. `write_r1_pro_state()` 把新状态写给 Bridge publisher；
4. `camera.update(dt)` 刷新相机数据；
5. OmniGraph 的 playback tick 触发发布和命令订阅。

`finally` 很重要。即使 Python 抛异常也关闭 Kit，避免残留一个继续占 GPU 和 DDS topic 的 Isaac 进程。

## 6. OmniGraph 和官方 ROS 2 Bridge

### 6.1 为什么使用 OmniGraph

本项目不能在 Isaac Python 里使用 Jazzy `rclpy`，所以采用：

```text
Isaac Python
  -> 写 OmniGraph 输入
官方 isaacsim.ros2.bridge C++ 节点
  -> 序列化 ROS 消息
  -> DDS
```

命令方向反过来：

```text
DDS
  -> ROS2SubscribeJointState C++ 节点
  -> OmniGraph 数据端口
  -> IsaacArticulationController
  -> PhysX articulation
```

### 6.2 `omni.graph.core`

项目导入：

```python
import omni.graph.core as og
```

常用 API：

| API | 用途 |
| --- | --- |
| `og.Controller(...)` | 创建控制器对象 |
| `Controller.Keys` | `CREATE_NODES`、`SET_VALUES`、`CONNECT` 键 |
| `controller.edit(...)` | 批量创建和连接图 |
| `Controller.node(path)` | 获取图节点 |
| `Controller.attribute(name, node)` | 获取节点属性 |
| `og.DataView.get()` | 读取属性值 |
| `og.DataView.set()` | 高性能写属性值 |
| `og.get_graph_by_path()` | 检查图是否存在 |

### 6.3 图的三部分

创建节点：

```python
keys.CREATE_NODES: [
    ("OnPlaybackTick", "omni.graph.action.OnPlaybackTick"),
    ("PublishClock", "isaacsim.ros2.bridge.ROS2PublishClock"),
]
```

设置常量：

```python
keys.SET_VALUES: [
    ("PublishClock.inputs:topicName", "/clock"),
]
```

连接端口：

```python
keys.CONNECT: [
    ("OnPlaybackTick.outputs:tick", "PublishClock.inputs:execIn"),
]
```

可以把它理解成搭积木：节点是积木，属性是旋钮，连接是线。

### 6.4 `update_usd=False`

状态图使用：

```python
controller = og.Controller(
    graph_id={"graph_path": "/R1ProRos2Graph", "evaluator_name": "execution"},
    update_usd=False,
)
```

含义：图运行数据放在 Fabric/运行时，不把每帧状态持续写回 USD 文件。优点是减少 Stage 写入和文件污染，也避免把动态状态保存到场景资产。

### 6.5 状态图节点说明

| 节点类型 | 本项目用途 |
| --- | --- |
| `OnPlaybackTick` | 每个播放 tick 触发图 |
| `IsaacReadSimulationTime` | 读取仿真时间 |
| `ROS2PublishClock` | 发布 `/clock` |
| `ROS2SubscribeJointState` | 接收 JointState 命令 |
| `IsaacArticulationController` | 将位置/速度/力矩命令写到机器人 |
| `ROS2Publisher` | 通用发布 `sensor_msgs/JointState` |
| `ROS2PublishOdometry` | 发布 `/odom` |

项目把 steering 和 wheel 拆成两个订阅器和两个 controller：

```text
steering JointState.position -> SteeringController
wheel JointState.velocity    -> WheelController
```

这样不会因为同一条 JointState 中的空值或零速度覆盖另一种控制目标。

### 6.6 通用 `ROS2Publisher`

项目使用 generic publisher 发布 JointState：

```python
og.Controller.attribute("inputs:messagePackage", publisher).set("sensor_msgs")
og.Controller.attribute("inputs:messageSubfolder", publisher).set("msg")
og.Controller.attribute("inputs:messageName", publisher).set("JointState")
```

设置消息类型后，节点动态产生字段：

```text
inputs:header:stamp:sec
inputs:header:stamp:nanosec
inputs:header:frame_id
inputs:name
inputs:position
inputs:velocity
inputs:effort
```

代码会检查这些字段是否有效，若消息定义未正确加载就立即报错。

为什么不用专用 JointState helper：当前 Isaac Sim 5.1 的动态 Fabric 图对某些 USD relationship（例如 `targetPrim`）设置有限制。generic publisher 让 Python 显式写消息字段，但最终 ROS 序列化仍由官方 C++ Bridge 完成。

### 6.7 `write_r1_pro_state()`

JointState 数据来自：

```python
robot.joint_names
robot.data.joint_pos
robot.data.joint_vel
robot.data.applied_torque
```

时间戳来自 `IsaacReadSimulationTime`：

```python
simulation_time = float(...)
stamp_sec = int(simulation_time)
stamp_nanosec = int((simulation_time - stamp_sec) * 1_000_000_000)
```

Odometry 数据来自：

```python
robot.data.root_pos_w
robot.data.root_quat_w
robot.data.root_lin_vel_w
robot.data.root_ang_vel_w
```

四元数必须转换：

```python
w, x, y, z = orientation_wxyz
orientation_xyzw = (x, y, z, w)
```

这是接口约定转换，不是数学上的旋转变换。

### 6.8 传感器图节点

| 节点 | 用途 |
| --- | --- |
| `ROS2Context` | 提供 ROS Bridge context |
| `ROS2CameraInfoHelper` | 从 render product 发布 CameraInfo |
| `ROS2CameraHelper` | 发布 RGB Image |
| `ROS2RtxLidarHelper` | 发布 LaserScan |

Camera helper 设置：

```python
("PublishRgbImage.inputs:type", "rgb")
("PublishRgbImage.inputs:frameId", "zed2_left_camera_optical_frame")
("PublishRgbImage.inputs:nodeNamespace", "/r1_pro/camera")
("PublishRgbImage.inputs:topicName", "color/image_raw")
```

最终 topic 是 namespace 和 topicName 组合：

```text
/r1_pro/camera/color/image_raw
```

LiDAR helper 使用仿真时间：

```python
("PublishLaserScan.inputs:useSystemTime", False)
```

### 6.9 ROS Bridge 节点不是普通 Python 对象

`isaacsim.ros2.bridge.ROS2PublishClock` 这样的字符串是 OmniGraph 节点类型名，不是：

```python
publisher = ROS2PublishClock()
```

它们由扩展注册，必须通过 OmniGraph 创建、设置端口和连接执行流。

## 7. 当前 ROS 2 接口所有权表

### 7.1 Isaac 到 ROS

| Topic | 类型 | 发布者 | 主要订阅者 | 用途 |
| --- | --- | --- | --- | --- |
| `/clock` | `rosgraph_msgs/msg/Clock` | Isaac Bridge | 全部 `use_sim_time` 节点 | 仿真时间 |
| `/joint_states` | `sensor_msgs/msg/JointState` | Isaac Bridge | control、robot_state_publisher、监控 | 关节反馈 |
| `/odom` | `nav_msgs/msg/Odometry` | Isaac Bridge | TF broadcaster、Nav2、监控 | 根位姿和速度 |
| `/r1_pro/camera/color/image_raw` | `sensor_msgs/msg/Image` | Isaac Bridge | RViz/感知 | RGB 图像 |
| `/r1_pro/camera/camera_info` | `sensor_msgs/msg/CameraInfo` | Isaac Bridge | 感知 | 相机内参 |
| `/scan_raw` | `sensor_msgs/msg/LaserScan` | Isaac Bridge | scan_sanitizer | 原始 RTX LiDAR |

### 7.2 ROS 内部和 ROS 到 Isaac

| Topic | 类型 | 发布者 | 订阅者 | 用途 |
| --- | --- | --- | --- | --- |
| `/scan` | `sensor_msgs/msg/LaserScan` | scan_sanitizer | Nav2、SLAM、health | 清洗后激光 |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | collision_monitor/测试工具 | r1_pro_control | 底盘目标速度 |
| `/r1_pro/control/steering_joint_command` | `sensor_msgs/msg/JointState` | r1_pro_control | bridge adapter | 舵向位置命令 |
| `/r1_pro/control/wheel_joint_command` | `sensor_msgs/msg/JointState` | r1_pro_control | bridge adapter | 轮子速度命令 |
| `/r1_pro/steering_joint_command` | `sensor_msgs/msg/JointState` | bridge adapter | Isaac Bridge | 最终舵向命令 |
| `/r1_pro/wheel_joint_command` | `sensor_msgs/msg/JointState` | bridge adapter | Isaac Bridge | 最终轮速命令 |
| `/r1_pro/control/joint_command` | `sensor_msgs/msg/JointState` | control | bridge adapter | 通用关节命令 |
| `/r1_pro/joint_command` | `sensor_msgs/msg/JointState` | bridge adapter | Isaac Bridge | 最终通用关节命令 |
| `/r1_pro/control/status` | `std_msgs/msg/String` | control | UI/监控 | 模式和状态 |
| `/r1_pro/bridge/health` | `std_msgs/msg/String` | bridge adapter | UI/监控 | clock/odom/scan 健康 |

Bridge adapter 还有一条 Twist 转发接口：

```text
/r1_pro/control/cmd_vel -> /r1_pro/sim/cmd_vel
```

当前主要底盘闭环不依赖它，因为实际执行路径已经把 `/cmd_vel` 转成 steering/wheel JointState；Isaac 图也没有把 `/r1_pro/sim/cmd_vel` 直接接到 articulation。新代码不要误把这条辅助转发当作当前底盘驱动入口。

### 7.3 Action 接口

| Action | 类型 | Server | 下游 |
| --- | --- | --- | --- |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` | Nav2 | 底盘控制链 |
| `/r1/navigation/navigate_to_named_place` | `r1_interfaces/action/NavigateToNamedPlace` | named_place_server | `/navigate_to_pose` |
| `/r1/perception/detect_objects` | `r1_interfaces/action/DetectObjects` | detection_server | 检测缓存 |
| `/r1/manipulation/pick` | `r1_interfaces/action/Pick` | manipulation_server | manipulation backend |
| `/r1/manipulation/place` | `r1_interfaces/action/Place` | manipulation_server | manipulation backend |
| `/r1/task/execute` | `r1_interfaces/action/ExecuteTask` | task_server | 上述四类 skill |

## 8. ROS 2 库字典

### 8.1 `rclcpp`

ROS 2 C++ 客户端库，项目用于底盘控制和 Bridge adapter。

提供：

- `rclcpp::Node`；
- publisher/subscription；
- timer；
- parameter；
- logging；
- QoS；
- executor/spin；
- ROS 时间。

最小节点：

```cpp
#include "rclcpp/rclcpp.hpp"

class MyNode : public rclcpp::Node
{
public:
  MyNode() : Node("my_node") {}
};

int main(int argc, char ** argv)
{
  rclcpp::init(argc, argv);
  rclcpp::spin(std::make_shared<MyNode>());
  rclcpp::shutdown();
  return 0;
}
```

### 8.2 `rclpy`

ROS 2 Python 客户端库，项目用于导航网关、检测、抓取、任务和数据转换节点。

最小节点：

```python
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__("my_node")

def main():
    rclpy.init()
    node = MyNode()
    try:
        rclpy.spin(node)
    finally:
        node.destroy_node()
        rclpy.shutdown()
```

这段代码只能在 ROS Jazzy 进程运行，不放进 IsaacLab Python 3.11。

### 8.3 消息包

| 包 | 常用类型 | 用途 |
| --- | --- | --- |
| `std_msgs` | `String`, `Header` | 基础数据和消息头 |
| `geometry_msgs` | `Twist`, `Pose`, `PoseStamped`, `TransformStamped` | 速度、位姿、变换 |
| `sensor_msgs` | `JointState`, `Image`, `CameraInfo`, `LaserScan` | 机器人和传感器状态 |
| `nav_msgs` | `Odometry` | 里程计 |
| `rosgraph_msgs` | `Clock` | 仿真时钟 |
| `trajectory_msgs` | `JointTrajectory` | 关节轨迹 |
| `action_msgs` | `GoalStatus` | action 状态码 |
| `nav2_msgs` | `NavigateToPose` | Nav2 action |

`Header` 里的两个关键字段：

```text
stamp      数据对应的时间
frame_id   数据在哪个坐标系表达
```

数据数值正确但 `frame_id` 错误，同样无法用于导航或抓取。

### 8.4 `tf2_ros`

用途：发布、查询坐标变换。

项目使用 `TransformBroadcaster`：

```python
self._broadcaster = TransformBroadcaster(self)
self._broadcaster.sendTransform(transform)
```

`odom_tf_broadcaster.py` 将 `/odom.pose.pose` 复制到 `odom -> base_link` TF。它先检查 `child_frame_id`，防止误把其他 frame 的 odometry 当作 base_link。

识别和抓取后续还需要 `tf2_ros.Buffer` 与 `TransformListener` 查询 camera 到 base/map 的变换。

### 8.5 `robot_state_publisher`

它不是 Python 库，而是标准 ROS 节点。输入：

- `robot_description` URDF；
- `/joint_states`。

输出：

- `/tf`：运动关节变换；
- `/tf_static`：固定关节变换。

它不会发布 `odom -> base_link`，因为 URDF 描述的是机器人内部结构，不描述机器人在世界中的移动。

### 8.6 `launch` 和 `launch_ros`

用途：同时启动多个节点并传参数、remap 和条件。

常用类：

| API | 用途 |
| --- | --- |
| `LaunchDescription` | 整个启动描述 |
| `Node` | 启动 ROS 节点 |
| `DeclareLaunchArgument` | 声明命令行参数 |
| `LaunchConfiguration` | 读取 launch 参数 |
| `IncludeLaunchDescription` | 包含其他 launch 文件 |
| `PythonLaunchDescriptionSource` | Python launch 来源 |
| `IfCondition` | 条件启动 |
| `TimerAction` | 延迟启动 |
| `PathJoinSubstitution` | 运行时拼路径 |

### 8.7 `ament_index_python`

安装后，源码路径不一定是运行时路径。使用：

```python
share = get_package_share_directory("r1_bringup")
```

可以找到 `install/r1_bringup/share/r1_bringup`，再读取配置、URDF 和 RViz 文件。

### 8.8 Nav2 和 SLAM

| 组件 | 用途 |
| --- | --- |
| `slam_toolbox` | `/scan` + TF -> 地图和 `map -> odom` |
| `planner_server` | 全局路径规划 |
| `controller_server` | 局部轨迹跟踪 |
| `bt_navigator` | 行为树导航流程 |
| `velocity_smoother` | 平滑速度 |
| `collision_monitor` | 发送到机器人前做碰撞安全限制 |
| local/global costmap | 障碍物和代价地图 |

项目当前全局规划器是 NavFn，局部控制器是 DWB，激光输入是 `/scan`。

## 9. 怎样写 `rclcpp` 底盘控制节点

### 9.1 类和生命周期

```cpp
class R1ProControlNode final : public rclcpp::Node
{
public:
  R1ProControlNode() : Node("r1_pro_control")
  {
    // 声明参数
    // 创建 publisher/subscription
    // 创建 timer
  }
};
```

构造函数只负责建接口和初始状态；周期控制放在 timer 回调中。

### 9.2 参数声明和校验

```cpp
wheel_radius_ = declare_parameter<double>("wheel_radius", 0.07);
command_timeout_ = declare_parameter<double>("command_timeout", 0.5);

if (wheel_radius_ <= 0.0 || command_timeout_ <= 0.0) {
  throw std::invalid_argument("limits must be positive");
}
```

不要假设 YAML 永远正确。负轮半径或零超时应当启动时失败，而不是产生 NaN 或不可预测控制。

### 9.3 创建 publisher

```cpp
steering_joint_pub_ =
  create_publisher<sensor_msgs::msg::JointState>(
    "/r1_pro/control/steering_joint_command", 10);
```

模板参数是消息类型，第一个参数是 topic，第二个是 QoS depth 的简写。

### 9.4 创建 subscription

```cpp
navigation_cmd_sub_ = create_subscription<geometry_msgs::msg::Twist>(
  "/r1_pro/navigation/cmd_vel",
  10,
  std::bind(
    &R1ProControlNode::on_navigation_command,
    this,
    std::placeholders::_1));
```

`system.launch.py` remap：

```python
remappings=[("/r1_pro/navigation/cmd_vel", "/cmd_vel")]
```

因此代码内部保持模块化名称，系统集成时接到公共 `/cmd_vel`。

### 9.5 反馈订阅使用 SensorDataQoS

```cpp
joint_state_sub_ = create_subscription<sensor_msgs::msg::JointState>(
  "/joint_states",
  rclcpp::SensorDataQoS(),
  ...);
```

控制器建立 `joint name -> position` 映射，不能假设数组固定顺序。ROS `JointState` 的语义是 name、position、velocity、effort 同索引对应。

### 9.6 timer 与控制频率

```cpp
control_timer_ = create_wall_timer(
  20ms,
  std::bind(&R1ProControlNode::control_step, this));
```

20 ms 对应 50 Hz。这里使用 wall timer 保持控制循环稳定，而超时判断使用 ROS 时间。代码计算真实 steady-clock `dt`，并限制在 `0.001..0.1`，避免调度暂停后一步加速度跳太大。

### 9.7 输入限幅

```cpp
const double speed = std::hypot(vx, vy);
if (speed > max_linear_speed_) {
  const double scale = max_linear_speed_ / speed;
  vx *= scale;
  vy *= scale;
}
wz = std::clamp(wz, -max_angular_speed_, max_angular_speed_);
```

对 `(vx, vy)` 作为二维向量整体缩放，能保留方向。分别 clamp x 和 y 会使对角方向速度超过总限速。

### 9.8 加速度限制

控制器不直接从当前命令跳到目标命令，而是每周期靠近：

```text
maximum_delta = acceleration_limit * dt
```

这减少轮子冲击、打滑和 PhysX 不稳定。

### 9.9 舵轮运动学分离

纯数学放在 `swerve_kinematics.hpp`：

```cpp
auto commands = compute_modules(vx, vy, wz, current_angles, wheel_radius);
```

ROS 通信、timer 和状态机放节点中。这样数学函数可以用 GTest 独立测试，不需要启动 ROS 或 Isaac。

### 9.10 舵向闭锁

```cpp
const bool module_aligned = feedback_ready &&
  std::abs(error) <= steering_tolerance_;
wheel_velocity = module_aligned ?
  target * std::max(0.0, std::cos(error)) : 0.0;
```

先把舵轮转到正确方向，再驱动轮子。否则横移命令刚到时，轮子朝前却立即旋转，会把机器人推向错误方向。

### 9.11 命令超时

```cpp
if ((now() - last_command_time_).seconds() > command_timeout_) {
  requested_x_ = requested_y_ = requested_yaw_ = 0.0;
}
```

所有实际机器人或高保真仿真控制都应有超时停车。发布节点崩溃时，最后一条非零命令不能永久保留。

### 9.12 为什么位置和速度分两个 JointState

舵向命令只填 `position`：

```cpp
steering_command.name = {"servo_joint1", ...};
steering_command.position = {...};
```

轮子命令只填 `velocity`：

```cpp
wheel_command.name = {"wheel_joint1", ...};
wheel_command.velocity = {...};
```

如果混在一条消息里，不相关字段中的默认零可能被 controller 解释成真实目标，导致舵向位置和轮子速度互相覆盖。

## 10. C++ ROS 包怎么构建

### 10.1 `package.xml`

声明包依赖：

```xml
<buildtool_depend>ament_cmake</buildtool_depend>
<depend>rclcpp</depend>
<depend>geometry_msgs</depend>
<depend>sensor_msgs</depend>
```

### 10.2 `CMakeLists.txt`

```cmake
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(sensor_msgs REQUIRED)

add_executable(r1_pro_control_node src/r1_pro_control_node.cpp)
target_compile_features(r1_pro_control_node PUBLIC cxx_std_17)
ament_target_dependencies(
  r1_pro_control_node
  rclcpp
  geometry_msgs
  sensor_msgs
)

install(TARGETS r1_pro_control_node DESTINATION lib/${PROJECT_NAME})
ament_package()
```

三个层次都要有：源码 include、CMake `find_package/ament_target_dependencies`、`package.xml` 依赖。漏掉一个可能在本机偶然编译成功，但换环境后失败。

### 10.3 测试

项目用 `ament_cmake_gtest` 测试纯运动学：

```cmake
ament_add_gtest(test_swerve_kinematics test/test_swerve_kinematics.cpp)
```

测试包括前进、横移闭锁、余弦补偿、反向等价解、零速度保持舵角和非法参数。

## 11. 怎样写 `rclpy` 数据处理节点

### 11.1 ScanSanitizer 的结构

```python
class ScanSanitizer(Node):
    def __init__(self):
        super().__init__("r1_scan_sanitizer")
        self.declare_parameter("input_topic", "/scan_raw")
        self._publisher = self.create_publisher(LaserScan, "/scan", output_qos)
        self._subscription = self.create_subscription(
            LaserScan, "/scan_raw", self._on_scan, input_qos
        )
```

这是最常见的“订阅 -> 转换 -> 发布”节点。

### 11.2 不要直接修改收到的消息

项目创建新消息：

```python
sanitized = LaserScan()
sanitized.header = message.header
...
sanitized.ranges = [...]
self._publisher.publish(sanitized)
```

原因：输入消息属于订阅回调的数据对象。创建新消息更清晰，也避免后续多个处理器共享时产生意外修改。

### 11.3 数据有效性

```python
valid = (
    math.isfinite(value)
    and message.range_min <= value <= message.range_max
)
```

无效值转换为 `math.inf` 或 `math.nan`。不能只判断 `value < 0`，因为正数也可能超过传感器最大范围。

### 11.4 输入和输出 QoS 可以不同

RTX 原始扫描使用 best effort，输出给 Nav2 的 `/scan` 使用 reliable。这是一个 QoS 适配点。

## 12. 怎样写 TF 节点

项目从 Odometry 构造 TransformStamped：

```python
transform = TransformStamped()
transform.header.stamp = message.header.stamp
transform.header.frame_id = "odom"
transform.child_frame_id = "base_link"
transform.transform.translation.x = message.pose.pose.position.x
transform.transform.rotation = message.pose.pose.orientation
self._broadcaster.sendTransform(transform)
```

关键规则：

1. 使用 odom 消息自己的时间戳，不要在回调中换成另一个 `now()`；
2. parent/child 方向不能反；
3. 同一 TF 只能有一个权威发布者；
4. 四元数必须归一化且顺序正确；
5. sensor frame 的名称要与消息 `frame_id` 和 URDF 一致。

## 13. 怎样写 ROS 2 Action Server

### 13.1 action 文件结构

`DetectObjects.action`：

```text
# Goal
string[] class_ids
float32 minimum_score
float32 timeout
---
# Result
bool success
uint16 error_code
string message
Detection3D[] detections
---
# Feedback
string state
uint32 candidates_seen
```

两行 `---` 将文件分成 goal、result、feedback 三个区域。

### 13.2 创建 server

```python
self._server = ActionServer(
    self,
    DetectObjects,
    "/r1/perception/detect_objects",
    execute_callback=self._execute,
    goal_callback=self._on_goal,
    cancel_callback=lambda _: CancelResponse.ACCEPT,
)
```

### 13.3 Goal 校验

```python
valid = 0.0 <= request.minimum_score <= 1.0 and request.timeout > 0.0
return GoalResponse.ACCEPT if valid else GoalResponse.REJECT
```

无效请求在执行前拒绝，比进入 `_execute()` 后才报错更明确。

### 13.4 异步执行

```python
async def _execute(self, goal_handle):
    while self.get_clock().now() < deadline:
        if goal_handle.is_cancel_requested:
            goal_handle.canceled()
            return result
        ...
        await asyncio.sleep(0.05)
```

`await asyncio.sleep()` 让出执行权。不要在 action callback 里用长时间阻塞 `time.sleep()`，否则同一执行器中的其他回调可能无法处理。

### 13.5 Feedback 和 Result

```python
goal_handle.publish_feedback(feedback)

if success:
    goal_handle.succeed()
else:
    goal_handle.abort()
return result
```

只填 `result.success=True` 不足以设置 action 协议状态，还需要 `succeed()/abort()/canceled()`。

### 13.6 新鲜度

DetectionServer 不只是返回最后一条消息，而是检查接收时间：

```python
age = (now - received_at).nanoseconds / 1.0e9
if age <= maximum_age:
    ...
```

机器人行动依赖当前世界状态，不能拿几秒前的目标位姿去抓取。

## 14. 怎样写 Action Client 和任务编排

TaskServer 为每个 skill 创建一个 client：

```python
self._action_clients = {
    "NavigateTo": ActionClient(...),
    "DetectObjects": ActionClient(...),
    "PickObject": ActionClient(...),
    "PlaceObject": ActionClient(...),
}
```

调用顺序：

```python
if not client.wait_for_server(timeout_sec=timeout):
    # 后端不可用

child_handle = await client.send_goal_async(child_goal)
if not child_handle.accepted:
    # goal 被拒绝

wrapped = await child_handle.get_result_async()
child_result = wrapped.result
```

三类失败必须区分：

1. action server 根本不存在；
2. server 存在但拒绝 goal；
3. goal 接受后执行失败。

TaskServer 使用白名单 skill，拒绝任意低层关节控制 JSON。这能防止规划器绕开控制安全层。

## 15. 自定义 msg/action 怎么生成

### 15.1 文件位置

```text
src/r1_interfaces/msg/*.msg
src/r1_interfaces/action/*.action
```

### 15.2 CMake

```cmake
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Detection3D.msg"
  "action/DetectObjects.action"
  DEPENDENCIES geometry_msgs std_msgs
)

ament_export_dependencies(rosidl_default_runtime)
```

### 15.3 package.xml

```xml
<buildtool_depend>rosidl_default_generators</buildtool_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<depend>geometry_msgs</depend>
<depend>std_msgs</depend>
```

### 15.4 构建和使用

```bash
colcon build --base-paths src --packages-select r1_interfaces
source install/setup.bash
ros2 interface show r1_interfaces/action/DetectObjects
```

修改 `.msg` 或 `.action` 后必须重新构建并重新 source。只重启节点不会生成新 Python/C++ 类型。

## 16. Python ROS 包怎么安装成节点

`setup.py` 中：

```python
entry_points={
    "console_scripts": [
        "detection_server = r1_perception.detection_server:main"
    ]
}
```

等号左边是 ROS 可执行名，右边是 `Python模块:函数`。

构建后：

```bash
ros2 run r1_perception detection_server
```

如果 `ros2 run` 找不到节点，检查：

1. `setup.py` entry point；
2. Python 包中是否有 `__init__.py`；
3. 是否执行 `colcon build --symlink-install`；
4. 当前终端是否重新 `source install/setup.bash`。

## 17. Launch 文件逐段解释

### 17.1 找安装目录

```python
share = Path(get_package_share_directory("r1_bringup"))
```

### 17.2 声明参数

```python
DeclareLaunchArgument(
    "publish_odom_tf",
    default_value="true",
)
publish_odom_tf = LaunchConfiguration("publish_odom_tf")
```

### 17.3 启动节点

```python
Node(
    package="r1_pro_control",
    executable="r1_pro_control_node",
    name="r1_pro_control",
    output="screen",
    parameters=[parameters],
    remappings=[("/r1_pro/navigation/cmd_vel", "/cmd_vel")],
)
```

### 17.4 条件启动

```python
condition=IfCondition(publish_odom_tf)
```

### 17.5 包含另一个 launch

`navigation.launch.py` 包含基础 `system.launch.py` 和 Nav2 bringup，所以不能再手动启动第二套 system。

### 17.6 延迟启动

Nav2 延迟 5 秒启动：

```python
TimerAction(period=5.0, actions=[IncludeLaunchDescription(...)])
```

这给基础 TF、Bridge 和传感器一些初始化时间。延迟不是健康检查；如果 Isaac 没启动，5 秒后 Nav2 仍会因为缺数据报错。

## 18. 如何增加一个新传感器

以深度相机为例，分五层开发。

### 18.1 第 1 层：Isaac 传感器输出

在 `CameraCfg` 中增加需要的数据类型。具体字符串必须以 Isaac Sim 5.1 Camera 支持列表为准，例如距离到图像平面或深度 annotator。

先在 Isaac Python 中确认该数据存在、尺寸正确、单位明确，再做 ROS 发布。

### 18.2 第 2 层：render product 和 Bridge helper

在 sensor graph 增加另一个 `ROS2CameraHelper`，设置：

```text
renderProductPath
topicName
type
frameId
nodeNamespace
```

不要复用 RGB 节点然后每帧修改 `type`；每种稳定输出建立独立 helper 更清晰。

### 18.3 第 3 层：ROS 消息契约

确定：

- topic，例如 `/r1_pro/camera/depth/image_raw`；
- 类型，通常 `sensor_msgs/msg/Image`；
- encoding；
- 深度单位；
- frame_id；
- 时间戳是否与 RGB/CameraInfo 同源；
- QoS。

### 18.4 第 4 层：ROS 消费节点

感知节点订阅 RGB、Depth、CameraInfo。需要同步时使用 `message_filters` 的 exact 或 approximate time 策略，不能随意取“当前最新三条”后假设同一帧。

### 18.5 第 5 层：验证

```bash
ros2 topic info -v /r1_pro/camera/depth/image_raw
ros2 topic hz /r1_pro/camera/depth/image_raw
ros2 topic echo --once /r1_pro/camera/depth/image_raw --field encoding
```

然后检查：

- 图像不是全零或全 NaN；
- 时间戳随 `/clock`；
- frame_id 存在于 TF；
- RGB/Depth 分辨率和相机内参一致或已做配准。

## 19. 如何增加一条新控制接口

假设增加夹爪位置命令：

### 19.1 定义契约

优先复用 `sensor_msgs/msg/JointState`：

```text
topic: /r1_pro/control/gripper_joint_command
name: [left_gripper_axis1, left_gripper_axis2]
position: [0.02, 0.02]
```

### 19.2 ROS 控制层发布

由 manipulation backend 发布内部 control topic，不直接越过 adapter 发布 Isaac topic。

### 19.3 Bridge adapter 转发

增加 subscription 和 publisher，把：

```text
/r1_pro/control/gripper_joint_command
-> /r1_pro/gripper_joint_command
```

### 19.4 Isaac graph 订阅

创建：

```text
ROS2SubscribeJointState
-> IsaacArticulationController.positionCommand
```

controller `robotPath` 指向 `/R1_Pro/base_link`。

### 19.5 安全检查

- 只允许夹爪关节名；
- 检查 position 数组长度；
- 夹紧位置限幅；
- 命令超时或任务取消时进入安全状态；
- 不能让未知 joint name 进入底层。

### 19.6 分层验证

1. `ros2 topic echo` 看内部命令；
2. 看 adapter 输出；
3. 看 Isaac graph 是否订阅；
4. 看 `/joint_states` 对应关节反馈；
5. 最后测试接触物体。

## 20. 如何增加一个新的 ROS 功能包

### 20.1 Python 包

```bash
cd /home/robot/LLM-as-BT-Planner/src
ros2 pkg create --build-type ament_python my_package \
  --dependencies rclpy sensor_msgs
```

然后实现：

- `my_package/my_node.py`；
- `setup.py` entry point；
- `package.xml` 依赖；
- 测试。

### 20.2 C++ 包

```bash
cd /home/robot/LLM-as-BT-Planner/src
ros2 pkg create --build-type ament_cmake my_cpp_package \
  --dependencies rclcpp geometry_msgs
```

然后补：

- `src/my_node.cpp`；
- `add_executable()`；
- `ament_target_dependencies()`；
- `install(TARGETS ...)`；
- 测试。

### 20.3 选择 Python 还是 C++

| 场景 | 建议 |
| --- | --- |
| 高频、确定性控制 | C++ `rclcpp` |
| 状态机、action 编排 | Python `rclpy` |
| 快速数据转换 | Python，性能不足再迁移 |
| 深度学习推理 | 取决于框架，常用 Python |
| Isaac 内部物理对象控制 | IsaacLab Python，但不导入 Jazzy rclpy |

## 21. 调试接口的常用命令

### 21.1 查看图结构

```bash
ros2 node list
ros2 topic list -t
ros2 action list -t
```

### 21.2 查看谁发布和订阅

```bash
ros2 topic info -v /odom
ros2 topic info -v /cmd_vel
```

`Publisher count` 大于预期时先排查重复进程。

### 21.3 查看频率和带宽

```bash
ros2 topic hz /scan
ros2 topic hz /r1_pro/camera/color/image_raw
ros2 topic bw /r1_pro/camera/color/image_raw
```

### 21.4 查看字段

```bash
ros2 interface show sensor_msgs/msg/JointState
ros2 topic echo --once /joint_states
ros2 topic echo --once /odom --field pose.pose
```

### 21.5 TF

```bash
ros2 run tf2_ros tf2_echo odom base_link
ros2 run tf2_ros tf2_echo base_link zed2_left_camera_optical_frame
```

### 21.6 Action

```bash
ros2 action info /navigate_to_pose
ros2 action info /r1/perception/detect_objects
```

### 21.7 参数

```bash
ros2 param list /r1_pro_control
ros2 param get /r1_pro_control wheel_radius
```

## 22. 编写代码时的检查清单

### Isaac 代码

- `AppLauncher` 是否最先初始化；
- 路径是磁盘路径还是 Prim 路径；
- Prim 是否存在并 `IsValid()`；
- robot spawn 是否早于按路径修改物理属性；
- `sim.reset()` 是否早于读取运行时 tensor；
- 主循环是否调用 `sim.step()` 和 `robot.update(dt)`；
- 退出时是否 `simulation_app.close()`；
- 四元数顺序和 frame 是否明确；
- 传感器是否有 render product；
- Bridge 是否使用仿真时间。

### ROS 代码

- 消息类型和 topic 是否双方一致；
- publisher/subscriber QoS 是否兼容；
- `Header.stamp` 和 `frame_id` 是否正确；
- 参数是否声明并校验；
- 控制是否有超时停车；
- action 是否支持拒绝、反馈、取消、超时和明确失败码；
- TF 是否只有一个发布者；
- 所有仿真节点是否 `use_sim_time=true`；
- launch 是否重复包含基础系统；
- `.msg/.action` 修改后是否重新构建和 source。

### 测试

- 数学算法是否能脱离 ROS 单元测试；
- 数据过滤是否覆盖边界值；
- action 是否测试无后端、拒绝、取消和超时；
- 集成测试是否先检查 `/clock`；
- 发布运动命令是否使用 `timeout` 限制持续时间。

## 23. 推荐的代码阅读顺序

不要从 300 行控制节点中间开始看。按数据流阅读：

1. `run_official_bridge.sh`：理解进程环境。
2. `isaac_sim_core.py` 的 `main()`：理解生命周期。
3. `create_robot()`：理解 USD 和 articulation。
4. `create_camera()/create_lidar()`：理解传感器。
5. `isaac_graph.py`：理解 ROS Bridge。
6. `system.launch.py`：理解 ROS 节点组合。
7. `r1_pro_control_node.cpp`：理解命令到关节。
8. `scan_sanitizer.py` 和 `odom_tf_broadcaster.py`：理解数据适配。
9. `navigation.launch.py` 和 `nav2_params.yaml`：理解导航链路。
10. detection、manipulation、task server：理解 action 组合。

每读一个节点都写下四件事：输入、输出、状态、失败方式。能够回答这四项，才算真正读懂。

## 24. 最后的整体数据流

```text
                          Isaac Sim 5.1

warehouse.usda -> USD Stage
r1_pro.usd     -> Articulation -> PhysX
Camera/LiDAR   -> render product
                         │
                         v
              official ROS2 Bridge graph
       /clock /joint_states /odom /image /scan_raw
                         │ DDS
                         v
                         ROS 2 Jazzy

/scan_raw -> sanitizer -> /scan -> SLAM/Nav2
/odom -> odom_tf_broadcaster -> odom -> base_link TF
/joint_states -> robot_state_publisher -> robot TF

Nav2 -> /cmd_vel -> r1_pro_control
     -> steering/wheel JointState
     -> isaac_bridge_adapter
     -> Isaac ROS2SubscribeJointState
     -> IsaacArticulationController
     -> PhysX

RGB/Depth/CameraInfo -> detection model -> Detection3DArray
     -> DetectObjects action
     -> Pick/Place action
     -> MoveIt/IK backend（待实现）

ExecuteTask action
     -> NavigateTo -> DetectObjects -> PickObject -> PlaceObject
```

当系统出问题时，沿这张图逐条检查，不要同时修改场景、Bridge、控制器和 Nav2 参数。先找到数据在哪一个箭头中断，再修改拥有该接口的模块。
