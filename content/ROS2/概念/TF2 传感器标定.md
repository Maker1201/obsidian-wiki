---
type: concept
area: ros2
tags:
  - ros2
  - tf2
  - calibration
  - hand-eye
  - extrinsic
  - coordinate-transform
sources:
  - ROS2 Jazzy 官方文档 tf2 tutorials
  - ros-perception/image_pipeline
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/ZAnCdNHJnoggPxx50Tccumhynsc
---

# TF2 传感器标定

## 定义

TF2 传感器标定是利用 [[tf2 变换库]] 管理**传感器坐标系之间变换关系**的过程，包括传感器与机器人基座的**外参标定**（Extrinsic Calibration）和手眼标定（Hand-Eye Calibration）。

> **核心目标**：确定各传感器（相机、激光雷达、IMU）相对于机器人基座坐标系的精确位姿，使感知数据能在统一坐标系下融合。

## 坐标系命名约定

| 坐标系 | 说明 |
|--------|------|
| `base_link` | 机器人基座坐标系 |
| `odom` | 里程计坐标系 |
| `map` | 地图坐标系 |
| `camera_link` | 相机物理坐标系 |
| `camera_optical_frame` | 相机光心坐标系（Z 轴向前） |
| `laser` / `laser_frame` | 激光雷达坐标系 |
| `imu_link` | IMU 坐标系 |
| `gripper_link` | 末端执行器坐标系 |

### 坐标系方向约定

- **机器人坐标系**：X 前、Y 左、Z 上
- **相机光心坐标系**：Z 前、X 右、Y 下（与图像坐标系一致）

## 变换树结构示例

```
map
 └── odom
      └── base_link
           ├── base_footprint
           ├── laser              ← 激光雷达外参
           ├── camera_link        ← 相机外参
           │    └── camera_optical_frame
           ├── imu_link           ← IMU 外参
           └── arm_base
                ├── arm_link1
                └── gripper_link
                     └── hand_eye_transform  ← 手眼标定
```

## 静态变换发布

### 命令行发布

```bash
# 发布静态变换（激光雷达相对于 base_link）
ros2 run tf2_ros static_transform_publisher \
    0.2 0.0 0.5 \
    0.0 0.0 0.0 \
    base_link laser

# 带四元数的完整形式
ros2 run tf2_ros static_transform_publisher \
    x y z qx qy qz qw \
    parent_frame child_frame

# 使用 RPY 角（弧度）
ros2 run tf2_ros static_transform_publisher \
    x y z yaw pitch roll \
    parent_frame child_frame
```

### URDF 中定义

```xml
<!-- 在 URDF 中定义传感器坐标系 -->
<link name="camera_link">
  <visual>
    <geometry>
      <box size="0.05 0.05 0.05"/>
    </geometry>
  </visual>
</link>

<joint name="camera_joint" type="fixed">
  <parent link="base_link"/>
  <child link="camera_link"/>
  <origin xyz="0.1 0.0 0.3" rpy="0 0 0"/>
</joint>

<!-- 光心坐标系（Z 轴向前） -->
<joint name="camera_optical_joint" type="fixed">
  <parent link="camera_link"/>
  <child link="camera_optical_frame"/>
  <origin xyz="0 0 0" rpy="-1.5708 0 -1.5708"/>
</joint>
```

### Launch 文件中发布

```python
# static_tf.launch.py
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='tf2_ros',
            executable='static_transform_publisher',
            arguments=[
                '0.2', '0.0', '0.5',     # x, y, z
                '0.0', '0.0', '0.0',      # qx, qy, qz, qw
                'base_link', 'laser'
            ],
        ),
        Node(
            package='tf2_ros',
            executable='static_transform_publisher',
            arguments=[
                '0.1', '0.0', '0.3',
                '-0.5', '0.5', '-0.5', '0.5',  # 四元数
                'base_link', 'camera_link'
            ],
        ),
    ])
```

## 外参标定 (Extrinsic Calibration)

### 相机-激光雷达标定

**目标**：确定相机与激光雷达之间的变换关系。

**常用工具**：

| 工具 | 说明 |
|------|------|
| `kalibr` | 相机-IMU 联合标定（支持多相机） |
| `lidar_camera_calibration` | 激光雷达-相机标定 |
| `easy_handeye` | 手眼标定 |
| `camodocal` | 相机内参+外参标定 |

### kalibr 标定流程

```bash
# 1. 安装 kalibr
sudo apt install ros-$ROS_DISTRO-kalibr

# 2. 录制标定数据（ros2bag）
ros2 bag record /camera/image_raw /camera/camera_info /imu/data

# 3. 运行标定
kalibr_calibrate_cameras \
    --target aprilgrid.yaml \
    --bag calibration.bag \
    --topics /camera/image_raw \
    --models pinhole-radtan

# 4. 相机-IMU 联合标定
kalibr_calibrate_imu_camera \
    --target aprilgrid.yaml \
    --cam cam.yaml \
    --imu imu.yaml \
    --bag calibration.bag
```

### easy_handeye 手眼标定

```bash
# 安装
sudo apt install ros-$ROS_DISTRO-easy-handeye2

# 启动标定
ros2 launch easy_handeye2 calibrate.launch.py \
    eye_on_hand:=true \
    robot_base_frame:=base_link \
    robot_effector_frame:=gripper_link \
    tracking_base_frame:=optical_frame \
    tracking_target_frame:=target_frame
```

## TF2 变换查询

### C++ 查询变换

```cpp
#include <tf2_ros/buffer.h>
#include <tf2_ros/transform_listener.h>
#include <tf2/exceptions.hpp>

class SensorFusion : public rclcpp::Node {
public:
    SensorFusion() : Node("sensor_fusion") {
        tf_buffer_ = std::make_unique<tf2_ros::Buffer>(this->get_clock());
        tf_listener_ = std::make_shared<tf2_ros::TransformListener>(*tf_buffer_);
    }

    void transformPoint() {
        try {
            // 查询从 laser 到 camera_optical_frame 的变换
            geometry_msgs::msg::TransformStamped transform =
                tf_buffer_->lookupTransform(
                    "camera_optical_frame",  // 目标坐标系
                    "laser",                // 源坐标系
                    tf2::TimePointZero);    // 最新可用变换

            // 变换点云
            geometry_msgs::msg::PointStamped point_laser, point_camera;
            point_laser.header.frame_id = "laser";
            point_laser.point.x = 1.0;
            point_laser.point.y = 0.0;
            point_laser.point.z = 0.0;

            tf2::doTransform(point_laser, point_camera, transform);

        } catch (const tf2::TransformException& ex) {
            RCLCPP_ERROR(this->get_logger(), "Transform error: %s", ex.what());
        }
    }

private:
    std::unique_ptr<tf2_ros::Buffer> tf_buffer_;
    std::shared_ptr<tf2_ros::TransformListener> tf_listener_;
};
```

### Python 查询变换

```python
import rclpy
from rclpy.node import Node
from tf2_ros.buffer import Buffer
from tf2_ros.transform_listener import TransformListener
from tf2_ros import TransformException

class SensorFusion(Node):
    def __init__(self):
        super().__init__('sensor_fusion')
        self.tf_buffer = Buffer()
        self.tf_listener = TransformListener(self.tf_buffer, self)

    def get_transform(self):
        try:
            # 查询变换
            transform = self.tf_buffer.lookup_transform(
                'camera_optical_frame',  # 目标坐标系
                'laser',                 # 源坐标系
                rclpy.time.Time())       # 最新可用

            self.get_logger().info(
                f'Translation: {transform.transform.translation}')
            return transform

        except TransformException as ex:
            self.get_logger().error(f'Transform error: {ex}')
```

## 传感器数据时间同步

### message_filters 时间同步

```cpp
#include <message_filters/subscriber.h>
#include <message_filters/synchronizer.h>
#include <message_filters/sync_policies/approximate_time.h>

// 定义同步策略
typedef message_filters::sync_policies::ApproximateTime<
    sensor_msgs::msg::Image,
    sensor_msgs::msg::CameraInfo> SyncPolicy;

// 创建订阅者和同步器
message_filters::Subscriber<sensor_msgs::msg::Image> image_sub(this, "/camera/image_raw");
message_filters::Subscriber<sensor_msgs::msg::CameraInfo> info_sub(this, "/camera/camera_info");

message_filters::Synchronizer<SyncPolicy> sync(SyncPolicy(10), image_sub, info_sub);
sync.registerCallback([this](const auto& img, const auto& info) {
    // 处理同步后的图像和标定信息
});
```

### tf2_ros::MessageFilter

```cpp
#include <tf2_ros/message_filter.h>

// 确保传感器数据在正确的时间戳下进行变换
tf2_ros::MessageFilter<sensor_msgs::msg::PointCloud2> filter(
    point_cloud_sub, *tf_buffer_, "camera_optical_frame", 10, nullptr);
```

## 标定结果验证

### 1. 可视化验证

```bash
# 在 RViz 中显示各坐标系
ros2 run rviz2 rviz2

# 查看 TF 树
ros2 run tf2_tools view_frames.py
# 生成 frames.pdf 显示完整变换树

# 实时查看变换
ros2 run tf2_ros tf2_echo source_frame target_frame
```

### 2. 重投影误差验证

```python
# 将激光点云投影到图像上，检查对齐程度
import numpy as np

def project_lidar_to_image(points_3d, camera_matrix, distortion):
    """将 3D 激光点投影到图像平面"""
    points_2d, _ = cv2.projectPoints(
        points_3d, np.zeros(3), np.zeros(3),
        camera_matrix, distortion)
    return points_2d
```

## 常见标定误差来源

| 误差来源 | 影响 | 解决 |
|----------|------|------|
| 标定板精度 | 内参误差 | 使用高精度标定板 |
| 标定板摆放不足 | 外参不准确 | 多角度、多距离采集 |
| 时间不同步 | 动态场景模糊 | 使用硬件同步或 message_filters |
| 机械振动 | 变换漂移 | 定期检查并重新标定 |
| 温度变化 | 结构形变 | 在标定温度下使用 |

## 相关概念

- [[tf2 变换库]] — TF2 核心概念与 API
- [[传感器消息类型]] — 传感器消息定义
- [[相机标定与图像处理]] — 相机内参标定
- [[URDF 机器人描述]] — 机器人模型定义
