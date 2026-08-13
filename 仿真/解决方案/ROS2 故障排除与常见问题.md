---
type: solution
area: simulation
tags:
  - isaac-sim
  - ros2
  - troubleshooting
  - faq
  - clock-sync
  - qos
  - topic-bridge
sources:
  - https://docs.isaacsim.omniverse.nvidia.com/latest/ros2_tutorials/ros2_faq.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/R56pdPc2RoEZOGxT7gVcSs4In0g
---

# ROS2 故障排除与常见问题

> Isaac Sim 与 ROS2 集成时的常见问题、原因分析和解决方案。

## 问题 1：ROS2 主题在 Isaac Sim 外部不可见

**问题描述**：在终端运行 `ros2 topic list` 显示没有 Isaac Sim 主题，尽管已安装 ROS2 并启用 ROS2 Bridge 扩展。

### 可能原因和解决方案

#### 内部 ROS 库未配置

没有原生 ROS2 安装 source 时，Isaac Sim 依赖其自己的内部 ROS2 库。可能需要在启动 Isaac Sim 前显式设置环境变量。

**解决方案**：参考内部 ROS 库配置指南设置环境变量。

#### ROS2 环境未在外部终端 source

运行 `ros2 topic list` 的终端必须 source 相同的 ROS2 发行版。

```bash
source /opt/ros/jazzy/setup.bash
ros2 topic list
```

#### DDS 中间件不匹配

Isaac Sim 和外部终端必须共享相同的 DDS 中间件和配置。跨 Docker 容器或多台机器通信时，确保在所有终端正确设置 `FASTRTPS_DEFAULT_PROFILES_FILE`。

**解决方案**：

```bash
export FASTRTPS_DEFAULT_PROFILES_FILE=~/.ros/fastdds.xml
export ROS_DOMAIN_ID=(id_number)  # 可选
```

#### ROS_DOMAIN_ID 不匹配

如果一个环境设置了 domain ID 而另一个没有，两个环境之间无法看到主题。

**解决方案**：在 Isaac Sim 和任何外部 ROS2 终端中使用相同的 domain ID。

#### 仿真未播放

ROS2 主题仅在仿真积极运行时发布。在 Isaac Sim 中点击 **Play** 后再检查主题。

**解决方案**：点击 Isaac Sim 的 Play 按钮开始仿真。

### 最终解决方案

如果未解决，尝试清洁重新安装并重新按照 ROS2 安装指南操作。

---

## 问题 2：ROS2 发布速率与物理速率不匹配

**问题描述**：仿真帧率增加到 100 Hz，但 ROS 主题发布速率保持在约 60 Hz。

### 根本原因

仅更改一个设置（例如 `/app/runLoops/main/rateLimitFrequency`）会导致三个内部时钟（物理步率、时间线 tick 率、运行循环 tick 率）失去同步。

### 仿真时间与挂钟时间

- **仿真时间**：基于配置的物理时间步长推进（例如 100 Hz 下每步 10 ms）
- **挂钟时间**：机器上实际经过的真实世界时间
- **实时因子（RTF）** = simulation_elapsed_time / wall_elapsed_time

当 RTF < 1.0 时，仿真运行慢于实时，因为硬件无法跟上。

> **注意**：`ros2 topic hz` 测量消息频率是相对于挂钟时间，而非仿真时间。报告速率反映真实吞吐量，通常更接近渲染 FPS 而非配置的仿真速率。例如，物理 120 Hz 且 RTF = 0.5 产生约 60 Hz 报告速率——这是预期行为。

### 使用正确的触发器节点

| 节点 | 触发时机 |
|-----|---------|
| **On Playback Tick** | 每渲染帧触发一次。渲染帧率通常受 GPU 限制，可能与物理速率不匹配 |
| **On Physics Step** | 每个物理步触发一次。使用此节点将 ROS2 发布速率与物理速率对齐 |

**解决方案**：如果需要物理速率的发布，将 Action Graph 中的 **On Playback Tick** 替换为 **On Physics Step** 作为执行触发器。

### 硬件限制

即使使用 **On Physics Step**，实际挂钟发布速率取决于机器维持目标速率的能力。重场景、多个传感器或高分辨率相机可能降低有效速率。

**诊断方法**：
1. 通过 **(eye icon) > Heads Up Display > FPS** 启用 FPS 显示
2. 检查 CPU/GPU 利用率

---

## 问题 3：占用图工具生成空图

**问题描述**：尽管场景中存在障碍物，占用图显示为空。

### 检查清单

#### 物体位于坐标原点

放置在世界原点或原点附近的障碍物可能与地图原点重叠并无法注册。移动障碍物远离原点测试。

#### 地图 Z 范围包含地面

地图通过沿 Z 轴扫描高度范围生成。如果下 Z 边界包含地面，地图可能显示完全占用或障碍物被遮挡。

**解决方案**：调整 **Origin Z** 和 **Z 范围**，使扫描从地面上方开始。例如，地面在 `Z = 0` 时，将下 Z 边界设置为小正值如 `0.05`。

#### 地图分辨率过粗糙

相对于障碍物尺寸的大单元格尺寸可能导致小障碍物遗漏。

**解决方案**：减小单元格尺寸以获得更精细分辨率。

#### 地图范围未覆盖障碍物

验证地图 XY 边界包含障碍物所在区域。

---

## 问题 4：理解仿真时间与挂钟时间

### 关键区别

- **挂钟时间**（系统/真实时间）：由计算机时钟报告；始终以正常速率推进
- **仿真时间**：由模拟器维护的虚拟时钟；基于物理时间步长推进，可能根据场景复杂性和硬件快于或慢于实时

### 为什么对 ROS2 很重要

许多 ROS2 节点（Nav2、RViz2、TF 监听器）依赖一致的时间戳。运行模拟器时，这些节点通常应使用**仿真时间**保持同步，特别是当仿真运行慢于或快于实时时。

**启用方法**：

1. 使用 ROS2 Clock 发布器从 Isaac Sim 发布 `/clock` 主题
2. 将外部 ROS2 节点的 `use_sim_time` 设置为 `true`：
   ```bash
   ros2 param set /node_name use_sim_time true
   ```
   或在 ROS2 启动文件中配置

### 如果时间戳似乎错误或 TF 变换跳跃/滞后

验证：
- `/clock` 主题正在发布
- 所有相关 ROS2 节点的 `use_sim_time` 设置为 `true`
- 您理解消息时间戳反映仿真时间还是系统时间（由 Camera Helper 和 RTX Lidar Helper 节点上的 `useSystemTime` 字段控制）

---

## 问题 5：WSL2 上 ROS2 主题缓慢或丢消息

**问题描述**：在 WSL2（Windows）上运行 Isaac Sim 时，ROS2 主题出现延迟、滞后或丢消息。

### 原因

#### WSL2 端口转发网络

Isaac Sim 通过 DDS over 端口转发 UDP 连接与 WSL2 中的 ROS2 节点通信。这种跨边界网络相比原生 Linux 上的共享内存传输增加延迟，大 UDP 数据包在此桥上更容易丢包。

#### 高带宽主题

发布大负载的主题（原始图像、点云、压缩图像）最受影响。对于压缩图像，订阅器端的额外软件解码开销可能进一步降低有效可视化速率。

**注意**：这些是 WSL2 平台限制，非 Isaac Sim 特有。对于最佳高吞吐量 ROS2 性能，考虑在原生 Linux 上运行。

---

## 其他常见配置问题

### QoS 配置

所有 ROS2 OmniGraph 节点公开 `qosProfile` 字符串输入（JSON 格式）。默认设置：

| 设置 | 默认值 |
|-----|-------|
| history | keepLast |
| depth | 10 |
| reliability | reliable |
| durability | volatile |
| deadline | 0.0 |
| lifespan | 0.0 |
| liveliness | systemDefault |
| leaseDuration | 0.0 |

### 静态发布器

静态发布器适用于消息应发布一次但保持可用于任何数量订阅器的情况。

配置：
- `depth`：1
- `durability`：transientLocal

### 已知限制

- 自定义配置文件无法保存到 USD，除非首先将 `createProfile` 输入切换到"Custom"再调整其他字段
- Fast DDS 不保留深度信息，深度策略可能显示为 UNKNOWN。切换到 Cyclone DDS 或 Zenoh 中间件解决此问题

---

## 相关页面

- [[仿真/概念/ROS2 Bridge 内部机制]]
- [[仿真/教程/Isaac Sim ROS2 安装与配置官方指南]]
- [[仿真/教程/Isaac Sim + ROS2 Jazzy 移动操作机器人完整仿真教程]]
