---
type: concept
area: ros2
tags: [ros2, moveit, motion-planning, manipulation]
sources: [MoveIt 官方文档 https://moveit.ros.org/]
created: 2026-07-29
updated: 2026-07-29
---

# MoveIt 运动规划 (Motion Planning)

## 定义

MoveIt 是 ROS2 中用于**机械臂运动规划、操作、3D 感知**的集成开发平台，整合了运动规划、碰撞检测、轨迹优化、抓取等功能。

> **设计哲学**：MoveIt 将运动规划算法（OMPL）、碰撞检测（FCL）、轨迹处理（trajectory_processing）等封装为可组合的插件系统，提供统一的规划接口。

## 架构

```
┌─────────────────────────────────────────┐
│          move_group 节点                │
│  (统一接口：规划/执行/抓取)              │
├─────────────────────────────────────────┤
│  Motion Planning │  Collision Detection │
│  (OMPL)          │  (FCL)               │
├─────────────────────────────────────────┤
│  Kinematics      │  Trajectory          │
│  (TRAC-IK/KDL)   │  Processing          │
├─────────────────────────────────────────┤
│  Planning Scene │  Robot Model          │
│  (环境表示)      │  (SRDF/URDF)          │
├─────────────────────────────────────────┤
│  ros2_control   │  Gazebo/Real HW       │
│  (硬件接口)      │  (执行器)             │
└─────────────────────────────────────────┘
```

## 核心概念

### 1. Planning Scene（规划场景）

表示机器人和周围环境的当前状态：
- 机器人关节状态
- 障碍物信息
- 碰撞矩阵

### 2. Robot Model（机器人模型）

- **URDF**：机器人几何/运动学描述
- **SRDF**：语义信息（规划组、末端执行器、初始位姿）

### 3. Planning Groups（规划组）

将机器人关节分组，如：
- `arm`：机械臂关节
- `gripper`：夹爪关节

### 4. End Effector（末端执行器）

定义操作工具（夹爪、吸盘等）

## 配置文件

### SRDF 示例

```xml
<?xml version="1.0"?>
<robot name="my_robot">
    <!-- 规划组 -->
    <group name="arm">
        <chain base_link="arm_base" tip_link="arm_link6"/>
    </group>

    <group name="gripper">
        <joint name="gripper_joint"/>
    </group>

    <!-- 组状态 -->
    <group_state name="home" group="arm">
        <joint name="arm_joint1" value="0"/>
        <joint name="arm_joint2" value="-0.5"/>
        <joint name="arm_joint3" value="0.5"/>
        <joint name="arm_joint4" value="0"/>
        <joint name="arm_joint5" value="0"/>
        <joint name="arm_joint6" value="0"/>
    </group_state>

    <!-- 末端执行器 -->
    <end_effector name="robot_eef" parent_link="arm_link6" group="gripper" parent_group="arm"/>

    <!-- 虚拟关节（连接到世界） -->
    <virtual_joint name="fixed_base" type="fixed" parent_frame="world" child_link="base_link"/>

    <!-- 禁用碰撞 -->
    <disable_collisions link1="arm_link1" link2="arm_link2" reason="Adjacent"/>
</robot>
```

### moveit_config.yaml

```yaml
move_group:
  ros__parameters:
    planning_pipelines:
      pipeline_names: ["ompl", "pilz_industrial_motion_planner"]

    # OMPL 规划器配置
    ompl:
      planner_configs:
        RRTkConfigDefault:
          type: geometric::RRT
          range: 0.0  # 步长，0 表示自动
          goal_bias: 0.05  # 目标导向偏差

        PRMkConfigDefault:
          type: geometric::PRM
          max_nearest_neighbors: 10

      arm:
        planner_configs:
          - RRTkConfigDefault
          - PRMkConfigDefault
        projection_evaluator: joints(arm_joint1,arm_joint2)
        longest_valid_segment_fraction: 0.005

    # 规划场景
    planning_scene_monitor:
      name: "planning_scene_monitor"
      robot_description: "robot_description"
      joint_state_topic: "/joint_states"
      attached_collision_object_topic: "/move_group/planning_scene_monitor"
      publish_planning_scene_topic: "/move_group/publish_planning_scene"
      monitored_topic: "/move_group/monitored_planning_scene"
      wait_for_initial_state_timeout: 10.0

    # 轨迹执行
    trajectory_execution:
      moveit_manage_controllers: true
      trajectory_execution_duration_monitoring: true
      allowed_execution_duration_scaling: 1.2
      allowed_goal_duration_margin: 0.5
```

## Python 使用示例

```python
import rclpy
from rclpy.node import Node
from moveit_msgs.msg import MotionPlanRequest
from moveit.planning import MoveItPy

class MoveItNode(Node):
    def __init__(self):
        super().__init__('moveit_node')
        self.moveit = MoveItPy(node_name="move_it_py")
        self.arm = self.moveit.get_planning_component("arm")

    def plan_to_pose(self, target_pose):
        # 设置目标
        self.arm.set_start_state_to_current_state()
        self.arm.set_goal_state(pose_stamped_msg=target_pose, pose_link="arm_link6")

        # 规划
        plan_result = self.arm.plan()

        if plan_result:
            self.get_logger().info("规划成功")
            # 执行
            self.moveit.execute(plan_result.trajectory, controllers=[])
        else:
            self.get_logger().info("规划失败")

    def plan_to_joint_goal(self, joint_goals):
        self.arm.set_start_state_to_current_state()
        self.arm.set_goal_state(
            joint_goals=joint_goals,
            joint_names=["arm_joint1", "arm_joint2", "arm_joint3",
                        "arm_joint4", "arm_joint5", "arm_joint6"]
        )
        plan_result = self.arm.plan()
        return plan_result
```

## CLI 操作

```bash
# 启动 MoveIt
ros2 launch moveit_config demo.launch.py

# 查看规划组
ros2 service call /move_group/list_planning_groups moveit_msgs/srv/ListPlanningGroups

# 查看当前状态
ros2 topic echo /monitored_planning_scene
```

## Launch 启动

```python
from launch import LaunchDescription
from launch.actions import DeclareLaunchArgument
from launch.substitutions import LaunchConfiguration
from launch_ros.actions import Node
from moveit_configs_utils import MoveItConfigsBuilder

def generate_launch_description():
    moveit_config = MoveItConfigsBuilder("my_robot").to_moveit_configs()

    move_group_node = Node(
        package="move_ros_move_group",
        executable="move_group",
        output="screen",
        parameters=[
            moveit_config.to_dict(),
            {"use_sim_time": True},
        ],
    )

    return LaunchDescription([move_group_node])
```

## 相关概念

- [[节点]] — MoveIt 的 move_group 节点
- [[动作]] — MoveIt 使用动作接口
- [[tf2 变换库]] — MoveIt 依赖 TF
- [[URDF 机器人描述]] — 机器人模型
- [[ROS2 Control]] — 硬件接口
