---
type: tutorial
area: ros2
tags:
  - nav2
  - navigation
  - tutorial
  - simulation
  - turtlebot3
  - rviz
  - waypoint
sources:
  - https://docs.nav2.org/
  - https://navigation.ros.org/
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/JfsDdk20uo5MUaxHDYJc7Ttrn5g
---

# Nav2 导航实战教程

本教程通过实际操作演示 Nav2 导航系统的完整流程，包括仿真环境导航、SLAM 建图导航、路点跟踪等高级功能。

## 实验一：仿真环境导航

### 目标

在 Gazebo 仿真环境中使用 TurtleBot3 完成自主导航。

### 步骤 1：启动仿真环境

```bash
# 设置 TurtleBot3 模型
export TURTLEBOT3_MODEL=waffle

# 启动仿真 + Nav2 + RViz
ros2 launch nav2_bringup tb3_simulation_launch.py \
  world:=/opt/ros/jazzy/share/turtlebot3_gazebo/worlds/turtlebot3_world.sdf
```

### 步骤 2：设置初始位姿

1. 打开 RViz（自动启动）
2. 点击工具栏中的 **"2D Pose Estimate"** 按钮
3. 在地图上**点击并拖动**设置机器人的初始位置和朝向
4. 观察粒子云（PoseArray）收敛

### 步骤 3：发送导航目标

1. 点击工具栏中的 **"Nav2 Goal"** 按钮
2. 在地图上**点击并拖动**设置目标位置和朝向
3. 机器人开始：
   - 全局路径规划（绿色路径）
   - 局部轨迹跟踪
   - 实时避障

### 步骤 4：观察导航过程

在 RViz 中观察：

| 显示 | 颜色 | 说明 |
|------|------|------|
| 全局路径 | 绿色 | 规划器输出的完整路径 |
| 局部路径 | 红色/粉色 | 控制器跟踪的局部轨迹 |
| 代价地图 | 蓝-红渐变 | 障碍物膨胀区域 |
| 粒子云 | 绿色箭头 | AMCL 粒子分布 |

---

## 实验二：SLAM 建图与导航

### 目标

在未知环境中使用 SLAM Toolbox 实时建图并导航。

### 步骤 1：启动机器人

```bash
# 启动 TurtleBot3 仿真
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

### 步骤 2：启动 SLAM

```bash
# 启动 SLAM Toolbox（同步模式）
ros2 launch slam_toolbox online_sync_launch.py
```

### 步骤 3：启动 Nav2（SLAM 模式）

```bash
# 启动 Nav2（不加载静态地图，使用 SLAM 发布的地图）
ros2 launch nav2_bringup bringup_launch.py \
  params_file:=/path/to/nav2_params.yaml \
  use_sim_time:=True
```

### 步骤 4：手动探索建图

```bash
# 使用键盘控制机器人探索环境
ros2 run turtlebot3_teleop teleop_keyboard
```

**键盘控制说明**：

| 按键 | 动作 |
|------|------|
| `W` / `↑` | 前进 |
| `S` / `↓` | 后退 |
| `A` / `←` | 左转 |
| `D` / `→` | 右转 |
| `X` | 停止 |
| `Q` / `Z` | 加速/减速 |

### 步骤 5：保存地图

```bash
# 保存地图
ros2 run nav2_map_server map_saver_cli -f ~/my_map

# 或通过 SLAM Toolbox 服务
ros2 service call /slam_toolbox/save_map slam_toolbox/srv/SaveMap \
  "{name: '/home/user/my_map'}"
```

### 步骤 6：使用建好的地图导航

```bash
# 停止 SLAM
# Ctrl+C 停止 SLAM Toolbox

# 使用 AMCL + 已建地图启动 Nav2
ros2 launch nav2_bringup bringup_launch.py \
  map:=~/my_map.yaml \
  params_file:=/path/to/nav2_params.yaml
```

---

## 实验三：路点跟踪（Waypoint Following）

### 目标

让机器人依次经过多个路点，并在每个路点执行任务。

### 使用 RViz 交互

1. 在 RViz 中多次点击 **"Nav2 Goal"** 设置多个目标
2. 机器人会依次导航到每个目标

### 使用 Simple Commander API

```python
#!/usr/bin/env python3
"""
Nav2 路点跟踪示例
使用 Simple Commander API 实现多路点导航
"""

from geometry_msgs.msg import PoseStamped
from nav2_simple_commander.navigator import BasicNavigator, TaskResult
import rclpy
from rclpy.duration import Duration

def create_pose(navigator, x, y, yaw=0.0):
    """创建 PoseStamped 消息"""
    pose = PoseStamped()
    pose.header.frame_id = 'map'
    pose.header.stamp = navigator.get_clock().now().to_msg()
    pose.pose.position.x = x
    pose.pose.position.y = y
    pose.pose.position.z = 0.0
    
    # 欧拉角转四元数（简化）
    pose.pose.orientation.z = 0.0
    pose.pose.orientation.w = 1.0
    return pose

def main():
    rclpy.init()
    
    # 初始化导航器
    navigator = BasicNavigator()
    
    # 设置初始位姿
    initial_pose = create_pose(navigator, 0.0, 0.0, 0.0)
    navigator.setInitialPose(initial_pose)
    
    # 等待 Nav2 激活
    navigator.waitUntilNav2Active()
    
    # 定义路点
    waypoints = [
        create_pose(navigator, 2.0, 0.0, 0.0),
        create_pose(navigator, 2.0, 2.0, 1.57),
        create_pose(navigator, 0.0, 2.0, 3.14),
        create_pose(navigator, 0.0, 0.0, 0.0),
    ]
    
    # 方式一：依次导航到每个路点
    print("开始路点导航...")
    for i, waypoint in enumerate(waypoints):
        print(f"导航到路点 {i+1}/{len(waypoints)}")
        navigator.goToPose(waypoint)
        
        # 等待导航完成
        while not navigator.isTaskComplete():
            feedback = navigator.getFeedback()
            if feedback:
                print(f"  剩余距离: {feedback.distance_remaining:.2f} m")
        
        # 检查结果
        result = navigator.getResult()
        if result == TaskResult.SUCCEEDED:
            print(f"  路点 {i+1} 到达！")
        elif result == TaskResult.CANCELED:
            print(f"  路点 {i+1} 被取消")
            break
        elif result == TaskResult.FAILED:
            print(f"  路点 {i+1} 失败")
            break
    
    # 方式二：一次性跟踪所有路点
    # navigator.followWaypoints(waypoints)
    # while not navigator.isTaskComplete():
    #     pass
    
    # 方式三：带任务执行的路点跟踪
    # navigator.followWaypoints(waypoints)
    # for i in range(len(waypoints)):
    #     while not navigator.isTaskComplete():
    #         pass
    #     # 在每个路点执行任务
    #     print(f"执行路点 {i+1} 的任务...")
    #     # 例如：拍照、扫描 RFID 等
    
    # 旋转 360° 扫描
    navigator.spin(spin_dist=6.28)  # 2*pi
    
    # 清理
    navigator.destroyNode()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### 运行示例

```bash
# 安装依赖
sudo apt install ros-jazzy-nav2-simple-commander

# 运行示例
ros2 run nav2_simple_commander example_waypoint_follower
```

---

## 实验四：路径跟随与平滑

### 目标

计算路径、平滑处理并跟踪执行。

```python
#!/usr/bin/env python3
"""
Nav2 路径跟随示例
演示路径规划、平滑和跟踪
"""

from geometry_msgs.msg import PoseStamped
from nav2_simple_commander.navigator import BasicNavigator, TaskResult
import rclpy

def main():
    rclpy.init()
    navigator = BasicNavigator()
    
    # 设置初始位姿
    initial_pose = PoseStamped()
    initial_pose.header.frame_id = 'map'
    initial_pose.pose.position.x = 0.0
    initial_pose.pose.position.y = 0.0
    navigator.setInitialPose(initial_pose)
    
    navigator.waitUntilNav2Active()
    
    # 定义起点和终点
    start = PoseStamped()
    start.header.frame_id = 'map'
    start.pose.position.x = 0.0
    start.pose.position.y = 0.0
    
    goal = PoseStamped()
    goal.header.frame_id = 'map'
    goal.pose.position.x = 3.0
    goal.pose.position.y = 2.0
    
    # 计算路径
    path = navigator.getPath(start, goal)
    print(f"路径包含 {len(path.poses)} 个点")
    
    # 平滑路径
    smoothed_path = navigator.smoothPath(path)
    print(f"平滑后路径包含 {len(smoothed_path.poses)} 个点")
    
    # 跟随路径
    navigator.followPath(smoothed_path)
    
    # 监控进度
    while not navigator.isTaskComplete():
        feedback = navigator.getFeedback()
        if feedback:
            print(f"  速度: {feedback.speed:.2f} m/s, "
                  f"距离: {feedback.distance_to_goal:.2f} m")
    
    result = navigator.getResult()
    print(f"导航结果: {result}")
    
    navigator.destroyNode()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

---

## 实验五：禁区与限速配置

### 目标

配置禁区（Keepout Zones）和限速区域（Speed Limit Zones）。

### 步骤 1：创建过滤器掩码地图

创建禁区掩码图像（`keepout_mask.pgm`）：
- 白色 = 正常区域
- 黑色 = 禁区

### 步骤 2：配置过滤器信息

```yaml
# mask_params.yaml
costmap_filter_info_server:
  ros__parameters:
    use_sim_time: True
    type: 0                        # 0=keepout, 1=speed limit
    filter_info_topic: "/filter_info"
    mask_topic: "/filter_mask"
    base: 0.0
    multiplier: 1.0
```

### 步骤 3：配置 Costmap 过滤器

```yaml
global_costmap:
  filters:
    - name: keepout_filter
      type: "nav2_costmap_2d::KeepoutFilter"
      keepout_filter:
        filter_info_topic: "/filter_info"
        enabled: True

local_costmap:
  filters:
    - name: keepout_filter
      type: "nav2_costmap_2d::KeepoutFilter"
      keepout_filter:
        filter_info_topic: "/filter_info"
        enabled: True
```

### 步骤 4：启动过滤器

```bash
ros2 launch nav2_bringup bringup_launch.py \
  map:=/path/to/map.yaml \
  params_file:=/path/to/nav2_params.yaml
```

---

## 实验六：多机器人导航

### 目标

在仿真环境中运行多个机器人协同导航。

### 克隆模式启动

```bash
# 启动多机器人仿真（克隆模式）
ros2 launch nav2_bringup multi_tb3_simulation_launch.py \
  world:=/path/to/world.sdf \
  map:=/path/to/map.yaml
```

### 自定义多机器人配置

```yaml
# nav2_multirobot_params_1.yaml
amcl:
  ros__parameters:
    base_frame_id: "tb1/base_footprint"
    odom_frame_id: "tb1/odom"
    global_frame_id: "map"
    scan_topic: "/tb1/scan"

bt_navigator:
  ros__parameters:
    robot_base_frame: "tb1/base_footprint"

controller_server:
  ros__parameters:
    odom_topic: "/tb1/odom"
```

---

## 调试技巧

### 使用 Groot 监控行为树

Groot 是 BehaviorTree.CPP 的可视化调试工具：

```bash
# 安装 Groot
sudo apt install ros-jazzy-groot

# 启动 Groot（监控模式）
ros2 run groot Groot

# 在 Groot 中选择 "Monitor" 模式
# 连接 ZMQ 话题：
# - Publisher: /bt_navigator_navigate_to_pose_rclcpp_node
# - Publisher: /bt_navigator_navigate_through_poses_rclcpp_node
```

### 使用 RQT 查看节点图

```bash
# 启动 RQT
rqt

# 在 Plugins → Introspection → Node Graph 中查看节点连接
```

### 日志调试

```bash
# 设置特定节点的日志级别
ros2 service call /bt_navigator/set_logger_level \
  r_interfaces/srv/SetLoggerLevel \
  "{logger: 'bt_navigator', level: 'DEBUG'}"

# 查看日志
ros2 topic echo /rosout --filter "msg.severity >= 10"
```

### 常见问题排查

| 问题 | 排查方法 |
|------|---------|
| 机器人不动 | 检查 `/cmd_vel` 是否有输出，检查控制器状态 |
| 路径规划失败 | 检查 costmap 是否有数据，检查起点/终点是否在自由空间 |
| 定位丢失 | 检查 AMCL 粒子云，重新设置初始位姿 |
| 导航超时 | 增大 `movement_time_allowance`，检查是否有障碍物阻挡 |
| 机器人振荡 | 调整控制器参数，检查 costmap 膨胀参数 |

---

## 性能优化

### 控制频率优化

```yaml
controller_server:
  ros__parameters:
    controller_frequency: 20.0    # 提高到 20-30 Hz
```

### Costmap 优化

```yaml
local_costmap:
  ros__parameters:
    update_frequency: 5.0         # 局部 costmap 更新频率
    width: 3                      # 减小窗口大小
    height: 3
    resolution: 0.05              # 适当降低分辨率
```

### 组合式启动

```bash
# 使用组合式启动减少 IPC 开销
ros2 launch nav2_bringup bringup_launch.py use_composition:=True
```

### 进程优先级

```bash
# 设置实时优先级
sudo chrt -f -p 99 $(pgrep -f controller_server)
```

---

## 进阶功能

### 路由导航（Route Server）

基于图的路由导航，适用于大型环境：

```python
# 使用路由服务器
route = navigator.getRoute(start, goal)
path = route[0]  # nav_msgs/Path
route_info = route[1]  # nav_msgs/Route
```

### 碰撞监控（Collision Monitor）

```yaml
collision_monitor:
  ros__parameters:
    base_frame_id: "base_footprint"
    odom_frame_id: "odom"
    cmd_vel_in_topic: "cmd_vel_smoothed"
    cmd_vel_out_topic: "cmd_vel"
    transform_tolerance: 0.5
    source_timeout: 5.0
    stop_pub_timeout: 2.0
    polygons: ["Polygon"]
    Polygon:
      type: "polygon"
      points: "[0.3, 0.3, 0.3, -0.3, -0.3, -0.3, -0.3, 0.3]"
      min_points: 4
      visualize: True
      polygon_pub_topic: "polygon"
    observation_sources: ["scan"]
    scan:
      type: "scan"
      topic: "/scan"
```

### 自动对接（Docking Server）

```yaml
dock_server:
  ros__parameters:
    dock_plugins: ["charge_dock"]
    charge_dock:
      plugin: "opennav_docking/SimpleChargingDock"
      use_external_detection_pose: False
      use_battery_status: True
```

---

## 相关教程

- [[Nav2 安装与配置教程]] - 基础安装与参数配置
- [[Nav2 导航栈架构]] - 理解导航系统架构
- [[Nav2 路径规划器]] - 路径规划算法详解
- [[Nav2 控制器]] - 控制器算法详解
- [[SLAM 同步定位与建图]] - SLAM 建图与定位
- [[AMCL 自适应蒙特卡洛定位]] - 概率定位方法
