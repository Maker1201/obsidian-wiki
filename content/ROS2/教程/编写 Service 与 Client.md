---
type: tutorial
area: ros2
tags:
  - ros2
  - service
  - client
  - synchronous
sources:
  - ROS2 Jazzy 官方文档 - Writing Simple Service/Client
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/OcpbduJfboIxSbxs9cqcDEpKnbh
---

# 编写 Service 与 Client

## 目标

学习实现服务通信：客户端发送请求，服务端返回响应。

## 前置条件

- 已完成 [[创建 ROS2 包 (Python/C++)]]

## Python 实现

### 1. 定义服务文件

在 `my_interfaces/srv/` 目录下创建：

```
# srv/AddTwoInts.srv
int64 a
int64 b
---
int64 sum
```

### 2. 配置 CMakeLists.txt（接口包）

```cmake
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "srv/AddTwoInts.srv"
)
```

### 3. 服务端节点

```python
# my_py_package/my_py_package/service_server.py
import rclpy
from rclpy.node import Node
from my_interfaces.srv import AddTwoInts

class AddTwoIntsServer(Node):
    def __init__(self):
        super().__init__('add_two_ints_server')

        # 创建服务（服务名，回调函数）
        self.srv = self.create_service(
            AddTwoInts,
            'add_two_ints',
            self.add_two_ints_callback)

        self.get_logger().info('服务 add_two_ints 已就绪')

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(
            f'请求: a={request.a}, b={request.b}')
        self.get_logger().info(
            f'响应: sum={response.sum}')
        return response

def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsServer()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### 4. 客户端节点

```python
# my_py_package/my_py_package/service_client.py
import sys
import rclpy
from rclpy.node import Node
from my_interfaces.srv import AddTwoInts
from functools import partial

class AddTwoIntsClient(Node):
    def __init__(self):
        super().__init__('add_two_ints_client')
        self.client = self.create_client(AddTwoInts, 'add_two_ints')

        # 等待服务可用
        while not self.client.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('等待服务...')

        self.get_logger().info('服务已找到')

    def send_request(self, a, b):
        request = AddTwoInts.Request()
        request.a = a
        request.b = b

        # 异步调用
        future = self.client.call_async(request)
        future.add_done_callback(
            partial(self.response_callback, a=a, b=b))

    def response_callback(self, future, a, b):
        try:
            response = future.result()
            self.get_logger().info(
                f'{a} + {b} = {response.sum}')
        except Exception as e:
            self.get_logger().error(f'调用失败: {e}')

def main(args=None):
    rclpy.init(args=args)

    client = AddTwoIntsClient()

    # 发送请求
    if len(sys.argv) == 3:
        a = int(sys.argv[1])
        b = int(sys.argv[2])
    else:
        a, b = 2, 3

    client.send_request(a, b)

    rclpy.spin(client)
    client.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## C++ 实现

### 1. 服务端节点

```cpp
// src/service_server.cpp
#include "rclcpp/rclcpp.hpp"
#include "my_interfaces/srv/add_two_ints.hpp"

#include <memory>

void add(const std::shared_ptr<my_interfaces::srv::AddTwoInts::Request> request,
         std::shared_ptr<my_interfaces::srv::AddTwoInts::Response> response) {
    response->sum = request->a + request->b;
    RCLCPP_INFO(rclcpp::get_logger("rclcpp"),
                "请求: a=%ld, b=%ld", request->a, request->b);
    RCLCPP_INFO(rclcpp::get_logger("rclcpp"),
                "响应: sum=%ld", response->sum);
}

int main(int argc, char **argv) {
    rclcpp::init(argc, argv);

    std::shared_ptr<rclcpp::Node> node =
        rclcpp::Node::make_shared("add_two_ints_server");

    rclcpp::Service<my_interfaces::srv::AddTwoInts>::SharedPtr service =
        node->create_service<my_interfaces::srv::AddTwoInts>(
            "add_two_ints", &add);

    RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "服务 add_two_ints 已就绪");

    rclcpp::spin(node);
    rclcpp::shutdown();
    return 0;
}
```

### 2. 客户端节点

```cpp
// src/service_client.cpp
#include "rclcpp/rclcpp.hpp"
#include "my_interfaces/srv/add_two_ints.hpp"

#include <chrono>
#include <cstdlib>
#include <memory>

using namespace std::chrono_literals;

int main(int argc, char **argv) {
    rclcpp::init(argc, argv);

    if (argc != 3) {
        RCLCPP_INFO(rclcpp::get_logger("rclcpp"),
                    "用法: service_client A B");
        return 1;
    }

    std::shared_ptr<rclcpp::Node> node =
        rclcpp::Node::make_shared("add_two_ints_client");

    rclcpp::Client<my_interfaces::srv::AddTwoInts>::SharedPtr client =
        node->create_client<my_interfaces::srv::AddTwoInts>("add_two_ints");

    auto request = std::make_shared<my_interfaces::srv::AddTwoInts::Request>();
    request->a = atoll(argv[1]);
    request->b = atoll(argv[2]);

    // 等待服务
    while (!client->wait_for_service(1s)) {
        if (!rclcpp::ok()) {
            RCLCPP_ERROR(rclcpp::get_logger("rclcpp"),
                         "等待被中断");
            return 0;
        }
        RCLCPP_INFO(rclcpp::get_logger("rclcpp"),
                    "等待服务...");
    }

    // 异步调用
    auto result_future = client->async_send_request(request);

    // 等待响应
    if (rclcpp::spin_until_future_complete(node, result_future) ==
        rclcpp::FutureReturnCode::SUCCESS) {
        RCLCPP_INFO(rclcpp::get_logger("rclcpp"),
                    "结果: %ld", result_future.get()->sum);
    } else {
        RCLCPP_ERROR(rclcpp::get_logger("rclcpp"),
                     "调用失败");
    }

    rclcpp::shutdown();
    return 0;
}
```

## CMakeLists.txt 配置

```cmake
# 查找接口包
find_package(my_interfaces REQUIRED)

# 服务端
add_executable(service_server src/service_server.cpp)
ament_target_dependencies(service_server rclcpp my_interfaces)

# 客户端
add_executable(service_client src/service_client.cpp)
ament_target_dependencies(service_client rclcpp my_interfaces)

# 安装
install(TARGETS
  service_server service_client
  DESTINATION lib/${PROJECT_NAME}
)
```

## 构建与运行

```bash
cd ~/ros2_ws

# 构建接口包
colcon build --packages-select my_interfaces

# 构建使用接口的包
colcon build --packages-select my_py_package my_cpp_package

source install/setup.bash

# 运行服务端
ros2 run my_py_package service_server

# 另开终端运行客户端
ros2 run my_py_package service_client 2 3

# 命令行调用服务
ros2 service call /add_two_ints my_interfaces/srv/AddTwoInts "{a: 5, b: 7}"
```

## 使用内置服务类型

ROS2 提供常用内置服务：

```python
from std_srvs.srv import SetBool, Trigger, Empty

# SetBool: 设置布尔值
# Trigger: 触发动作（无请求参数）
# Empty:   无参数无返回
```

## 相关页面

- [[服务]] — 服务通信概念详解
- [[编写 Publisher 与 Subscriber]] — 异步通信教程
- [[编写 Action Server 与 Client]] — 长任务通信教程
