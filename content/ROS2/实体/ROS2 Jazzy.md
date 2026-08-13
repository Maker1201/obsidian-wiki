---
type: entity
area: ros2
tags:
  - distribution
  - lts
  - jazzy
  - jalisco
  - release
sources:
  - ros2-releases
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/UxR5daaLIobulKxnNFDcvpRqnVg
---

# ROS2 Jazzy Jalisco

> Jazzy Jalisco 是 ROS2 的第四个 LTS（长期支持）发行版，于 2024 年 5 月 23 日发布。

## 基本信息

| 属性 | 值 |
|------|-----|
| **代号** | Jazzy Jalisco |
| **发布日期** | 2024-05-23 |
| **EOL 日期** | 2029-05 |
| **类型** | LTS（长期支持） |
| **ROS Boss** | Marco A. Gutiérrez |
| **前一版本** | Iron Irwini |
| **后一版本** | Kilted Kaiju |

## 支持平台

### 一级支持平台 (Tier 1)

| 平台 | 架构 | 说明 |
|------|------|------|
| Ubuntu Noble 24.04 | amd64, arm64 | 主要开发平台 |
| Windows 10/11 | amd64 | 完整支持 |

### 二级支持平台 (Tier 2)

| 平台 | 架构 |
|------|------|
| macOS | amd64 |
| RHEL-9 | amd64 |

### 三级支持平台 (Tier 3)

| 平台 | 架构 |
|------|------|
| Debian Bookworm | amd64, arm64 |
| Ubuntu Noble (其他变体) | - |

## 核心特性

### 中间件与通信

- **默认 RMW**：rmw_fastrtps_cpp（Fast DDS）
- **可选 RMW**：rmw_cyclonedds_cpp（CycloneDDS）、rmw_connextdds（RTI Connext）
- **DDS-Security**：完整支持 SROS2
- **Content Filtered Topics**：支持基于内容的订阅过滤

### 构建系统

- **构建工具**：colcon
- **构建类型**：ament_cmake, ament_python, ament_cmake_pytest
- **Python 版本**：3.12（Ubuntu Noble）

### 客户端库

| 库 | 语言 | 状态 |
|----|------|------|
| rclcpp | C++ | 完整功能 |
| rclpy | Python | 完整功能 |
| rcl | C | 基础支持 |

## 关键改进（相比 Iron Irwini）

### Nav2 导航栈

- 性能优化和新行为
- 改进的路径规划器
- 更好的多机器人支持

### Gazebo 集成

- 改进的 Gazebo Harmonic 集成
- 更好的传感器和控制器仿真
- ROS2 Control 与仿真的无缝集成

### MoveIt 运动规划

- MoveIt 2 持续改进
- 更好的实时性能
- 改进的碰撞检测

### ROS2 Control

- 控制器管理器改进
- 更好的硬件接口支持
- 改进的控制器切换机制

## 发行版约定

### 发布后变更策略

- **核心包**（ros-desktop-full 下）：仅限错误修复和非破坏性改进
- **高级包**：有更多灵活性

### 跨发行版通信

> **警告**：不同发行版构建的节点**不保证能够相互通信**，这明确不受支持。

## 与其他实体的关系

- [[DDS 中间件]] - Jazzy 使用 DDS 作为中间件层
- [[Nav2 导航栈]] - Jazzy 包含 Nav2 的最新稳定版本
- [[MoveIt 运动规划]] - Jazzy 包含 MoveIt 2 的最新版本
- [[ROS2 Control]] - Jazzy 支持最新的 ROS2 Control 框架

## 安装

### Ubuntu Noble

```bash
# 设置 locale
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8

# 添加 ROS2 仓库
sudo apt install software-properties-common
sudo add-apt-repository universe
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update
sudo apt upgrade

# 安装
sudo apt install ros-jazzy-desktop-full
```

## 参考资源

- [ROS2 Releases - Jazzy Jalisco](https://docs.ros.org/en/jazzy/Releases/Jazzy-Jalisco.html)
- [ROS2 Distributions](https://docs.ros.org/en/jazzy/Releases.html)
