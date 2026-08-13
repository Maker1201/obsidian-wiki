---
type: tutorial
area: ros2
tags:
  - 教程
  - IMU
  - RViz
  - ROS2
  - 可视化
  - RPY
  - 位移
sources:
  - debugidea.cn
  - csdn.net
created: 2026-07-01
updated: 2026-07-07
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Jcz1dva4KoE79DxJ4YLcKw6bnSh
---

# IMU 数据 RViz 可视化完整指南

## 实现目标

- ✅ 在 RViz 中显示 IMU 的 **RPY（Roll/Pitch/Yaw）转角**
- ✅ 显示某一方向的**位移**（通过加速度积分）

---

## 前置准备

### 安装 rviz_imu_plugin

```bash
sudo apt update
sudo apt install ros-$ROS_DISTRO-rviz-imu-plugin
```

### 确认 IMU 话题

```bash
ros2 topic list | grep imu
# 常见话题名: /imu/data, /sensor/imu, /imu0
```

```bash
ros2 topic echo /imu/data --once
# 确认有 orientation (四元数) 和 angular_velocity 数据
```

---

## 第一步：启动 RViz 并添加 IMU 显示

### 1. 启动 RViz

```bash
rviz2
```

### 2. 添加 Imu 显示插件

1. 点击左下角 **Add** 按钮
2. 选择 **rviz_imu_plugin → Imu**（注意不是默认的 Imu，是带图标的插件版本）
3. 点击 **OK**

### 3. 配置 Imu 插件参数

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| **Topic** | `/imu/data` | 你的 IMU 数据话题 |
| **Fixed Frame** | `imu_link` | IMU 的坐标系 |
| **Box Scale** | `0.3` | 3D 方框大小 |
| **Axes Scale** | `0.2` | 坐标轴长度 |
| **Alpha** | `1.0` | 透明度 |
| **Color** | 默认 | X轴红色, Y轴绿色, Z轴蓝色 |

**关键配置：Fixed Frame**
- 必须设置为 IMU 数据 `frame_id` 对应的坐标系
- 查看方法：`ros2 topic echo /imu/data --once | grep frame_id`
- 常见值：`imu_link`、`base_imu_link`

---

## 第二步：显示 RPY 转角

### 方法A：直接观察 IMU 坐标架（最简单）

rviz_imu_plugin 的 **IMU 显示**直接展示一个 3D 坐标架：

| 坐标轴 | 颜色 | RPY 含义 |
|--------|------|---------|
| X 轴 | 红色 | Roll（横滚） |
| Y 轴 | 绿色 | Pitch（俯仰） |
| Z 轴 | 蓝色 | Yaw（偏航） |

- **Roll**：绕 X 轴旋转，坐标架左右倾斜
- **Pitch**：绕 Y 轴旋转，坐标架前后俯仰
- **Yaw**：绕 Z 轴旋转，坐标架水平转向

### 方法B：添加 Pose 箭头显示

如果想更直观地看**朝向**（Yaw）：

1. **Add → rviz_default_plugins → Pose**
2. 设置 Topic 为 `/imu/pose`（需要转换节点发布）
3. 箭头指向即为当前朝向

#### 创建 IMU 转 Pose 节点

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Imu
from geometry_msgs.msg import PoseStamped

class ImuToPose(Node):
    def __init__(self):
        super().__init__('imu_to_pose')
        self.sub = self.create_subscription(Imu, '/imu/data', self.callback, 10)
        self.pub = self.create_publisher(PoseStamped, '/imu/pose', 10)

    def callback(self, msg):
        pose = PoseStamped()
        pose.header = msg.header
        pose.pose.orientation = msg.orientation  # 直接复制四元数
        pose.pose.position.x = 0.0
        pose.pose.position.y = 0.0
        pose.pose.position.z = 0.0
        self.pub.publish(pose)

def main():
    rclpy.init()
    node = ImuToPose()
    rclpy.spin(node)

if __name__ == '__main__':
    main()
```

---

## 第三步：显示位移（加速度积分）

### 核心原理

IMU 测量的是**加速度**，通过两次积分得位移：

```
velocity = ∫ acceleration dt
position = ∫ velocity dt
```

### 完整位移计算节点

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Imu
from nav_msgs.msg import Path
from geometry_msgs.msg import PoseStamped
import numpy as np

class ImuDisplacement(Node):
    def __init__(self):
        super().__init__('imu_displacement')
        self.sub = self.create_subscription(Imu, '/imu/data', self.callback, 10)
        self.pub_path = self.create_publisher(Path, '/imu/trajectory', 10)

        # 状态变量
        self.velocity = np.zeros(3)    # 速度 [vx, vy, vz]
        self.position = np.zeros(3)    # 位移 [x, y, z]
        self.last_time = None
        self.gravity = np.array([0.0, 0.0, -9.81])  # 重力补偿

        # 滤波参数
        self.alpha = 0.95  # 高通滤波系数

        self.path = Path()
        self.path.header.frame_id = 'odom'

    def callback(self, msg):
        # 提取加速度 (减去重力)
        accel = np.array([
            msg.linear_acceleration.x,
            msg.linear_acceleration.y,
            msg.linear_acceleration.z
        ])

        # 简单高通滤波去除零偏
        accel_filtered = accel - self.gravity

        # 时间积分
        now = self.get_clock().now()
        if self.last_time is not None:
            dt = (now - self.last_time).nanoseconds / 1e9

            if dt > 0 and dt < 0.1:  # 防止跳变
                # 一阶积分：速度
                self.velocity += accel_filtered * dt
                # 二阶积分：位移
                self.position += self.velocity * dt

        self.last_time = now

        # 发布轨迹
        pose = PoseStamped()
        pose.header.stamp = now.to_msg()
        pose.header.frame_id = 'odom'
        pose.pose.position.x = self.position[0]
        pose.pose.position.y = self.position[1]
        pose.pose.position.z = self.position[2]

        self.path.header.stamp = now.to_msg()
        self.path.header.frame_id = 'odom'
        self.path.poses.append(pose)
        self.pub_path.publish(self.path)

    def reset(self):
        """重置积分状态"""
        self.velocity = np.zeros(3)
        self.position = np.zeros(3)

def main():
    rclpy.init()
    node = ImuDisplacement()
    rclpy.spin(node)

if __name__ == '__main__':
    main()
```

### 在 RViz 中显示位移

1. **Add → rviz_default_plugins → Path**
2. 设置 Topic 为 `/imu/trajectory`
3. 设置 Fixed Frame 为 `odom`

---

## 第四步：完整 RViz 配置

保存以下为 `imu_display.rviz`：

```yaml
Panels:
  - Class: rviz_common/Displays
    Name: Displays
Visualization Manager:
  Displays:
    - Class: rviz_imu_plugin/Imu
      Enabled: true
      Name: IMU_Orientation
      Topic: /imu/data
      Fixed Frame: imu_link
      Box Scale: 0.5
      Axes Scale: 0.3
      Alpha: 0.8
    - Class: rviz_default_plugins/Pose
      Enabled: true
      Name: IMU_Pose
      Topic: /imu/pose
      Fixed Frame: imu_link
      Arrow Length: 0.3
    - Class: rviz_default_plugins/Path
      Enabled: true
      Name: IMU_Trajectory
      Topic: /imu/trajectory
      Fixed Frame: odom
      Line Style: Lines
      Color: 255; 255; 0
  Global Options:
    Fixed Frame: odom
```

### 自定义配置文件路径

```bash
rviz2 -d ~/rviz_config/imu_display.rviz
```

---

## 常见错误排查

| 错误现象 | 原因 | 解决方案 |
|---------|------|---------|
| 无数据显示 | 话题名称不匹配 | `ros2 topic list` 确认话题名，修改 RViz 中的 Topic |
| 坐标架不移动 | Fixed Frame 设置错误 | 检查 `frame_id`，确保 Fixed Frame 一致 |
| 位移漂移严重 | IMU 零偏未校准 | 添加卡尔曼滤波或结合其他传感器（GPS/视觉） |
| 显示卡顿 | 发布频率过高 | 降低发布频率或启用 Decimation（降采样） |
| rviz_imu_plugin 不显示 | 插件未安装或版本不匹配 | `dpkg -l | grep rviz-imu-plugin` 确认安装 |
| 坐标系报错 "No transform" | TF 树不完整 | 发布 static_transform 或确保 IMU 到 odom 的 TF 存在 |

---

## 进阶优化

### 1. 减少漂移：卡尔曼滤波

```python
# 使用 robot_localization 包
sudo apt install ros-$ROS_DISTRO-robot-localization
```

配置 `ekf.yaml` 融合 IMU + 里程计数据，减少积分漂移。

### 2. 只显示特定方向位移

```python
# 只关注 X 方向（前进方向）
position_x += velocity_x * dt  # 忽略 Y 和 Z
```

### 3. 添加参考坐标系

```bash
# 发布 IMU 到 odom 的静态变换
ros2 run tf2_ros static_transform_publisher 0 0 0 0 0 0 odom imu_link
```

---

## 总结

| 需求        | 方案        | 关键工具                       |
| --------- | --------- | -------------------------- |
| 显示 RPY 转角 | IMU 坐标架显示 | rviz_imu_plugin::Imu       |
| 显示朝向箭头    | Pose 显示   | rviz_default_plugins::Pose |
| 显示位移轨迹    | Path 显示   | rviz_default_plugins::Path |
| 减少漂移      | 卡尔曼滤波     | robot_localization         |

**推荐工作流**：
1. 安装 `rviz-imu-plugin`
2. 配置 Fixed Frame 为 IMU 的 `frame_id`
3. 添加 Imu 显示查看 RPY 转角
4. 运行位移节点 + 添加 Path 显示
5. 根据实际效果调优滤波参数
