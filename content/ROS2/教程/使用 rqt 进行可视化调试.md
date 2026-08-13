---
type: tutorial
area: ros2
tags: [rqt, visualization, debugging, gui, introspection]
sources: [ros2-tutorial-rqt]
created: 2026-07-29
updated: 2026-07-29
---

# 使用 rqt 进行可视化调试

> rqt 是 ROS2 的 Qt 框架 GUI 工具集合，提供多种可视化插件用于系统监控和调试。

## 前置条件

- 已安装 ROS2（rqt 包含在完整安装中）
- 熟悉 [[节点]]、[[话题]]、[[服务]] 基本概念

## 启动 rqt

```bash
rqt
```

## 核心插件

### rqt_graph - 节点图可视化

```bash
ros2 run rqt_graph rqt_graph
# 或从 rqt 菜单：Plugins > Introspection > Node Graph
```

**功能**：
- 可视化节点、话题、服务和动作的连接关系
- 鼠标悬停话题高亮相关节点
- 支持命名空间过滤
- 支持按类型过滤（话题/服务/动作）

**使用场景**：
- 检查节点是否正常连接
- 验证话题发布/订阅关系
- 调试复杂系统的通信拓扑

### rqt_topic - 话题监控

```bash
ros2 run rqt_topic rqt_topic
# 或从 rqt 菜单：Plugins > Topics > Topic Monitor
```

**功能**：
- 列出所有活跃话题
- 显示发布/订阅速率
- 显示消息类型
- 显示带宽使用

### rqt_publisher - 话题发布

```bash
ros2 run rqt_publisher rqt_publisher
# 或从 rqt 菜单：Plugins > Topics > Message Publisher
```

**功能**：
- 从 GUI 发布消息到话题
- 支持设置发布速率
- 支持复杂消息类型

### rqt_service_caller - 服务调用

```bash
ros2 run rqt_service_caller rqt_service_caller
# 或从 rqt 菜单：Plugins > Services > Service Caller
```

**功能**：
- 从 GUI 调用服务
- 支持设置请求参数
- 显示服务响应

### rqt_plot - 数据绘图

```bash
ros2 run rqt_plot rqt_plot
# 或从 rqt 菜单：Plugins > Visualization > Plot
```

**功能**：
- 实时绘制话题数据
- 支持多个数据系列
- 支持时间序列显示

**使用示例**：
```bash
# 绘制 turtlesim 的位置数据
ros2 run rqt_plot rqt_plot /turtle1/pose/x /turtle1/pose/y
```

### rqt_reconfigure - 动态参数配置

```bash
ros2 run rqt_reconfigure rqt_reconfigure
# 或从 rqt 菜单：Plugins > Configuration > Dynamic Reconfigure
```

**功能**：
- 查看和修改节点参数
- 支持动态重配置节点
- 实时参数更新

### rqt_console - 日志控制台

```bash
ros2 run rqt_console rqt_console
# 或从 rqt 菜单：Plugins > Logging > Console
```

**功能**：
- 显示所有节点的日志消息
- 按严重程度过滤（Debug, Info, Warn, Error, Fatal）
- 按节点/关键词过滤
- 支持正则表达式过滤

### rqt_bag - Bag 文件回放

```bash
ros2 run rqt_bag rqt_bag
```

**功能**：
- 可视化 bag 文件内容
- 按话题浏览消息
- 支持回放控制

### rqt_tf_tree - TF 树可视化

```bash
ros2 run rqt_tf_tree rqt_tf_tree
# 或从 rqt 菜单：Plugins > Visualization > TF Tree
```

**功能**：
- 可视化 tf2 变换树
- 显示坐标系间关系
- 检查变换是否正常发布

## 自定义 rqt 插件

### 创建插件

```python
# 示例：自定义 rqt 插件
import rqt_gui.plugin

class MyPlugin(rqt_gui.plugin.Plugin):
    def __init__(self, context):
        super(MyPlugin, self).__init__(context)
        self.setObjectName('MyPlugin')
        # 初始化代码
```

### 注册插件

在 `plugin.xml` 中注册：

```xml<library path="src">
  <class name="MyPlugin" type="my_package.my_plugin.MyPlugin" base_class_type="rqt_gui_py::Plugin">
    <description>
      My custom rqt plugin.
    </description>
    <qtgui>
      <group>
        <label>My Plugins</label>
      </group>
    </qtgui>
  </class>
</library>
```

## 调试工作流

### 典型调试流程

1. **启动系统**：运行节点和 Launch 文件
2. **检查拓扑**：使用 rqt_graph 验证连接
3. **监控话题**：使用 rqt_topic 检查发布速率
4. **查看日志**：使用 rqt_console 查找错误
5. **调用服务**：使用 rqt_service_caller 测试服务
6. **修改参数**：使用 rqt_reconfigure 调整配置
7. **绘制数据**：使用 rqt_plot 可视化数据

### 常见问题排查

| 问题 | 使用工具 | 方法 |
|------|----------|------|
| 节点未连接 | rqt_graph | 检查话题名称和 QoS 是否匹配 |
| 消息未发布 | rqt_topic | 检查发布速率是否为 0 |
| 服务不可用 | rqt_service_caller | 检查服务名称是否正确 |
| 参数错误 | rqt_reconfigure | 检查参数值和类型 |
| TF 错误 | rqt_tf_tree | 检查变换树是否完整 |

## 与其他概念的关联

- [[节点]] - rqt 可视化和监控节点
- [[话题]] - rqt_topic 和 rqt_publisher 操作话题
- [[服务]] - rqt_service_caller 调用服务
- [[参数]] - rqt_reconfigure 配置参数
- [[tf2 变换库]] - rqt_tf_tree 可视化变换树
- [[QoS 服务质量]] - rqt_graph 显示 QoS 信息

## 参考资源

- [ROS2 Tutorial - Getting Started with rqt](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Getting-Started-With-Rqt/Getting-Started-With-Rqt.html)
- [rqt GitHub](https://github.com/ros-visualization/rqt)
