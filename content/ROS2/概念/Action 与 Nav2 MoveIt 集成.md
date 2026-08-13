---
type: concept
area: ros2
tags:
  - ros2
  - action
  - nav2
  - moveit
  - integration
  - navigation
  - manipulation
  - behavior-tree
  - move-group
sources:
  - nav2-docs
  - moveit-docs
  - ros2-design
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/R5FedKpWEorNN6xiHh0cjVYPnWg
---

# Action 与 Nav2/MoveIt 集成

> 本页面深入讲解 Action 如何在 Nav2 导航栈和 MoveIt 2 运动规划框架中使用，包括架构设计、消息类型、行为树编排、代码示例和最佳实践。

---

## 目录

1. [Action 在 Nav2 中的应用](#action-在-nav2-中的应用)
2. [Action 在 MoveIt 2 中的应用](#action-在-moveit-2-中的应用)
3. [Nav2 vs MoveIt Action 对比](#nav2-vs-moveit-action-对比)
4. [完整代码示例](#完整代码示例)
5. [最佳实践](#最佳实践)

---

## Action 在 Nav2 中的应用

### 架构概览

Nav2 完全基于 Action 构建，所有导航任务都通过 Action Server 暴露：

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户应用层                                │
│  (RViz / 自主程序 / 上层任务规划)                                 │
└──────────────────────────┬──────────────────────────────────────┘
                           │ NavigateToPose Action
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     BT Navigator (行为树导航器)                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  行为树 (Behavior Tree)                                    │  │
│  │  ├── ComputePathToPose Action → Planner Server             │  │
│  │  ├── FollowPath Action → Controller Server                 │  │
│  │  ├── Spin/BackUp Action → Behavior Server                  │  │
│  │  └── SmoothPath Action → Smoother Server                   │  │
│  └──────────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
    │  Planner    │ │ Controller  │ │  Behavior   │
    │  Server     │ │  Server     │ │  Server     │
    └─────────────┘ └─────────────┘ └─────────────┘
```

### Nav2 核心 Action 列表

| Action | 包名 | 服务端 | 功能 |
|--------|------|--------|------|
| `NavigateToPose` | `nav2_msgs` | BT Navigator | 导航到单个目标位姿 |
| `NavigateThroughPoses` | `nav2_msgs` | BT Navigator | 依次导航通过多个位姿 |
| `ComputePathToPose` | `nav2_msgs` | Planner Server | 计算到目标的路径 |
| `ComputePathThroughPoses` | `nav2_msgs` | Planner Server | 计算通过多个位姿的路径 |
| `FollowPath` | `nav2_msgs` | Controller Server | 跟随给定路径 |
| `SmoothPath` | `nav2_msgs` | Smoother Server | 平滑路径 |
| `FollowWaypoints` | `nav2_msgs` | Waypoint Follower | 顺序跟踪路点 |
| `Spin` | `nav2_msgs` | Behavior Server | 原地旋转 |
| `BackUp` | `nav2_msgs` | Behavior Server | 后退 |
| `DriveOnHeading` | `nav2_msgs` | Behavior Server | 沿指定方向行驶 |
| `ComputeRoute` | `nav2_msgs` | Route Server | 基于路由图计算路径 |
| `DockRobot` | `nav2_msgs` | Docking Server | 对接充电坞 |
| `UndockRobot` | `nav2_msgs` | Docking Server | 脱离充电坞 |

### Nav2 Action 消息详解

#### 1. NavigateToPose

```yaml
# Goal (nav2_msgs/action/NavigateToPose)
geometry_msgs/PoseStamped pose    # 目标位姿
string behavior_tree              # 可选：自定义行为树 XML 路径

# Feedback
geometry_msgs/PoseStamped current_pose      # 当前位姿
builtin_interfaces/Duration navigation_time # 已导航时间
int32 number_of_recoveries                  # 恢复行为执行次数
float32 distance_remaining                  # 剩余距离

# Result
std_msgs/Empty result  # 空结果
```

#### 2. ComputePathToPose

```yaml
# Goal (nav2_msgs/action/ComputePathToPose)
geometry_msgs/PoseStamped goal    # 目标位姿
string start                      # 起始位姿（可选）
string planner_id                 # 规划器 ID（可选）

# Feedback
# 无反馈

# Result
nav_msgs/Path path                # 计算得到的路径
double planning_time              # 规划耗时
string planner_id                 # 使用的规划器 ID
```

#### 3. FollowPath

```yaml
# Goal (nav2_msgs/action/FollowPath)
nav_msgs/Path path                # 要跟随的路径
string controller_id              # 控制器 ID（可选）
string goal_checker_id            # 目标检查器 ID（可选）

# Feedback
geometry_msgs/PoseStamped pose    # 当前位姿
float32 speed                     # 当前速度
string controller_id              # 使用的控制器 ID

# Result
std_msgs/Empty result             # 空结果
```

#### 4. SmoothPath

```yaml
# Goal (nav2_msgs/action/SmoothPath)
nav_msgs/Path path                # 原始路径
string smoother_id                # 平滑器 ID（可选）
builtin_interfaces/Duration max_smoothing_duration  # 最大平滑时间
bool check_for_collisions         # 是否检查碰撞

# Feedback
# 无反馈

# Result
nav_msgs/Path smoothed_path       # 平滑后的路径
builtin_interfaces/Duration smoothing_duration  # 实际平滑耗时
bool was_completed                # 是否完成全部平滑
```

### 行为树中的 Action 调用

Nav2 使用 BehaviorTree.CPP 编排 Action 调用：

```xml
<!-- navigate_to_pose_w_replanning_and_recovery.xml -->
<Root ID="TreeToExecute">
    <BehaviorTree ID="MainTree">
        <RecoveryNode number_of_retries="6">
            <PipelineSequence name="NavigateWithReplanning">
                <!-- 1. 检查目标是否更新 -->
                <GoalUpdater input_goal="{goal}" output_goal="{updated_goal}">
                    <ComputePathToPose goal="{updated_goal}" path="{path}" planner_id="GridBased"/>
                </GoalUpdater>
                
                <!-- 2. 跟随路径 -->
                <FollowPath path="{path}" controller_id="FollowPath"/>
                
                <!-- 3. 恢复行为（失败时执行） -->
                <Recovery number_of_retries="1">
                    <Sequence>
                        <Spin spin_dist="3.14"/>
                        <Wait wait_duration="5"/>
                        <BackUp backup_dist="0.3" backup_speed="0.05"/>
                    </Sequence>
                </Recovery>
            </PipelineSequence>
        </RecoveryNode>
    </BehaviorTree>
</Root>
```

### Nav2 Action 客户端（Python）

```python
import rclpy
from rclpy.action import ActionClient
from rclpy.node import Node
from nav2_msgs.action import NavigateToPose, FollowWaypoints
from geometry_msgs.msg import PoseStamped

class Nav2ActionClient(Node):
    def __init__(self):
        super().__init__('nav2_action_client')
        self.nav_client = ActionClient(self, NavigateToPose, 'navigate_to_pose')
        self.waypoint_client = ActionClient(self, FollowWaypoints, 'follow_waypoints')
    
    def navigate_to_pose(self, x, y, theta):
        """导航到目标位姿"""
        goal_msg = NavigateToPose.Goal()
        goal_msg.pose = PoseStamped()
        goal_msg.pose.header.frame_id = 'map'
        goal_msg.pose.header.stamp = self.get_clock().now().to_msg()
        goal_msg.pose.pose.position.x = x
        goal_msg.pose.pose.position.y = y
        # 将欧拉角转换为四元数
        goal_msg.pose.pose.orientation.z = np.sin(theta / 2)
        goal_msg.pose.pose.orientation.w = np.cos(theta / 2)
        
        self.get_logger().info(f'导航到: ({x}, {y}, {theta})')
        
        # 等待 Server
        if not self.nav_client.wait_for_server(timeout_sec=5.0):
            self.get_logger().error('Nav2 Action Server 不可用')
            return False
        
        # 发送目标
        self.send_goal_future = self.nav_client.send_goal_async(
            goal_msg,
            feedback_callback=self.feedback_callback
        )
        self.send_goal_future.add_done_callback(self.goal_response_callback)
        return True
    
    def goal_response_callback(self, future):
        """目标响应回调"""
        goal_handle = future.result()
        if not goal_handle.accepted:
            self.get_logger().error('导航目标被拒绝')
            return
        
        self.get_logger().info('导航目标已接受')
        self.goal_handle = goal_handle
        
        # 请求结果
        self.result_future = goal_handle.get_result_async()
        self.result_future.add_done_callback(self.result_callback)
    
    def feedback_callback(self, feedback_msg):
        """反馈回调 - 实时导航状态"""
        feedback = feedback_msg.feedback
        self.get_logger().info(
            f'当前位置: ({feedback.current_pose.pose.position.x:.2f}, '
            f'{feedback.current_pose.pose.position.y:.2f}), '
            f'剩余距离: {feedback.distance_remaining:.2f}m, '
            f'已用时间: {feedback.navigation_time.sec}s, '
            f'恢复次数: {feedback.number_of_recoveries}'
        )
    
    def result_callback(self, future):
        """结果回调"""
        result = future.result()
        status = result.status
        
        if status == GoalStatus.STATUS_SUCCEEDED:
            self.get_logger().info('导航成功！')
        elif status == GoalStatus.STATUS_ABORTED:
            self.get_logger().error('导航被中止')
        elif status == GoalStatus.STATUS_CANCELED:
            self.get_logger().info('导航已取消')
    
    def cancel_navigation(self):
        """取消当前导航"""
        if hasattr(self, 'goal_handle'):
            self.get_logger().info('请求取消导航')
            self.goal_handle.cancel_goal_async()
    
    def follow_waypoints(self, waypoints):
        """跟随多个路点"""
        goal_msg = FollowWaypoints.Goal()
        
        for x, y, theta in waypoints:
            pose = PoseStamped()
            pose.header.frame_id = 'map'
            pose.pose.position.x = x
            pose.pose.position.y = y
            pose.pose.orientation.z = np.sin(theta / 2)
            pose.pose.orientation.w = np.cos(theta / 2)
            goal_msg.poses.append(pose)
        
        self.waypoint_client.wait_for_server()
        self.waypoint_client.send_goal_async(goal_msg)
```

### Nav2 Action 客户端（C++）

```cpp
#include <rclcpp/rclcpp.hpp>
#include <rclcpp_action/rclcpp_action.hpp>
#include <nav2_msgs/action/navigate_to_pose.hpp>
#include <geometry_msgs/msg/pose_stamped.hpp>

class Nav2ActionClient : public rclcpp::Node {
public:
    using NavigateToPose = nav2_msgs::action::NavigateToPose;
    using GoalHandleNav = rclcpp_action::ClientGoalHandle<NavigateToPose>;

    Nav2ActionClient() : Node("nav2_action_client") {
        client_ = rclcpp_action::create_client<NavigateToPose>(this, "navigate_to_pose");
    }

    void navigateToPose(double x, double y, double theta) {
        if (!client_->wait_for_action_server(std::chrono::seconds(5))) {
            RCLCPP_ERROR(get_logger(), "Nav2 Action Server 不可用");
            return;
        }

        auto goal_msg = NavigateToPose::Goal();
        goal_msg.pose.header.frame_id = "map";
        goal_msg.pose.header.stamp = now();
        goal_msg.pose.pose.position.x = x;
        goal_msg.pose.pose.position.y = y;
        goal_msg.pose.pose.orientation.z = std::sin(theta / 2);
        goal_msg.pose.pose.orientation.w = std::cos(theta / 2);

        auto send_goal_options = rclcpp_action::Client<NavigateToPose>::SendGoalOptions();
        send_goal_options.goal_response_callback =
            std::bind(&Nav2ActionClient::goal_response_callback, this, _1);
        send_goal_options.feedback_callback =
            std::bind(&Nav2ActionClient::feedback_callback, this, _1, _2);
        send_goal_options.result_callback =
            std::bind(&Nav2ActionClient::result_callback, this, _1);

        client_->async_send_goal(goal_msg, send_goal_options);
    }

private:
    void goal_response_callback(std::shared_ptr<GoalHandleNav> goal_handle) {
        if (!goal_handle) {
            RCLCPP_ERROR(get_logger(), "目标被拒绝");
        } else {
            RCLCPP_INFO(get_logger(), "目标已接受");
        }
    }

    void feedback_callback(
        GoalHandleNav::SharedPtr,
        const std::shared_ptr<const NavigateToPose::Feedback> feedback) {
        RCLCPP_INFO(get_logger(),
            "剩余距离: %.2fm, 已用时间: %lds",
            feedback->distance_remaining,
            feedback->navigation_time.sec);
    }

    void result_callback(const GoalHandleNav::WrappedResult& result) {
        switch (result.code) {
            case rclcpp_action::ResultCode::SUCCEEDED:
                RCLCPP_INFO(get_logger(), "导航成功！");
                break;
            case rclcpp_action::ResultCode::ABORTED:
                RCLCPP_ERROR(get_logger(), "导航被中止");
                break;
            case rclcpp_action::ResultCode::CANCELED:
                RCLCPP_INFO(get_logger(), "导航已取消");
                break;
            default:
                break;
        }
    }

    rclcpp_action::Client<NavigateToPose>::SharedPtr client_;
};
```

---

## Action 在 MoveIt 2 中的应用

### 架构概览

MoveIt 2 通过 Action Server 暴露运动规划和操作功能：

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户应用层                                │
│  (C++ API / Python API / RViz 插件)                              │
└──────────────────────────┬──────────────────────────────────────┘
                           │
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
    │ MoveGroup  │ │ Pickup/Place│ │  Cartesian  │
    │  Action    │ │   Action    │ │   Path      │
    └──────┬──────┘ └──────┬──────┘ └──────┬──────┘
           │               │               │
           ▼               ▼               ▼
    ┌─────────────────────────────────────────────────────────────┐
    │                    move_group 节点                            │
    │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
    │  │ 运动规划 │ │ 碰撞检测 │ │ 运动学   │ │ 轨迹处理 │       │
    │  │ (OMPL)   │ │ (FCL)    │ │ (KDL)    │ │ (时间参数)│       │
    │  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
    └──────────────────────────┬──────────────────────────────────┘
                               │ FollowJointTrajectory Action
                               ▼
                    ┌─────────────────────┐
                    │   ros2_control      │
                    │ (硬件接口/控制器)     │
                    └─────────────────────┘
```

### MoveIt 2 核心 Action 列表

| Action | 包名 | 服务端 | 功能 |
|--------|------|--------|------|
| `MoveGroup` | `moveit_msgs` | move_group | 通用运动规划 |
| `ExecuteTrajectory` | `moveit_msgs` | move_group | 执行轨迹 |
| `Pickup` | `moveit_msgs` | move_group | 抓取物体 |
| `Place` | `moveit_msgs` | move_group | 放置物体 |
| `MoveGroupSequence` | `moveit_msgs` | move_group | 序列运动规划 |
| `GetMotionPlan` | `moveit_msgs` | move_group | 获取运动规划（服务） |
| `ApplyPlanningScene` | `moveit_msgs` | move_group | 应用场景（服务） |
| `FollowJointTrajectory` | `control_msgs` | ros2_control | 关节轨迹执行 |
| `GripperCommand` | `control_msgs` | ros2_control | 夹爪控制 |

### MoveIt 2 Action 消息详解

#### 1. MoveGroup Action

```yaml
# Goal (moveit_msgs/action/MoveGroup)
moveit_msgs/MotionPlanRequest request  # 运动规划请求

#  MotionPlanRequest 包含:
#  - workspace_parameters: 工作空间参数
#  - start_state: 起始状态
#  - goal_constraints: 目标约束
#  - path_constraints: 路径约束
#  - trajectory_constraints: 轨迹约束
#  - planner_id: 规划器 ID
#  - group_name: 规划组名称
#  - num_planning_attempts: 规划尝试次数
#  - allowed_planning_time: 允许规划时间

# Feedback
# 无反馈

# Result
moveit_msgs/MotionPlanResponse response  # 规划响应
# 包含:
#  - trajectory_start: 轨迹起始状态
#  - group_name: 规划组名称
#  - robot_trajectory: 机器人轨迹
#  - planning_time: 规划耗时
#  - error_code: 错误码
```

#### 2. Pickup Action

```yaml
# Goal (moveit_msgs/action/Pickup)
string target_name                    # 目标物体名称
string group_name                     # 规划组名称
string end_effector                  # 末端执行器名称
moveit_msgs/Grasp[] grasps           # 抓取候选列表
int32 max_grasp_attempts             # 最大抓取尝试次数
string support_surface_name          # 支撑面名称
bool allow_gripper_support_collision # 允许夹爪与支撑面碰撞
string attached_object_touch_links   # 接触链接

# Feedback
string state                          # 当前状态描述

# Result
moveit_msgs/MoveItErrorCodes error_code  # 错误码
moveit_msgs/RobotTrajectory arm_motion   # 手臂运动轨迹
moveit_msgs/Grasp grasp                  # 使用的抓取
duration plan_duration                    # 规划耗时
```

#### 3. Grasp 消息详解

```yaml
# moveit_msgs/Grasp
string id                              # 抓取 ID
geometry_msgs/PoseStamped grasp_pose   # 抓取位姿
float64 grasp_quality                  # 抓取质量评分

# 接近参数
geometry_msgs/Vector3Stamped approach_direction  # 接近方向
float64 desired_approach_distance                 # 期望接近距离
float64 min_approach_distance                    # 最小接近距离

# 回退参数
geometry_msgs/Vector3Stamped retreat_direction   # 回退方向
float64 desired_retreat_distance                 # 期望回退距离
float64 min_retreat_distance                    # 最小回退距离

# 预抓取姿态（夹爪打开）
trajectory_msgs/JointTrajectory pre_grasp_posture

# 抓取姿态（夹爪闭合）
trajectory_msgs/JointTrajectory grasp_posture

# 最大接触力
float64 max_contact_force

# 允许触碰的链接名称
string[] allowed_touch_objects
```

### MoveIt 2 Action 客户端（Python）

```python
import rclpy
from rclpy.node import Node
from moveit_msgs.action import MoveGroup, Pickup, Place
from moveit_msgs.msg import (
    MotionPlanRequest, Constraints, PositionConstraint,
    OrientationConstraint, JointConstraint, Grasp,
    PlanningOptions, RobotState
)
from geometry_msgs.msg import PoseStamped, Vector3, Vector3Stamped
from shape_msgs.msg import SolidPrimitive
from rclpy.action import ActionClient
import numpy as np

class MoveItActionClient(Node):
    def __init__(self):
        super().__init__('moveit_action_client')
        self.move_client = ActionClient(self, MoveGroup, 'move_action')
        self.pickup_client = ActionClient(self, Pickup, 'pickup')
        self.place_client = ActionClient(self, Place, 'place')
    
    def plan_to_pose(self, target_pose, group_name="panda_arm"):
        """规划到目标位姿"""
        goal_msg = MoveGroup.Goal()
        
        # 设置规划请求
        request = MotionPlanRequest()
        request.group_name = group_name
        request.num_planning_attempts = 5
        request.allowed_planning_time = 5.0
        request.max_velocity_scaling_factor = 0.5
        request.max_acceleration_scaling_factor = 0.5
        
        # 设置目标约束
        constraints = Constraints()
        
        # 位置约束
        pos_constraint = PositionConstraint()
        pos_constraint.header.frame_id = "panda_link0"
        pos_constraint.link_name = "panda_link8"
        pos_constraint.target_point_offset = Vector3(x=0.0, y=0.0, z=0.0)
        # 设置约束区域（球体，半径 0.01m）
        primitive = SolidPrimitive()
        primitive.type = SolidPrimitive.SPHERE
        primitive.dimensions = [0.01]
        pos_constraint.constraint_region.primitives.append(primitive)
        pose = PoseStamped()
        pose.pose = target_pose
        pos_constraint.constraint_region.primitive_poses.append(pose)
        pos_constraint.weight = 1.0
        constraints.position_constraints.append(pos_constraint)
        
        # 方向约束
        ori_constraint = OrientationConstraint()
        ori_constraint.header.frame_id = "panda_link0"
        ori_constraint.link_name = "panda_link8"
        ori_constraint.orientation = target_pose.orientation
        ori_constraint.absolute_x_axis_tolerance = 0.01
        ori_constraint.absolute_y_axis_tolerance = 0.01
        ori_constraint.absolute_z_axis_tolerance = 0.01
        ori_constraint.weight = 1.0
        constraints.orientation_constraints.append(ori_constraint)
        
        request.goal_constraints.append(constraints)
        goal_msg.request = request
        
        # 发送目标
        self.move_client.wait_for_server()
        self.send_goal_future = self.move_client.send_goal_async(goal_msg)
        self.send_goal_future.add_done_callback(self.move_response_callback)
    
    def move_response_callback(self, future):
        """运动规划响应回调"""
        goal_handle = future.result()
        if not goal_handle.accepted:
            self.get_logger().error('运动规划目标被拒绝')
            return
        
        self.get_logger().info('运动规划目标已接受')
        self.result_future = goal_handle.get_result_async()
        self.result_future.add_done_callback(self.move_result_callback)
    
    def move_result_callback(self, future):
        """运动规划结果回调"""
        result = future.result()
        error_code = result.result.error_code.val
        
        if error_code == 1:  # SUCCESS
            self.get_logger().info(
                f'规划成功！耗时: {result.result.planning_time:.2f}s')
            # 执行轨迹
            self.execute_trajectory(result.result.planned_trajectory)
        else:
            self.get_logger().error(f'规划失败，错误码: {error_code}')
    
    def pick_object(self, object_name, grasps):
        """抓取物体"""
        goal_msg = Pickup.Goal()
        goal_msg.target_name = object_name
        goal_msg.group_name = "panda_arm"
        goal_msg.end_effector = "panda_hand"
        goal_msg.support_surface_name = "table"
        goal_msg.allow_gripper_support_collision = True
        
        # 设置抓取候选
        for grasp_pose, quality in grasps:
            grasp = Grasp()
            grasp.grasp_pose = grasp_pose
            grasp.grasp_quality = quality
            
            # 设置接近方向（沿 Z 轴）
            approach_dir = Vector3Stamped()
            approach_dir.header.frame_id = "panda_link8"
            approach_dir.vector.z = -1.0
            grasp.approach_direction = approach_dir
            grasp.desired_approach_distance = 0.1
            grasp.min_approach_distance = 0.05
            
            # 设置回退方向
            retreat_dir = Vector3Stamped()
            retreat_dir.header.frame_id = "panda_link0"
            retreat_dir.vector.z = 1.0
            grasp.retreat_direction = retreat_dir
            grasp.desired_retreat_distance = 0.1
            grasp.min_retreat_distance = 0.05
            
            goal_msg.grasps.append(grasp)
        
        self.pickup_client.wait_for_server()
        self.pickup_client.send_goal_async(
            goal_msg, feedback_callback=self.pickup_feedback_callback)
    
    def pickup_feedback_callback(self, feedback_msg):
        """抓取反馈回调"""
        self.get_logger().info(f'抓取状态: {feedback_msg.feedback.state}')
    
    def execute_trajectory(self, trajectory):
        """执行规划好的轨迹"""
        from moveit_msgs.action import ExecuteTrajectory
        
        exec_client = ActionClient(self, ExecuteTrajectory, 'execute_trajectory')
        exec_client.wait_for_server()
        
        goal = ExecuteTrajectory.Goal()
        goal.trajectory = trajectory
        
        exec_client.send_goal_async(goal)
```

### MoveIt 2 Action 客户端（C++）

```cpp
#include <rclcpp/rclcpp.hpp>
#include <rclcpp_action/rclcpp_action.hpp>
#include <moveit_msgs/action/move_group.hpp>
#include <moveit_msgs/msg/motion_plan_request.hpp>
#include <moveit_msgs/msg/constraints.hpp>
#include <geometry_msgs/msg/pose_stamped.hpp>

class MoveItActionClient : public rclcpp::Node {
public:
    using MoveGroup = moveit_msgs::action::MoveGroup;
    using GoalHandleMoveGroup = rclcpp_action::ClientGoalHandle<MoveGroup>;

    MoveItActionClient() : Node("moveit_action_client") {
        client_ = rclcpp_action::create_client<MoveGroup>(this, "move_action");
    }

    void planToPose(const geometry_msgs::msg::Pose& target_pose,
                    const std::string& group_name = "panda_arm") {
        if (!client_->wait_for_action_server(std::chrono::seconds(5))) {
            RCLCPP_ERROR(get_logger(), "MoveIt Action Server 不可用");
            return;
        }

        auto goal_msg = MoveGroup::Goal();
        goal_msg.request.group_name = group_name;
        goal_msg.request.num_planning_attempts = 5;
        goal_msg.request.allowed_planning_time = 5.0;
        goal_msg.request.max_velocity_scaling_factor = 0.5;

        // 设置约束
        moveit_msgs::msg::Constraints constraints;
        
        // 位置约束
        moveit_msgs::msg::PositionConstraint pos_constraint;
        pos_constraint.header.frame_id = "panda_link0";
        pos_constraint.link_name = "panda_link8";
        pos_constraint.weight = 1.0;
        constraints.position_constraints.push_back(pos_constraint);

        // 方向约束
        moveit_msgs::msg::OrientationConstraint ori_constraint;
        ori_constraint.header.frame_id = "panda_link0";
        ori_constraint.link_name = "panda_link8";
        ori_constraint.orientation = target_pose.orientation;
        ori_constraint.absolute_x_axis_tolerance = 0.01;
        ori_constraint.absolute_y_axis_tolerance = 0.01;
        ori_constraint.absolute_z_axis_tolerance = 0.01;
        ori_constraint.weight = 1.0;
        constraints.orientation_constraints.push_back(ori_constraint);

        goal_msg.request.goal_constraints.push_back(constraints);

        auto send_goal_options = rclcpp_action::Client<MoveGroup>::SendGoalOptions();
        send_goal_options.goal_response_callback =
            std::bind(&MoveItActionClient::goal_response_callback, this, _1);
        send_goal_options.result_callback =
            std::bind(&MoveItActionClient::result_callback, this, _1);

        client_->async_send_goal(goal_msg, send_goal_options);
    }

private:
    void goal_response_callback(std::shared_ptr<GoalHandleMoveGroup> goal_handle) {
        if (!goal_handle) {
            RCLCPP_ERROR(get_logger(), "运动规划目标被拒绝");
        } else {
            RCLCPP_INFO(get_logger(), "运动规划目标已接受");
        }
    }

    void result_callback(const GoalHandleMoveGroup::WrappedResult& result) {
        if (result.code == rclcpp_action::ResultCode::SUCCEEDED) {
            if (result.result->error_code.val == moveit_msgs::msg::MoveItErrorCodes::SUCCESS) {
                RCLCPP_INFO(get_logger(), "规划成功！耗时: %.2fs",
                    result.result->planning_time);
            } else {
                RCLCPP_ERROR(get_logger(), "规划失败，错误码: %d",
                    result.result->error_code.val);
            }
        }
    }

    rclcpp_action::Client<MoveGroup>::SharedPtr client_;
};
```

---

## Nav2 vs MoveIt Action 对比

| 特性 | Nav2 | MoveIt 2 |
|------|------|----------|
| **主要 Action** | NavigateToPose, FollowPath | MoveGroup, Pickup, Place |
| **反馈内容** | 实时位姿、剩余距离、恢复次数 | 当前状态字符串 |
| **行为树编排** | 是（BehaviorTree.CPP） | 否（直接调用或 MTC） |
| **取消支持** | 完整（随时取消导航） | 完整（取消规划/执行） |
| **抢占支持** | 是（新目标抢占） | 是（新规划抢占） |
| **生命周期管理** | 所有节点均为 Lifecycle Node | 部分节点支持 |
| **QoS 配置** | 可配置各组件 QoS | 默认配置 |
| **参数体系** | YAML 参数文件 | YAML + SRDF |
| **仿真支持** | Gazebo/Ignition | Gazebo/Isaac Sim |
| **典型客户端** | RViz Nav2 插件 | RViz Motion Planning 插件 |

---

## 完整代码示例

### 示例 1：Nav2 多目标巡逻

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from nav2_msgs.action import NavigateToPose
from geometry_msgs.msg import PoseStamped
import math

class PatrolNode(Node):
    """巡逻节点：依次导航到多个目标点"""
    
    def __init__(self):
        super().__init__('patrol_node')
        self.nav_client = ActionClient(self, NavigateToPose, 'navigate_to_pose')
        self.current_goal = 0
        self.waypoints = [
            (1.0, 0.0, 0.0),
            (1.0, 1.0, math.pi/2),
            (0.0, 1.0, math.pi),
            (0.0, 0.0, -math.pi/2),
        ]
    
    def start_patrol(self):
        self.get_logger().info('开始巡逻...')
        self.navigate_to_next()
    
    def navigate_to_next(self):
        if self.current_goal >= len(self.waypoints):
            self.current_goal = 0
        
        x, y, theta = self.waypoints[self.current_goal]
        
        goal_msg = NavigateToPose.Goal()
        goal_msg.pose = PoseStamped()
        goal_msg.pose.header.frame_id = 'map'
        goal_msg.pose.pose.position.x = x
        goal_msg.pose.pose.position.y = y
        goal_msg.pose.pose.orientation.z = math.sin(theta / 2)
        goal_msg.pose.pose.orientation.w = math.cos(theta / 2)
        
        self.nav_client.wait_for_server()
        self.send_goal_future = self.nav_client.send_goal_async(
            goal_msg, feedback_callback=self.feedback_callback)
        self.send_goal_future.add_done_callback(self.goal_response_callback)
    
    def goal_response_callback(self, future):
        goal_handle = future.result()
        if not goal_handle.accepted:
            self.get_logger().error('目标被拒绝')
            return
        self.result_future = goal_handle.get_result_async()
        self.result_future.add_done_callback(self.result_callback)
    
    def feedback_callback(self, feedback_msg):
        fb = feedback_msg.feedback
        self.get_logger().info(
            f'剩余: {fb.distance_remaining:.2f}m, '
            f'恢复次数: {fb.number_of_recoveries}')
    
    def result_callback(self, future):
        result = future.result()
        if result.status == GoalStatus.STATUS_SUCCEEDED:
            self.get_logger().info(f'目标 {self.current_goal + 1} 到达！')
            self.current_goal += 1
            self.timer = self.create_timer(2.0, self.navigate_to_next)
```

### 示例 2：MoveIt 抓取 + 放置

```python
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient
from moveit_msgs.action import Pickup, Place
from moveit_msgs.msg import Grasp
from geometry_msgs.msg import PoseStamped, Vector3Stamped

class PickAndPlaceNode(Node):
    def __init__(self):
        super().__init__('pick_and_place_node')
        self.pickup_client = ActionClient(self, Pickup, 'pickup')
        self.place_client = ActionClient(self, Place, 'place')
    
    def pick(self, object_pose, object_name="object"):
        goal_msg = Pickup.Goal()
        goal_msg.target_name = object_name
        goal_msg.group_name = "panda_arm"
        
        grasp = Grasp()
        grasp.grasp_pose = object_pose
        grasp.grasp_quality = 1.0
        
        # 接近方向
        approach = Vector3Stamped()
        approach.header.frame_id = "panda_link8"
        approach.vector.z = -1.0
        grasp.approach_direction = approach
        grasp.desired_approach_distance = 0.1
        
        # 回退方向
        retreat = Vector3Stamped()
        retreat.header.frame_id = "panda_link0"
        retreat.vector.z = 1.0
        grasp.retreat_direction = retreat
        grasp.desired_retreat_distance = 0.1
        
        goal_msg.grasps.append(grasp)
        
        self.pickup_client.wait_for_server()
        self.pickup_client.send_goal_async(
            goal_msg, feedback_callback=self.pickup_feedback_cb)
    
    def place(self, place_pose, object_name="object"):
        goal_msg = Place.Goal()
        goal_msg.group_name = "panda_arm"
        goal_msg.attached_object_name = object_name
        goal_msg.place_locations.append(place_pose)
        
        self.place_client.wait_for_server()
        self.place_client.send_goal_async(goal_msg)
    
    def pickup_feedback_cb(self, feedback_msg):
        self.get_logger().info(f'抓取状态: {feedback_msg.feedback.state}')
```

### 示例 3：Nav2 + MoveIt 联合（导航 + 抓取）

```python
class NavPickAndPlaceNode(Node):
    """导航 + 抓取联合节点"""
    
    def __init__(self):
        super().__init__('nav_pick_and_place_node')
        self.nav_client = ActionClient(self, NavigateToPose, 'navigate_to_pose')
        self.pickup_client = ActionClient(self, Pickup, 'pickup')
        self.place_client = ActionClient(self, Place, 'place')
    
    def execute_mission(self):
        """执行完整任务"""
        self.navigate_to_object()
    
    def navigate_to_object(self):
        goal_msg = NavigateToPose.Goal()
        goal_msg.pose.header.frame_id = 'map'
        goal_msg.pose.pose.position.x = 2.0
        goal_msg.pose.pose.position.y = 1.0
        
        self.nav_client.wait_for_server()
        self.nav_client.send_goal_async(goal_msg).add_done_callback(
            self.nav_response_cb)
    
    def nav_response_cb(self, future):
        goal_handle = future.result()
        if goal_handle.accepted:
            goal_handle.get_result_async().add_done_callback(self.nav_result_cb)
    
    def nav_result_cb(self, future):
        if future.result().status == GoalStatus.STATUS_SUCCEEDED:
            self.get_logger().info('到达物体位置，开始抓取...')
            self.pick_object()
    
    def pick_object(self):
        goal_msg = Pickup.Goal()
        goal_msg.target_name = "target_object"
        goal_msg.group_name = "panda_arm"
        # ... 设置抓取参数
        self.pickup_client.wait_for_server()
        self.pickup_client.send_goal_async(goal_msg)
```

---

## 最佳实践

### 1. 客户端设计

| 实践 | 说明 |
|------|------|
| **等待 Server 就绪** | 调用 `wait_for_server()` 确保 Server 可用 |
| **设置超时** | 为 `get_result_async()` 设置合理超时 |
| **处理所有回调** | 实现 goal_response、feedback、result 三个回调 |
| **支持取消** | 提供取消接口，处理取消响应 |
| **追踪目标状态** | 保存 `goal_handle` 以追踪和管理目标 |
| **错误恢复** | 根据错误码执行恢复策略 |

### 2. 服务端设计

| 实践 | 说明 |
|------|------|
| **使用独立线程** | `handle_accepted` 中启动新线程执行 |
| **定期检查取消** | 在 `execute_callback` 循环中检查 `is_cancel_requested()` |
| **发布有意义的反馈** | 反馈应包含进度、预计剩余时间 |
| **合理拒绝目标** | 在 `goal_callback` 中验证目标合法性 |
| **使用互斥回调组** | 确保单目标执行，避免资源竞争 |

### 3. 调试技巧

```bash
# 查看所有 Action
ros2 action list -t

# 查看 Action 详情
ros2 action info /navigate_to_pose

# 监控反馈话题
ros2 topic echo /navigate_to_pose/_feedback

# 监控状态话题
ros2 topic echo /navigate_to_pose/_status

# 手动发送目标（Nav2）
ros2 action send_goal -f /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: map}, pose: {position: {x: 1.0, y: 2.0}}}}"

# 手动发送目标（MoveIt）
ros2 action send_goal /move_action moveit_msgs/action/MoveGroup \
  "{request: {group_name: panda_arm, allowed_planning_time: 5.0}}"

# 取消目标
ros2 service call /navigate_to_pose/_action/cancel_goal \
  action_msgs/srv/CancelGoal
```

### 4. 性能优化

| 优化 | 说明 |
|------|------|
| **使用组合式启动** | Nav2 默认将所有节点组合到单个进程 |
| **配置 QoS** | Feedback 使用 Best Effort 减少延迟 |
| **限制并发** | 使用互斥回调组限制同时执行的目标数 |
| **预加载行为树** | 避免运行时加载 XML 文件 |

---

## 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| Action Server 不可用 | 节点未启动或名称错误 | 检查 `ros2 action list` 确认 Server 名称 |
| 目标被拒绝 | 目标不合理或资源冲突 | 检查 `goal_callback` 日志 |
| 无反馈 | 未注册 feedback_callback | 在 send_goal_options 中注册 |
| 结果超时 | 执行时间过长 | 设置合理超时，检查执行逻辑 |
| 取消无效 | 未检查 is_cancel_requested | 在 execute 循环中定期检查 |
| Nav2 导航失败 | 路径规划失败或控制器发散 | 检查 Costmap 和控制器参数 |
| MoveIt 规划失败 | 无解或碰撞 | 检查约束条件和碰撞环境 |

---

## 与其他概念的关联

- [[动作]] - Action 核心概念详解
- [[Nav2 导航栈架构]] - Nav2 整体架构
- [[Nav2 路径规划器]] - Nav2 规划器 Action
- [[Nav2 控制器]] - Nav2 控制器 Action
- [[MoveIt2 运动规划架构]] - MoveIt2 整体架构
- [[运动规划算法 OMPL]] - MoveIt 规划器
- [[碰撞检测 FCL]] - MoveIt 碰撞检测
- [[抓取规划 Grasp Planning]] - MoveIt 抓取 Action
- [[MoveIt Task Constructor]] - 任务级规划
- [[生命周期节点]] - Nav2 节点生命周期管理
- [[行为树]] - Nav2 行为树编排

## 参考资源

- [Nav2 Documentation](https://docs.nav2.org/)
- [MoveIt Documentation](https://moveit.ros.org/documentation/)
- [ROS2 Design - Actions](https://design.ros2.org/articles/actions.html)
- [Nav2 BT Navigator](https://docs.nav2.org/behavior_trees/index.html)
- [MoveIt C++ Tutorial](https://moveit.github.io/moveit_tutorials/)