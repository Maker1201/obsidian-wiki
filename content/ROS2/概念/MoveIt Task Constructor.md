---
type: concept
area: ros2
tags: [mtc, task-planning, manipulation, ros2, moveit2]
sources: [https://github.com/ros-planning/moveit_task_constructor, https://moveit.github.io/moveit_tutorials/doc/moveit_task_constructor/moveit_task_constructor_tutorial.html]
created: 2026-07-29
updated: 2026-07-29
---

# MoveIt Task Constructor

> MoveIt Task Constructor (MTC) 是一个层级化多阶段操作规划框架，提供灵活且透明的方式来定义和规划由多个相互依赖的子任务组成的复杂操作动作。

## 1. 概述

### 1.1 核心思想

MTC 将复杂的运动规划问题分解为更简单的子问题：

- **Task（任务）**：顶层复杂问题
- **Stage（阶段）**：子问题的黑盒规划器
- **Container（容器）**：阶段的分层组织

### 1.2 设计原则

- 利用 MoveIt 的规划能力解决子问题
- 基于 MoveIt 的 PlanningScene 构建通用接口
- 支持阶段的层级组织（串行和并行）
- 透明机制便于调试复杂运动序列

## 2. 核心概念

### 2.1 Stage 类型

根据结果流向，Stage 分为三类：

#### 生成器 (Generator)

- 独立计算结果
- **同时向前和向后传递**结果
- 示例：IK 采样器（几何姿态的逆运动学）

```
[Generator] ← 结果 → [Neighbor 1]  [Neighbor 2]
```

#### 传播器 (Propagator)

- 接受一侧邻居的结果
- 解决子问题
- 将结果传递给**对面**的邻居
- 可向前、向后或双向传递
- 示例：笛卡尔路径计算

```
[State A] → [Propagator] → [State B]
```

#### 连接器 (Connector)

- **不传递结果**
- 尝试桥接相邻状态之间的间隙
- 示例：两个给定状态之间的自由运动规划

```
[State A] → [Connector] → [State B]
```

### 2.2 容器类型 (Container)

Stage 无下级时为**基本阶段 (Primitive Stage)**；高级阶段为**容器阶段 (Container Stage)**。

#### 包装器 (Wrapper)

- 封装**单个下级阶段**
- 修改或过滤结果
- 示例：过滤器（仅接受满足约束的解）、IK 包装器（从带姿态标注的规划场景生成 IK 解）

```
[Wrapper]
    └── [Child Stage]
```

#### 串行容器 (Serial Container)

- 持有**有序的下级阶段序列**
- 仅考虑端到端的解
- 示例：由连贯步骤组成的抓取运动

```
[Serial Container]
    ├── [Stage 1]
    ├── [Stage 2]
    └── [Stage 3]
```

#### 并行容器 (Parallel Container)

- 组合下级阶段
- 传递**最佳替代**结果
- 运行备用求解器
- 合并独立解
- 示例：
  - 运行备用规划器
  - 左右手抓取作为备选
  - 手臂运动的同时张开夹爪

```
[Parallel Container]
    ├── [Stage A] ──┐
    │               ├── 最佳解
    └── [Stage B] ──┘
```

## 3. 规划流程

### 3.1 接口基类

```cpp
// 规划阶段接口
class planning_interface::PlanningPipeline {
public:
  bool generatePlan(const planning_scene::PlanningSceneConstPtr& scene,
                    const moveit_msgs::MotionPlanRequest& req,
                    moveit_msgs::MotionPlanResponse& res);
};
```

### 3.2 方案传递

阶段之间通过 PlanningScene 接口传递解假设：

```cpp
// 解结构
struct Solution {
    trajectory_msgs::RobotTrajectory trajectory;
    double cost;
    std::string description;
};
```

## 4. 使用示例

### 4.1 创建任务

```cpp
#include <moveit_task_constructor/task.h>
#include <moveit_task_constructor/stages/current_state.h>
#include <moveit_task_constructor/stages/move_to.h>
#include <moveit_task_constructor/stages/move_relative.h>
#include <moveit_task_constructor/stages/connect.h>
#include <moveit_task_constructor/stages/grasp.h>
#include <moveit_task_constructor/stages/place.h>

// 创建任务
moveit_task_constructor::Task task("pick_place_task");

// 设置机器人模型
task.loadRobotModel("robot_description");

// 添加当前状态阶段
auto stage = std::make_unique<stages::CurrentState>("current state");
task.add(std::move(stage));
```

### 4.2 串行管线

```cpp
// 创建串行容器
auto serial = std::make_unique<SerialContainer>("pick pipeline");

// 添加运动到预抓取位置
auto approach = std::make_unique<stages::MoveTo>("approach", planning_pipeline);
approach->setGroup("panda_arm");
approach->setGoal(pre_grasp_pose);
serial->insert(std::move(approach));

// 添加打开夹爪
auto open_gripper = std::make_unique<stages::MoveTo>("open gripper", planning_pipeline);
open_gripper->setEndEffector("panda_hand");
open_gripper->setGoal("open");
serial->insert(std::move(open_gripper));

// 添加连接（下降）
auto descend = std::make_unique<stages::MoveRelative>("descend", planning_pipeline);
descend->setDirection(descend_vector);
serial->insert(std::move(descend));

// 添加关闭夹爪
auto close_gripper = std::make_unique<stages::MoveTo>("close gripper", planning_pipeline);
close_gripper->setEndEffector("panda_hand");
close_gripper->setGoal("close");
serial->insert(std::move(close_gripper));

// 添加到任务
task.add(std::move(serial));
```

### 4.3 并行备选

```cpp
// 创建并行容器
auto parallel = std::make_unique<ParallelContainer>("pick alternatives");

// 左手抓取
auto left_pick = std::make_unique<SerialContainer>("left hand pick");
// ... 配置左手 ...
parallel->insert(std::move(left_pick));

// 右手抓取
auto right_pick = std::make_unique<SerialContainer>("right hand pick");
// ... 配置右手 ...
parallel->insert(std::move(right_pick));

// 添加到任务
task.add(std::move(parallel));
```

## 5. 状态转换

阶段可以处理各种状态转换，如修改规划场景：

```cpp
// 修改规划场景的阶段
class ModifySceneStage : public PropagatingEitherWay {
public:
    void computeForward(const InterfaceState& from) override {
        // 修改规划场景
        planning_scene::PlanningScenePtr scene = from.scene()->diff();
        scene->processCollisionObjectMsg(collision_object);
        // ...
    }
};
```

## 6. 规划执行

### 6.1 顶层接口

```cpp
// 初始化任务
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

### 6.2 解的监控

```cpp
// 获取所有解
const auto& solutions = task.solutions();
for (size_t i = 0; i < solutions.size(); ++i) {
    ROS_INFO("Solution %zu: cost = %f", i, solutions[i]->cost);
    for (const auto& sub : solutions[i]->children()) {
        ROS_INFO("  Sub-solution: %s", sub->description().c_str());
    }
}
```

## 7. RViz 集成

### 7.1 Motion Planning Tasks 面板

MTC 在 RViz 中提供可视化面板：

- 显示层级阶段结构
- 选择阶段查看成功/失败的解
- 选择解触发可视化

### 7.2 可视化标记

```cpp
// 在 RViz 中可视化解
void visualizeSolution(const Solution& solution) {
    // 显示轨迹
    // 显示中间状态
    // 显示代价
}
```

## 8. 与旧管线对比

| 特性 | 旧管线 (MoveIt Grasp Pipeline) | MTC |
|---|---|---|
| 透明度 | 低（黑盒） | 高（白盒） |
| 可调试性 | 困难 | 容易 |
| 灵活性 | 固定流程 | 可组合阶段 |
| 并行规划 | 不支持 | 支持 |
| 状态修改 | 有限 | 灵活 |

## 9. 路线图

| 状态 | 特性 |
|---|---|
| 已实现 | 基本阶段、容器、串行/并行组合 |
| 计划中 | 规划与执行交织（早期执行、监控、代码钩子） |
| 计划中 | 子解融合 (Subsolution blending) |
| 计划中 | 并行规划 |
| 计划中 | 迭代解改进 |

## 10. 论文引用

如果使用此框架，请引用：

```
@inproceedings{goerner2019mtc,
  title={{MoveIt! Task Constructor for Task-Level Motion Planning}},
  author={Görner, Michael* and Haschke, Robert* and Ritter, Helge and Zhang, Jianwei},
  booktitle={IEEE International Conference on Robotics and Automation (ICRA)},
  year={2019}
}
```

## 11. 分支

| 分支 | 说明 |
|---|---|
| `master` | ROS 1 开发 |
| `ros2` | ROS 2 开发（兼容 MoveIt 2 main） |
| `humble` | ROS 2 稳定版（Humble 支持） |

## 12. 相关概念

- [[MoveIt2 运动规划架构]]
- [[抓取规划 Grasp Planning]]
- [[运动规划算法 OMPL]]
- [[轨迹处理与优化]]
