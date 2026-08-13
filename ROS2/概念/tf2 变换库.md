---
type: concept
area: ros2
tags:
  - ros2
  - tf2
  - transform
  - coordinate-frame
sources:
  - ROS2 Jazzy 官方文档 Concepts
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/KbHgdKzxwotwzyxbltJcqyK3nsf
---

# tf2 变换库 (Transform Library)

## 定义

tf2 是 ROS2 中用于**管理多坐标系之间变换关系**的库，跟踪机器人各部件在时间和空间中的位置关系。

> **设计哲学**：机器人系统涉及大量坐标系（基座、关节、传感器、地图），tf2 提供统一的变换树结构，支持任意坐标系间的变换查询。

## 核心概念

### 1. 坐标系 (Frame)

- 每个坐标系有唯一名称（如 `base_link`, `odom`, `map`, `laser`）
- 坐标系之间通过**变换**（Transform）关联

### 2. 变换树 (Transform Tree)

```
map
 └── odom
      └── base_link
           ├── base_laser
           ├── base_footprint
           └── arm_base
                ├── arm_link1
                └── arm_link2
                     └── gripper
```

- 树状结构，每个子坐标系只有一个父坐标系
- 任意两坐标系间的变换通过树路径计算

### 3. 变换数据

```python
# 变换包含：
- translation: (x, y, z)      # 平移
- rotation: (x, y, z, w)      # 四元数旋转
- timestamp: 时间戳
- parent_frame: 父坐标系
- child_frame: 子坐标系
```

## 广播与监听

### 广播器 (Broadcaster)

```python
import rclpy
from rclpy.node import Node
from tf2_ros import TransformBroadcaster
from geometry_msgs.msg import TransformStamped

class FrameBroadcaster(Node):
    def __init__(self):
        super().__init__('frame_broadcaster')
        self.broadcaster = TransformBroadcaster(self)
        self.timer = self.create_timer(0.1, self.broadcast_transform)

    def broadcast_transform(self):
        t = TransformStamped()
        t.header.stamp = self.get_clock().now().to_msg()
        t.header.frame_id = 'base_link'
        t.child_frame_id = 'laser'
        t.transform.translation.x = 0.1
        t.transform.translation.y = 0.0
        t.transform.translation.z = 0.2
        t.transform.rotation.x = 0.0
        t.transform.rotation.y = 0.0
        t.transform.rotation.z = 0.0
        t.transform.rotation.w = 1.0
        self.broadcaster.sendTransform(t)
```

### 监听器 (Listener)

```python
import rclpy
from rclpy.node import Node
from tf2_ros import TransformListener, Buffer
from geometry_msgs.msg import TransformStamped

class FrameListener(Node):
    def __init__(self):
        super().__init__('frame_listener')
        self.tf_buffer = Buffer()
        self.tf_listener = TransformListener(self.tf_buffer, self)
        self.timer = self.create_timer(1.0, self.lookup_transform)

    def lookup_transform(self):
        try:
            # 查询变换
            transform = self.tf_buffer.lookup_transform(
                'base_link',    # 目标坐标系
                'laser',        # 源坐标系
                rclpy.time.Time()  # 最新时刻
            )
            self.get_logger().info(f'变换: {transform}')
        except Exception as e:
            self.get_logger().warn(f'查询失败: {e}')
```

## CLI 操作

```bash
# 查看当前 TF 树
ros2 run tf2_tools view_frames
# 生成 frames.pdf 和 frames.gv

# 查看两个坐标系间的变换
ros2 run tf2_ros tf2_echo source_frame target_frame

# 监控 TF 数据
ros2 topic echo /tf
ros2 topic echo /tf_static

# 查看 TF 发布频率
ros2 topic hz /tf
```

## 静态变换

对于固定不变的变换（如传感器安装位置），使用静态变换：

```python
from tf2_ros.static_transform_broadcaster import StaticTransformBroadcaster

class StaticFrameBroadcaster(Node):
    def __init__(self):
        super().__init__('static_frame_broadcaster')
        self.broadcaster = StaticTransformBroadcaster(self)
        self.broadcast_static_transform()

    def broadcast_static_transform(self):
        t = TransformStamped()
        t.header.stamp = self.get_clock().now().to_msg()
        t.header.frame_id = 'base_link'
        t.child_frame_id = 'laser'
        t.transform.translation.x = 0.1
        t.transform.rotation.w = 1.0
        self.broadcaster.sendTransform(t)
```

### Launch 文件中发布静态变换

```python
Node(
    package='tf2_ros',
    executable='static_transform_publisher',
    arguments=['0.1', '0', '0.2', '0', '0', '0', 'base_link', 'laser']
)
```

## 时间处理

tf2 支持**时间插值**，可查询历史时刻的变换：

```python
# 查询特定时刻的变换
transform = self.tf_buffer.lookup_transform(
    'base_link',
    'laser',
    rclpy.time.Time(seconds=10)  # 10秒前的变换
)

# 等待变换可用
self.tf_buffer.can_transform(
    'base_link', 'laser',
    rclpy.time.Time(),
    rclpy.duration.Duration(seconds=1.0)
)
```

## 常见问题

### 1. 时间不同步警告

**现象**：`Lookup would require extrapolation into the past/future`

**解决**：
- 检查 `use_sim_time` 设置
- 增大 tf_buffer 时长
- 检查时间戳是否正确

### 2. TF 树不连通

**现象**：`Frame X does not exist`

**解决**：
- 检查所有坐标系是否已广播
- 检查 TF 树是否形成闭环
- 使用 `view_frames` 可视化检查

## 相关概念

- [[节点]] — TF 广播/监听的主体
- [[话题]] — TF 数据通过 `/tf` 话题传输
- [[URDF 机器人描述]] — URDF 自动发布静态 TF
- [[Nav2 导航栈]] — 依赖 TF 进行定位
