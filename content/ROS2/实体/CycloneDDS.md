---
type: entity
area: ros2
tags:
  - dds
  - middleware
  - cyclonedds
  - eclipse
  - rmw
sources:
  - ros2-design-ros-on-dds
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/UTS0dec8toEMSexYBO4cP0DTnh9
---

# CycloneDDS

> CycloneDDS 是 Eclipse 基金会开发的 DDS 实现，以低内存占用和简洁配置著称，是 ROS2 的可选中间件层。

## 基本信息

| 属性 | 值 |
|------|-----|
| **名称** | CycloneDDS |
| **开发者** | Eclipse Foundation / ZettaScale Technology |
| **许可证** | Eclipse Public License 2.0 |
| **语言** | C |
| **ROS2 中的包名** | rmw_cyclonedds_cpp |
| **状态** | ROS2 可选 RMW 实现 |

## 核心特性

### 发现机制

- **分布式发现**：使用简单发现协议 (SDP)
- **多播发现**：自动发现网络中的参与者
- **发现去抖动**：可配置的去抖动窗口，减少网络流量

### 传输支持

| 传输 | 说明 |
|------|------|
| **UDP** | 默认传输，支持多播和单播 |
| **TCP** | 可选 TCP 传输（实验性） |
| **共享内存** | 通过 Iceoryx 支持零拷贝共享内存 |
| **TLS** | TLS 加密传输支持 |
| **WebSocket** | WebSocket 传输支持 |

### QoS 支持

CycloneDDS 支持大多数 DDS QoS 策略：

| QoS | 支持 |
|-----|------|
| **Reliability** | ✓ Reliable / Best Effort |
| **Durability** | ✓ Volatile / Transient Local |
| **History** | ✓ Keep Last / Keep All |
| **Deadline** | ✓ |
| **Liveliness** | ✓ |
| **Lifespan** | ✓ |
| **Latency Budget** | ✓ |
| **Transport Priority** | ✓ |
| **Ownership** | ✓ |
| **Partition** | ✓ |
| **Presentation** | ✓ |
| **Content Filter** | ✗ 不支持 |

### DDS-Security

- 完整支持 DDS-Security 规范
- 身份验证、访问控制、加密
- 与 SROS2 集成

## 在 ROS2 中的使用

### 安装

```bash
sudo apt install ros-$ROS_DISTRO-rmw-cyclonedds-cpp
```

### 配置为默认 RMW

```bash
# 临时设置
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp

# 永久设置（添加到 ~/.bashrc）
echo "export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp" >> ~/.bashrc
```

### XML 配置文件

CycloneDDS 使用 XML 配置文件（CycloneDDS 配置格式）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CycloneDDS xmlns="https://cdds.io/config">
    <Domain id="any">
        <General>
            <NetworkInterfaceAddress>auto</NetworkInterfaceAddress>
            <AllowMulticast>spdp</AllowMulticast>
        </General>
        <Discovery>
            <ParticipantIndex>auto</ParticipantIndex>
            <MaxAutoParticipantIndex>100</MaxAutoParticipantIndex>
        </Discovery>
        <Internal>
            <Watermarks>
                <WhcHigh>500kB</WhcHigh>
            </Watermarks>
        </Internal>
    </Domain>
</CycloneDDS>
```

使用环境变量指定配置文件：

```bash
export CYCLONEDDS_URI=file:///path/to/cyclonedds.xml
```

### 配置选项

| 选项 | 说明 | 默认值 |
|------|------|--------|
| `NetworkInterfaceAddress` | 网络接口地址 | auto |
| `AllowMulticast` | 多播允许设置 | spdp |
| `ParticipantIndex` | 参与者索引（TCP 需要） | auto |
| `MaxAutoParticipantIndex` | 自动索引最大值 | 100 |
| `WhcHigh` | 高水位标记 | 500kB |

## 性能特点

### 优势

- **低内存占用**：适合嵌入式系统
- **简洁配置**：默认配置即可工作良好
- **快速启动**：发现速度快
- **低 CPU 开销**：运行时开销小

### 已知限制

- **不支持 Content Filtered Topics**：无法使用基于内容的订阅过滤
- **TCP 支持有限**：TCP 传输仍在完善中
- **大消息传输**：需要适当配置缓冲区大小

## 与其他 DDS 实现的比较

| 特性 | CycloneDDS | Fast DDS | Connext DDS |
|------|------------|----------|-------------|
| **许可证** | EPL 2.0 | Apache 2.0 | 商业/社区 |
| **内存占用** | 低 | 中等 | 高 |
| **配置复杂度** | 简单 | 中等 | 复杂 |
| **默认 RMW** | ✗ | ✓ | ✗ |
| **DDS-Security** | ✓ | ✓ | ✓ |
| **Content Filter** | ✗ | ✓ | ✓ |
| **共享内存** | ✓ (Iceoryx) | ✓ | ✓ |
| **TCP 传输** | ✓ (实验性) | ✓ | ✓ |

## 适用场景

| 场景 | 说明 |
|------|------|
| **嵌入式系统** | 低内存占用使其适合资源受限设备 |
| **多机器人系统** | 低 CPU 开销适合大规模部署 |
| **快速原型** | 简洁配置减少设置时间 |
| **与 Fast DDS 互操作** | 可与 Fast DDS 节点通信（使用兼容的 QoS） |

## 与其他概念的关系

- [[DDS 中间件]] - CycloneDDS 是 DDS 规范的具体实现
- [[RMW (ROS Middleware)]] - rmw_cyclonedds_cpp 是 CycloneDDS 的 ROS2 封装
- [[QoS 服务质量]] - CycloneDDS 支持大多数 DDS QoS
- [[安全 SROS2]] - CycloneDDS 支持 DDS-Security

## 参考资源

- [CycloneDDS 官网](https://cyclonedds.io/)
- [CycloneDDS Documentation](https://cyclonedds.io/docs/)
- [Eclipse CycloneDDS](https://github.com/eclipse-cyclonedds/cyclonedds)
