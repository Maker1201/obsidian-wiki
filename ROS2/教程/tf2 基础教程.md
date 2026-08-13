---
type: tutorial
area: ros2
tags:
  - ros2
  - tf2
  - transform
  - coordinate
sources:
  - ROS2 Jazzy 官方文档 - tf2 Tutorials
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Ws5od5C2uoJIStx5MCacI1ZLnvd
---

# tf2 基础教程

## 目标

学习使用 tf2 广播和监听坐标变换。

## 前置条件

- 已完成 [[创建 ROS2 包 (Python/C++)]]
- 理解 [[tf2 变换库]] 概念

## 安装

```bash
sudo apt install ros-jazzy-tf2-tools ros-jazzy-tf-transformations
```

## 广播器 (Broadcaster)

### Python 实现

```python
# my_py_package/my_py_package/tf2_broadcaster.py
import rclpy
from rclpy.node import Node
from tf2_ros import TransformBroadcaster
from geometry_msgs.msg import TransformStamped
from tf_transformations import quaternion_from_euler
import math

class DynamicFrameBroadcaster(Node):
    def __init__(self):
        super().__init__('dynamic_frame_broadcaster')
        self.broadcaster = TransformBroadcaster(self)
        self.timer = self.create_timer(0.1, self.broadcast_timer_callback)
        self.t = 0.0

    def broadcast_timer_callback(self):
        # 创建变换消息
        t = TransformStamped()
        t.header.stamp = self.get_clock().now().to_msg()
        t.header.frame_id = 'turtle1'
        t.child_frame_id = 'carrot'

        # 计算旋转位置
        self.t += 0.1
        t.transform.translation.x = math.sin(self.t) * 2.0
        t.transform.translation.y = math.cos(self.t) * 2.0
        t.transform.translation.z = 0.0

        # 计算朝向（始终朝向原点）
        quat = quaternion_from_euler(0, 0, self.t + math.pi)
        t.transform.rotation.x = quat[0]
        t.transform.rotation.y = quat[1]
        t.transform.rotation.z = quat[2]
        t.transform.rotation.w = quat[3]

        # 广播变换
        self.broadcaster.sendTransform(t)

def main(args=None):
    rclpy.init(args=args)
    node = DynamicFrameBroadcaster()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### C++ 实现

```cpp
// src/tf2_broadcaster.cpp
#include <chrono>
#include <functional>
#include <memory>
#include <string>

#include "rclcpp/rclcpp.hpp"
#include "geometry_msgs/msg/transform_stamped.hpp"
#include "tf2/LinearMath/Quaternion.h"
#include "tf2_ros/transform_broadcaster.h"

using namespace std::chrono_literals;

class FrameBroadcaster : public rclcpp::Node {
public:
    FrameBroadcaster() : Node("frame_broadcaster"), x_(0.0) {
        tf_broadcaster_ = std::make_unique<tf2_ros::TransformBroadcaster>(*this);
        timer_ = this->create_wall_timer(
            100ms, std::bind(&FrameBroadcaster::broadcast_timer_callback, this));
    }

private:
    void broadcast_timer_callback() {
        geometry_msgs::msg::TransformStamped t;

        t.header.stamp = this->get_clock().now();
        t.header.frame_id = "world";
        t.child_frame_id = "turtle";
        t.transform.translation.x = cos(x_) * 2.0;
        t.transform.translation.y = sin(x_) * 2.0;
        t.transform.translation.z = 0.0;

        tf2::Quaternion q;
        q.setRPY(0, 0, x_);
        t.transform.rotation.x = q.x();
        t.transform.rotation.y = q.y();
        t.transform.rotation.z = q.z();
        t.transform.rotation.w = q.w();

        tf_broadcaster_->sendTransform(t);

        x_ += 0.1;
    }

    std::unique_ptr<tf2_ros::TransformBroadcaster> tf_broadcaster_;
    rclcpp::TimerBase::SharedPtr timer_;
    double x_;
};

int main(int argc, char *argv[]) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<FrameBroadcaster>());
    rclcpp::shutdown();
    return 0;
}
```

## 静态变换广播器

### Python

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
        t.transform.translation.y = 0.0
        t.transform.translation.z = 0.2
        t.transform.rotation.w = 1.0
        self.broadcaster.sendTransform(t)
```

### Launch 文件

```python
Node(
    package='tf2_ros',
    executable='static_transform_publisher',
    arguments=['0.1', '0', '0.2', '0', '0', '0', 'base_link', 'laser']
)
```

## 监听器 (Listener)

### Python 实现

```python
# my_py_package/my_py_package/tf2_listener.py
import rclpy
from rclpy.node import Node
from tf2_ros import TransformException
from tf2_ros.buffer import Buffer
from tf2_ros.transform_listener import TransformListener
from geometry_msgs.msg import TransformStamped, Twist

class FrameListener(Node):
    def __init__(self):
        super().__init__('frame_listener')

        # 创建 TF Buffer 和 Listener
        self.tf_buffer = Buffer()
        self.tf_listener = TransformListener(self.tf_buffer, self)

        # 创建发布者
        self.publisher = self.create_publisher(Twist, 'turtle2/cmd_vel', 1)

        # 定时查询变换
        self.timer = self.create_timer(0.1, self.on_timer)

    def on_timer(self):
        try:
            # 查询变换（目标坐标系，源坐标系，时间）
            now = rclpy.time.Time()
            trans = self.tf_buffer.lookup_transform(
                'turtle2', 'carrot', now)
        except TransformException as ex:
            self.get_logger().info(
                f'无法获取变换: {ex}')
            return

        # 计算速度指令
        msg = Twist()
        scale_rotation_rate = 1.0
        msg.angular.z = scale_rotation_rate * math.atan2(
            trans.transform.translation.y,
            trans.transform.translation.x)

        scale_forward_speed = 0.5
        msg.linear.x = scale_forward_speed * math.sqrt(
            math.pow(trans.transform.translation.x, 2) +
            math.pow(trans.transform.translation.y, 2))

        self.publisher.publish(msg)

def main(args=None):
    rclpy.init(args=args)
    node = FrameListener()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### C++ 实现

```cpp
// src/tf2_listener.cpp
#include <chrono>
#include <memory>

#include "geometry_msgs/msg/transform_stamped.hpp"
#include "geometry_msgs/msg/twist.hpp"
#include "rclcpp/rclcpp.hpp"
#include "tf2/exceptions.h"
#include "tf2_ros/transform_listener.h"
#include "tf2_ros/buffer.h"

using namespace std::chrono_literals;

class FrameListener : public rclcpp::Node {
public:
    FrameListener() : Node("frame_listener") {
        tf_buffer_ = std::make_unique<tf2_ros::Buffer>(this->get_clock());
        tf_listener_ = std::make_shared<tf2_ros::TransformListener>(*tf_buffer_);

        publisher_ = this->create_publisher<geometry_msgs::msg::Twist>(
            "turtle2/cmd_vel", 1);

        timer_ = this->create_wall_timer(
            100ms, std::bind(&FrameListener::on_timer, this));
    }

private:
    void on_timer() {
        std::string to_frame_rel = "carrot";
        std::string from_frame_rel = "turtle2";

        try {
            geometry_msgs::msg::TransformStamped t = tf_buffer_->lookupTransform(
                to_frame_rel, from_frame_rel,
                tf2::TimePointZero);

            geometry_msgs::msg::Twist msg;
            msg.angular.z = 1.0 * atan2(
                t.transform.translation.y,
                t.transform.translation.x);
            msg.linear.x = 0.5 * sqrt(
                pow(t.transform.translation.x, 2) +
                pow(t.transform.translation.y, 2));

            publisher_->publish(msg);
        } catch (tf2::TransformException &ex) {
            RCLCPP_INFO(this->get_logger(), "无法获取变换: %s", ex.what());
        }
    }

    std::unique_ptr<tf2_ros::Buffer> tf_buffer_;
    std::shared_ptr<tf2_ros::TransformListener> tf_listener_;
    rclcpp::Publisher<geometry_msgs::msg::Twist>::SharedPtr publisher_;
    rclcpp::TimerBase::SharedPtr timer_;
};

int main(int argc, char *argv[]) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<FrameListener>());
    rclcpp::shutdown();
    return 0;
}
```

## 使用 tf2::doTransform

将消息从一个坐标系转换到