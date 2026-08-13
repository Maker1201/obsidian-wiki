---
type: tutorial
area: ros2
tags:
  - moveit2
  - motion-planning
  - move-group
  - ros2
  - tutorial
sources:
  - https://moveit.github.io/moveit_tutorials/doc/move_group_interface/move_group_interface_tutorial.html
  - https://moveit.github.io/moveit_tutorials/doc/planning_scene/planning_scene_tutorial.html
  - https://moveit.github.io/moveit_tutorials/doc/planning_scene_ros_api/planning_scene_ros_api_tutorial.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/EIHLdm9zBoNjP6x9r31cVPpxnUc
---

# MoveIt 2 运动规划实战教程

> 本教程通过实际代码示例介绍 MoveIt 2 的运动规划功能，包括 Move Group 接口、规划场景、碰撞检测和轨迹执行。

## 1. 环境设置

### 1.1 启动 Demo

```bash
# 终端 1：启动 Panda 机器人 demo
ros2 launch moveit_resources_panda_moveit_config demo.launch.py
```

### 1.2 工作空间

```bash
# 创建功能包
ros2 pkg create --build-type acmake moveit2_tutorial \
  --dependencies moveit_ros_planning_interface rclcpp
```

## 2. Move Group 接口

### 2.1 基本初始化

```cpp
#include <moveit/move_group_interface/move_group_interface.h>
#include <moveit/planning_scene_interface/planning_scene_interface.h>
#include <moveit_visual_tools/moveit_visual_tools.h>

// 定义规划组
static const std::string PLANNING_GROUP = "panda_arm";

// 创建 MoveGroupInterface
moveit::planning_interface::MoveGroupInterface move_group(PLANNING_GROUP);

// 创建 PlanningSceneInterface
moveit::planning_interface::PlanningSceneInterface planning_scene_interface;

// 获取关节模型组
const moveit::core::JointModelGroup* joint_model_group =
    move_group.getCurrentState()->getJointModelGroup(PLANNING_GROUP);
```

### 2.2 基本信息获取

```cpp
// 获取规划帧
ROS_INFO("Planning frame: %s", move_group.getPlanningFrame().c_str());

// 获取末端执行器链接
ROS_INFO("End effector link: %s", move_group.getEndEffectorLink().c_str());

// 获取所有规划组
auto group_names = move_group.getJointModelGroupNames();
for (const auto& name : group_names) {
    ROS_INFO("Group: %s", name.c_str());
}
```

## 3. 位姿目标规划

### 3.1 设置位姿目标

```cpp
// 创建目标位姿
geometry_msgs::msg::Pose target_pose1;
target_pose1.orientation.w = 1.0;
target_pose1.position.x = 0.28;
target_pose1.position.y = -0.2;
target_pose1.position.z = 0.5;

// 设置目标
move_group.setPoseTarget(target_pose1);

// 设置目标容差
move_group.setGoalTolerance(0.01);  // 1cm
```

### 3.2 规划与执行

```cpp
// 规划
moveit::planning_interface::MoveGroupInterface::Plan my_plan;
bool success = (move_group.plan(my_plan) == moveit::core::MoveItErrorCode::SUCCESS);

if (success) {
    // 可视化轨迹
    namespace rvt = rviz_visual_tools;
    moveit_visual_tools::MoveitVisualTools visual_tools("panda_link0");
    visual_tools.publishTrajectoryLine(my_plan.trajectory, joint_model_group);
    visual_tools.trigger();
    
    // 执行
    move_group.execute(my_plan);
} else {
    ROS_ERROR("Planning failed!");
}
```

### 3.3 单次调用（推荐）

```cpp
// 更健壮的方式：内部规划 + 执行
move_group.move();
```

## 4. 关节空间目标

### 4.1 设置关节值

```cpp
// 获取当前状态
moveit::core::RobotStatePtr current_state = move_group.getCurrentState();
std::vector<double> joint_group_positions;
current_state->copyJointGroupPositions(joint_model_group, joint_group_positions);

// 修改关节值
joint_group_positions[0] = -1.0;  // rad
joint_group_positions[1] = -0.5;
joint_group_positions[2] = 0.0;
joint_group_positions[3] = -1.0;
joint_group_positions[4] = 0.0;
joint_group_positions[5] = 0.5;
joint_group_positions[6] = 0.5;

// 设置目标
move_group.setJointValueTarget(joint_group_positions);

// 设置速度/加速度缩放
move_group.setMaxVelocityScalingFactor(0.05);
move_group.setMaxAccelerationScalingFactor(0.05);
```

### 4.2 规划与执行

```cpp
moveit::planning_interface::MoveGroupInterface::Plan plan;
bool success = (move_group.plan(plan) == moveit::core::MoveItErrorCode::SUCCESS);
if (success) {
    move_group.execute(plan);
}
```

## 5. 路径约束

### 5.1 方向约束

```cpp
// 创建方向约束
moveit_msgs::msg::OrientationConstraint ocm;
ocm.link_name = "panda_link8";
ocm.header.frame_id = "panda_link0";
ocm.orientation.w = 1.0;
ocm.absolute_x_axis_tolerance = 0.1;  // rad
ocm.absolute_y_axis_tolerance = 0.1;
ocm.absolute_z_axis_tolerance = M_PI;
ocm.weight = 1.0;

// 添加约束
moveit_msgs::msg::Constraints path_constraints;
path_constraints.orientation_constraints.push_back(ocm);
move_group.setPathConstraints(path_constraints);
```

### 5.2 位置约束

```cpp
// 创建位置约束
moveit_msgs::msg::PositionConstraint pcm;
pcm.link_name = "panda_link8";
pcm.header.frame_id = "panda_link0";
pcm.target_point_offset.x = 0.0;
pcm.target_point_offset.y = 0.0;
pcm.target_point_offset.z = 0.0;
pcm.constraint_region.primitives.resize(1);
pcm.constraint_region.primitives[0].type = shape_msgs::msg::SolidPrimitive::SPHERE;
pcm.constraint_region.primitives[0].dimensions = {0.1};
pcm.constraint_region.primitive_poses.resize(1);
pcm.constraint_region.primitive_poses[0].orientation.w = 1.0;
pcm.weight = 1.0;

path_constraints.position_constraints.push_back(pcm);
move_group.setPathConstraints(path_constraints);
```

### 5.3 清除约束

```cpp
// 清除路径约束
move_group.clearPathConstraints();
```

## 6. 笛卡尔路径

### 6.1 路点规划

```cpp
// 定义路点
std::vector<geometry_msgs::msg::Pose> waypoints;
geometry_msgs::msg::Pose target_pose = move_group.getCurrentPose().pose;

// 向下移动
target_pose.position.z -= 0.2;
waypoints.push_back(target_pose);

// 向右移动
target_pose.position.y += 0.2;
waypoints.push_back(target_pose);

// 向上移动
target_pose.position.z += 0.2;
waypoints.push_back(target_pose);

// 计算笛卡尔路径
moveit_msgs::msg::RobotTrajectory trajectory;
const double eef_step = 0.01;  // 1cm 分辨率
const double jump_threshold = 0.0;  // 禁用跳跃阈值
double fraction = move_group.computeCartesianPath(waypoints, eef_step, jump_threshold, trajectory);

ROS_INFO("Cartesian path: %.2f%% achieved", fraction * 100.0);

// 执行
if (fraction > 0.9) {
    move_group.execute(trajectory);
}
```

## 7. 碰撞物体

### 7.1 添加物体

```cpp
// 创建碰撞物体
moveit_msgs::msg::CollisionObject collision_object;
collision_object.header.frame_id = move_group.getPlanningFrame();
collision_object.id = "box";

// 定义形状
shape_msgs::msg::SolidPrimitive primitive;
primitive.type = primitive.BOX;
primitive.dimensions = {0.1, 0.1, 0.1};

// 定义位姿
geometry_msgs::msg::Pose box_pose;
box_pose.orientation.w = 1.0;
box_pose.position.x = 0.5;
box_pose.position.y = 0.0;
box_pose.position.z = 0.5;

// 添加到物体
collision_object.primitives.push_back(primitive);
collision_object.primitive_poses.push_back(box_pose);
collision_object.operation = collision_object.ADD;

// 添加到规划场景
std::vector<moveit_msgs::msg::CollisionObject> collision_objects;
collision_objects.push_back(collision_object);
planning_scene_interface.addCollisionObjects(collision_objects);
```

### 7.2 附加物体

```cpp
// 附加物体到机器人（模拟抓取）
std::vector<std::string> touch_links = {"panda_hand", "panda_leftfinger", "panda_rightfinger"};
move_group.attachObject("box", "panda_hand", touch_links);

// 重新规划
move_group.setStartStateToCurrentState();
move_group.move();
```

### 7.3 分离和移除

```cpp
// 分离物体
move_group.detachObject("box");

// 移除物体
planning_scene_interface.removeCollisionObjects({"box"});
```

## 8. 规划场景 ROS API

### 8.1 通过话题更新

```cpp
// 创建规划场景发布者
rclcpp::Publisher<moveit_msgs::msg::PlanningScene>::SharedPtr planning_scene_pub =
    node->create_publisher<moveit_msgs::msg::PlanningScene>("planning_scene", 1);

// 等待订阅者
while (planning_scene_pub->get_subscription_count() < 1) {
    rclcpp::sleep_for(std::chrono::milliseconds(100));
}

// 创建规划场景消息
moveit_msgs::msg::PlanningScene planning_scene_msg;
planning_scene_msg.is_diff = true;
planning_scene_msg.world.collision_objects.push_back(collision_object);

// 发布
planning_scene_pub->publish(planning_scene_msg);
```

### 8.2 同步更新

```cpp
// 使用服务进行同步更新
rclcpp::Client<moveit_msgs::srv::ApplyPlanningScene>::SharedPtr apply_scene_client =
    node->create_client<moveit_msgs::srv::ApplyPlanningScene>("apply_planning_scene");

// 等待服务
while (!apply_scene_client->wait_for_service(std::chrono::seconds(1))) {
    RCLCPP_INFO(node->get_logger(), "Waiting for service...");
}

// 创建请求
auto request = std::make_shared<moveit_msgs::srv::ApplyPlanningScene::Request>();
request->scene = planning_scene_msg;

// 调用服务
auto result = apply_scene_client->async_send_request(result);
```

## 9. 可视化工具

### 9.1 MoveIt Visual Tools

```cpp
#include <moveit_visual_tools/moveit_visual_tools.h>

// 创建可视化工具
moveit_visual_tools::MoveitVisualTools visual_tools("panda_link0");

// 发布标签
visual_tools.publishText(text_pose, "Text", rvt::WHITE, rvt::XLARGE);

// 发布轨迹
visual_tools.publishTrajectoryLine(trajectory, joint_model_group);

// 发布路径
visual_tools.publishPath(path, rvt::LIME_GREEN, rvt::SMALL);

// 触发渲染
visual_tools.trigger();
```

### 9.2 远程控制

```cpp
// 创建远程控制
moveit_visual_tools::MoveitVisualTools visual_tools("panda_link0");
visual_tools.prompt("Press 'next' to continue");
```

## 10. 完整示例

### 10.1 CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.8)
project(moveit2_tutorial)

find_package(ament_cmake REQUIRED)
find_package(moveit_ros_planning_interface REQUIRED)
find_package(rclcpp REQUIRED)
find_package(moveit_visual_tools REQUIRED)

add_executable(move_group_tutorial src/move_group_tutorial.cpp)
ament_target_dependencies(move_group_tutorial
  moveit_ros_planning_interface
  rclcpp
  moveit_visual_tools
)

install(TARGETS move_group_tutorial DESTINATION lib/${PROJECT_NAME})
ament_package()
```

### 10.2 完整代码

```cpp
#include <moveit/move_group_interface/move_group_interface.h>
#include <moveit/planning_scene_interface/planning_scene_interface.h>
#include <moveit_visual_tools/moveit_visual_tools.h>
#include <rclcpp/rclcpp.hpp>

int main(int argc, char** argv) {
    rclcpp::init(argc, argv);
    auto node = rclcpp::Node::make_shared("move_group_tutorial");
    
    // 创建 MoveGroupInterface
    moveit::planning_interface::MoveGroupInterface move_group(node, "panda_arm");
    moveit::planning_interface::PlanningSceneInterface planning_scene_interface;
    
    // 设置目标
    geometry_msgs::msg::Pose target_pose;
    target_pose.orientation.w = 1.0;
    target_pose.position.x = 0.28;
    target_pose.position.y = -0.2;
    target_pose.position.z = 0.5;
    move_group.setPoseTarget(target_pose);
    
    // 规划
    moveit::planning_interface::MoveGroupInterface::Plan plan;
    bool success = (move_group.plan(plan) == moveit::core::MoveItErrorCode::SUCCESS);
    
    if (success) {
        move_group.execute(plan);
    }
    
    rclcpp::shutdown();
    return 0;
}
```

## 11. 相关教程

- [[MoveIt2 安装与配置教程]]
- [[MoveIt2 抓取操作教程]]
- [[MoveIt2 运动规划架构]]
- [[运动规划算法 OMPL]]
- [[碰撞检测 FCL]]
