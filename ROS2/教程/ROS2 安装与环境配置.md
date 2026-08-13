---
type: tutorial
area: ros2
tags:
  - ros2
  - installation
  - setup
  - environment
sources:
  - ROS2 Jazzy 官方文档 - Installation
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JR93dfD30oyGfQxv2p9cGN6Xnqd
---

# ROS2 安装与环境配置

## 目标

在 Ubuntu 24.04 (Noble) 上安装 ROS2 Jazzy (LTS) 并配置开发环境。

## 系统要求

| 项目 | 要求 |
|------|------|
| 操作系统 | Ubuntu 24.04 (Noble Numbat) |
| ROS2 版本 | Jazzy Jalisco (LTS: 2024-2029) |
| 架构 | amd64 / arm64 |
| Python | 3.12 |

## 安装步骤

### 1. 设置 Locale

```bash
# 确保 locale 支持 UTF-8
sudo apt update && sudo apt install locales
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
export LANG=en_US.UTF-8
```

### 2. 添加 ROS2 软件源

```bash
# 安装依赖
sudo apt install software-properties-common curl -y

# 添加 GPG 密钥
sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

# 添加软件源
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(. /etc/os-release && echo $UBUNTU_CODENAME) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null

# 更新 apt
sudo apt update
sudo apt upgrade -y
```

### 3. 安装 ROS2

```bash
# 桌面安装（推荐，包含 RViz、Gazebo 等）
sudo apt install ros-jazzy-desktop -y

# 基础安装（仅核心功能）
# sudo apt install ros-jazzy-ros-base -y

# 开发工具
sudo apt install ros-dev-tools -y
```

### 4. 环境配置

```bash
# 自动 source（推荐添加到 ~/.bashrc）
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
source ~/.bashrc

# 验证安装
printenv | grep ROS
```

## 验证安装

```bash
# 检查 ROS2 版本
ros2 --version

# 运行 demo 节点
ros2 run demo_nodes_cpp talker
# 另开终端
ros2 run demo_nodes_py listener
```

## 创建工作空间

```bash
# 创建目录
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws

# 从现有包开始（可选）
git clone https://github.com/ros2/examples src/examples -b jazzy

# 安装依赖
sudo rosdep init  # 首次使用
rosdep update
rosdep install -i --from-path src --rosdistro jazzy -y

# 构建
colcon build

# 配置工作空间
source install/setup.bash
```

## 工作空间配置（~/.bashrc）

```bash
# ROS2 基础环境
source /opt/ros/jazzy/setup.bash

# 工作空间 overlay
source ~/ros2_ws/install/setup.bash

# 常用别名
alias cb='colcon build --symlink-install'
alias cbt='colcon build --symlink-install --packages-select'
alias source_ws='source ~/ros2_ws/install/setup.bash'

# 常用环境变量
export ROS_DOMAIN_ID=0
export ROS_LOCALHOST_ONLY=0
```

## 常用环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `ROS_DISTRO` | ROS2 发行版 | `jazzy` |
| `ROS_VERSION` | ROS 版本 | `2` |
| `ROS_PYTHON_VERSION` | Python 版本 | `3` |
| `ROS_DOMAIN_ID` | DDS 域 ID | `0` |
| `ROS_LOCALHOST_ONLY` | 仅本地通信 | `0` |
| `RMW_IMPLEMENTATION` | DDS 实现 | `rmw_fastrtps_cpp` |
| `RCUTILS_COLORIZED_OUTPUT` | 彩色输出 | `1` |

## 故障排除

### 问题：找不到 ros2 命令

```bash
# 检查是否 source
source /opt/ros/jazzy/setup.bash

# 检查安装
dpkg -l | grep ros-jazzy
```

### 问题：节点无法发现

```bash
# 检查域 ID
echo $ROS_DOMAIN_ID

# 检查多播
ip link show | grep MULTICAST

# 测试发现
ros2 multicast receive
# 另开终端
ros2 multicast send
```

### 问题：构建失败

```bash
# 安装缺失依赖
rosdep install -i --from-path src --rosdistro jazzy -y

# 清理重建
colcon build --cmake-clean-cache
```

## 相关页面

- [[工作空间]] — 工作空间详细概念
- [[DDS 中间件]] — 发现机制配置
- [[创建 ROS2 包 (Python/C++)]] — 下一步教程
