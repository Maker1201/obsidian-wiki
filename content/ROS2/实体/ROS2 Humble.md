---
type: entity
area: ros2
tags:
  - distribution
  - lts
  - humble
  - hawksbill
  - release
sources:
  - ros2-releases
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Iu46dAjU5oxfr2xRxAQcgfS7nqd
---

# ROS2 Humble Hawksbill

> Humble Hawksbill 是 ROS2 的第三个 LTS 发行版，于 2022 年 5 月 23 日发布，是许多生产系统的基础版本。

## 基本信息

| 属性 | 值 |
|------|-----|
| **代号** | Humble Hawksbill |
| **发布日期** | 2022-05-23 |
| **EOL 日期** | 2027-05 |
| **类型** | LTS（长期支持） |
| **ROS Boss** | Christophe Bédard / Audrow Nash |
| **前一版本** | Galactic Geochelone |
| **后一版本** | Iron Irwini |

## 支持平台

### 一级支持平台 (Tier 1)

| 平台 | 架构 | 说明 |
|------|------|------|
| Ubuntu Jammy 22.04 | amd64, arm64 | 主要开发平台 |
| Windows 10/11 | amd64 | 完整支持 |

### 二级支持平台 (Tier 2)

| 平台 | 架构 |
|------|------|
| macOS | amd64 |
| RHEL-8 | amd64 |

### 三级支持平台 (Tier 3)

| 平台 | 架构 |
|------|------|
| Debian Bullseye | amd64, arm64 |
| Ubuntu Jammy (其他变体) | - |

## 核心特性

### 中间件与通信

- **默认 RMW**：rmw_fastrtps_cpp（Fast DDS）
- **可选 RMW**：rmw_cyclonedds_cpp（CycloneDDS）
- **DDS-Security**：支持 SROS2
- **QoS 策略**：完整的 QoS 配置支持

### 构建系统

- **构建工具**：colcon
- **构建类型**：ament_cmake, ament_python
- **Python 版本**：3.10（Ubuntu Jammy）

### 客户端库

| 库 | 语言 | 状态 |
|----|------|------|
| rclcpp | C++ | 完整功能 |
| rclpy | Python | 完整功能 |
| rcl | C | 基础支持 |

## 关键改进（相比 Galactic Geochelone）

### 生命周期节点

- 完整的生命周期节点支持
- 更好的启动顺序管理
- 改进的错误恢复机制

### Nav2 导航栈

- Nav2 的重大改进
- 新的行为树节点
- 更好的路径规划器插件

### ROS2 Control

- 控制器管理器改进
- 更好的硬件接口
- 改进的控制器加载/卸载

### Launch 系统

- Python Launch 文件改进
- 更好的事件处理
- 支持 YAML 参数文件

## 生产环境采用

Humble 是许多生产机器人系统的首选版本：

| 应用领域 | 说明 |
|----------|------|
| **工业机器人** | 机械臂、AGV、AMR |
| **服务机器人** | 配送、清洁、巡检 |
| **自动驾驶** | 低速自动驾驶车辆 |
| **无人机** | 飞控系统集成 |
| **研究平台** | 学术研究和教育 |

## 与其他发行版的比较

| 特性 | Humble | Jazzy |
|------|--------|-------|
| **Ubuntu 版本** | 22.04 Jammy | 24.04 Noble |
| **Python 版本** | 3.10 | 3.12 |
| **EOL** | 2027-05 | 2029-05 |
| **Nav2** | v1.1.x | v1.2.x |
| **MoveIt 2** | v2.5.x | v2.6.x |

## 安装

### Ubuntu Jammy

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
sudo apt install ros-humble-desktop-full
```

## 与其他实体的关系

- [[DDS 中间件]] - Humble 使用 DDS 作为中间件层
- [[Nav2 导航栈]] - Humble 包含 Nav2 的稳定版本
- [[生命周期节点]] - Humble 完整支持生命周期节点
- [[ROS2 Control]] - Humble 支持 ROS2 Control 框架

## 参考资源

- [ROS2 Releases - Humble Hawksbill](https://docs.ros.org/en/humble/Releases/Humble-Hawksbill.html)
- [ROS2 Distributions](https://docs.ros.org/en/humble/Releases.html)
