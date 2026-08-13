---
type: tutorial
area: ros2
tags:
  - moveit2
  - grasping
  - pick-place
  - manipulation
  - ros2
  - tutorial
sources:
  - https://moveit.github.io/moveit_tutorials/doc/pick_place/pick_place_tutorial.html
  - https://moveit.github.io/moveit_tutorials/doc/moveit_task_constructor/moveit_task_constructor_tutorial.html
  - https://github.com/ros-planning/moveit_task_constructor
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/RdBGdgYvuovLstxIRt8cNsBsnUh
---

# MoveIt 2 抓取操作教程

> 本教程介绍 MoveIt 2 的抓取和操作功能，包括基于 MoveGroup 接口的抓取管线和 MoveIt Task Constructor 高级任务规划。

## 1. 环境设置

### 1.1 启动 Demo

```bash
# 终端 1：启动 Panda 机器人 demo
ros2 launch moveit_resources_panda_moveit_config demo.launch.py
```

### 1.2 工作空间

```bash
# 创建功能包
ros2 pkg create --build-type ament_cmake moveit2_grasp_tutorial \
  --dependencies moveit_ros_planning_interface rclcpp moveit_task_constructor
```

## 2. 基于 MoveGroup 的抓取

### 2.1 创建碰撞环境

```cpp
#include <moveit/move_group_interface/move_group_interface.h>
#include <moveit/planning_scene_interface/planning_scene_interface.h>

// 创建规划场景接口
moveit::planning_interface::PlanningSceneInterface planning_scene_interface;

// 创建桌子 1
moveit_msgs::msg::CollisionObject table1;
table1.header.frame_id = "panda_link0";
table1.id = "table1";
table1.primitives.resize(1);
table1.primitives[0].type = table1.primitives[0].BOX;
table1.primitives[0].dimensions = {0.2, 0.4, 0.4};
table1.primitive_poses.resize(1);
table1.primitive_poses[0].orientation.w = 1.0;
table1.primitive_poses[0].position.x = 0.5;
table1.primitive_poses[0].position.y = 0.0;
table1.primitive_poses[0].position.z = 0.2;
table1.operation = table1.ADD;

// 创建桌子 2
moveit_msgs::msg::CollisionObject table2;
table2.header.frame_id = "panda_link0";
table2.id = "table2";
table2.primitives.resize(1);
table2.primitives[0].type = table2.primitives[0].BOX;
table2.primitives[0].dimensions = {0.4, 0.2, 0.4};
table2.primitive_poses.resize(1);
table2.primitive_poses[0].orientation.w = 1.0;
table2.primitive_poses[0].position.x = 0.0;
table2.primitive_poses[0].position.y = 0.5;
table2.primitive_poses[0].position.z = 0.2;
table2.operation = table2.ADD;

// 创建物体
moveit_msgs::msg::CollisionObject object;
object.header.frame_id = "panda_link0";
object.id = "object";
object.primitives.resize(1);
object.primitives[0].type = object.primitives[0].BOX;
object.primitives[0].dimensions = {0.02, 0.02, 0.2};
object.primitive_poses.resize(1);
object.primitive_poses[0].orientation.w = 1.0;
object.primitive_poses[0].position.x = 0.5;
object.primitive_poses[0].position.y = 0.0;
object.primitive_poses[0].position.z = 0.5;
object.operation = object.ADD;

// 添加到场景
std::vector<moveit_msgs::msg::CollisionObject> collision_objects;
collision_objects.push_back(table1);
collision_objects.push_back(table2);
collision_objects.push_back(object);
planning_scene_interface.addCollisionObjects(collision_objects);
```

### 2.2 定义抓取

```cpp
// 创建抓取
moveit_msgs::msg::Grasp grasp;

// 预抓取姿态（张开）
grasp.pre_grasp_posture.joint_names = {"panda_finger_joint1", "panda_finger_joint2"};
grasp.pre_grasp_posture.points.resize(1);
grasp.pre_grasp_posture.points[0].positions = {0.04, 0.04};
grasp.pre_grasp_posture.points[0].time_from_start.sec = 1;

// 抓取姿态（闭合）
grasp.grasp_posture.joint_names = {"panda_finger_joint1", "panda_finger_joint2"};
grasp.grasp_posture.points.resize(1);
grasp.grasp_posture.points[0].positions = {0.00, 0.00};
grasp.grasp_posture.points[0].time_from_start.sec = 1;

// 抓取位姿
grasp.grasp_pose.header.frame_id = "panda_link0";
grasp.grasp_pose.pose.orientation = tf2::toMsg(tf2::Quaternion(-M_PI/4, -M_PI/8, -M_PI/4));
grasp.grasp_pose.pose.position.x = 0.415;
grasp.grasp_pose.pose.position.y = 0.0;
grasp.grasp_pose.pose.position.z = 0.5;

// 预抓取接近
grasp.pre_grasp_approach.direction.x = 1.0;
grasp.pre_grasp_approach.direction.y = 0.0;
grasp.pre_grasp_approach.direction.z = 0.0;
grasp.pre_grasp_approach.desired_distance = 0.115;
grasp.pre_grasp_approach.min_distance = 0.095;

// 抓取后回退
grasp.post_grasp_retreat.direction.x = 0.0;
grasp.post_grasp_retreat.direction.y = 0.0;
grasp.post_grasp_retreat.direction.z = 1.0;
grasp.post_grasp_retreat.desired_distance = 0.25;
grasp.post_grasp_retreat.min_distance = 0.1;
```

### 2.3 执行抓取

```cpp
// 创建 MoveGroupInterface
moveit::planning_interface::MoveGroupInterface move_group("panda_arm");

// 设置支撑面
move_group.setSupportSurfaceName("table1");

// 执行抓取
std::vector<moveit_msgs::msg::Grasp> grasps;
grasps.push_back(grasp);
bool success = move_group.pick("object", grasps);

if (success) {
    ROS_INFO("Pick successful!");
} else {
    ROS_ERROR("Pick failed!");
}
```

### 2.4 定义放置

```cpp
// 创建放置位置
moveit_msgs::msg::PlaceLocation place_location;

// 放置位姿
place_location.place_pose.header.frame_id = "panda_link0";
place_location.place_pose.pose.orientation = tf2::toMsg(tf2::Quaternion(0, 0, M_PI/4));
place_location.place_pose.pose.position.x = 0.0;
place_location.place_pose.pose.position.y = 0.5;
place_location.place_pose.pose.position.z = 0.5;

// 预放置接近
place_location.pre_place_approach.direction.x = 0.0;
place_location.pre_place_approach.direction.y = 0.0;
place_location.pre_place_approach.direction.z = -1.0;
place_location.pre_place_approach.desired_distance = 0.115;
place_location.pre_place_approach.min_distance = 0.095;

// 后放置回退
place_location.post_place_retreat.direction.x = 0.0;
place_location.post_place_retreat.direction.y = -1.0;
place_location.post_place_retreat.direction.z = 0.0;
place_location.post_place_retreat.desired_distance = 0.25;
place_location.post_place_retreat.min_distance = 0.1;

// 放置姿态（张开）
place_location.post_place_posture.joint_names = {"panda_finger_joint1", "panda_finger_joint2"};
place_location.post_place_posture.points.resize(1);
place_location.post_place_posture.points[0].positions = {0.04, 0.04};
place_location.post_place_posture.points[0].time_from_start.sec = 1;
```

### 2.5 执行放置

```cpp
// 设置支撑面
move_group.setSupportSurfaceName("table2");

// 执行放置
std::vector<moveit_msgs::msg::PlaceLocation> place_locations;
place_locations.push_back(place_location);
bool success = move_group.place("object", place_locations);

if (success) {
    ROS_INFO("Place successful!");
} else {
    ROS_ERROR("Place failed!");
}
```

## 3. 夹爪控制

### 3.1 夹爪状态

```cpp
// 张开夹爪
auto openGripper = []() {
    trajectory_msgs::msg::JointTrajectory gripper_pos;
    gripper_pos.joint_names = {"panda_finger_joint1", "panda_finger_joint2"};
    gripper_pos.points.resize(1);
    gripper_pos.points[0].positions = {0.04, 0.04};
    gripper_pos.points[0].time_from_start.sec = 0.5;
    return gripper_pos;
};

// 闭合夹爪
auto closedGripper = []() {
    trajectory_msgs::msg::JointTrajectory gripper_pos;
    gripper_pos.joint_names = {"panda_finger_joint1", "panda_finger_joint2"};
    gripper_pos.points.resize(1);
    gripper_pos.points[0].positions = {0.00, 0.00};
    gripper_pos.points[0].time_from_start.sec = 0.5;
    return gripper_pos;
};
```

### 3.2 夹爪规划组

```cpp
// 使用单独的夹爪规划组
moveit::planning_interface::MoveGroupInterface gripper_group("hand");

// 设置夹爪目标
gripper_group.setJointValueTarget(openGripper());
gripper_group.move();
```

## 4. MoveIt Task Constructor 抓取

### 4.1 创建任务

```cpp
#include <moveit_task_constructor/task.h>
#include <moveit_task_constructor/stages/current_state.h>
#include <moveit_task_constructor/stages/move_to.h>
#include <moveit_task_constructor/stages/move_relative.h>
#include <moveit_task_constructor/stages/connect.h>
#include <moveit_task_constructor/stages/grasp.h>
#include <moveit_task_constructor/stages/place.h>
#include <moveit_task_constructor/solvers/pipeline_planner.h>

// 创建任务
moveit_task_constructor::Task task("pick_place_task");
task.loadRobotModel("robot_description");

// 创建规划器
auto pipeline_planner = std::make_shared<solvers::PipelinePlanner>("panda_arm");
```

### 4.2 添加当前状态

```cpp
// 添加当前状态阶段
auto stage = std::make_unique<stages::CurrentState>("current state");
task.add(std::move(stage));
```

### 4.3 添加抓取序列

```cpp
// 创建串行容器
auto pick_pipeline = std::make_unique<SerialContainer>("pick pipeline");

// 移动到预抓取位置
auto approach = std::make_unique<stages::MoveTo>("approach", pipeline_planner);
approach->setGroup("panda_arm");
approach->setGoal(pre_grasp_pose);
pick_pipeline->insert(std::move(approach));

// 打开夹爪
auto open_gripper = std::make_unique<stages::MoveTo>("open gripper", pipeline_planner);
open_gripper->setEndEffector("panda_hand");
open_gripper->setGoal("open");
pick_pipeline->insert(std::move(open_gripper));

// 下降
auto descend = std::make_unique<stages::MoveRelative>("descend", pipeline_planner);
descend->setDirection(descend_vector);
pick_pipeline->insert(std::move(descend));

// 关闭夹爪
auto close_gripper = std::make_unique<stages::MoveTo>("close gripper", pipeline_planner);
close_gripper->setEndEffector("panda_hand");
close_gripper->setGoal("close");
pick_pipeline->insert(std::move(close_gripper));

// 添加到任务
task.add(std::move(pick_pipeline));
```

### 4.4 添加放置序列

```cpp
// 创建串行容器
auto place_pipeline = std::make_unique<SerialContainer>("place pipeline");

// 抬升
auto lift = std::make_unique<stages::MoveRelative>("lift", pipeline_planner);
lift->setDirection(lift_vector);
place_pipeline->insert(std::move(lift));

// 移动到放置位置
auto move_to_place = std::make_unique<stages::MoveTo>("move to place", pipeline_planner);
move_to_place->setGroup("panda_arm");
move_to_place->setGoal(place_pose);
place_pipeline->insert(std::move(move_to_place));

// 下降
auto lower = std::make_unique<stages::MoveRelative>("lower", pipeline_planner);
lower->setDirection(lower_vector);
place_pipeline->insert(std::move(lower));

// 打开夹爪
auto release = std::make_unique<stages::MoveTo>("release", pipeline_planner);
release->setEndEffector("panda_hand");
release->setGoal("open");
place_pipeline->insert(std::move(release));

// 添加到任务
task.add(std::move(place_pipeline));
```

### 4.5 规划和执行

```cpp
// 初始化
if (!task.init()) {
    ROS_ERROR("Task initialization failed");
    return;
}

// 规划
if (task.plan()) {
    // 获取解
    const auto& solution = task.solutions().front();
    
    // 可视化
    task.introspection().publishSolution(solution);
    
    // 执行
    task.execute(solution);
}
```

## 5. 抓取姿态生成

### 5.1 随机抓取

```cpp
// 生成随机抓取姿态
std::vector<moveit_msgs::msg::Grasp> generateGrasps() {
    std::vector<moveit_msgs::msg::Grasp> grasps;
    
    for (int i = 0; i < 10; ++i) {
        moveit_msgs::msg::Grasp grasp;
        
        // 随机位姿
        grasp.grasp_pose.pose.position.x = 0.5 + (rand() % 100) / 1000.0;
        grasp.grasp_pose.pose.position.y = (rand() % 100) / 1000.0;
        grasp.grasp_pose.pose.position.z = 0.5 + (rand() % 100) / 1000.0;
        
        // 随机方向
        // ...
        
        grasps.push_back(grasp);
    }
    
    return grasps;
}
```

### 5.2 基于物体的抓取

```cpp
// 基于物体几何生成抓取
std::vector<moveit_msgs::msg::Grasp> generateGraspsForObject(
    const moveit_msgs::msg::CollisionObject& object) {
    
    std::vector<moveit_msgs::msg::Grasp> grasps;
    
    // 获取物体尺寸
    double width = object.primitives[0].dimensions[0];
    double height = object.primitives[0].dimensions[2];
    
    // 生成顶部抓取
    moveit_msgs::msg::Grasp top_grasp;
    top_grasp.grasp_pose.pose.position = object.primitive_poses[0].position;
    top_grasp.grasp_pose.pose.position.z += height / 2;
    // ...
    grasps.push_back(top_grasp);
    
    // 生成侧面抓取
    // ...
    
    return grasps;
}
```

## 6. 抓取验证

### 6.1 可行性检查

```cpp
// 检查抓取是否可行
bool isGraspFeasible(const moveit_msgs::msg::Grasp& grasp) {
    // 检查预抓取姿态是否在关节限制内
    // 检查抓取位姿是否在可达范围内
    // 检查接近/回退路径是否无碰撞
    return true;
}
```

### 6.2 力闭合检查

```cpp
// 检查力闭合
bool isForceClosure(const moveit_msgs::msg::Grasp& grasp) {
    // 计算接触力
    // 检查摩擦锥
    // 验证力平衡
    return true;
}
```

## 7. 完整示例

### 7.1 CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.8)
project(moveit2_grasp_tutorial)

find_package(ament_cmake REQUIRED)
find_package(moveit_ros_planning_interface REQUIRED)
find_package(rclcpp REQUIRED)
find_package(moveit_task_constructor REQUIRED)

add_executable(pick_place_tutorial src/pick_place_tutorial.cpp)
ament_target_dependencies(pick_place_tutorial
  moveit_ros_planning_interface
  rclcpp
  moveit_task_constructor
)

install(TARGETS pick_place_tutorial DESTINATION lib/${PROJECT_NAME})
ament_package()
```

### 7.2 完整代码

```cpp
#include <moveit/move_group_interface/move_group_interface.h>
#include <moveit/planning_scene_interface/planning_scene_interface.h>
#include <rclcpp/rclcpp.hpp>

int main(int argc, char** argv) {
    rclcpp::init(argc, argv);
    auto node = rclcpp::Node::make_shared("pick_place_tutorial");
    
    // 创建接口
    moveit::planning_interface::MoveGroupInterface move_group(node, "panda_arm");
    moveit::planning_interface::PlanningSceneInterface planning_scene_interface;
    
    // 添加碰撞物体
    // ... (见 2.1 节)
    
    // 创建抓取
    moveit_msgs::msg::Grasp grasp;
    // ... (见 2.2 节)
    
    // 执行抓取
    move_group.setSupportSurfaceName("table1");
    move_group.pick("object", {grasp});
    
    // 创建放置
    moveit_msgs::msg::PlaceLocation place_location;
    // ... (见 2.4 节)
    
    // 执行放置
    move_group.setSupportSurfaceName("table2");
    move_group.place("object", {place_location});
    
    rclcpp::shutdown();
    return 0;
}
```

## 8. 常见问题

### 8.1 抓取失败

| 问题 | 解决方案 |
|---|---|
| 规划失败 | 检查抓取位姿是否在可达范围内 |
| 碰撞检测失败 | 检查碰撞几何体和 ACM |
| 夹爪不工作 | 检查夹爪控制器配置 |

### 8.2 放置失败

| 问题 | 解决方案 |
|---|---|
| 放置位置不可达 | 调整放置位姿 |
| 放置碰撞 | 检查支撑面和障碍物 |
| 已知问题 | 放置函数可能返回失败，需要重试 |

## 9. 下一步

- [[MoveIt2 安装与配置教程]]
- [[MoveIt2 运动规划实战教程]]
- [[抓取规划 Grasp Planning]]
- [[MoveIt Task Constructor]]
- [[ROS2 Control]]
