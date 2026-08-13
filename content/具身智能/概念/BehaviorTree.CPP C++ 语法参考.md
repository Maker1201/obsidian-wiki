---
type: concept
area: embodied
tags:
  - C++
  - BehaviorTree.CPP
  - BT.CPP
  - 语法参考
  - 行为树
  - 编程基础
sources: []
created: 2026-07-16
updated: 2026-07-16
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/EesQdrMKKoAjbXxlQV1cStLdn9e
---

# BehaviorTree.CPP C++ 语法参考

> 面向 C++ 初学者的 BehaviorTree.CPP 框架语法速查。配套 [[PAI 行为树架构教程]] 第四节使用——教程中遇到看不懂的 C++ 语法，来这里查。

---

## 一、`#include` 是什么

```cpp
#include <behaviortree_cpp/bt_factory.h>
```

| 符号 | 含义 | Python 对应 |
|------|------|------------|
| `#include` | 导入头文件（把外部工具包"复制"到当前文件） | `import` |
| `<X.h>` | 系统/第三方库头文件（用 `<>`） | — |
| `"X.h"` | 自己写的头文件（用 `""`） | `from . import X` |

> **头文件 = 工具清单**：只声明"有什么工具"，不包含实现代码。编译器靠它检查你用的方法存不存在。

---

## 二、`bt_factory.h` 里有什么

这个头文件是 BehaviorTree.CPP 框架的**工厂模块**，主要包含两个类：

### 2.1 `BT::BehaviorTreeFactory` — 注册表

| 方法 | 做什么 | Python 对应 |
|------|--------|------------|
| `registerNodeType<T>("名字")` | 把字符串"名字"绑定到类 T | `SKILL_IMPL["Nav"] = NavigateTo` |
| `createTreeFromFile("x.xml")` | 读 XML → 解析 → new 节点 → 组装成树 | `json.load(f)` + `tick(bt)` |
| `createTreeFromJsonString(...)` | 同上，输入是 JSON 字符串 | — |

### 2.2 `BT::StatefulActionNode` — Action 基类

你继承它之后，框架自动调用这些方法：

| 方法 | 你写不写 | 什么时候被调用 | 类比 [[行为树教程]] 的 Python |
|------|---------|--------------|--------------------------|
| `tick()` | ✅ 必须重写 | 每个 tick 节点执行时 | `def tick(self, bb)` |
| `onStart()` | 可选 | RUNNING 任务开始时 | — |
| `onRunning()` | 可选 | RUNNING 任务持续中 | — |
| `onHalted()` | 可选 | 节点被中断时 | — |
| `providedPorts()` | ✅ 必须实现 | 注册时声明"我要什么参数" | YAML 的 `params: [target]` |
| `getInput<T>("key")` | 调用 | tick 里读参数 | `node["target"]` |
| `setOutput("key", val)` | 调用 | tick 里写输出 | `bb["key"] = val` |
| `config().blackboard` | 调用 | 访问全局黑板 | `blackboard` 参数 |

---

## 三、教程中每一行 C++ 语法拆解

### 3.1 继承（Inheritance）

```cpp
class NavigateTo : public BT::StatefulActionNode
```

```
class NavigateTo        ← 定义一个叫 NavigateTo 的类
        :               ← "继承自"
      public            ← 公开继承（保留父类公开接口）
BT::StatefulActionNode  ← 父类名（BT:: 是命名空间）
```

**Python 对照：**

```python
class NavigateTo(BT.StatefulActionNode):   # 括号里是父类
    pass
```

> **`BT::`** 命名空间 ≈ Python 的 `BT.` 模块前缀。框架把所有类放在 `BT` 命名空间里防止名字冲突。

---

### 3.2 构造函数 + 初始化列表

```cpp
NavigateTo(const std::string& name, const BT::NodeConfig& cfg)
    : BT::StatefulActionNode(name, cfg) {}
//  ↑ 初始化列表       ↑ 调父类构造函数    ↑ 函数体为空
```

```
NavigateTo(...)                         ← 构造函数（创建对象时自动调用）
    const std::string& name             ← 参数：const 常量 + string 类型 + & 引用传递
    const BT::NodeConfig& cfg           ← 参数：节点配置
: BT::StatefulActionNode(name, cfg)     ← 初始化列表：把参数传给父类构造
{}                                      ← 函数体为空（父类已经处理了所有事）
```

**Python 对照：**

```python
class NavigateTo(BT.StatefulActionNode):
    def __init__(self, name, cfg):
        super().__init__(name, cfg)    # ← 调父类构造
```

> **关键区别**：
> - `const` = 只读，不能改（Python 没有这概念）
> - `std::string&` = 引用传递（不拷贝，直接传原对象，Python 默认就是这样）
> - `std::string` = C++ 的字符串类型（Python 直接用 `str`）

---

### 3.3 静态方法 + 返回类型

```cpp
static BT::PortsList providedPorts() {
    return { BT::Input<std::string>("target") };
}
```

```
static                      ← 静态方法（不需要创建对象就能调用）
BT::PortsList               ← 返回值类型（一个列表/数组）
providedPorts()             ← 函数名 + 空参数列表
return { ... }              ← 返回一个花括号列表（C++11 初始化列表）
BT::Input<std::string>      ← 模板函数：创建一个"输入端口"，类型是 string
("target")                  ← 端口名字
```

**Python 对照：**

```python
@staticmethod               # ← static 的 Python 写法
def providedPorts():
    return [BT.Input("target")]   # ← 返回一个列表
```

> **模板 `<std::string>`** ≈ Python 不需要写类型。C++ 是静态类型，必须告诉框架"这个端口传的是 string 不是 int"。

---

### 3.4 `override` 关键字

```cpp
BT::NodeStatus tick() override {
```

```
BT::NodeStatus     ← 返回值类型（枚举：SUCCESS / FAILURE / RUNNING）
tick()             ← 函数名
override           ← 告诉编译器："我是重写父类的虚函数，帮我检查签名对不对"
```

**Python 对照：**

```python
def tick(self) -> BT.NodeStatus:   # ← -> 是类型提示（可选），C++ 的返回类型是强制的
    ...
```

> **`override` 是 C++11 的安全网**：如果你写错函数名或参数，编译器会报错（Python 会默默创建了一个新方法）。

---

### 3.5 模板函数调用

```cpp
auto target = getInput<std::string>("target");
```

```
auto                ← 自动推导类型（编译器猜 target 是 string 类型）
target              ← 变量名
getInput            ← 函数名（从端口读数据）
<std::string>       ← 模板参数：告诉函数"我要 string 类型的值"
("target")          ← 函数参数：端口名字
```

**Python 对照：**

```python
target = self.get_input("target")   # ← 不需要写 <string>，Python 自动识别类型
```

> **`auto`** ≈ Python 的不声明类型。但 C++ 在编译期就确定了类型（不是动态类型）。

---

### 3.6 方法链 + 指针

```cpp
config().blackboard->set("robot_at", target);
```

```
config()                ← 调用 config() 方法，返回一个 NodeConfig 对象
  .blackboard           ← 访问它的 blackboard 成员（返回指针）
  ->set(...)            ← 指针用 -> 调用方法（等价于 (*ptr).set(...)）
  ("robot_at", target)  ← 往黑板写：key = "robot_at", value = target
```

**Python 对照：**

```python
self.config().blackboard.set("robot_at", target)
#      ↑ 方法      ↑ 属性（不是指针）  ↑ 用 . 调用
```

> **关键区别**：
> - C++ 的 `->` = Python 的 `.`（当对象是指针时用 `->`）
> - C++ 的 `.` = Python 的 `.`（当对象本身不是指针时用 `.`）

---

### 3.7 模板注册

```cpp
factory.registerNodeType<NavigateTo>("NavigateTo");
```

```
factory.                ← 对象调用方法
registerNodeType        ← 方法名
<NavigateTo>            ← 模板参数：告诉工厂"绑定的是 NavigateTo 这个类"
("NavigateTo")          ← 函数参数：字符串名字（写进 XML 里的 ID）
```

**Python 对照：**

```python
SKILL_IMPL["NavigateTo"] = NavigateTo   # ← 不需要 <NavigateTo>，Python 直接传类
```

> **为什么 C++ 要写 `<NavigateTo>`**：因为 `registerNodeType` 是一个**模板方法**，它要根据你给的类类型**在编译期生成一份专用代码**。Python 是运行时动态的，不需要这步。

---

### 3.8 枚举

```cpp
return BT::NodeStatus::SUCCESS;
```

```
BT::NodeStatus     ← 枚举类型名（类似 Python 的 class）
::SUCCESS          ← 枚举值（类似 Python 的 NodeStatus.SUCCESS）
```

**Python 对照：**

```python
from enum import Enum

class NodeStatus(Enum):
    SUCCESS = "SUCCESS"

return NodeStatus.SUCCESS
```

---

### 3.9 `auto` + 工厂创建树

```cpp
auto tree = factory.createTreeFromFile("tree.xml");
```

```
auto                            ← 自动推导类型（tree 的实际类型很复杂，auto 帮你省写）
tree                            ← 变量名
factory.createTreeFromFile(...) ← 工厂方法：读 XML → 解析 → new 节点 → 组装成树
```

**Python 对照：**

```python
tree = load_tree_from_file("tree.json")   # ← 返回一个 BehaviorTree 对象
```

---

## 四、C++ 符号速查表

| C++ 符号 | 含义 | Python 对应 |
|----------|------|------------|
| `#include <X.h>` | 导入头文件 | `import X` |
| `class A : public B` | A 继承 B | `class A(B)` |
| `::` | 命名空间/类作用域 | `.`（模块.类） |
| `&` | 引用（不拷贝传参） | Python 默认行为 |
| `const` | 只读，不可改 | Python 无（靠约定） |
| `<Type>` | 模板参数（编译期指定类型） | Python 不需要 |
| `->` | 指针调用方法 | `.` |
| `.` | 对象调用方法 | `.` |
| `auto` | 自动推导类型 | 不声明类型 |
| `override` | 标记重写父类虚函数 | Python 直接重写 |
| `static` | 静态方法（无 self/this） | `@staticmethod` |
| `{}` | 初始化列表 / 代码块 | `[]` / 缩进 |

---

## 五、完整代码标注版

```cpp
#include <behaviortree_cpp/bt_factory.h>    // ① 导入工具包

class NavigateTo : public BT::StatefulActionNode  // ② 继承基类
{
public:
    // ③ 构造函数 + 初始化列表（调父类构造）
    NavigateTo(const std::string& name, const BT::NodeConfig& cfg)
        : BT::StatefulActionNode(name, cfg) {}

    // ④ 静态方法：声明参数端口
    static BT::PortsList providedPorts() {
        return { BT::Input<std::string>("target") };  // ⑤ 模板函数创建端口
    }

    // ⑥ 重写 tick()（override 是安全检查）
    BT::NodeStatus tick() override {
        auto target = getInput<std::string>("target");  // ⑦ 模板函数读参数
        nav_client_->async_send_goal(target);            // ⑧ 指针调用硬件
        config().blackboard->set("robot_at", target);    // ⑨ 方法链写黑板
        return BT::NodeStatus::SUCCESS;                  // ⑩ 枚举返回值
    }
};

int main() {
    BT::BehaviorTreeFactory factory;                          // ⑪ 创建工厂
    factory.registerNodeType<NavigateTo>("NavigateTo");        // ⑫ 模板注册
    auto tree = factory.createTreeFromFile("tree.xml");       // ⑬ 工厂造树
    tree.tickWhileRunning();                                  // ⑭ 运行
    return 0;
}
```

---

## 六、延伸阅读

- 配套教程：[[PAI 行为树架构教程]] — PAI 架构的整体设计思想
- BT 节点语义：[[行为树教程]] — Sequence/Fallback 的 tick 逻辑
- LLM 生成 BT：[[Step 1（先跑通软件闭环）]] — LLM→JSON→py_trees 实现
- 官方文档：[BehaviorTree.CPP 官方文档](https://www.behaviortree.dev/)
- 可视化编辑器：[Groot](https://www.behaviortree.dev/groot)（拖拽设计树，自动生成 C++ 骨架）
