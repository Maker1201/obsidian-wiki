---
type: tutorial
area: ros2
tags:
  - ros2
  - publisher
  - subscriber
  - topic
  - communication
sources:
  - ROS2 Jazzy 官方文档 - Writing Simple Publisher/Subscriber
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/WLavdRiwYoJbMJxr4LJcHVWVn5c
---

# 编写 Publisher 与 Subscriber

## 目标

学习实现话题通信：一个节点发布数据，另一个节点订阅接收。

## 前置条件

- 已完成 [[创建 ROS2 包 (Python/C++)]]
- 已创建包 `my_cpp_package` 或 `my_py_package`

## Python 实现

### 1. 发布者节点

```python
# my_py_package/my_py_package/publisher.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String
from geometry_msgs.msg import Pose

class MinimalPublisher(Node):
    def __init__(self):
        super().__init__('minimal_publisher')

        # 创建发布者（话题名，QoS）
        self.publisher_string = self.create_publisher(String, 'topic_string', 10)
        self.publisher_pose = self.create_publisher(Pose, 'topic_pose', 10)

        # 创建定时器（周期，回调函数）
        self.timer = self.create_timer(0.5, self.timer_callback)

        self.count = 0
        self.get_logger().info('发布者节点已启动')

    def timer_callback(self):
        # 发布 String 消息
        msg_string = String()
        msg_string.data = f'Hello: {self.count}'
        self.publisher_string.publish(msg_string)
        self.get_logger().info(f'发布: {msg_string.data}')

        # 发布 Pose 消息
        msg_pose = Pose()
        msg_pose.position.x = float(self.count)
        msg_pose.position.y = 1.0
        msg_pose.position.z = 0.0
        msg_pose.orientation.w = 1.0
        self.publisher_pose.publish(msg_pose)

        self.count += 1

def main(args=None):
    rclpy.init(args=args)
    node = MinimalPublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### 2. 订阅者节点

```python
# my_py_package/my_py_package/subscriber.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')

        # 创建订阅者（话题名，回调函数，QoS）
        self.subscription = self.create_subscription(
            String,
            'topic_string',
            self.listener_callback,
            10)

        self.subscription  # 避免未使用警告

        self.get_logger().info('订阅者节点已启动')

    def listener_callback(self, msg):
        self.get_logger().info(f'收到: {msg.data}')

def main(args=None):
    rclpy.init(args=args)
    node = MinimalSubscriber()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### 3. 注册入口点

```python
# setup.py
entry_points={
    'console_scripts': [
        'publisher = my_py_package.publisher:main',
        'subscriber = my_py_package.subscriber:main',
    ],
},
```

## C++ 实现

### 1. 发布者节点

```cpp
// src/publisher.cpp
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

using namespace std::chrono_literals;

class MinimalPublisher : public rclcpp::Node {
public:
    MinimalPublisher() : Node("minimal_publisher"), count_(0) {
        // 创建发布者
        publisher_ = this->create_publisher<std_msgs::msg::String>("topic_string", 10);

        // 创建定时器
        timer_ = this->create_wall_timer(
            500ms,
            std::bind(&MinimalPublisher::timer_callback, this));

        RCLCPP_INFO(this->get_logger(), "发布者节点已启动");
    }

private:
    void timer_callback() {
        auto message = std_msgs::msg::String();
        message.data = "Hello: " + std::to_string(count_++);
        RCLCPP_INFO(this->get_logger(), "发布: '%s'", message.data.c_str());
        publisher_->publish(message);
    }

    rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;
    rclcpp::TimerBase::SharedPtr timer_;
    size_t count_;
};

int main(int argc, char * argv[]) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<MinimalPublisher>());
    rclcpp::shutdown();
    return 0;
}
```

### 2. 订阅者节点

```cpp
// src/subscriber.cpp
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

class MinimalSubscriber : public rclcpp::Node {
public:
    MinimalSubscriber() : Node("minimal_subscriber") {
        // 创建订阅者
        subscription_ = this->create_subscription<std_msgs::msg::String>(
            "topic_string", 10,
            std::bind(&MinimalSubscriber::topic_callback, this, std::placeholders::_1));

        RCLCPP_INFO(this->get_logger(), "订阅者节点已启动");
    }

private:
    void topic_callback(const std_msgs::msg::String & msg) const {
        RCLCPP_INFO(this->get_logger(), "收到: '%s'", msg.data.c_str());
    }

    rclcpp::Subscription<std_msgs::msg::String>::SharedPtr subscription_;
};

int main(int argc, char * argv[]) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<MinimalSubscriber>());
    rclcpp::shutdown();
    return 0;
}
```

### 3. 注册 CMakeLists.txt

```cmake
# 添加可执行文件
add_executable(publisher src/publisher.cpp)
ament_target_dependencies(publisher rclcpp std_msgs)

add_executable(subscriber src/subscriber.cpp)
ament_target_dependencies(subscriber rclcpp std_msgs)

# 安装目标
install(TARGETS
  publisher subscriber
  DESTINATION lib/${PROJECT_NAME}
)
```

## 使用自定义消息

### 1. 创建自定义消息包

```bash
ros2 pkg create --build-type ament_cmake my_interfaces
cd my_interfaces
mkdir msg
```

### 2. 定义消息文件

```
# msg/MyMessage.msg
string name
int32 count
float64[] data
geometry_msgs/Pose pose
```

### 3. 配置 CMakeLists.txt

```cmake
find_package(rosidl_default_generators REQUIRED)
find_package(geometry_msgs REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/MyMessage.msg"
  DEPENDENCIES geometry_msgs
)
```

### 4. 在代码中使用

```python
from my_interfaces.msg import MyMessage

msg = MyMessage()
msg.name = "test"
msg.count = 42
msg.data = [1.0, 2.0, 3.0]
```

## 构建与运行

```bash
cd ~/ros2_ws

# 构建
colcon build --packages-select my_py_package my_cpp_package
source install/setup.bash

# 运行发布者
ros2 run my_py_package publisher

# 另开终端运行订阅者
ros2 run my_py_package subscriber

# 验证通信
ros2 topic list
ros2 topic echo /topic_string
ros2 topic hz /topic_string
```

## 常见问题

### 问题：订阅者收不到消息

- 检查话题名称是否一致
- 检查 QoS 是否兼容
- 检查命名空间

### 问题：消息类型不匹配

```bash
# 查看话题类型
ros2 topic type /topic_string
```

## 相关页面

- [[话题]] — 话题通信概念详解
- [[QoS 服务质量]] — 通信质量配置
- [[编写 Service 与 Client]] — 同步通信教程
