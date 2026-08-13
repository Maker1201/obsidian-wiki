---
type: tutorial
area: ros2
tags: [ros2bag, recording, playback, data-logging, bag-file]
sources: [ros2-tutorial-ros2bag]
created: 2026-07-29
updated: 2026-07-29
---

# 使用 ros2bag 记录和回放数据

> ros2bag 是 ROS2 中用于记录和回放话题与服务数据的命令行工具，数据存储在数据库中以便后续分析和复现。

## 前置条件

- 已安装 ROS2（ros2bag 包含在完整安装中）
- 熟悉 [[节点]]、[[话题]]、[[服务]] 基本概念
- 每个新终端 source ROS2

## 话题数据管理

### 设置

启动 turtlesim 系统：

```bash
# 终端 1
ros2 run turtlesim turtlesim_node

# 终端 2
ros2 run turtlesim turtle_teleop_key
```

创建录制目录：

```bash
mkdir ~/bag_files
cd ~/bag_files
```

### 话题选择

查看可用话题：

```bash
ros2 topic list
```

监控实时数据：

```bash
ros2 topic echo /turtle1/cmd_vel
```

### 录制

| 命令 | 说明 |
|------|------|
| `ros2 bag record /turtle1/cmd_vel` | 录制单个话题 |
| `ros2 bag record -o subset /turtle1/cmd_vel /turtle1/pose` | 录制多个话题，自定义名称 |
| `ros2 bag record -a` | 录制所有话题 |
| `ros2 bag record -e "/turtle.*"` | 使用正则表达式匹配话题 |

录制文件保存到包含 `metadata.yaml` 和 bag 文件的目录中。按 Ctrl+C 停止录制。

### 检查录制文件

```bash
ros2 bag info <bag_file_name>
```

显示信息包括：
- 持续时间
- 消息数量
- 话题类型
- 压缩格式

### 回放

```bash
ros2 bag play <bag_file_name>
```

> **注意**：像 `/turtle1/pose` 这样持续发布的话题，回放持续时间取决于录制的内容。

## 服务数据管理

### 设置

启动带内省的服务和客户端：

```bash
# 终端 1：启动服务
ros2 run demo_nodes_cpp add_two_ints_server \
  --ros-args -p service_configure_introspection:=contents

# 终端 2：启动客户端
ros2 run demo_nodes_cpp add_two_ints_client \
  --ros-args -p client_configure_introspection:=contents
```

### 可用性检查

```bash
# 列出服务
ros2 service list

# 验证内省
ros2 service echo --flow-style /add_two_ints
```

### 录制服务

| 命令 | 说明 |
|------|------|
| `ros2 bag record --service /add_two_ints` | 录制特定服务 |
| `ros2 bag record --all-services` | 录制所有服务 |
| `ros2 bag record -a --all-services` | 录制所有话题和服务 |

### 回放服务

```bash
ros2 bag play --publish-service-requests <bag_file_name>
```

使用 `ros2 service echo` 观察请求和响应。

## 高级选项

### 录制选项

| 选项 | 说明 |
|------|------|
| `-o NAME` | 自定义输出名称 |
| `-a` | 录制所有话题 |
| `-e REGEX` | 正则表达式过滤话题 |
| `--all-services` | 录制所有服务 |
| `-b SIZE` | bag 文件大小限制（字节） |
| `--max-cache-size SIZE` | 最大缓存大小 |
| `--compression-mode file` | 压缩文件 |
| `--compression-format zstd` | 使用 zstd 压缩 |

### 回放选项

| 选项 | 说明 |
|------|------|
| `-r RATE` | 回放速率（默认 1.0） |
| `-d SECONDS` | 启动前等待时间 |
| `--loop` | 循环回放 |
| `--topics TOPICS` | 指定要回放的话题 |
| `--publish-service-requests` | 发布服务请求 |
| `--clock` | 发布 `/clock` 话题（用于仿真时间） |

## 与其他概念的关联

- [[话题]] - ros2bag 记录话题数据
- [[服务]] - ros2bag 记录服务数据
- [[时钟与时间]] - 回放时使用 `/clock` 话题同步时间
- [[QoS 服务质量]] - 录制时自动匹配发布者的 QoS 设置

## 参考资源

- [ROS2 Tutorial - Recording and Playing Back Data](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html)
