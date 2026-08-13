---
type: tutorial
area: ros2
tags:
  - lifecycle
  - managed-node
  - state-machine
  - transition
  - lifecycle-node
sources:
  - ros2-tutorial-lifecycle
created: 2026-07-29
updated: 2026-07-29
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/LFD1dIGQ6olg6Zxf9olc8BStnSb
---

# 使用 Lifecycle 节点

> 生命周期节点（Lifecycle/Managed Nodes）提供了对节点启动、配置和错误恢复的精细控制。

## 前置条件

- 已安装 ROS2
- 熟悉 [[节点]] 基本概念
- 了解 [[生命周期节点]] 概念

## 生命周期节点基础

### 状态机回顾

生命周期节点有 4 个主要状态和 6 个过渡状态：

| 状态 | 说明 |
|------|------|
| **Unconfigured** | 初始状态 |
| **Inactive** | 已配置但未激活 |
| **Active** | 运行状态 |
| **Finalized** | 终止状态 |

### 转换动作

| 动作 | 说明 |
|------|------|
| `configure` | 从 Unconfigured 到 Inactive |
| `activate` | 从 Inactive 到 Active |
| `deactivate` | 从 Active 到 Inactive |
| `cleanup` | 从 Inactive 到 Unconfigured |
| `shutdown` | 到 Finalized |

## 使用生命周期节点

### 命令行管理

```bash
# 查看节点状态
ros2 lifecycle list /my_lifecycle_node

# 获取当前状态
ros2 lifecycle get /my_lifecycle_node

# 设置状态（触发转换）
ros2 lifecycle set /my_lifecycle_node configure
ros2 lifecycle set /my_lifecycle_node activate
ros2 lifecycle set /my_lifecycle_node deactivate
ros2 lifecycle set /my_lifecycle_node cleanup
ros2 lifecycle set /my_lifecycle_node shutdown

# 查看所有可用转换
ros2 lifecycle list /my_lifecycle_node
```

### 使用 LifecycleNode 创建节点

#### C++ 示例

```cpp
#include "rclcpp_lifecycle/lifecycle_node.hpp"
#include "rclcpp_lifecycle/lifecycle_publisher.hpp"

class MyLifecycleNode : public rclcpp_lifecycle::LifecycleNode
{
public:
    MyLifecycleNode() : LifecycleNode("my_lifecycle_node") {}

    // 配置阶段：设置资源
    rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn
    on_configure(const rclcpp_lifecycle::State & previous_state) override
    {
        RCLCPP_INFO(get_logger(), "Configuring...");
        // 创建发布者、订阅者等
        return rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn::SUCCESS;
    }

    // 清理阶段：释放资源
    rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn
    on_cleanup(const rclcpp_lifecycle::State & previous_state) override
    {
        RCLCPP_INFO(get_logger(), "Cleaning up...");
        // 释放资源
        return rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn::SUCCESS;
    }

    // 激活阶段：开始处理
    rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn
    on_activate(const rclcpp_lifecycle::State & previous_state) override
    {
        RCLCPP_INFO(get_logger(), "Activating...");
        // 开始处理数据
        return rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn::SUCCESS;
    }

    // 去激活阶段：停止处理
    rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn
    on_deactivate(const rclcpp_lifecycle::State & previous_state) override
    {
        RCLCPP_INFO(get_logger(), "Deactivating...");
        // 停止处理数据
        return rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn::SUCCESS;
    }

    // 关闭阶段
    rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn
    on_shutdown(const rclcpp_lifecycle::State & previous_state) override
    {
        RCLCPP_INFO(get_logger(), "Shutting down...");
        return rclcpp_lifecycle::node_interfaces::LifecycleNodeInterface::CallbackReturn::SUCCESS;
    }
};
```

#### Python 示例

```python
import rclpy
from rclpy.lifecycle import LifecycleNode, CallbackReturn, State

class MyLifecycleNode(LifecycleNode):
    def __init__(self):
        super().__init__('my_lifecycle_node')

    def on_configure(self, state: State) -> CallbackReturn:
        self.get_logger().info('Configuring...')
        # 创建发布者、订阅者等
        return CallbackReturn.SUCCESS

    def on_cleanup(self, state: State) -> CallbackReturn:
        self.get_logger().info('Cleaning up...')
        # 释放资源
        return CallbackReturn.SUCCESS

    def on_activate(self, state: State) -> CallbackReturn:
        self.get_logger().info('Activating...')
        # 开始处理数据
        return CallbackReturn.SUCCESS

    def on_deactivate(self, state: State) -> CallbackReturn:
        self.get_logger().info('Deactivating...')
        # 停止处理数据
        return CallbackReturn.SUCCESS

    def on_shutdown(self, state: State) -> CallbackReturn:
        self.get_logger().info('Shutting down...')
        return CallbackReturn.SUCCESS
```

## 使用 Launch 管理生命周期节点

### Python Launch 文件

```python
from launch import LaunchDescription
from launch.actions import EmitEvent, RegisterEventHandler
from launch.event_handlers import OnProcessStart
from launch.events import matches_node_name
from launch_ros.actions import LifecycleNode
from lifecycle_msgs.msg import Transition

def generate_launch_description():
    lifecycle_node = LifecycleNode(
        package='my_package',
        executable='my_lifecycle_node',
        name='my_lifecycle_node',
        namespace='',
        output='screen',
    )
    
    # 启动后自动配置
    emit_configure = EmitEvent(
        event=ChangeTransition(
            lifecycle_node=lifecycle_node,
            transition_id=Transition.TRANSITION_CONFIGURE,
        )
    )
    
    # 配置完成后自动激活
    emit_activate = EmitEvent(
        event=ChangeTransition(
            lifecycle_node=lifecycle_node,
            transition_id=Transition.TRANSITION_ACTIVATE,
        )
    )
    
    return LaunchDescription([
        lifecycle_node,
        RegisterEventHandler(
            OnProcessStart(
                target_action=lifecycle_node,
                on_start=[emit_configure],
            )
        ),
        # 配置完成后激活
        RegisterEventHandler(
            OnTransition(
                target_lifecycle_node=lifecycle_node,
                goal_state='inactive',
                entities=[emit_activate],
            )
        ),
    ])
```

## 错误恢复

### 自动恢复策略

```python
from launch.actions import RegisterEventHandler
from launch.event_handlers import OnProcessExit
from launch.actions import EmitEvent
from lifecycle_msgs.msg import Transition

# 节点异常退出时自动重启
restart_node = RegisterEventHandler(
    OnProcessExit(
        target_action=lifecycle_node,
        on_exit=[
            LogInfo(msg='Node exited, restarting...'),
            EmitEvent(event=ReloadLaunchDescription()),
        ],
    )
)
```

## 与其他概念的关联

- [[生命周期节点]] - 概念详解
- [[Launch 启动系统]] - 管理生命周期节点
- [[节点]] - 生命周期节点是节点的特殊类型
- [[参数]] - 生命周期节点支持参数配置

## 参考资源

- [ROS2 Tutorial - Managed Nodes](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Managed-Nodes.html)
- [ROS2 Design - Node Lifecycle](https://design.ros2.org/articles/node_lifecycle.html)
