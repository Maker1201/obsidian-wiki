---
type: concept
area: ros2
tags:
  - ros2
  - qos
  - quality-of-service
  - reliability
sources:
  - ROS2 Jazzy 官方文档 Concepts
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/SWmWdP7tro8iKSx559CcnbYEnNe
---

# QoS 服务质量 (Quality of Service)

## 定义

QoS（Quality of Service）是 ROS2 中定义通信**可靠性、持久性、历史深度**等策略的集合，通过 [[DDS 中间件]] 实现。

> **设计哲学**：不同应用场景对通信质量有不同要求（传感器数据可丢包、控制指令必须可靠），QoS 提供细粒度的通信策略配置。

## QoS 策略

### 1. Reliability（可靠性）

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| **RELIABLE** | 确保消息必达，自动重传 | 控制指令、配置数据 |
| **BEST_EFFORT** | 尽力而为，允许丢包 | 高频传感器数据 |

### 2. Durability（持久性）

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| **TRANSIENT_LOCAL** | 为晚加入的订阅者保留最后 N 消息 | TF 变换、静态地图 |
| **VOLATILE** | 不保留历史消息 | 实时传感器数据 |

### 3. History（历史深度）

| 策略 | 说明 |
|------|------|
| **KEEP_LAST(N)** | 保留最后 N 条消息 |
| **KEEP_ALL** | 保留所有消息（受资源限制） |

### 4. Deadline（截止时间）

- 消息发布的最大间隔
- 超时触发回调

### 5. Lifespan（生命周期）

- 消息的最大有效期
- 过期消息自动丢弃

### 6. Liveliness（活跃度）

| 策略 | 说明 |
|------|------|
| **AUTOMATIC** | 系统自动确认节点活跃 |
| **MANUAL_BY_TOPIC** | 需手动确认话题活跃 |

## 预设 QoS Profile

ROS2 提供常用预设配置：

| Profile | Reliability | Durability | History | 适用场景 |
|---------|-------------|------------|---------|----------|
| **sensor_data** | BEST_EFFORT | VOLATILE | KEEP_LAST(5) | 传感器数据 |
| **parameters** | RELIABLE | VOLATILE | KEEP_LAST(1000) | 参数事件 |
| **services_default** | RELIABLE | VOLATILE | KEEP_LAST(10) | 服务通信 |
| **parameter_events** | RELIABLE | VOLATILE | KEEP_LAST(1000) | 参数变化事件 |
| **system_default** | RELIABLE | VOLATILE | KEEP_LAST(10) | 系统默认 |
| **tf** | RELIABLE | TRANSIENT_LOCAL | KEEP_LAST(100) | TF 变换 |

## 代码示例

### Python 使用 QoS

```python
import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy, DurabilityPolicy, HistoryPolicy

class QosNode(Node):
    def __init__(self):
        super().__init__('qos_node')

        # 使用预设 Profile
        sensor_qos = QoSProfile(
            reliability=ReliabilityPolicy.BEST_EFFORT,
            durability=DurabilityPolicy.VOLATILE,
            history=HistoryPolicy.KEEP_LAST,
            depth=5
        )

        # 创建带 QoS 的发布者
        self.publisher = self.create_publisher(
            String, 'topic', sensor_qos
        )

        # 创建带 QoS 的订阅者
        self.subscription = self.create_subscription(
            String, 'topic', self.callback, sensor_qos
        )
```

### C++ 使用 QoS

```cpp
#include "rclcpp/rclcpp.hpp"
#include "rclcpp/qos.hpp"

class QosNode : public rclcpp::Node {
public:
    QosNode() : Node("qos_node") {
        // 自定义 QoS
        rclcpp::QoS qos(10);  // history depth
        qos.reliability(RMW_QOS_POLICY_RELIABILITY_BEST_EFFORT);
        qos.durability(RMW_QOS_POLICY_DURABILITY_VOLATILE);

        // 创建发布者
        publisher_ = this->create_publisher<std_msgs::msg::String>("topic", qos);

        // 创建订阅者
        subscription_ = this->create_subscription<std_msgs::msg::String>(
            "topic", qos,
            std::bind(&QosNode::callback, this, std::placeholders::_1));
    }

private:
    void callback(const std_msgs::msg::String::SharedPtr msg) {
        RCLCPP_INFO(this->get_logger(), "收到: '%s'", msg->data.c_str());
    }

    rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;
    rclcpp::Subscription<std_msgs::msg::String>::SharedPtr subscription_;
};
```

## QoS 兼容性

发布者和订阅者的 QoS 必须**兼容**才能建立通信：

| 发布者 \ 订阅者 | RELIABLE | BEST_EFFORT |
|-----------------|----------|-------------|
| **RELIABLE** | ✅ 兼容 | ✅ 兼容 |
| **BEST_EFFORT** | ❌ 不兼容 | ✅ 兼容 |

| 发布者 \ 订阅者 | TRANSIENT_LOCAL | VOLATILE |
|-----------------|-----------------|----------|
| **TRANSIENT_LOCAL** | ✅ 兼容 | ✅ 兼容 |
| **VOLATILE** | ❌ 不兼容 | ✅ 兼容 |

## CLI 操作

```bash
# 查看话题的 QoS 配置
ros2 topic info /topic_name --verbose

# 查看 QoS 兼容性
ros2 topic echo /topic_name --qos-profile sensor_data
```

## 相关概念

- [[DDS 中间件]] — QoS 的底层实现
- [[话题]] — QoS 的应用对象
- [[服务]] — 服务也有 QoS 配置
- [[节点]] — QoS 的配置主体
