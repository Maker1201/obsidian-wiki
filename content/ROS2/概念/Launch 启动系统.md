---
type: concept
area: ros2
tags: [ros2, launch, startup, multi-node]
sources: [ROS2 Jazzy 官方文档 Concepts]
created: 2026-07-29
updated: 2026-07-29
---

# ROS2 Launch 启动系统

## 定义

Launch 启动系统是 ROS2 中用于**自动化多节点启动和配置**的框架，支持 Python、XML、YAML 三种格式编写启动文件。

> **设计哲学**：将复杂机器人系统的启动流程（节点启动、参数加载、命名空间配置、条件启动）声明式地描述在单个文件中，实现一键部署。

## 三种格式对比

| 格式 | 文件扩展名 | 特点 | 推荐场景 |
|------|-----------|------|----------|
| **Python** | `.launch.py` | 最灵活，支持逻辑控制、事件处理 | 复杂启动逻辑 |
| **XML** | `.launch.xml` | 声明式，结构清晰 | 简单启动场景 |
| **YAML** | `.launch.yaml` | 简洁，易读 | 中等复杂度 |

## 核心概念

### 1. 节点启动

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='my_package',
            executable='my_node',
            name='custom_name',           # 自定义节点名
            namespace='my_namespace',     # 命名空间
            parameters=[{'my_param': 42}], # 参数
            remappings=[('/old_topic', '/new_topic')],  # 话题重映射
            arguments=['--ros-args', '--log-level', 'info'],
            output='screen',              # 输出到屏幕
        ),
    ])
```

### 2. 参数加载

```python
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration

def generate_launch_description():
    # 声明启动参数
    declare_arg = DeclareLaunchArgument(
        'use_sim_time',
        default_value='true',
        description='是否使用仿真时间'
    )

    return LaunchDescription([
        declare_arg,
        Node(
            package='my_package',
            executable='my_node',
            parameters=[{
                'use_sim_time': LaunchConfiguration('use_sim_time')
            }],
        ),
    ])
```

### 3. 包含其他 Launch 文件

```python
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource

def generate_launch_description():
    other_launch = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            '/path/to/other_launch.py'
        ),
        launch_arguments={'arg1': 'value1'}.items(),
    )

    return LaunchDescription([other_launch])
```

### 4. 条件启动

```python
from launch.conditions import IfCondition, UnlessCondition
from launch.substitutions import LaunchConfiguration

def generate_launch_description():
    return LaunchDescription([
        DeclareLaunchArgument('use_rviz', default_value='true'),
        Node(
            package='rviz2',
            executable='rviz2',
            condition=IfCondition(LaunchConfiguration('use_rviz')),
        ),
    ])
```

### 5. 事件处理

```python
from launch.event_handlers import OnProcessExit, OnProcessStart
from launch.actions import RegisterEventHandler, LogInfo, EmitEvent
from launch.events import Shutdown

def generate_launch_description():
    node = Node(package='my_package', executable='my_node')

    # 节点退出时执行动作
    on_exit = RegisterEventHandler(
        OnProcessExit(
            target_action=node,
            on_exit=[LogInfo(msg='节点已退出'), EmitEvent(event=Shutdown())]
        )
    )

    return LaunchDescription([node, on_exit])
```

## CLI 操作

```bash
# 运行 launch 文件
ros2 launch <package_name> <launch_file>

# 带参数运行
ros2 launch my_package my_launch.py use_sim_time:=true

# 查看 launch 文件内容
ros2 launch my_package my_launch.py --show-args
```

## 完整示例

```python
# robot_bringup.launch.py
import os
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument, IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import LaunchConfiguration, PathJoinSubstitution
from launch_ros.actions import Node
from launch_ros.substitutions import FindPackageShare

def generate_launch_description():
    # 参数声明
    use_sim = DeclareLaunchArgument('use_sim', default_value='true')
    robot_name = DeclareLaunchArgument('robot_name', default_value='my_robot')

    # 配置文件路径
    config_file = PathJoinSubstitution([
        FindPackageShare('my_package'), 'config', 'params.yaml'
    ])

    # 驱动节点
    driver_node = Node(
        package='my_robot_driver',
        executable='driver_node',
        name='driver',
        namespace=LaunchConfiguration('robot_name'),
        parameters=[config_file, {'use_sim_time': LaunchConfiguration('use_sim')}],
        output='screen',
    )

    # 状态发布节点
    state_publisher = Node(
        package='robot_state_publisher',
        executable='robot_state_publisher',
        parameters=[{
            'robot_description': PathJoinSubstitution([
                FindPackageShare('my_package'), 'urdf', 'robot.urdf'
            ])
        }],
    )

    # RViz 可视化
    rviz = Node(
        package='rviz2',
        executable='rviz2',
        arguments=['-d', PathJoinSubstitution([
            FindPackageShare('my_package'), 'rviz', 'default.rviz'
        ])],
        condition=IfCondition(LaunchConfiguration('use_sim')),
    )

    return LaunchDescription([
        use_sim,
        robot_name,
        driver_node,
        state_publisher,
        rviz,
    ])
```

## 相关概念

- [[节点]] — 启动的基本单元
- [[参数]] — 启动时加载配置
- [[工作空间]] — Launch 文件的存放位置
- [[URDF 机器人描述]] — 启动时加载机器人模型
