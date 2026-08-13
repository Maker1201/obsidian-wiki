---
type: tutorial
area: ros2
tags:
  - ros2
  - package
  - ament
  - build
sources:
  - ROS2 Jazzy 官方文档 - Tutorials
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/XkOPd3n2moNynpxVlPPco1OHn1d
---

# 创建 ROS2 包 (Python/C++)

## 目标

学习使用 `ros2 pkg create` 创建 Python 和 C++ 包，理解包结构和构建配置。

## 前置条件

- 已完成 [[ROS2 安装与环境配置]]
- 已创建 [[工作空间]] `~/ros2_ws/src`

## 创建 C++ 包

### 1. 使用 ros2 pkg create

```bash
cd ~/ros2_ws/src

# 创建 C++ 包
ros2 pkg create --build-type ament_cmake \
  --license Apache-2.0 \
  my_cpp_package \
  --dependencies rclcpp std_msgs geometry_msgs

# 目录结构
my_cpp_package/
├── CMakeLists.txt
├── include/my_cpp_package/
├── package.xml
└── src/
```

### 2. 编辑 package.xml

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd"?>
<package format="3">
  <name>my_cpp_package</name>
  <version>0.1.0</version>
  <description>我的 C++ ROS2 包</description>
  <maintainer email="user@example.com">User</maintainer>
  <license>Apache-2.0</license>

  <buildtool_depend>ament_cmake</buildtool_depend>

  <depend>rclcpp</depend>
  <depend>std_msgs</depend>
  <depend>geometry_msgs</depend>

  <test_depend>ament_lint_auto</test_depend>
  <test_depend>ament_lint_common</test_depend>

  <export>
    <build_type>ament_cmake</build_type>
  </export>
</package>
```

### 3. 编辑 CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.8)
project(my_cpp_package)

# C++17 标准
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# 查找依赖
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)

# 添加可执行文件
add_executable(my_node src/my_node.cpp)
ament_target_dependencies(my_node rclcpp std_msgs geometry_msgs)

# 安装目标
install(TARGETS
  my_node
  DESTINATION lib/${PROJECT_NAME}
)

# 安装 launch 和 config 目录
install(DIRECTORY
  launch config
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
```

### 4. 编写节点代码

```cpp
// src/my_node.cpp
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

class MyNode : public rclcpp::Node {
public:
    MyNode() : Node("my_node"), count_(0) {
        // 创建发布者
        publisher_ = this->create_publisher<std_msgs::msg::String>("chatter", 10);

        // 创建定时器
        timer_ = this->create_wall_timer(
            std::chrono::seconds(1),
            std::bind(&MyNode::timer_callback, this));

        RCLCPP_INFO(this->get_logger(), "节点已启动");
    }

private:
    void timer_callback() {
        auto message = std_msgs::msg::String();
        message.data = "Hello World: " + std::to_string(count_++);
        RCLCPP_INFO(this->get_logger(), "发布: '%s'", message.data.c_str());
        publisher_->publish(message);
    }

    rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;
    rclcpp::TimerBase::SharedPtr timer_;
    size_t count_;
};

int main(int argc, char * argv[]) {
    rclcpp::init(argc, argv);
    rclcpp::spin(std::make_shared<MyNode>());
    rclcpp::shutdown();
    return 0;
}
```

## 创建 Python 包

### 1. 使用 ros2 pkg create

```bash
cd ~/ros2_ws/src

# 创建 Python 包
ros2 pkg create --build-type ament_python \
  --license Apache-2.0 \
  my_py_package \
  --dependencies rclpy std_msgs

# 目录结构
my_py_package/
├── my_py_package/
│   └── __init__.py
├── package.xml
├── resource/my_py_package
├── setup.cfg
├── setup.py
└── test/
```

### 2. 编辑 package.xml

```xml
<?xml version="1.0"?>
<?xml-model href="http://download.ros.org/schema/package_format3.xsd"?>
<package format="3">
  <name>my_py_package</name>
  <version>0.1.0</version>
  <description>我的 Python ROS2 包</description>
  <maintainer email="user@example.com">User</maintainer>
  <license>Apache-2.0</license>

  <buildtool_depend>ament_python</buildtool_depend>

  <depend>rclpy</depend>
  <depend>std_msgs</depend>

  <test_depend>ament_copyright</test_depend>
  <test_depend>ament_flake8</test_depend>
  <test_depend>ament_pep257</test_depend>
  <test_depend>python3-pytest</test_depend>

  <export>
    <build_type>ament_python</build_type>
  </export>
</package>
```

### 3. 编辑 setup.py

```python
from setuptools import setup, find_packages
import os
from glob import glob

package_name = 'my_py_package'

setup(
    name=package_name,
    version='0.1.0',
    packages=find_packages(exclude=['test']),
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),
        ('share/' + package_name, ['package.xml']),
        (os.path.join('share', package_name, 'launch'),
            glob('launch/*.launch.py')),
        (os.path.join('share', package_name, 'config'),
            glob('config/*.yaml')),
    ],
    install_requires=['setuptools'],
    zip_safe=True,
    maintainer='User',
    maintainer_email='user@example.com',
    description='我的 Python ROS2 包',
    license='Apache-2.0',
    tests_require=['pytest'],
    entry_points={
        'console_scripts': [
            'my_node = my_py_package.my_node:main',
        ],
    },
)
```

### 4. 编写节点代码

```python
# my_py_package/my_py_package/my_node.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        self.timer = self.create_timer(1.0, self.timer_callback)
        self.count = 0
        self.get_logger().info('节点已启动')

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World: {self.count}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'发布: "{msg.data}"')
        self.count += 1

def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## 构建包

```bash
cd ~/ros2_ws

# 构建所有包
colcon build

# 构建指定包
colcon build --packages-select my_cpp_package my_py_package

# 符号链接安装（开发模式）
colcon build --symlink-install

# 配置环境
source install/setup.bash
```

## 运行节点

```bash
# C++ 节点
ros2 run my_cpp_package my_node

# Python 节点
ros2 run my_py_package my_node
```

## 包结构对比

| 特性 | ament_cmake (C++) | ament_python (Python) |
|------|-------------------|----------------------|
| 构建工具 | CMake | setuptools |
| 配置文件 | CMakeLists.txt | setup.py + setup.cfg |
| 头文件目录 | include/ | 无 |
| 源码目录 | src/ | 包同名目录 |
| 入口点 | add_executable | entry_points |
| 性能 | 高 | 较低 |

## 相关页面

- [[工作空间]] — 包在工作空间中的位置
- [[节点]] — 包中的可执行单元
- [[编写 Publisher 与 Subscriber]] — 下一步教程
