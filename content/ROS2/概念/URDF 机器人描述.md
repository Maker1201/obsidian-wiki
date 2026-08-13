---
type: concept
area: ros2
tags:
  - ros2
  - urdf
  - robot-model
  - xacro
sources:
  - ROS2 Jazzy 官方文档 Concepts
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/A6rkd2U0fozSLKx7kTqcsKtCnGe
---

# URDF 机器人描述 (Unified Robot Description Format)

## 定义

URDF（Unified Robot Description Format）是 ROS2 中用于**描述机器人几何形状、物理属性和连接关系**的 XML 格式文件。

> **设计哲学**：URDF 将机器人建模为**连杆**（Link）和**关节**（Joint）的树状结构，支持可视化、运动学计算、动力学仿真。

## 核心元素

### 1. 连杆 (Link)

描述刚体的视觉、碰撞和惯性属性：

```xml
<link name="base_link">
    <!-- 视觉属性 -->
    <visual>
        <geometry>
            <box size="0.5 0.3 0.1"/>
        </geometry>
        <material name="blue">
            <color rgba="0 0 1 1"/>
        </material>
    </visual>

    <!-- 碰撞属性 -->
    <collision>
        <geometry>
            <box size="0.5 0.3 0.1"/>
        </geometry>
    </collision>

    <!-- 惯性属性 -->
    <inertial>
        <mass value="5.0"/>
        <origin xyz="0 0 0" rpy="0 0 0"/>
        <inertia ixx="0.01" ixy="0" ixz="0"
                 iyy="0.01" iyz="0"
                 izz="0.01"/>
    </inertial>
</link>
```

### 2. 关节 (Joint)

描述连杆之间的连接关系：

```xml
<!-- 旋转关节 -->
<joint name="shoulder_joint" type="revolute">
    <parent link="base_link"/>
    <child link="arm_link1"/>
    <origin xyz="0 0 0.1" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="-3.14" upper="3.14" effort="100" velocity="1.0"/>
</joint>

<!-- 固定关节 -->
<joint name="laser_joint" type="fixed">
    <parent link="base_link"/>
    <child link="laser_frame"/>
    <origin xyz="0.2 0 0.15" rpy="0 0 0"/>
</joint>
```

### 关节类型

| 类型 | 说明 | 自由度 |
|------|------|--------|
| `revolute` | 旋转关节（有限位） | 1 |
| `continuous` | 旋转关节（无限位） | 1 |
| `prismatic` | 移动关节 | 1 |
| `fixed` | 固定连接 | 0 |
| `floating` | 浮动关节 | 6 |
| `planar` | 平面关节 | 2 |

## 完整 URDF 示例

```xml
<?xml version="1.0"?>
<robot name="my_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">

    <!-- 材料定义 -->
    <material name="blue">
        <color rgba="0 0 1 1"/>
    </material>
    <material name="white">
        <color rgba="1 1 1 1"/>
    </material>

    <!-- 基座 -->
    <link name="base_link">
        <visual>
            <geometry>
                <box size="0.5 0.3 0.1"/>
            </geometry>
            <material name="blue"/>
        </visual>
        <collision>
            <geometry>
                <box size="0.5 0.3 0.1"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="5.0"/>
            <inertia ixx="0.01" ixy="0" ixz="0" iyy="0.01" iyz="0" izz="0.01"/>
        </inertial>
    </link>

    <!-- 激光雷达 -->
    <link name="laser_frame">
        <visual>
            <geometry>
                <cylinder radius="0.05" length="0.04"/>
            </geometry>
            <material name="white"/>
        </visual>
        <collision>
            <geometry>
                <cylinder radius="0.05" length="0.04"/>
            </geometry>
        </collision>
        <inertial>
            <mass value="0.1"/>
            <inertia ixx="0.001" ixy="0" ixz="0" iyy="0.001" iyz="0" izz="0.001"/>
        </inertial>
    </link>

    <!-- 固定关节 -->
    <joint name="laser_joint" type="fixed">
        <parent link="base_link"/>
        <child link="laser_frame"/>
        <origin xyz="0.2 0 0.1" rpy="0 0 0"/>
    </joint>

</robot>
```

## Xacro 宏语言

Xacro 是 URDF 的扩展，支持参数化、宏定义、数学表达式：

```xml
<?xml version="1.0"?>
<robot name="my_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">

    <!-- 属性定义 -->
    <xacro:property name="pi" value="3.14159"/>
    <xacro:property name="wheel_radius" value="0.05"/>
    <xacro:property name="wheel_width" value="0.02"/>

    <!-- 宏定义 -->
    <xacro:macro name="wheel" params="prefix parent *origin">
        <link name="${prefix}_wheel">
            <visual>
                <geometry>
                    <cylinder radius="${wheel_radius}" length="${wheel_width}"/>
                </geometry>
            </visual>
            <collision>
                <geometry>
                    <cylinder radius="${wheel_radius}" length="${wheel_width}"/>
                </geometry>
            </collision>
        </link>

        <joint name="${prefix}_wheel_joint" type="continuous">
            <parent link="${parent}"/>
            <child link="${prefix}_wheel"/>
            <xacro:insert_block name="origin"/>
            <axis xyz="0 0 1"/>
        </joint>
    </xacro:macro>

    <!-- 使用宏 -->
    <xacro:wheel prefix="left" parent="base_link">
        <origin xyz="0 0.15 0" rpy="${-pi/2} 0 0"/>
    </xacro:wheel>
    <xacro:wheel prefix="right" parent="base_link">
        <origin xyz="0 -0.15 0" rpy="${-pi/2} 0 0"/>
    </xacro:wheel>

</robot>
```

## 加载 URDF

### 命令行

```bash
# 检查 URDF 语法
check_urdf robot.urdf

# 转换为图形
urdf_to_graphiz robot.urdf
```

### Launch 文件

```python
from launch_ros.actions import Node
from launch.substitutions import Command, PathJoinSubstitution
from launch_ros.substitutions import FindPackageShare

# 加载 URDF
robot_description = Command([
    'xacro ', PathJoinSubstitution([
        FindPackageShare('my_robot_description'),
        'urdf', 'robot.urdf.xacro'
    ])
])

# 发布机器人状态
robot_state_publisher = Node(
    package='robot_state_publisher',
    executable='robot_state_publisher',
    parameters=[{'robot_description': robot_description}]
)
```

### Python 代码

```python
import xacro
from urdf_parser_py.urdf import URDF

# 解析 xacro
doc = xacro.process_file('robot.urdf.xacro')
urdf_string = doc.toxml()

# 解析 URDF
robot = URDF.from_xml_string(urdf_string)
print(f"机器人名称: {robot.name}")
print(f"连杆数量: {len(robot.links)}")
print(f"关节数量: {len(robot.joints)}")
```

## 与 ROS2 Control 集成

URDF 中定义 `ros2_control` 标签，实现硬件接口：

```xml
<ros2_control name="my_robot_hardware" type="system">
    <hardware>
        <plugin>my_robot/MyRobotHardware</plugin>
    </hardware>

    <joint name="left_wheel_joint">
        <command_interface name="velocity"/>
        <state_interface name="position"/>
        <state_interface name="velocity"/>
    </joint>

    <joint name="right_wheel_joint">
        <command_interface name="velocity"/>
        <state_interface name="position"/>
        <state_interface name="velocity"/>
    </joint>
</ros2_control>
```

## 相关概念

- [[节点]] — 加载 URDF 的节点
- [[tf2 变换库]] — URDF 自动发布静态 TF
- [[Launch 启动系统]] — 启动时加载 URDF
- [[ROS2 Control]] — URDF 定义硬件接口
