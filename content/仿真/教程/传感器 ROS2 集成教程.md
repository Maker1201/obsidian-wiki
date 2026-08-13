---
type: tutorial
area: simulation
tags:
  - isaac-lab
  - sensor
  - camera
  - lidar
  - imu
  - contact
  - ros2-bridge
  - rviz
sources:
  - raw/isaaclab/tutorials/04_sensors/add_sensors_on_robot.html
  - raw/isaaclab/how-to/save_camera_output.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JpInd4r2PoWun7xT3ySc4Umqnte
---

# 传感器 ROS2 集成教程

> 本教程详细讲解如何在 Isaac Sim + Isaac Lab 中配置相机、激光雷达、IMU 和接触传感器，并通过 ROS2 Bridge 将数据发布到 ROS2 进行可视化和处理。

## 前置知识

- 已完成 [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
- 了解 ROS2 消息类型（sensor_msgs/Image, LaserScan, Imu）
- 了解 RViz2 基本使用

## 传感器配置总览

```
┌─────────────────────────────────────────────────────────────────────┐
│                      传感器 ROS2 集成架构                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  Isaac Lab 传感器层                                                  │
│  ├── CameraCfg ──────────────► /camera/color/image_raw              │
│  │                    ────────► /camera/depth/image_rect_raw         │
│  │                    ────────► /camera/camera_info                  │
│  ├── RayCasterCfg (2D) ─────► /scan                                 │
│  ├── ImuCfg ─────────────────► /imu                                 │
│  └── ContactSensorCfg ───────► (自定义节点发布)                       │
│                                                                      │
│  ROS2 Bridge 层                                                      │
│  ├── 自动发布传感器 Topic                                            │
│  ├── 仿真时钟 /clock                                                  │
│  └── TF 变换 /tf, /tf_static                                         │
│                                                                      │
│  ROS2 消费层                                                         │
│  ├── RViz2 可视化                                                    │
│  ├── Isaac ROS Visual SLAM (相机 + IMU)                              │
│  ├── Nav2 (激光雷达)                                                 │
│  └── 自定义处理节点                                                   │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

## 第一部分：相机传感器配置

### 1.1 基础 RGB-D 相机

```python
import isaaclab.sim as sim_utils
from isaaclab.sensors import CameraCfg
from isaaclab.scene import InteractiveSceneCfg
from isaaclab.utils import configclass


@configclass
class CameraSceneCfg(InteractiveSceneCfg):
    """带相机的场景配置"""

    # 标准场景元素
    ground = AssetBaseCfg(prim_path="/World/defaultGroundPlane")
    light = AssetBaseCfg(
        prim_path="/World/Light",
        spawn=sim_utils.DomeLightCfg(intensity=3000.0)
    )

    # 机器人
    robot = ANYMAL_C_CFG.replace(prim_path="{ENV_REGEX_NS}/Robot")

    # RGB-D 相机
    camera = CameraCfg(
        prim_path="{ENV_REGEX_NS}/Robot/base/front_cam",
        update_period=1/30,  # 30 Hz
        height=480,
        width=640,
        data_types=["rgb", "distance_to_image_plane"],
        spawn=sim_utils.PinholeCameraCfg(
            focal_length=24.0,
            focus_distance=400.0,
            horizontal_aperture=20.955,
            clipping_range=(0.1, 1.0e5),
        ),
        offset=CameraCfg.OffsetCfg(
            pos=(0.510, 0.0, 0.015),
            rot=(0.5, -0.5, 0.5, -0.5),  # ROS convention
            convention="ros",
        ),
    )
```

### 1.2 立体相机（双目）

```python
# 左目
camera_left = CameraCfg(
    prim_path="{ENV_REGEX_NS}/Robot/base/camera_left",
    update_period=1/30,
    height=480,
    width=640,
    data_types=["rgb", "distance_to_image_plane"],
    spawn=sim_utils.PinholeCameraCfg(
        focal_length=24.0,
        horizontal_aperture=20.955,
        clipping_range=(0.1, 1.0e5),
    ),
    offset=CameraCfg.OffsetCfg(
        pos=(0.5, -0.1, 0.015),  # 左偏移 10cm
        rot=(0.5, -0.5, 0.5, -0.5),
        convention="ros",
    ),
)

# 右目
camera_right = CameraCfg(
    prim_path="{ENV_REGEX_NS}/Robot/base/camera_right",
    update_period=1/30,
    height=480,
    width=640,
    data_types=["rgb", "distance_to_image_plane"],
    spawn=sim_utils.PinholeCameraCfg(
        focal_length=24.0,
        horizontal_aperture=20.955,
        clipping_range=(0.1, 1.0e5),
    ),
    offset=CameraCfg.OffsetCfg(
        pos=(0.5, 0.1, 0.015),  # 右偏移 10cm
        rot=(0.5, -0.5, 0.5, -0.5),
        convention="ros",
    ),
)
```

### 1.3 语义分割相机

```python
camera_semantic = CameraCfg(
    prim_path="{ENV_REGEX_NS}/Robot/base/camera",
    update_period=1/10,
    height=480,
    width=640,
    data_types=["semantic_segmentation"],
    spawn=sim_utils.PinholeCameraCfg(...),
    offset=CameraCfg.OffsetCfg(...),
)
```

**注意**：使用语义分割需要在 USD 场景中为物体设置语义标签。

## 第二部分：激光雷达配置

### 2.1 2D 激光雷达（导航用）

```python
from isaaclab.sensors import RayCasterCfg, patterns

lidar_2d = RayCasterCfg(
    prim_path="{ENV_REGEX_NS}/Robot/lidar_link/lidar",
    update_period=1/10,  # 10 Hz
    offset=RayCasterCfg.OffsetCfg(pos=(0.0, 0.0, 0.3)),  # 距地面 30cm
    attach_yaw_only=True,  # 只考虑偏航
    pattern_cfg=patterns.LidarPatternCfg(
        channels=1,
        vertical_fov_range=(0.0, 0.0),
        horizontal_fov_range=(-180.0, 180.0),  # 360°
        horizontal_res=1.0,  # 1° 分辨率 → 360 条光线
    ),
    debug_vis=False,
    max_distance=30.0,
    min_distance=0.1,
)
```

### 2.2 3D 激光雷达

```python
lidar_3d = RayCasterCfg(
    prim_path="{ENV_REGEX_NS}/Robot/lidar_link/lidar",
    update_period=1/10,
    offset=RayCasterCfg.OffsetCfg(pos=(0.0, 0.0, 0.5)),
    attach_yaw_only=False,
    pattern_cfg=patterns.LidarPatternCfg(
        channels=32,  # 32 线
        vertical_fov_range=(-15.0, 15.0),
        horizontal_fov_range=(-180.0, 180.0),
        horizontal_res=0.25,  # 0.25° 分辨率
    ),
    debug_vis=False,
    max_distance=100.0,
    min_distance=0.3,
)
```

## 第三部分：IMU 配置

```python
from isaaclab.sensors import ImuCfg

imu = ImuCfg(
    prim_path="{ENV_REGEX_NS}/Robot/imu_link/imu",
    update_period=1/100,  # 100 Hz
    gravity_bias=(0.0, 0.0, -9.81),  # 补偿重力
)
```

## 第四部分：接触传感器配置

```python
from isaaclab.sensors import ContactSensorCfg

# 四足机器人足端接触传感器
contact_forces = ContactSensorCfg(
    prim_path="{ENV_REGEX_NS}/Robot/.*_FOOT",  # 正则匹配 4 个足端
    update_period=0.0,  # 与仿真同频
    history_length=6,   # 存储 6 步历史
    debug_vis=True,     # 可视化接触力
)
```

**重要**：需要在机器人资产配置中启用接触报告：

```python
robot.spawn.rigid_props.activate_contact_sensors = True
```

## 第五部分：ROS2 Bridge 集成

### 5.1 启动带传感器的仿真

```bash
cd ~/IsaacLab
./isaaclab.sh -p source/my_robot_project/scripts/run_sensors.py \
    --ros2 \
    --ros2_bridge \
    --enable_cameras \
    --num_envs 1
```

### 5.2 验证 Topic

```bash
# 终端 2：检查 Topic
source /opt/ros/jazzy/setup.bash
ros2 topic list

# 预期输出:
# /camera/camera_info
# /camera/color/image_raw
# /camera/depth/image_rect_raw
# /imu
# /joint_states
# /scan
# /tf
# /tf_static
# /clock

# 检查频率
ros2 topic hz /camera/color/image_raw
ros2 topic hz /scan
ros2 topic hz /imu
```

### 5.3 RViz2 可视化

```bash
# 启动 RViz2
rviz2
```

**RViz2 显示配置**：

| 显示类型 | Topic | 帧 ID |
|---------|-------|-------|
| Image | `/camera/color/image_raw` | `camera_link` |
| Image | `/camera/depth/image_rect_raw` | `camera_link` |
| LaserScan | `/scan` | `lidar_link` |
| Imu | `/imu` | `imu_link` |
| RobotModel | - | `base_link` |
| TF | - | - |

### 5.4 自定义传感器数据发布

接触传感器不自动发布到 ROS2，需要自定义节点：

```python
# ~/ros2_ws/src/my_robot_bringup/scripts/contact_publisher.py
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import WrenchStamped
from std_msgs.msg import Float32MultiArray


class ContactForcePublisher(Node):
    """发布接触力数据到 ROS2"""

    def __init__(self):
        super().__init__('contact_force_publisher')

        # 为每个足端创建发布者
        self.publishers = {
            'LF_FOOT': self.create_publisher(WrenchStamped, '/contact/lf_foot', 10),
            'RF_FOOT': self.create_publisher(WrenchStamped, '/contact/rf_foot', 10),
            'LH_FOOT': self.create_publisher(WrenchStamped, '/contact/lh_foot', 10),
            'RH_FOOT': self.create_publisher(WrenchStamped, '/contact/rh_foot', 10),
        }

        self.timer = self.create_timer(0.01, self.publish_callback)

    def publish_callback(self):
        # 从 Isaac Sim 获取接触力（通过共享内存或 ROS2 订阅）
        for foot_name, pub in self.publishers.items():
            msg = WrenchStamped()
            msg.header.stamp = self.get_clock().now().to_msg()
            msg.header.frame_id = foot_name
            msg.wrench.force.z = self.get_force_for(foot_name)
            pub.publish(msg)


def main():
    rclpy.init()
    node = ContactForcePublisher()
    rclpy.spin(node)
    rclpy.shutdown()
```

## 第六部分：Isaac ROS 集成

### 6.1 Isaac ROS Visual SLAM

Isaac ROS Visual SLAM 订阅相机和 IMU 数据，输出视觉里程计：

```yaml
# config/visual_slam.yaml
isaac_ros_visual_slam:
  ros__parameters:
    image_topic: "/camera/color/image_raw"
    depth_topic: "/camera/depth/image_rect_raw"
    camera_info_topic: "/camera/camera_info"
    imu_topic: "/imu"
    odom_topic: "/visual_slam/odom"
    base_frame: "base_footprint"
    odom_frame: "odom"
    map_frame: "map"
    enable_imu: true
```

### 6.2 Isaac ROS Image Pipeline

用于图像校正和缩放：

```bash
ros2 launch isaac_ros_image_pipeline isaac_ros_image_pipeline.launch.py \
    image_width:=640 \
    image_height:=480
```

## 第七部分：完整 Launch 文件

```python
# launch/sensors_ros2.launch.py
from launch import LaunchDescription
from launch_ros.actions import Node
from launch.substitutions import PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare


def generate_launch_description():
    return LaunchDescription([
        # 机器人状态发布
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            parameters=[{
                'robot_description': open('urdf/my_robot.urdf').read(),
                'use_sim_time': True
            }]
        ),

        # RViz2
        Node(
            package='rviz2',
            executable='rviz2',
            arguments=['-d', PathJoinSubstitution([
                FindPackageShare('my_robot_bringup'),
                'rviz',
                'sensors.rviz'
            ])],
            parameters=[{'use_sim_time': True}]
        ),

        # Isaac ROS Visual SLAM
        Node(
            package='isaac_ros_visual_slam',
            executable='isaac_ros_visual_slam_node',
            parameters=[PathJoinSubstitution([
                FindPackageShare('my_robot_bringup'),
                'config',
                'visual_slam.yaml'
            ])],
            remappings=[
                ('/image', '/camera/color/image_raw'),
                ('/depth', '/camera/depth/image_rect_raw'),
                ('/imu', '/imu'),
            ],
        ),

        # 接触力发布器（自定义）
        Node(
            package='my_robot_bringup',
            executable='contact_publisher.py',
        ),
    ])
```

## 故障排除

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| 相机无图像 | `--enable_cameras` 未设置 | 添加参数 |
| 图像全黑 | 渲染模式不匹配 | 检查 `RenderCfg` |
| 激光雷达无数据 | `attach_yaw_only` 配置错误 | 检查参数 |
| IMU 数据异常 | 重力偏置未配置 | 设置 `gravity_bias` |
| 接触传感器无数据 | `activate_contact_sensors` 未启用 | 在资产配置中启用 |
| RViz 不显示 | `use_sim_time` 不一致 | 统一设置为 True |
| TF 时间戳不匹配 | 时钟同步问题 | 检查 `/clock` Topic |

## 相关页面

- [[仿真/概念/相机传感器]] — 相机配置详解
- [[仿真/概念/激光雷达与高度扫描]] — 激光雷达配置详解
- [[仿真/概念/IMU与接触传感器]] — IMU 和接触传感器详解
- [[仿真/概念/ROS2 Bridge 内部机制]] — 桥接原理
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]] — 完整系统教程
