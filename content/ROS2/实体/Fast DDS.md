---
type: entity
area: ros2
tags:
  - dds
  - middleware
  - fast-dds
  - fast-rtps
  - eprosima
  - rmw
sources:
  - ros2-design-ros-on-dds
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/IAUQdQmqZoyv9ExCWJMcX68CnMd
---

# Fast DDS (Fast RTPS)

> Fast DDS（原名 Fast RTPS）是 eProsima 开发的 DDS 实现，是 ROS2 的默认中间件层。

## 基本信息

| 属性 | 值 |
|------|-----|
| **名称** | Fast DDS（Fast RTPS） |
| **开发者** | eProsima |
| **许可证** | Apache 2.0 |
| **语言** | C++ |
| **ROS2 中的包名** | rmw_fastrtps_cpp |
| **状态** | ROS2 默认 RMW 实现 |

## 核心特性

### 发现机制

- **分布式发现**：默认使用分布式发现系统，无需中心节点
- **简单发现协议 (SDP)**：参与者自动发现彼此
- **静态发现**：支持预配置的发现信息，加速启动

### 传输支持

| 传输 | 说明 |
|------|------|
| **UDPv4** | 默认传输，支持多播 |
| **UDPv6** | IPv6 支持 |
| **TCPv4** | 可靠的 TCP 传输 |
| **TCPv6** | IPv6 TCP 传输 |
| **共享内存** | 同一机器进程间传输（与进程内通信配合） |
| **数据共享** | 零拷贝发布-订阅 |

### QoS 支持

Fast DDS 完整支持 DDS 规范定义的 QoS 策略：

| QoS | 说明 |
|-----|------|
| **Reliability** | Reliable / Best Effort |
| **Durability** | Volatile / Transient Local / Transient / Persistent |
| **History** | Keep Last (N) / Keep All |
| **Deadline** | 消息发布/读取截止时间 |
| **Liveliness** | Automatic / Manual by Topic / Manual by Participant |
| **Lifespan** | 消息有效期 |
| **Latency Budget** | 延迟预算 |
| **Transport Priority** | 传输优先级 |
| **Ownership** | Shared / Exclusive |
| **Partition** | 逻辑分区 |
| **Presentation** | Coherent Access / Ordered Access / Group Presentation |

### DDS-Security 支持

- 身份验证 (Authentication)
- 访问控制 (Access Control)
- 加密 (Cryptographic)
- 日志 (Logging)
- 数据标记 (Data Tagging)

### Content Filtered Topics

- 支持基于内容的订阅过滤
- 可配置过滤表达式
- 运行时修改过滤器

## 在 ROS2 中的使用

### 配置默认 RMW

```bash
# 设置 Fast DDS 为默认 RMW
export RMW_IMPLEMENTATION=rmw_fastrtps_cpp
```

### XML 配置文件

Fast DDS 支持通过 XML 文件进行详细配置：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<profiles xmlns="http://www.eprosima.com">
    <participant profile_name="default_profile" is_default_profile="true">
        <rtps>
            <userTransports>
                <transport_id>udp_transport</transport_id>
            </userTransports>
            <useBuiltinTransports>false</useBuiltinTransports>
        </rtps>
    </participant>
</profiles>
```

使用环境变量指定配置文件：

```bash
export FASTRTPS_DEFAULT_PROFILES_FILE=/path/to/config.xml
```

### 环境变量

| 变量 | 说明 |
|------|------|
| `FASTRTPS_DEFAULT_PROFILES_FILE` | 默认 XML 配置文件路径 |
| `RMW_FASTRTPS_USE_QOS_FROM_FILE` | 从文件读取 QoS 设置 |

## 性能特点

### 优势

- **低延迟**：优化的 UDP 传输
- **高吞吐量**：支持大消息传输
- **零拷贝**：数据共享发布-订阅
- **实时性**：支持实时调度配置

### 已知限制

- **内存开销**：进程内通信时内存使用随订阅者数量增长
- **大消息**：传输大消息时需要适当配置缓冲区

## 与其他 DDS 实现的比较

| 特性 | Fast DDS | CycloneDDS | Connext DDS |
|------|----------|------------|-------------|
| **许可证** | Apache 2.0 | Eclipse | 商业/社区 |
| **默认 RMW** | ✓ | ✗ | ✗ |
| **内存占用** | 中等 | 低 | 高 |
| **性能** | 高 | 高 | 高 |
| **配置复杂度** | 中等 | 简单 | 复杂 |
| **DDS-Security** | ✓ | ✓ | ✓ |
| **Content Filter** | ✓ | ✗ | ✓ |

## 与其他概念的关系

- [[DDS 中间件]] - Fast DDS 是 DDS 规范的具体实现
- [[RMW (ROS Middleware)]] - rmw_fastrtps_cpp 是 Fast DDS 的 ROS2 封装
- [[QoS 服务质量]] - Fast DDS 完整支持 DDS QoS
- [[安全 SROS2]] - Fast DDS 支持 DDS-Security
- [[内容过滤话题]] - Fast DDS 支持 ContentFilteredTopic

## 参考资源

- [eProsima Fast DDS](https://www.eprosima.com/index.php/products-all/eprosima-fast-dds)
- [Fast DDS Documentation](https://fast-dds.docs.eprosima.com/)
- [ROS2 Design - ROS on DDS](https://design.ros2.org/articles/ros_on_dds.html)
