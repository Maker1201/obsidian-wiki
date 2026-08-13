---
type: concept
area: ros2
tags:
  - ros2
  - dds
  - middleware
  - communication
sources:
  - ROS2 Jazzy 官方文档 Concepts
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Fuj6dlqUcoGqyQxaTkTcRiUwnzf
---

# DDS 中间件 (Data Distribution Service)

## 定义

DDS（Data Distribution Service）是 ROS2 的**底层通信中间件**，提供分布式系统的实时、可靠、自动发现的发布-订阅通信。

> **设计哲学**：ROS2 将通信机制从 ROS1 的自定义协议替换为工业标准 DDS，获得 QoS 感知、自动发现、跨平台互操作等能力。

## 架构层次

```
┌─────────────────────────────────┐
│         ROS2 应用层              │
├─────────────────────────────────┤
│    rclcpp / rclpy (客户端库)     │
├─────────────────────────────────┤
│         rcl (ROS2 客户端库)      │
├─────────────────────────────────┤
│    rmw (中间件抽象层)            │
├─────────────────────────────────┤
│  DDS 实现 (Fast-DDS/Cyclone DDS) │
├─────────────────────────────────┤
│         UDP / TCP 传输           │
└─────────────────────────────────┘
```

## DDS 实现对比

| 实现 | 开发者 | 默认 | 特点 |
|------|--------|------|------|
| **Fast-DDS** (fastrtps) | eProsima | ✅ 是 | 功能丰富，默认集成 |
| **Cyclone DDS** | Eclipse | 否 | 轻量高效，低延迟 |
| **Connext DDS** | RTI | 否 | 商业级，高可靠 |
| **GurumDDS** | GurumNetworks | 否 | 嵌入式优化 |

## 核心机制

### 1. 自动发现

DDS 使用**多播**（Multicast）自动发现网络中的节点和话题：

```
节点启动 → 多播通告 → 其他节点自动发现 → 建立通信
```

### 2. 域 (Domain)

- 同一域内的节点可互相发现
- 不同域完全隔离
- 默认域 ID：`0`

```bash
# 设置域 ID
export ROS_DOMAIN_ID=42
```

### 3. 分区 (Partition)

- 逻辑隔离机制
- 节点可加入不同分区
- 跨分区默认不通信

## 发现模式

| 模式 | 说明 | 适用场景 |
|------|------|----------|
| **Simple Discovery** | 多播自动发现 | 局域网，默认模式 |
| **Discovery Server** | 通过服务器发现 | 跨网段，大规模部署 |
| **Static Discovery** | 静态配置 peer 列表 | 嵌入式，确定性网络 |

### Discovery Server 配置

```bash
# 启动 Discovery Server
fastdds discovery --server-id 0

# 节点连接 Server
export ROS_DISCOVERY_SERVER="localhost:11811"
```

## CLI 操作

```bash
# 查看当前 DDS 实现
echo $MW_IMPLEMENTATION

# 切换 DDS 实现
export MW_IMPLEMENTATION=rmw_cyclonedds_cpp

# 查看域 ID
echo $ROS_DOMAIN_ID

# 查看发现信息
ros2 doctor --report
```

## 常见问题

### 多播被禁用

**现象**：节点无法互相发现

**解决**：
```bash
# 检查多播是否启用
ip link show | grep MULTICAST

# 启用多播
sudo ip link set multicast dev eth0 on

# 或使用 Discovery Server
export ROS_DISCOVERY_SERVER="server_ip:11811"
```

### 跨网段通信

**现象**：不同子网的节点无法发现

**解决**：
1. 配置多播路由
2. 使用 Discovery Server
3. 使用静态 peer 配置

## 相关概念

- [[节点]] — DDS 通信的参与者
- [[话题]] — DDS 的 Topic 概念
- [[QoS 服务质量]] — DDS 的核心特性
- [[工作空间]] — 域隔离的应用场景
