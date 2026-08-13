---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/AfQXdkZccoKXNLxAdtWcpCsln1d
---
# R1 Pro 项目新手完整开发教程

> 本教程面向编程基础一般、第一次接触 Isaac Sim、ROS 2 和机器人仿真的同学。
> 它不是一份脱离项目的概念介绍，而是按照本仓库当前已经实现的代码，带你从“模型文件”一路走到“仿真、通信、控制、导航、识别、抓取和任务编排”。
>
> 项目版本：Isaac Sim 5.1、IsaacLab、ROS 2 Jazzy。默认 DDS 域为 `ROS_DOMAIN_ID=6`。

## 0. 先知道最终要做什么

这个项目把一个机器人系统拆成两部分：

```text
Isaac Sim / IsaacLab（Python 3.11）
  场景、机器人 USD、PhysX、关节驱动、相机、RTX LiDAR、官方 ROS Bridge
                         │ DDS，ROS_DOMAIN_ID=6
ROS 2 Jazzy（系统 Python 3.12 / C++）
  底盘控制、TF、Nav2、SLAM、检测 action、抓取 action、任务编排
```

最重要的边界是：Isaac Sim 进程不导入系统 ROS 2 的 `rclpy`。Isaac Sim 使用 NVIDIA 官方 `isaacsim.ros2.bridge` 扩展完成 DDS 发布和订阅；ROS 2 Jazzy 侧使用普通的 C++/Python 节点。

原因是 IsaacLab 环境通常是 Python 3.11，而 ROS 2 Jazzy 的 `rclpy` 通常绑定系统 Python 3.12。把两者混在一个 Python 进程里，容易出现导入错误、动态库 ABI 不兼容或启动后崩溃。

本项目当前的完成状态如下：

| 功能                              | 当前状态   | 主要代码                                         |
| ------------------------------- | ------ | -------------------------------------------- |
| 纯环境 USD 加载                      | 已完成    | `simulated_world/isaac_sim_core.py`          |
| 独立机器人 USD 导入                    | 已完成    | `simulated_world/isaac_sim_core.py`          |
| 官方 ROS Bridge 状态闭环              | 已验收    | `src/ros2_bridge/isaac_graph.py`             |
| 三舵轮底盘控制                         | 已验收    | `src/r1_pro_control/`                        |
| RGB 图像、CameraInfo               | 已接入    | `isaac_graph.py`                             |
| RTX LiDAR、`/scan` 清洗            | 已接入    | `isaac_graph.py`、`scan_sanitizer.py`         |
| Nav2 和 SLAM 基础启动                | 已接入    | `src/r1_bringup/launch/navigation.launch.py` |
| 识别 action 接口                    | 已完成接口层 | `src/r1_perception/`                         |
| 真实目标检测模型                        | 待完善    | 需要发布 `Detection3DArray`                      |
| 抓取/放置 action 接口                 | 已完成适配层 | `src/r1_manipulation/`                       |
| MoveIt 2、IK 和真实执行后端             | 待完善    | 需要实现 backend                                 |
| Navigate-Detect-Pick-Place 任务编排 | 已完成框架  | `src/r1_task_manager/`                       |

不要一开始就同时调试所有模块。正确的学习顺序是：

```text
能打开场景
  -> 机器人能落地且不乱飞
  -> /clock、/joint_states、/odom 能收到
  -> /cmd_vel 能控制底盘
  -> 相机和 LiDAR 能收到
  -> TF、SLAM、Nav2 能工作
  -> 发布检测结果
  -> 接入 IK/MoveIt 执行抓取
  -> 用 task action 串起完整任务
```

## 1. 环境与终端规则

### 1.1 版本和目录

项目根目录假定为：

```text
/home/robot/LLM-as-BT-Planner
```

核心版本关系：

| 组件 | 版本或环境 |
| --- | --- |
| Isaac Sim | 5.1 |
| IsaacLab | 与 Isaac Sim 5.1 配套 |
| Isaac 侧 Python | 3.11，conda 环境 `env_isaaclab` |
| ROS 2 | Jazzy |
| ROS 侧 Python | 系统 Python 3.12 |
| DDS RMW | `rmw_fastrtps_cpp` |
| 默认 DDS 域 | `6` |

### 1.2 两个终端必须分工

终端 A 运行 Isaac Sim：

```bash
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh --headless --disable-rgbd --disable-lidar
```

终端 B 运行 ROS 2：

```bash
source /opt/ros/jazzy/setup.bash
source /home/robot/LLM-as-BT-Planner/install/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

不要在终端 A 执行：

```bash
source /opt/ros/jazzy/setup.bash
```

这会把 ROS 的 Python 路径和库路径带进 IsaacLab Python 3.11 环境。项目启动脚本会自动设置：

```text
ROS_DISTRO=jazzy
ROS_DOMAIN_ID=6
RMW_IMPLEMENTATION=rmw_fastrtps_cpp
LD_LIBRARY_PATH=<Isaac bridge>/jazzy/lib
PYTHONPATH 未设置
```

### 1.3 编译 ROS 2 工作区

第一次使用项目，先在 ROS 终端执行：

```bash
cd /home/robot/LLM-as-BT-Planner
source /opt/ros/jazzy/setup.bash
colcon build --base-paths src --symlink-install --packages-select \
  r1_interfaces ros2_bridge r1_pro_control r1_navigation \
  r1_perception r1_manipulation r1_task_manager r1_bringup
source install/setup.bash
```

为什么要先构建 `r1_interfaces`：它提供识别、抓取、放置和任务 action/message。其他 Python/C++ 包都会依赖它生成的接口。

修改 ROS 代码后通常只需要重新执行：

```bash
colcon build --base-paths src --symlink-install --packages-select <被修改的包>
source install/setup.bash
```

### 1.4 先做最小 smoke test

不加传感器，先确认 Isaac 进程可以启动：

```bash
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh \
  --headless \
  --disable-rgbd \
  --disable-lidar \
  --exit-after-steps 300
```

看到类似 `Completed 300 requested smoke-test steps`，说明脚本、场景 USD、机器人 USD 和 IsaacLab 基本初始化成功。

## 2. 项目目录怎么读

只记住下面这些目录就足够开始开发：

```text
simulated_world/
  isaac_sim_core.py             Isaac 主程序
  run_official_bridge.sh        Isaac 启动脚本
  r1_pro_bridge_config.py       机器人 Prim、关节名、物理常量
  usd/warehouse.usda            纯环境场景
  robot/r1_pro/r1_pro.urdf      URDF 源文件
  robot/r1_pro/r1_pro.usd       Isaac 使用的机器人 USD
  robot/r1_pro/config.yaml      URDF -> USD 转换参数

src/
  ros2_bridge/                  官方 Bridge 的 ROS 侧适配和 Isaac 图
  r1_pro_control/               三舵轮底盘控制
  r1_bringup/                   TF、LiDAR 清洗、统一启动
  r1_navigation/                语义地点 action
  r1_perception/                检测 action 和过滤逻辑
  r1_manipulation/              抓取/放置 action 和后端适配
  r1_task_manager/              多步骤任务 action
  r1_interfaces/                自定义 msg/action 定义
```

阅读代码时，建议按这个顺序：

1. 先看 `simulated_world/isaac_sim_core.py`，理解“场景、机器人、传感器、主循环”。
2. 再看 `src/ros2_bridge/isaac_graph.py`，理解 topic 在 Isaac 侧怎么产生。
3. 再看 `src/r1_bringup/launch/system.launch.py`，理解 ROS 侧怎么把节点串起来。
4. 最后看控制、导航、识别、抓取和任务包。

## 3. 三维模型如何变成可仿真的 URDF

### 3.1 先理解 URDF 的五个词

URDF 不是一个普通的“模型文件”，它同时描述机器人结构和物理属性：

| 名称 | 含义 | 初学者理解 |
| --- | --- | --- |
| `link` | 刚体连杆 | 一块不会自身变形的实体 |
| `joint` | 两个 link 的连接关系 | 铰链、旋转轴或滑轨 |
| `visual` | 只用于显示的网格 | 看起来像什么 |
| `collision` | 用于碰撞检测的几何体 | 物理上撞到什么 |
| `inertial` | 质量、质心和惯量 | 运动起来有多难 |

典型结构是：

```text
base_link
  ├── servo_joint1 -> servo_link1
  │                    └── wheel_joint1 -> wheel_link1
  ├── servo_joint2 -> servo_link2
  │                    └── wheel_joint2 -> wheel_link2
  ├── servo_joint3 -> servo_link3
  │                    └── wheel_joint3 -> wheel_link3
  └── torso_joint1 -> torso_link1 -> ... -> arms / grippers / cameras
```

一个 link 只描述一个刚体。两个 link 之间必须通过 joint 连接，不能把所有 STL 直接堆在一起就期待仿真器自动知道它们怎样运动。

### 3.2 CAD 导出前先整理模型

无论使用 SolidWorks、Fusion 360、Blender 还是其他 CAD 软件，先做这些准备：

1. 以米为单位确认尺寸。很多 CAD 软件默认是毫米，导出后会造成机器人放大 1000 倍或缩小 1000 倍。
2. 确认每个可运动部件对应一个 link。
3. 给每个旋转轴定义明确的轴线和正方向。
4. 清理重复面、极小螺钉和不影响任务的装饰结构。
5. 为每个 link 准备简化碰撞体。视觉网格可以精细，碰撞网格应尽量简单。
6. 为每个 link 提供质量、质心和惯量。没有惯量或惯量不合理，仿真中常见的结果是抖动、飞出、倒下或关节异常加速。

建议的文件布局：

```text
robot/my_robot/
  my_robot.urdf
  meshes/
    base_link.stl
    wheel_link1.stl
  config.yaml
```

URDF 中的 mesh 路径最好使用相对于 URDF 文件的路径，例如 `meshes/base_link.STL`。这样移动整个机器人目录时不需要修改几十个绝对路径。

### 3.3 一个最小 URDF 片段

下面是一个底座和一个轮子的最小示例：

```xml
<robot name="my_robot">
  <link name="base_link">
    <inertial>
      <origin xyz="0 0 0.2" rpy="0 0 0"/>
      <mass value="20.0"/>
      <inertia ixx="1.0" ixy="0" ixz="0"
               iyy="1.0" iyz="0" izz="1.0"/>
    </inertial>
    <visual>
      <geometry>
        <mesh filename="meshes/base_link.stl"/>
      </geometry>
    </visual>
    <collision>
      <geometry>
        <box size="0.6 0.5 0.3"/>
      </geometry>
    </collision>
  </link>

  <link name="wheel_link1">
    <inertial>
      <mass value="1.0"/>
      <inertia ixx="0.01" ixy="0" ixz="0"
               iyy="0.01" iyz="0" izz="0.01"/>
    </inertial>
    <visual>
      <geometry>
        <cylinder radius="0.07" length="0.055"/>
      </geometry>
    </visual>
    <collision>
      <geometry>
        <cylinder radius="0.07" length="0.055"/>
      </geometry>
    </collision>
  </link>

  <joint name="wheel_joint1" type="continuous">
    <parent link="base_link"/>
    <child link="wheel_link1"/>
    <origin xyz="0.2 0.25 0.07" rpy="0 0 0"/>
    <axis xyz="0 1 0"/>
  </joint>
</robot>
```

### 3.4 `visual`、`collision` 和 `inertial` 怎么填

`visual` 只影响渲染，适合使用高精度 STL/DAE/OBJ。`collision` 参与 PhysX 碰撞，建议优先使用：

- box：底盘、机箱、桌面；
- sphere：球形传感器或末端；
- cylinder：轮子、轴、柱状物；
- convex hull：形状较复杂但仍然是单个凸体的部件；
- 多个简单体组合：比一整个三角网格更稳定。

不要直接把超高面数的视觉 STL 同时当作 collision。这样会让碰撞检测变慢，轮子尤其容易因为三角网格近似不稳定而打滑或跳动。

`inertial` 至少需要：

- `mass`：单位 kg；
- `origin`：质心相对 link 坐标系的位置；
- `inertia`：相对质心的惯量矩阵。

惯量必须是物理上可行的正定矩阵。初学阶段不要为了“让它不倒”随便填极大或极小的数字；应先从 CAD 导出，然后在仿真中观察运动是否合理。

### 3.5 joint 的关键字段

对旋转 joint 要确认：

```xml
<joint name="servo_joint1" type="revolute">
  <parent link="base_link"/>
  <child link="servo_link1"/>
  <origin xyz="0.21516 0.28001 0.116" rpy="0 0 0"/>
  <axis xyz="0 0 1"/>
  <limit lower="-1.5708" upper="1.5708"
         effort="44" velocity="3.1416"/>
</joint>
```

- `revolute`：有上下限的旋转关节；
- `continuous`：无限旋转，轮子常用；
- `fixed`：不运动，传感器安装座常用；
- `axis`：在 joint 坐标系中的旋转轴；
- `origin`：子 link 相对父 link 的位置和姿态；
- `limit`：位置、力矩和速度限制，单位分别是 rad、N·m、rad/s。

最容易出错的是 `axis` 和 `origin rpy`。轮子视觉上转轴横向，不代表 URDF 的 `axis` 就一定是 `(1,0,0)`；要结合轮子 link 坐标系和 joint 的旋转一起检查。转换后一定要做单轮低速测试。

### 3.6 项目当前的 R1 Pro URDF

当前源文件是 `simulated_world/robot/r1_pro/r1_pro.urdf`，由 SolidWorks URDF Exporter 生成，里面已经包含：

- `base_link` 和底盘惯性；
- `servo_joint1/2/3` 三个舵向关节；
- `wheel_joint1/2/3` 三个连续旋转关节；
- torso、左右机械臂和夹爪；
- 相机相关固定 link 和 optical frame；
- 每个主要 link 的 visual、collision 和 inertial。

控制代码依赖这些名字，不能随意把 `servo_joint1` 改成 `steering_1`，除非同步修改 `simulated_world/r1_pro_bridge_config.py`、`src/r1_pro_control/src/r1_pro_control_node.cpp`、URDF 和所有相关配置。

## 4. URDF 转 USD

### 4.1 为什么要转 USD

URDF 是 ROS 生态常用的机器人描述文件；Isaac Sim 的场景、材质、PhysX 属性、渲染和 OmniGraph 以 USD 为核心。因此通常是：

```text
URDF + mesh
    -> Isaac Sim UrdfConverter
    -> robot.usd
    -> IsaacLab 通过 UsdFileCfg 导入
```

转换后的 USD 不是单纯的“把 STL 换个后缀”，它还应当包含 link 层级、joint、刚体、碰撞和 articulation 信息。

### 4.2 项目转换配置

项目配置文件是 `simulated_world/robot/r1_pro/config.yaml`：

```yaml
asset_path: /home/robot/LLM-as-BT-Planner/simulated_world/robot/r1_pro/r1_pro.urdf
usd_dir: /home/robot/LLM-as-BT-Planner/simulated_world/robot/r1_pro
usd_file_name: r1_pro.usd
force_usd_conversion: true
make_instanceable: true
fix_base: false
root_link_name: null
link_density: 0.0
merge_fixed_joints: true
convert_mimic_joints_to_normal_joints: false
joint_drive:
  drive_type: force
  target_type: position
  gains:
    stiffness: 100.0
    damping: 1.0
collider_type: convex_hull
self_collision: false
replace_cylinders_with_capsules: false
collision_from_visuals: false
```

对移动机器人最关键的是 `fix_base: false`。如果固定底座，模型在场景里看起来能显示，但底盘不会真正移动。

`merge_fixed_joints: true` 可以减少固定 link 对 articulation 的干扰；如果需要在 ROS TF 或 MoveIt 中保留某些固定 link 的独立语义，要先确认合并后的 USD 和 URDF frame 是否仍满足需求。

### 4.3 使用 Isaac Sim 的 UrdfConverter

在 Isaac Sim Python 环境中运行转换代码。以下代码是最小可复用版本：

```python
from isaacsim.asset.importer.urdf import UrdfConverter
from isaacsim.asset.importer.urdf._urdf import ImportConfig

config = ImportConfig.Create()
config.set_asset_path(
    "/home/robot/LLM-as-BT-Planner/simulated_world/robot/r1_pro/r1_pro.urdf"
)
config.set_usd_dir(
    "/home/robot/LLM-as-BT-Planner/simulated_world/robot/r1_pro"
)
config.set_usd_file_name("r1_pro.usd")
config.set_force_usd_conversion(True)
config.set_make_instanceable(True)
config.set_fix_base(False)
config.set_merge_fixed_joints(True)
config.set_drive_type("force")
config.set_target_type("position")
config.set_stiffness(100.0)
config.set_damping(1.0)
config.set_collider_type("convex_hull")
config.set_self_collision(False)

converter = UrdfConverter(config)
converter.import_asset()
```

不同 Isaac Sim 小版本的 Python API 名称可能略有差异。遇到 `ImportConfig` 方法不存在时，以当前 Isaac Sim 的 URDF Importer 界面或该版本 API 为准，但配置含义不变。

### 4.4 转换后必须检查的 USD 内容

打开 `r1_pro.usd` 后检查：

1. default prim 是否为 `/R1_Pro`。
2. articulation root 是否位于 `/R1_Pro/base_link`。
3. `servo_joint1/2/3` 和 `wheel_joint1/2/3` 是否存在。
4. 机器人是否以米为单位，轮子半径是否约 `0.07 m`。
5. 底座是否没有被固定。
6. visual 和 collision 是否都存在。
7. 关节轴方向和轮子朝向是否正确。
8. USD 中是否存在质量、刚体和关节 drive 属性。

项目采用的不是把机器人提前写进 warehouse USD，而是运行时单独导入机器人 USD。这让场景、机器人和物理调参彼此独立，更适合新手逐层排错。

## 5. 如何构建可以用于仿真的场景

### 5.1 场景必须同时满足视觉和物理要求

一个“看起来像仓库”的模型不一定可以仿真。至少要明确：

| 内容 | 作用 | 是否需要碰撞 |
| --- | --- | --- |
| 地面 | 承载机器人 | 必须 |
| 墙、货架、箱子 | 避障和碰撞 | 需要 |
| 灯光 | 视觉渲染 | 不需要 |
| 装饰物 | 提升真实感 | 可选 |
| 可抓取物 | 感知和抓取 | 需要刚体和碰撞 |

当前场景 `simulated_world/usd/warehouse.usda` 是纯环境 USD，主要环境 Prim 为 `/Environment/warehouse_multiple_shelves`，不包含机器人。`isaac_sim_core.py` 运行时执行：

```text
open_world_stage(warehouse.usda)
  -> 添加高摩擦 GroundPlane
  -> 通过 UsdFileCfg 导入 r1_pro.usd
  -> 创建传感器
  -> 创建 ROS Bridge OmniGraph
```

### 5.2 制作场景的实际步骤

推荐使用 Omniverse/USD 工具制作环境；也可以从 Blender 等软件导出 USD，再在 Isaac Sim 中补物理属性。

#### 第一步：确定世界坐标

约定：

- `x`：机器人前进方向；
- `y`：机器人左侧方向；
- `z`：竖直向上；
- 地面高度通常是 `z=0`；
- 移动机器人初始位置的 `z` 应根据底盘 link 和轮子几何确定。

场景中的货架、墙和桌子都应使用现实尺寸。不要为了“看起来近”随意缩放，导航的 footprint、传感器量程和抓取位置都会依赖真实尺度。

#### 第二步：给环境加碰撞

静态货架可以作为静态碰撞体；需要移动的箱子应当是独立的 dynamic rigid body。碰撞体建议使用盒子、凸包或简单组合体。环境的视觉网格和碰撞网格分开，避免整个高面数货架参与三角网格碰撞。

#### 第三步：制作可重复的场景

场景 USD 最好只放环境，不把机器人永久嵌入其中。这样可以从代码命令行改变机器人初始位置：

```bash
./simulated_world/run_official_bridge.sh \
  --robot-spawn-x 3.0 \
  --robot-spawn-y 3.0 \
  --robot-spawn-z 0.0
```

### 5.3 场景加载和机器人放置的代码关系

`isaac_sim_core.py` 的关键参数是：

```python
parser.add_argument("--world-usd", default="simulated_world/usd/warehouse.usda")
parser.add_argument("--robot-usd", default="simulated_world/robot/r1_pro/r1_pro.usd")
parser.add_argument("--robot-prim-path", default="/R1_Pro")
parser.add_argument("--robot-spawn-x", type=float, default=3.0)
parser.add_argument("--robot-spawn-y", type=float, default=3.0)
parser.add_argument("--robot-spawn-z", type=float, default=0.0)
```

机器人通过 `ArticulationCfg` 和 `UsdFileCfg` 放入场景：

```python
spawn_cfg = sim_utils.UsdFileCfg(
    usd_path=robot_usd,
    rigid_props=sim_utils.RigidBodyPropertiesCfg(
        disable_gravity=False,
        max_depenetration_velocity=1.0,
    ),
    articulation_props=sim_utils.ArticulationRootPropertiesCfg(
        enabled_self_collisions=False,
        solver_position_iteration_count=32,
        solver_velocity_iteration_count=8,
    ),
    copy_from_source=True,
)

robot_cfg = ArticulationCfg(
    prim_path="/R1_Pro",
    spawn=spawn_cfg,
    init_state=ArticulationCfg.InitialStateCfg(
        pos=(robot_spawn_x, robot_spawn_y, robot_spawn_z),
        rot=(1.0, 0.0, 0.0, 0.0),
        joint_pos={".*": 0.0},
        joint_vel={".*": 0.0},
    ),
)
```

这里有两个容易混淆的路径：

- `/R1_Pro` 是 USD default prim，作为 IsaacLab 的 `prim_path`；
- `/R1_Pro/base_link` 是 articulation root，控制器的 `robotPath` 应该指向它。

项目在 `src/ros2_bridge/isaac_graph.py` 中已经按这个规则设置：

```python
articulation_root_path = f"{robot_prim_path}/base_link"
```

如果把 `/R1_Pro/base_link` 错当成 spawn 的 default prim，常见结果是模型找不到、控制器没有关节、或 USD 层级被重复包裹。

### 5.4 放置机器人时的检查顺序

第一次把机器人放入新场景，不要先调导航。按以下顺序检查：

1. 机器人是否出现在预期位置。
2. 机器人是否落在地面上，而不是完全埋入或悬空。
3. 关闭重力时模型是否不发生奇怪位移。
4. 开启重力后是否稳定落地。
5. 单独驱动一个舵向关节，确认轮模块转动方向。
6. 单独驱动一个轮子，确认轮子围绕正确轴旋转。
7. 检查轮子接触点是否真的接触地面。
8. 最后再启动 ROS 控制节点。

## 6. 机器人 USD 导入后的物理配置

### 6.1 为什么转换成功仍然不能直接开跑

URDF 转 USD 只解决了结构导入，不保证特定机器人在 PhysX 中一定稳定。还要检查：

- 重力是否打开；
- articulation root 是否正确；
- link 质量和惯量是否合理；
- wheel collision 是否稳定；
- joint drive 的 stiffness、damping、effort、velocity 是否足够；
- 地面摩擦是否与底盘类型匹配；
- PhysX solver 迭代次数是否足够。

### 6.2 R1 Pro 的实际配置

项目的 `create_robot()` 为不同关节组配置了 actuator：

| 关节组 | 主要控制方式 | 关键参数 |
| --- | --- | --- |
| `servo_joint1/2/3` | 位置 | stiffness `1200`、damping `80` |
| `wheel_joint1/2/3` | 速度 | stiffness `0`、damping `800`、effort `1000` |
| torso | 位置 | stiffness `3000`、damping `200` |
| arms | 位置 | stiffness `400`、damping `80` |
| grippers | 位置 | stiffness `1000`、damping `50` |

这些配置位于 `simulated_world/isaac_sim_core.py`，常量集中在 `simulated_world/r1_pro_bridge_config.py`。

### 6.3 轮子碰撞体的特殊处理

项目遇到过一个典型问题：URDF 转换生成的轮子三角网格碰撞体在高摩擦三舵轮底盘上不稳定。当前代码会：

1. 禁用导入 USD 中轮子路径下的脆弱 collision mesh；
2. 在每个 `wheel_link` 原点创建解析圆柱碰撞体；
3. 设置圆柱半径 `0.07 m`、高度 `0.0554 m`；
4. 绑定高摩擦物理材质。

对应函数是 `configure_wheel_ground_contact()`。不要只删掉这一段而直接恢复三角网格碰撞，否则可能重新出现轮子打滑、底盘滚动或原地旋转失败。

### 6.4 地面摩擦和 solver

当前地面和轮子材质使用：

```text
static_friction = 1.0
dynamic_friction = 0.95
friction_combine_mode = max
restitution = 0.0
```

PhysX 相关迭代次数是：

```text
position iterations = 32
velocity iterations = 8
minimum position iterations = 8
minimum velocity iterations = 4
```

低摩擦或低 solver 迭代并不一定导致模型立刻报错，它可能只表现为“能走但不准”“旋转时横向漂移”“轮子一直打滑”。调参前先确认模型坐标、轮半径、碰撞体和关节轴没有错误。

## 7. Isaac Sim 与 ROS 2 Jazzy 通讯

### 7.1 通讯闭环

当前官方 Bridge 状态图路径是 `/R1ProRos2Graph`：

```text
Isaac -> ROS
  /clock
  /joint_states
  /odom

ROS -> Isaac
  /r1_pro/joint_command
  /r1_pro/steering_joint_command
  /r1_pro/wheel_joint_command
```

ROS 侧控制链路是：

```text
/cmd_vel
  -> r1_pro_control
  -> /r1_pro/control/steering_joint_command
  -> /r1_pro/control/wheel_joint_command
  -> isaac_bridge_adapter
  -> /r1_pro/steering_joint_command
  -> /r1_pro/wheel_joint_command
  -> IsaacArticulationController
```

`isaac_bridge_adapter` 的职责是 ROS 侧命令转发和健康监控，不应该再发布公共 `/cmd_vel`，否则会和 Nav2 的命令互相覆盖。

### 7.2 启动 Isaac

最小状态闭环：

```bash
cd /home/robot/LLM-as-BT-Planner
./simulated_world/run_official_bridge.sh \
  --headless \
  --disable-rgbd \
  --disable-lidar
```

带 LiDAR、关闭相机以降低 GPU 压力：

```bash
./simulated_world/run_official_bridge.sh \
  --headless \
  --disable-rgbd \
  --sensor-rate 10
```

带 RGB 相机：

```bash
./simulated_world/run_official_bridge.sh \
  --headless \
  --sensor-rate 30
```

注意参数名 `--disable-rgbd` 是历史命名；当前相机代码默认发布 RGB，Depth 图像还没有默认发布。不要把它理解成“打开后一定有 RGB 和深度两路”。

启动脚本会检查是否已经有一个 `isaac_sim_core.py` 进程。如果重复启动，脚本会拒绝执行，因为两个 Isaac 实例会同时发布 `/odom`、相机和 LiDAR，导致 RViz 闪烁和位姿跳变。

### 7.3 启动 ROS 侧基础系统

在终端 B：

```bash
source /opt/ros/jazzy/setup.bash
source /home/robot/LLM-as-BT-Planner/install/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp

ros2 launch r1_bringup system.launch.py publish_odom_tf:=true
```

`system.launch.py` 包含：

- `robot_state_publisher`：根据 URDF 和 `/joint_states` 发布机器人内部 TF；
- `odom_tf_broadcaster`：根据 `/odom` 发布 `odom -> base_link`；
- `isaac_bridge_adapter`：转发控制命令和监控 Bridge；
- `scan_sanitizer`：把 `/scan_raw` 的无回波值清洗成 `/scan`；
- `r1_pro_control`：执行底盘运动学和底层控制。

当前 Isaac Bridge 发布 `/odom` 消息，但没有直接作为唯一节点发布 `odom -> base_link`，因此 `publish_odom_tf` 默认保持 `true`。如果另一个定位系统已经发布这条 TF，才需要关闭它，确保一条 TF 只有一个权威发布者。

### 7.4 验证 DDS 是否联通

```bash
ros2 topic list -t
ros2 topic info -v /clock
ros2 topic info -v /joint_states
ros2 topic info -v /odom
ros2 topic echo --once /clock
ros2 topic echo --once /joint_states
ros2 topic echo --once /odom
```

你应当看到：

| Topic | 类型 | 说明 |
| --- | --- | --- |
| `/clock` | `rosgraph_msgs/msg/Clock` | Isaac 仿真时间 |
| `/joint_states` | `sensor_msgs/msg/JointState` | 关节名、位置、速度、力矩 |
| `/odom` | `nav_msgs/msg/Odometry` | 机器人位姿和速度 |
| `/r1_pro/bridge/health` | 项目状态消息 | Bridge 健康状态 |

如果只在 Isaac 终端看到日志、ROS 终端看不到 topic，优先检查两个终端的 `ROS_DOMAIN_ID` 和 `RMW_IMPLEMENTATION` 是否一致。

### 7.5 四元数顺序问题

IsaacLab 内部姿态常用 `(w, x, y, z)`，ROS geometry 消息使用 `(x, y, z, w)`。项目的 `write_r1_pro_state()` 已经显式转换为 ROS 顺序。

如果转换错误，机器人看起来可能仍然在移动，但 TF 或 SLAM 会出现接近 180 度的 roll，常见日志包括：

```text
TF_OLD_DATA
Detected jump back in time
```

排查时执行：

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

在平地静止时，roll 和 pitch 应接近 0，yaw 随机器人朝向变化。

## 8. 添加传感器并让 ROS 2 收到数据

### 8.1 传感器的三层结构

添加一个传感器时，不要只创建一个相机或 LiDAR Prim。至少需要考虑：

1. 传感器在 USD 中挂在哪里；
2. 传感器数据如何在 Isaac 每帧更新；
3. 数据如何通过官方 Bridge 转成 ROS 消息；
4. ROS frame_id、topic、时间戳和 QoS 是否正确。

### 8.2 RGB 相机

当前相机创建在：

```text
/R1_Pro/torso_link4/ros_camera
```

默认参数：

```text
width = 320
height = 240
sensor rate = 10 Hz
data_types = ["rgb"]
clipping range = 0.1 .. 20.0 m
```

代码在 `create_camera()`：

```python
CameraCfg(
    prim_path=f"{parent_path}/ros_camera",
    update_period=1.0 / args_cli.sensor_rate,
    height=args_cli.camera_height,
    width=args_cli.camera_width,
    data_types=["rgb"],
)
```

运行时可以改分辨率：

```bash
./simulated_world/run_official_bridge.sh \
  --headless \
  --camera-width 640 \
  --camera-height 480 \
  --sensor-rate 15
```

`isaac_graph.py` 中的 `build_r1_pro_sensor_graph()` 使用官方：

- `ROS2CameraInfoHelper` 发布 CameraInfo；
- `ROS2CameraHelper` 发布 RGB Image。

当前 topic：

```text
/r1_pro/camera/color/image_raw
/r1_pro/camera/camera_info
```

验证：

```bash
ros2 topic hz /r1_pro/camera/color/image_raw
ros2 topic echo --once /r1_pro/camera/camera_info
ros2 topic info -v /r1_pro/camera/color/image_raw
```

如果要在 ROS 中查看图像，可使用 `rqt_image_view` 或 RViz 的 Image display。

### 8.3 深度图为什么还不能直接用于 3D 识别

当前相机 `data_types` 只有 `rgb`，项目文档中写的 RGB-D 是整体规划，不代表深度 topic 已经默认完成。要实现深度识别，需要：

1. 在 Isaac Camera 中启用 depth 数据类型；
2. 在 Bridge 图中添加 depth helper；
3. 选择正确的编码和单位；
4. 把 RGB、Depth、CameraInfo 用时间戳同步；
5. 在 ROS 侧根据相机内参做像素反投影；
6. 再使用 TF 把点从 camera frame 转到 `base_link` 或 `map`。

在这之前，识别服务器可以接收外部节点发布的 `Detection3DArray`，但 Isaac 本身并不会自动完成目标检测和 3D 定位。

### 8.4 RTX LiDAR

LiDAR 创建在：

```text
/R1_Pro/base_link/ros_lidar_mount
```

默认配置是 `SICK_picoScan150`，原始 topic 是：

```text
/scan_raw
```

Isaac RTX LiDAR 在没有回波时可能输出 `-1.0`。标准 ROS `LaserScan` 消费者通常期待 `inf` 或 `NaN`，所以 ROS 侧有一个清洗节点：

```text
/scan_raw -> r1_scan_sanitizer -> /scan
```

验证：

```bash
ros2 topic hz /scan_raw
ros2 topic hz /scan
ros2 topic echo --once /scan
```

Nav2 和 SLAM 使用清洗后的 `/scan`，不要直接把 `/scan_raw` 作为障碍物输入。

## 9. 如何写机器人的底层控制

### 9.1 底层控制的职责

底层控制器不应该负责“去哪个房间”或“识别什么物体”。它只做：

```text
Twist 速度命令
  -> 运动学计算
  -> 各轮舵角和轮速
  -> 关节命令
  -> Isaac ArticulationController
```

当前控制节点为 `r1_pro_control_node`，实现语言是 C++，因为它属于 ROS 2 Jazzy 外部控制层。

### 9.2 三舵轮运动学

三个轮模块在底盘坐标系中的位置是：

```text
module 1: ( 0.21516,  0.28001) m
module 2: ( 0.21516, -0.27999) m
module 3: (-0.28085,  0.00000) m
```

给定底盘速度 `(vx, vy, wz)`，第 i 个轮模块的速度为：

```text
module_vx = vx - wz * module_y
module_vy = vy + wz * module_x
speed     = sqrt(module_vx^2 + module_vy^2)
angle     = atan2(module_vy, module_vx)
wheel_w   = speed / wheel_radius
```

R1 Pro 轮半径是 `0.07 m`。由于舵向关节限制约为 `+/- pi/2`，代码会选择等价的最近舵角；如果反转舵角等价解，就把轮速符号一起反转。

### 9.3 控制器的安全机制

当前控制器包含：

- 最大线速度 `0.4 m/s`；
- 最大角速度 `0.6 rad/s`；
- 最大线加速度 `0.8 m/s^2`；
- 最大角加速度 `1.2 rad/s^2`；
- 舵向误差超过 15 度时轮速置零；
- 轮速乘 `cos(舵向误差)` 做对齐补偿；
- 命令超过 0.5 秒没有更新时自动停车；
- 前轮和后轮使用相同正方向。

控制参数在 `src/r1_pro_control/config/control.yaml`：

```yaml
r1_pro_control:
  ros__parameters:
    wheel_radius: 0.07
    max_linear_speed: 0.4
    max_angular_speed: 0.6
    max_linear_acceleration: 0.8
    max_angular_acceleration: 1.2
    steering_tolerance_degrees: 15.0
    command_timeout: 0.5
    use_sim_time: true
```

### 9.4 控制 topic

输入：

```text
/cmd_vel
geometry_msgs/msg/Twist
```

控制节点内部输出：

```text
/r1_pro/control/steering_joint_command
sensor_msgs/msg/JointState

/r1_pro/control/wheel_joint_command
sensor_msgs/msg/JointState
```

Bridge 侧最终接收：

```text
/r1_pro/steering_joint_command
/r1_pro/wheel_joint_command
```

### 9.5 安全测试命令

基础系统已经启动后，使用有限时长的速度命令：

```bash
timeout 2 ros2 topic pub -r 20 /cmd_vel geometry_msgs/msg/Twist \
  '{linear: {x: 0.1}, angular: {z: 0.0}}'
```

2 秒后命令发布器退出，控制器在 0.5 秒超时后停车。不要无期限执行 `ros2 topic pub -r ...`，否则机器人会持续运动。

检查控制数据：

```bash
ros2 topic echo --once /r1_pro/control/steering_joint_command
ros2 topic echo --once /r1_pro/control/wheel_joint_command
ros2 topic echo --once /r1_pro/control/status
```

如果轮子不动，按顺序检查：

1. `/joint_states` 是否包含三个舵向关节；
2. 舵向反馈是否已经到达 15 度误差范围；
3. `wheel_radius` 是否与 USD 实际轮半径一致；
4. Bridge 是否订阅了正确的 topic；
5. 轮子碰撞体是否接触地面；
6. 地面摩擦和 wheel drive effort 是否足够。

## 10. 导航和 SLAM

### 10.1 导航链路

```text
Nav2 controller_server
  -> /cmd_vel_nav
  -> velocity_smoother
  -> collision_monitor
  -> /cmd_vel
  -> r1_pro_control
  -> Isaac Sim
```

感知链路：

```text
Isaac RTX LiDAR
  -> /scan_raw
  -> scan_sanitizer
  -> /scan
  -> local/global costmap
  -> Nav2 / slam_toolbox
```

### 10.2 一次性启动导航

`navigation.launch.py` 已经包含 `system.launch.py`，所以不要同时再启动一份基础系统：

```bash
source /opt/ros/jazzy/setup.bash
source /home/robot/LLM-as-BT-Planner/install/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp

ros2 launch r1_bringup navigation.launch.py rviz:=true
```

默认行为：

- `slam:=true`：在线建图；
- `use_sim_time:=true`：使用 Isaac `/clock`；
- `publish_odom_tf:=true`：发布 `odom -> base_link`；
- `autostart:=true`：自动激活 Nav2 lifecycle 节点；
- `rviz:=false`：默认不启动 RViz，调试时显式传 `true`。

如果已有静态地图：

```bash
ros2 launch r1_bringup navigation.launch.py \
  slam:=false \
  map:=/absolute/path/to/map.yaml
```

### 10.3 如何在 RViz 发送导航目标

必须使用 Nav2 的 `GoalTool` 或 Navigation 2 面板发送目标。普通 RViz 的 `SetGoal` 可能只发布 `/goal_pose`，不会调用 Nav2 的 `/navigate_to_pose` action，因此表现为“目标点显示了，但机器人不动”。

验证 action：

```bash
ros2 action list -t | grep /navigate_to_pose
```

验证生命周期节点：

```bash
for n in /controller_server /planner_server /smoother_server \
  /behavior_server /waypoint_follower /velocity_smoother \
  /bt_navigator /slam_toolbox; do
  ros2 lifecycle get "$n"
done
```

### 10.4 TF 和时间是导航的地基

导航至少需要：

```text
map -> odom -> base_link -> sensor frame
```

在线 SLAM 时，`slam_toolbox` 提供 `map -> odom`；项目 `odom_tf_broadcaster` 提供 `odom -> base_link`；`robot_state_publisher` 根据 URDF 提供 `base_link` 到机器人各 link 和传感器 frame 的 TF。

常见现象和原因：

| 现象 | 优先检查 |
| --- | --- |
| Nav2 lifecycle 没激活 | `/clock`、`use_sim_time`、参数文件和 topic |
| 有目标但无 `/cmd_vel` | 使用了错误的 RViz 工具或 Nav2 action 不存在 |
| 有 `/cmd_vel` 但机器人不动 | r1_pro_control、舵向反馈、Bridge topic |
| SLAM `TF_OLD_DATA` | 旧 Isaac/bringup 进程仍在运行，或时间源不一致 |
| 地图漂移严重 | odom 四元数、轮子打滑、LiDAR frame、scan 清洗 |

## 11. 识别：从相机数据到 Detection3DArray

### 11.1 当前项目的识别分层

当前 `detection_server.py` 不是一个 YOLO 模型。它是一个 action server，负责：

1. 订阅检测数据；
2. 等待一条新鲜的 3D 检测消息；
3. 按 class id 和最低分数过滤；
4. 返回匹配的检测结果。

输入 topic：

```text
/r1/perception/detections_3d
r1_interfaces/msg/Detection3DArray
```

识别 action：

```text
/r1/perception/detect_objects
r1_interfaces/action/DetectObjects
```

一个检测包含：

```text
header
class_id
score
pose
size
source
```

### 11.2 识别真正需要实现什么

要把当前接口变成真实识别闭环，需要另一个感知节点完成：

```text
RGB image + depth image + camera_info
  -> 目标检测模型
  -> 像素框/分割区域
  -> 深度反投影
  -> camera frame 下的 3D pose
  -> TF 转到 base_link/map
  -> Detection3DArray
```

深度反投影的基本形式是：

```text
z = depth(u, v)
x = (u - cx) * z / fx
y = (v - cy) * z / fy
```

其中 `fx、fy、cx、cy` 来自 CameraInfo。注意深度单位，很多传感器是米，也有模型输出毫米或无效值。

### 11.3 调用识别 action 的概念

目标请求字段：

```text
class_ids:       允许的类别列表
minimum_score:   0 到 1
timeout:         等待新鲜结果的秒数
```

识别服务器默认只接受未超过 `maximum_age=0.5` 秒的数据。它不会把几秒前的旧检测当作当前目标。

在真实模型接入前，可以用一个测试节点发布合法的 `Detection3DArray`，先验证 action、过滤和后续任务链路。不要把“action 能返回”误认为“相机已经识别目标”。

## 12. 抓取和放置

### 12.1 当前抓取层做到哪里

当前 `src/r1_manipulation/r1_manipulation/manipulation_server.py` 已实现：

- `/r1/manipulation/pick` action；
- `/r1/manipulation/place` action；
- 将请求发布到 `/r1/manipulation/backend/command`；
- 订阅 `/r1/manipulation/backend/status`；
- 等待成功、失败、取消或超时。

它目前是“动作接口和后端适配层”，不是完整的 IK/MoveIt 执行器。没有后端时，典型结果是：

```text
manipulation backend timed out; start a MoveIt/IK backend on /r1/manipulation/backend/*
```

### 12.2 完整抓取闭环

真正抓取一个物体，至少需要：

```text
检测结果
  -> 目标 pose 转换到机械臂规划坐标系
  -> 选择左臂或右臂
  -> 生成预抓取位姿
  -> IK 求解
  -> 碰撞检查
  -> MoveIt 2 规划轨迹
  -> FollowJointTrajectory / 底层关节执行
  -> 闭合夹爪
  -> 反馈抓取是否成功
```

推荐把 MoveIt/IK 做成独立 backend 节点，通过项目已有的 `ManipulationCommand` 和 `ManipulationStatus` 对接。这样 action server 负责 ROS action 生命周期，MoveIt backend 负责机器人运动规划，不要把所有逻辑挤进一个函数。

### 12.3 必须补齐的机械臂配置

要接入 MoveIt，至少需要：

- 与实际 URDF/关节名一致的 SRDF；
- 左右臂 planning group；
- 末端执行器 link；
- 夹爪 mimic 或独立关节关系；
- 关节限位和速度限制；
- 碰撞矩阵；
- `ros2_control` 或等价的轨迹执行适配；
- 仿真时将轨迹转换成 Isaac 可接受的 `JointState` 或 `JointTrajectory`。

底盘控制器已经预留：

```text
/r1_pro/posture/request
/r1_pro/manipulation/joint_command
/r1_pro/manipulation/joint_trajectory
```

进入 manipulation 模式后，机械臂关节命令才会被接受。移动和抓取之间应先切换安全姿态，避免机械臂碰撞货架或影响底盘 footprint。

## 13. 导航、识别、抓取和放置如何串起来

### 13.1 自主启动

启动 `autonomy.launch.py`：

```bash
source /opt/ros/jazzy/setup.bash
source /home/robot/LLM-as-BT-Planner/install/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp

ros2 launch r1_bringup autonomy.launch.py
```

它会启动：

- 基础系统；
- 语义地点服务；
- 检测服务；
- 抓取服务；
- 任务服务。

它不会凭空生成检测模型，也不会凭空生成 MoveIt backend。那些节点仍需要另外实现和启动。

### 13.2 任务 action 的 plan JSON

任务入口：

```text
/r1/task/execute
r1_interfaces/action/ExecuteTask
```

任务 JSON 格式：

```json
{
  "steps": [
    {"skill": "NavigateTo", "args": {"place": "shelf_a"}},
    {"skill": "DetectObjects", "args": {
      "class_id": "red_box",
      "minimum_score": 0.6,
      "timeout": 5.0
    }},
    {"skill": "PickObject", "args": {"arm": "left"}},
    {"skill": "PlaceObject", "args": {
      "arm": "left",
      "frame_id": "map",
      "x": 1.0,
      "y": 2.0,
      "z": 0.8,
      "yaw": 0.0
    }}
  ]
}
```

任务服务器按顺序调用：

```text
NavigateTo
  -> /r1/navigation/navigate_to_named_place
DetectObjects
  -> /r1/perception/detect_objects
PickObject
  -> /r1/manipulation/pick
PlaceObject
  -> /r1/manipulation/place
```

计划解析器只允许这四种 skill，最多默认 20 步，并拒绝未知字段。这样做是为了把自然语言规划约束在可验证的动作集合里。

### 13.3 语义地点

语义地点配置在 `src/r1_navigation/config/semantic_locations.yaml`。`NavigateTo` 先把地点名转换为地图坐标，再调用 Nav2 `/navigate_to_pose` action。

因此导航失败要分成两层看：

- 语义地点服务是否找到了名称；
- Nav2 是否真正接受并执行了目标。

## 14. 一套完整的逐层验收流程

每次改模型或改代码都建议按下面顺序验收：

### A. 文件和模型

```bash
test -f simulated_world/usd/warehouse.usda
test -f simulated_world/robot/r1_pro/r1_pro.urdf
test -f simulated_world/robot/r1_pro/r1_pro.usd
test -f simulated_world/robot/r1_pro/meshes/base_link.STL
```

### B. Isaac 最小启动

```bash
./simulated_world/run_official_bridge.sh \
  --headless --disable-rgbd --disable-lidar --exit-after-steps 300
```

### C. Bridge 状态

启动 Isaac 后检查：

```bash
ros2 topic echo --once /clock
ros2 topic echo --once /joint_states
ros2 topic echo --once /odom
```

### D. 单关节

```bash
ros2 topic pub --once /r1_pro/joint_command sensor_msgs/msg/JointState \
  "{name: [left_arm_joint1], position: [1.40]}"
ros2 topic echo --once /joint_states
```

### E. 底盘

```bash
timeout 2 ros2 topic pub -r 20 /cmd_vel geometry_msgs/msg/Twist \
  '{linear: {x: 0.1}, angular: {z: 0.0}}'
```

观察 `/odom` 是否变化，停止后是否自动停车。

### F. 传感器

```bash
ros2 topic hz /r1_pro/camera/color/image_raw
ros2 topic echo --once /r1_pro/camera/camera_info
ros2 topic hz /scan_raw
ros2 topic hz /scan
```

### G. TF

```bash
ros2 run tf2_ros tf2_echo odom base_link
ros2 run tf2_ros tf2_echo base_link zed2_left_camera_optical_frame
```

### H. Nav2

```bash
ros2 action list -t | grep /navigate_to_pose
ros2 topic echo /cmd_vel
```

### I. 识别和抓取

先确认检测输入 topic 有新鲜消息，再调用 detection action；确认抓取 backend 有状态发布，再调用 pick/place。否则 action 超时是预期行为，不是 ROS action 框架本身损坏。

## 15. 已遇到的问题和解决记录

### 15.1 Isaac Python 与 `rclpy` 冲突

**现象**：Isaac Sim 中直接 `import rclpy` 报错，或启动后加载 ROS Python 库失败。

**原因**：IsaacLab Python 3.11 与 ROS Jazzy `rclpy` 的 Python 3.12 ABI 不一致。

**解决**：Isaac 侧只使用官方 `isaacsim.ros2.bridge` OmniGraph；ROS 侧使用 `rclcpp` adapter 和普通 Jazzy 节点；启动 Isaac 前清理 `PYTHONPATH`。

### 15.2 两边能启动但互相看不到 topic

**检查**：

```bash
echo "$ROS_DOMAIN_ID"
echo "$RMW_IMPLEMENTATION"
ros2 topic list
```

两边必须使用同一个 `ROS_DOMAIN_ID`，本项目默认是 `6`，并使用 `rmw_fastrtps_cpp`。

### 15.3 重复启动导致 RViz 闪烁和 odom 跳变

**原因**：同一个 DDS 域内同时有两套 Isaac 或两套 bringup，产生重复 publisher 和冲突 TF。

**解决**：完整停止旧进程后再重启。`navigation.launch.py` 已包含 `system.launch.py`，不要额外再启动一套 `system.launch.py`。

### 15.4 odom 姿态 roll 接近 180 度

**原因**：IsaacLab 四元数 `(w,x,y,z)` 被误当成 ROS `(x,y,z,w)`。

**解决**：确认 `write_r1_pro_state()` 输出的是 `(x,y,z,w)`，并重启旧 Isaac 进程。否则旧进程仍可能继续发布错误数据。

### 15.5 LiDAR 有数据但 Nav2 不避障

**原因**：RTX LiDAR 无回波输出 `-1.0`，不符合标准 `LaserScan` 无效值习惯。

**解决**：Nav2 使用 `/scan`，不要直接使用 `/scan_raw`。确认 `r1_scan_sanitizer` 已启动，并检查 `/scan` 中无效值是否为 `inf`。

### 15.6 相机 topic 不存在

**检查**：

1. 启动 Isaac 时没有传 `--disable-rgbd`；
2. 脚本是否启用了 `--enable_cameras`；
3. 是否真的运行了传感器 graph；
4. 检查 `/r1_pro/camera/color/image_raw` 和 `/r1_pro/camera/camera_info`；
5. 不要期待当前版本默认存在 depth topic。

### 15.7 轮子打滑或机器人不能原地旋转

**原因**：默认摩擦过低、轮子三角网格碰撞不稳定、wheel drive 力矩不足、solver 迭代不足，或轮子轴向/半径配置错误。

**项目解决**：

- 使用解析圆柱 wheel collision；
- 轮地静摩擦 `1.0`、动摩擦 `0.95`；
- wheel drive damping `800`、effort `1000`；
- 提高 PhysX solver 迭代次数；
- 三个轮子采用同一正方向。

### 15.8 Nav2 启动后没有动作

按顺序检查：

1. RViz 是否使用 Nav2 GoalTool；
2. `/navigate_to_pose` action 是否存在；
3. lifecycle 节点是否为 `active`；
4. `/scan`、`/odom`、`/tf` 是否存在；
5. `/cmd_vel` 是否只有一条控制链路；
6. r1_pro_control 是否处于 navigation mode；
7. Isaac 是否仍然运行且 `/clock` 在递增。

### 15.9 抓取 action 超时

**当前含义**：抓取服务器在等待 `/r1/manipulation/backend/status`，而 MoveIt/IK 后端尚未启动或没有发布终态。

**解决方向**：实现 backend 节点，订阅 `/r1/manipulation/backend/command`，执行规划和轨迹，再发布带相同 `request_id` 的 `ManipulationStatus`，并设置 `terminal=true`。

## 16. 新手建议的开发路线

### 第 1 阶段：只学会跑通

- 会用两个终端；
- 会构建 ROS 工作区；
- 会启动 Isaac 和基础系统；
- 会用 `ros2 topic echo` 看数据；
- 会用有限时长 `/cmd_vel` 测试。

### 第 2 阶段：只改模型和场景

- 修改一个相机位置；
- 修改机器人 spawn 坐标；
- 给场景增加一个盒子碰撞体；
- 修改 wheel 摩擦并观察差异；
- 学会从 USD 层级定位 Prim。

### 第 3 阶段：只改控制

- 阅读 `swerve_kinematics.hpp`；
- 写单元测试验证前进、横移和旋转；
- 记录舵向误差和轮速；
- 不要同时加入 Nav2。

### 第 4 阶段：导航

- 先确认 `/scan`、`/odom`、`/tf`；
- 再启动 SLAM；
- 再用 RViz GoalTool；
- 最后调 footprint、costmap 和速度参数。

### 第 5 阶段：识别和抓取

- 先人工发布 `Detection3DArray` 验证 action；
- 再接目标检测模型；
- 再实现深度反投影和 TF；
- 再实现 IK/MoveIt backend；
- 最后接入任务编排。

## 17. 后续待办清单

要把项目从“接口和仿真闭环”推进到“完整智能操作”，建议按以下顺序实现：

1. 完成 Isaac 相机 depth topic 和时间同步。
2. 增加一个简单的测试目标和可抓取物体。
3. 实现基于 RGB/depth 的 `Detection3DArray` 发布节点。
4. 为机械臂补充 MoveIt 2 配置、SRDF、末端执行器和控制器。
5. 实现 manipulation backend 的 IK、碰撞检查和轨迹执行。
6. 实现夹爪闭合、抓取成功判定和放置成功判定。
7. 用真实检测结果替换测试检测消息。
8. 在 `task_server` 之上接入受约束的规划器，并为每个 skill 写失败恢复策略。
9. 添加录包、回放、随机初始位姿和自动回归测试。

## 18. 相关专题文档

完成本教程后，再按需要阅读：

- [教程一：Isaac Sim 联合 ROS 2 完整仿真流程](./Tutorial_01_IsaacSim联合ROS2完整仿真流程.md)
- [教程二：导入 USD 场景与机器人模型](./Tutorial_02_导入USD场景与机器人模型.md)
- [教程三：ROS Bridge 连接与控制](./Tutorial_03_ROS_Bridge连接与控制.md)
- [教程四：通过代码单独导入机器人模型](./Tutorial_04_通过代码单独导入机器人模型.md)
- [教程五：CPP 启动 ROS2Bridge，避开 Python 版本冲突](./Tutorial_05_CPP启动ROS2Bridge避开Python版本冲突.md)
- [教程六：Isaac Sim 与 ROS 2 代码、接口和库详解](./Tutorial_06_IsaacSim与ROS2代码接口详解.md)
- [IsaacLab 接口指南](./IsaacLab_Interface_Guide.md)
- [项目结构说明](./PROJECT_STRUCTURE.md)

这份总教程的判断标准不是“每个模块都已经完成”，而是让你能明确知道：当前代码已经提供了什么、消息从哪里来、下一步还缺哪一个真实组件，以及出现问题时应该先查哪一层。
