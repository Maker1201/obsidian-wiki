---
type: concept
area: ros2
tags:
  - grasp-planning
  - pick-place
  - manipulation
  - ros2
  - moveit2
sources:
  - https://moveit.github.io/moveit_tutorials/doc/pick_place/pick_place_tutorial.html
  - https://moveit.ai/documentation/concepts/
  - https://github.com/ros-planning/moveit_task_constructor
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/NrWedu2vnonyomxinBRcpgZwnOc
---

# 抓取规划 Grasp Planning

> 抓取规划是机器人操作的核心任务，MoveIt 2 提供基于 `moveit_msgs::Grasp` 消息的抓取管线，支持预抓取、抓取、回退等完整流程。

## 1. 抓取消息结构

`moveit_msgs::Grasp` 消息定义完整的抓取操作：

### 1.1 消息字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `grasp_pose` | `geometry_msgs/Pose` | 抓取位姿（末端执行器位姿） |
| `pre_grasp_approach` | `GripperTranslation` | 接近方向 |
| `post_grasp_retreat` | `GripperTranslation` | 抓取后回退方向 |
| `pre_grasp_posture` | `trajectory_msgs/JointTrajectory` | 预抓取姿态（张开） |
| `grasp_posture` | `trajectory_msgs/JointTrajectory` | 抓取姿态（闭合） |

### 1.2 GripperTranslation 结构

```yaml
# moveit_msgs/GripperTranslation
direction: geometry_msgs/Vector3  # 方向向量
desired_distance: float64         # 期望距离（米）
min_distance: float64             # 最小距离（米）
```

## 2. 抓取管线

### 2.1 抓取阶段流程

```
预抓取姿态 → 接近物体 → 抓取姿态 → 抓取执行 → 回退
```

### 2.2 抓取对象定义

```cpp
// 创建抓取对象
moveit_msgs::Grasp grasp;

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
grasp.grasp_pose.pose.orientation.w = 1.0;
grasp.grasp_pose.pose.position.x = 0.415;
grasp.grasp_pose.pose.position.y = 0.0;
grasp.grasp_pose.pose.position.z = 0.5;
```

### 2.3 接近与回退

```cpp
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

## 3. MoveIt MoveGroup 接口

### 3.1 抓取调用

```cpp
// 创建抓取
moveit_msgs::Grasp grasp;
// ... 设置抓取参数 ...

// 执行抓取
moveit::planning_interface::MoveGroupInterface::Plan pick_plan;
bool success = move_group.pick("object", {grasp});

if (success) {
    ROS_INFO("Pick successful!");
} else {
    ROS_ERROR("Pick failed!");
}
```

### 3.2 放置调用

```cpp
// 创建放置位置
moveit_msgs::PlaceLocation place_location;
place_location.place_pose.header.frame_id = "panda_link0";
place_location.place_pose.pose.orientation.w = 1.0;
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

// 执行放置
move_group.setSupportSurfaceName("table2");
moveit::planning_interface::MoveGroupInterface::Plan place_plan;
bool success = move_group.place("object", {place_location});
```

## 4. 环境设置

### 4.1 碰撞对象创建

```cpp
// 创建桌子
moveit_msgs::CollisionObject table1;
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

// 创建物体
moveit_msgs::CollisionObject object;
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
std::vector<moveit_msgs::CollisionObject> collision_objects;
collision_objects.push_back(table1);
collision_objects.push_back(object);
planning_scene_interface.addCollisionObjects(collision_objects);
```

## 5. 抓取姿态规范化

### 5.1 末端执行器坐标系

抓取位姿对应末端执行器坐标系（如 panda_link8），需要根据实际末端执行器位置调整：

```cpp
// 调整抓取位姿以补偿末端执行器偏移
geometry_msgs::Pose grasp_pose = /* 原始位姿 */;
geometry_msgs::Pose end_effector_pose;

// 从 URDF 获取末端执行器偏移
// 通常在 SRDF 或 URDF 中定义
```

### 5.2 姿态计算

```cpp
// 计算抓取位姿
double tau = 6.283185307179586;  // 2*pi
grasp.grasp_pose.pose.orientation.w = cos(-tau/8/2);
grasp.grasp_pose.pose.orientation.x = 0.0;
grasp.grasp_pose.pose.orientation.y = sin(-tau/8/2);
grasp.grasp_pose.pose.orientation.z = 0.0;
```

## 6. 抓取失败处理

### 6.1 已知问题

- 放置函数可能返回："All supplied place locations failed. Retrying last location in verbose mode."
- 这是已知问题，需要重试机制

### 6.2 重试策略

```cpp
// 多抓取尝试
std::vector<moveit_msgs::Grasp> grasps;
for (int i = 0; i < 10; ++i) {
    moveit_msgs::Grasp grasp;
    // 生成随机位姿
    // ...
    grasps.push_back(grasp);
}

// 尝试所有抓取
bool success = move_group.pick("object", grasps);
```

## 7. MoveIt Task Constructor

### 7.1 MTC 抓取管线

```cpp
// 创建任务
moveit_task_constructor_msgs::Task task;
task.name = "pick_place_task";

// 添加抓取阶段
moveit_task_constructor_msgs::Stage grasp_stage;
grasp_stage.name = "grasp_stage";
grasp_stage.type = "GraspActionStage";
// ... 配置抓取 ...

// 添加放置阶段
moveit_task_constructor_msgs::Stage place_stage;
place_stage.name = "place_stage";
place_stage.type = "PlaceActionStage";
// ... 配置放置 ...
```

### 7.2 高级特性

- **并行阶段**：抓取和放置可同时规划
- **早期执行**：支持监控和代码钩子
- **解融合**：子解决方案合并
- **迭代改进**：逐步优化解

## 8. 抓取验证

### 8.1 抓取可行性检查

```cpp
// 检查抓取是否可行
bool is_grasp_valid(const moveit_msgs::Grasp& grasp) {
    // 检查预抓取姿态是否在关节限制内
    // 检查抓取位姿是否在可达范围内
    // 检查接近/回退路径是否无碰撞
    return true;
}
```

### 8.2 接触力预测

```cpp
// 预测抓取力
void predict_grasp_forces(const moveit_msgs::Grasp& grasp) {
    // 基于物体质量、摩擦系数等计算
    // 确保夹持力足够防止滑动
}
```

## 9. 相关概念

- [[MoveIt2 运动规划架构]]
- [[轨迹处理与优化]]
- [[碰撞检测 FCL]]
- [[MoveIt Task Constructor]]
- [[ROS2 Control]]
