---
type: tutorial
area: ros2
tags:
  - launch
  - startup
  - configuration
  - python-launch
  - xml-launch
sources:
  - ros2-design-launch
  - ros2-tutorial-launch
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/VUlDdof6ro4llzx8OaxcOSJPnpe
---

# 使用 Launch 启动系统

> ROS2 Launch 文件用于同时启动和配置多个包含 ROS2 节点的可执行文件。

## 前置条件

- 已安装 ROS2
- 熟悉 [[节点]]、[[参数]] 基本概念
- 了解 Python 或 XML 语法

## Launch 文件格式

ROS2 支持多种 Launch 文件格式：

| 格式 | 扩展名 | 说明 |
|------|--------|------|
| **Python** | `.launch.py` | 推荐，功能最完整 |
| **XML** | `.launch.xml` | 声明式，静态描述 |
| **YAML** | `.launch.yaml` | 较少使用 |

## Python Launch 文件

### 基本结构

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name='turtlesim',
            output='screen',
        ),
        Node(
            package='turtlesim',
            executable='turtle_teleop_key',
            name='teleop',
            output='screen',
        ),
    ])
```

### 常用参数

| 参数 | 说明 | 示例 |
|------|------|------|
| `package` | 包名 | `'turtlesim'` |
| `executable` | 可执行文件 | `'turtlesim_node'` |
| `name` | 节点名称 | `'my_turtle'` |
| `namespace` | 命名空间 | `'/robot1'` |
| `parameters` | 参数列表 | `[{'param1': value1}]` |
| `remappings` | 话题重映射 | `[('old_topic', 'new_topic')]` |
| `arguments` | 命令行参数 | `['--ros-args', '--log-level', 'debug']` |
| `output` | 输出目标 | `'screen'` 或 `'log'` |

### 使用参数

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        DeclareLaunchArgument(
            'turtle_name',
            default_value='turtle1',
            description='Name of the turtle'
        ),
        Node(
            package='turtlesim',
            executable='turtlesim_node',
            name=LaunchConfiguration('turtle_name'),
        ),
    ])
```

### 包含其他 Launch 文件

```python
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch.substitutions import ThisLaunchFileDir

return LaunchDescription([
    IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            [ThisLaunchFileDir(), '/other_launch.py']
        ),
        launch_arguments={'arg1': 'value1'}.items(),
    ),
])
```

## XML Launch 文件

### 基本结构

```xml
<launch>
  <node pkg="turtlesim" exec="turtlesim_node" name="turtlesim" output="screen"/>
  <node pkg="turtlesim" exec="turtle_teleop_key" name="teleop" output="screen"/>
</launch>
```

### 使用参数

```xml
<launch>
  <arg name="turtle_name" default="turtle1" description="Name of the turtle"/>
  
  <node pkg="turtlesim" exec="turtlesim_node" name="$(var turtle_name)"/>
</launch>
```

## 高级特性

### 事件处理器

```python
from launch.event_handlers import OnProcessExit
from launch.actions import RegisterEventHandler, LogInfo

return LaunchDescription([
    Node(package='my_pkg', executable='my_node'),
    RegisterEventHandler(
        OnProcessExit(
            target_action=my_node,
            on_exit=[LogInfo(msg='Node exited!')],
        )
    ),
])
```

### 条件执行

```python
from launch.conditions import IfCondition
from launch.substitutions import LaunchConfiguration

return LaunchDescription([
    DeclareLaunchArgument('use_rviz', default_value='true'),
    Node(
        package='rviz2',
        executable='rviz2',
        condition=IfCondition(LaunchConfiguration('use_rviz')),
    ),
])
```

### 环境变量

```python
from launch.actions import SetEnvironmentVariable, UnsetEnvironmentVariable

return LaunchDescription([
    SetEnvironmentVariable('RCUTILS_LOGGING_USE_ROS_TIME', '1'),
    # ...
])
```

## 管理大型项目

### 目录结构

```
my_robot_bringup/
├── launch/
│   ├── robot.launch.py
│   ├── sensors.launch.py
│   └── navigation.launch.py
├── config/
│   ├── robot_params.yaml
│   └── sensor_params.yaml
├── rviz/
│   └── robot.rviz
├── CMakeLists.txt
└── package.xml
```

### 参数文件 (YAML)

**config/robot_params.yaml**:

```yaml
my_robot:
  ros__parameters:
    max_velocity: 1.0
    acceleration: 0.5
    sensor_rate: 30.0
```

**引用参数文件**:

```python
import os
from ament_index_python.packages import get_package_share_directory

from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    config = os.path.join(
        get_package_share_directory('my_robot_bringup'),
        'config',
        'robot_params.yaml'
    )
    
    return LaunchDescription([
        Node(
            package='my_robot',
            executable='my_node',
            parameters=[config],
        ),
    ])
```

## 运行 Launch 文件

```bash
# 运行 Python Launch 文件
ros2 launch my_package robot.launch.py

# 带参数运行
ros2 launch my_package robot.launch.py turtle_name:=my_turtle

# 运行 XML Launch 文件
ros2 launch my_package robot.launch.xml
```

## 与其他概念的关联

- [[节点]] - Launch 文件启动和配置节点
- [[参数]] - Launch 文件设置节点参数
- [[生命周期节点]] - Launch 文件管理生命周期节点
- [[工作空间]] - Launch 文件在工作空间中运行
- [[tf2 变换库]] - Launch 文件启动静态变换发布器

## 参考资源

- [ROS2 Design - Launch System](https://design.ros2.org/articles/roslaunch.html)
- [ROS2 Tutorial - Launch](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Launch-Main.html)
