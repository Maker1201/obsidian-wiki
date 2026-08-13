---
type: concept
area: ros2
tags:
  - collision-detection
  - fcl
  - octomap
  - acm
  - planning-scene
  - ros2
  - moveit2
sources:
  - https://moveit.ai/documentation/concepts/
  - https://moveit.github.io/moveit_tutorials/doc/planning_scene/planning_scene_tutorial.html
  - https://moveit.github.io/moveit_tutorials/doc/perception_pipeline/perception_pipeline_tutorial.html
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/TjqgdaHFrozMmOxrRJLcnbulnmy
---

# 碰撞检测 FCL

> MoveIt 2 使用 FCL (Flexible Collision Library) 作为主要碰撞检测库，支持多种几何体类型和高效的碰撞查询。

## 1. 碰撞检测概述

碰撞检测是运动规划中最耗时的环节，约占规划计算量的 **90%**。MoveIt 通过以下机制优化：

- **FCL 库**：底层碰撞检测算法
- **Allowed Collision Matrix (ACM)**：跳过不可能碰撞的物体对
- **离散化参数**：平衡精度与速度

## 2. FCL 支持的几何体类型

| 类型 | 说明 |
|---|---|
| 网格 (Mesh) | 三角网格，最常用 |
| 盒 (Box) | 长方体 |
| 圆柱 (Cylinder) | 圆柱体 |
| 圆锥 (Cone) | 圆锥体 |
| 球 (Sphere) | 球体 |
| 平面 (Plane) | 无限平面 |
| Octomap | 八叉树占用地图 |

## 3. 规划场景 (Planning Scene)

### 3.1 PlanningScene 类

`PlanningScene` 是碰撞检查和约束检查的主要接口：

```cpp
// 创建机器人模型
robot_model_loader::RobotModelLoader robot_model_loader("robot_description");
moveit::core::RobotModelPtr kinematic_model = robot_model_loader.getModel();

// 创建规划场景
planning_scene::PlanningScene planning_scene(kinematic_model);
```

### 3.2 PlanningSceneMonitor

推荐使用 `PlanningSceneMonitor` 创建和维护当前规划场景：

```cpp
// 创建规划场景监视器
planning_scene_monitor::PlanningSceneMonitorPtr planning_scene_monitor =
    std::make_shared<planning_scene_monitor::PlanningSceneMonitor>("robot_description");

// 启动场景监视
planning_scene_monitor->startSceneMonitor("/planning_scene");
planning_scene_monitor->startStateMonitor("/joint_states", "/attached_collision_object");
planning_scene_monitor->startWorldGeometryMonitor();
```

## 4. 碰撞检查类型

### 4.1 自碰撞检查 (Self-Collision)

使用"无填充"版本的机器人（URDF 中的碰撞网格，无额外填充）：

```cpp
// 创建碰撞请求
collision_detection::CollisionRequest collision_request;
collision_request.contacts = true;
collision_request.max_contacts = 100;

// 创建碰撞结果
collision_detection::CollisionResult collision_result;

// 执行自碰撞检查
planning_scene.checkSelfCollision(collision_request, collision_result,
                                  robot_state, acm);

// 检查结果
if (collision_result.collision) {
    ROS_INFO("Self-collision detected!");
    for (const auto& contact : collision_result.contacts) {
        ROS_INFO("Collision between: %s and %s",
                 contact.first.first.c_str(),
                 contact.first.second.c_str());
    }
}
```

### 4.2 组特定检查

```cpp
// 仅检查特定规划组
collision_request.group_name = "panda_hand";
planning_scene.checkSelfCollision(collision_request, collision_result, robot_state);
```

### 4.3 全碰撞检查

检查自碰撞和环境碰撞（使用填充版本机器人）：

```cpp
// 全碰撞检查（自碰撞 + 环境碰撞）
planning_scene.checkCollision(collision_request, collision_result, robot_state, acm);
```

### 4.4 仅验证检查

```cpp
// 仅检查状态是否有效（碰撞 + 约束 + 可行性）
bool is_valid = planning_scene.isStateValid(robot_state, "arm");
```

## 5. Allowed Collision Matrix (ACM)

ACM 编码哪些物体对之间的碰撞检查可以跳过，显著减少计算量：

### 5.1 ACM 结构

```cpp
// 获取 ACM 副本
collision_detection::AllowedCollisionMatrix acm =
    planning_scene.getAllowedCollisionMatrix();

// 允许两个连杆之间的碰撞（跳过检查)
acm.setEntry("panda_link1", "panda_link2", true);

// 允许物体与特定连杆的碰撞
acm.setEntry("box", "panda_hand", true);

// 设置默认条目
acm.setEntry("panda_link0", "panda_link1", true);
```

### 5.2 碰撞状态类型

| 状态 | 说明 |
|---|---|
| `NEVER` | 从不碰撞（始终跳过检查） |
| `ALWAYS` | 始终碰撞（始终跳过检查） |
| `CONDITIONAL` | 条件碰撞（需要检查） |

## 6. 碰撞物体 (Collision Objects)

### 6.1 添加碰撞物体

```cpp
// 创建碰撞物体
moveit_msgs::CollisionObject collision_object;
collision_object.header.frame_id = move_group.getPlanningFrame();
collision_object.id = "box";

// 定义形状
shape_msgs::SolidPrimitive primitive;
primitive.type = primitive.BOX;
primitive.dimensions = {0.1, 0.1, 0.1};

// 定义位姿
geometry_msgs::Pose box_pose;
box_pose.orientation.w = 1.0;
box_pose.position.x = 0.5;
box_pose.position.y = 0.0;
box_pose.position.z = 0.5;

// 添加到物体
collision_object.primitives.push_back(primitive);
collision_object.primitive_poses.push_back(box_pose);
collision_object.operation = collision_object.ADD;

// 添加到规划场景
std::vector<moveit_msgs::CollisionObject> collision_objects;
collision_objects.push_back(collision_object);
planning_scene_interface.addCollisionObjects(collision_objects);
```

### 6.2 附加/分离物体

```cpp
// 附加物体到机器人（模拟抓取）
move_group.attachObject("box", "panda_hand", {"panda_leftfinger", "panda_rightfinger"});

// 分离物体
move_group.detachObject("box");

// 移除物体
planning_scene_interface.removeCollisionObjects({"box"});
```

## 7. OctoMap 感知管线

### 7.1 配置

MoveIt 通过 Octomap 集成 3D 传感器数据：

```yaml
# sensors_kinect_pointcloud.yaml
sensors:
  - sensor_plugin: occupancy_map_monitor/PointCloudOctomapUpdater
    point_cloud_topic: /camera/depth/color/points
    max_range: 5.0
    point_subsample: 1
    padding_scale: 1.0
    padding_offset: 0.1
    max_update_rate: 1.0
    filtered_cloud_topic: /filtered_cloud
```

### 7.2 深度图像配置

```yaml
# sensors_kinect_depthmap.yaml
sensors:
  - sensor_plugin: occupancy_map_monitor/DepthImageOctomapUpdater
    image_topic: /camera/depth/image_raw
    queue_size: 5
    near_clipping_plane_distance: 0.3
    far_clipping_plane_distance: 5.0
    shadow_threshold: 0.2
    padding_scale: 1.0
    padding_offset: 0.05
    max_update_rate: 1.0
```

### 7.3 Octomap 参数

```xml
<!-- sensor_manager.launch -->
<launch>
  <rosparam command="load" file="$(find panda_moveit_config)/config/sensors_kinect_pointcloud.yaml"/>
  <param name="octomap_frame" type="string" value="world"/>
  <param name="octomap_resolution" type="double" value="0.05"/>
  <param name="max_range" type="double" value="5.0"/>
</launch>
```

## 8. 碰撞检查性能优化

### 8.1 离散化参数

| 参数 | 说明 | 权衡 |
|---|---|---|
| `longest_valid_segment_fraction` | 状态空间离散化分数 | 值低→精确但慢；值高→快但可能漏检 |
| `maximum_waypoint_distance` | 绝对距离离散化 | 与分数互斥，取更保守值 |

### 8.2 填充 (Padding)

- **padding_scale**：碰撞形状缩放因子（≥1.0）
- **padding_offset**：绝对填充距离（米）
- 填充帮助机器人远离障碍物

### 8.3 接触信息

```cpp
// 启用接触信息
collision_request.contacts = true;
collision_request.max_contacts = 100;

// 获取接触信息
for (const auto& contact_pair : collision_result.contacts) {
    ROS_INFO("Contact: %s <-> %s",
             contact_pair.first.first.c_str(),
             contact_pair.first.second.c_str());
    for (const auto& contact : contact_pair.second) {
        ROS_INFO("  Depth: %f", contact.depth);
    }
}
```

## 9. 约束检查

### 9.1 运动学约束

| 约束类型 | 消息类型 | 说明 |
|---|---|---|
| 关节约束 | `JointConstraint` | 关节位置约束 |
| 位置约束 | `PositionConstraint` | 末端位置约束 |
| 方向约束 | `OrientationConstraint` | 末端姿态约束 |
| 可见性约束 | `VisibilityConstraint` | 传感器可见性约束 |

### 9.2 用户自定义约束

```cpp
// 定义可行性谓词
auto feasibility_predicate = [](const moveit::core::RobotState* state,
                                 bool verbose) -> bool {
    const double* joint_values = state->getVariablePositions();
    return joint_values[0] > -1.0;  // 自定义条件
};

// 设置约束
planning_scene.setStateFeasibilityPredicate(feasibility_predicate);
```

### 9.3 综合有效性检查

```cpp
// 综合检查：碰撞 + 约束 + 可行性
bool is_valid = planning_scene.isStateValid(
    robot_state,
    kinematic_constraints,  // 运动学约束
    "arm"                  // 规划组名
);
```

## 10. 相关概念

- [[MoveIt2 运动规划架构]]
- [[运动规划算法 OMPL]]
- [[轨迹处理与优化]]
- [[抓取规划 Grasp Planning]]
