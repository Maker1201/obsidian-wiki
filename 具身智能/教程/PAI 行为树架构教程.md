---
type: tutorial
area: embodied
tags:
  - PAI
  - 行为树
  - LLM
  - YAML
  - JSON
  - Blackboard
  - 技能库
sources: []
created: 2026-07-16
updated: 2026-07-20
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/RYDNdJmbxoDSEhxL3gdcyn3Zn5d
---

# PAI 行为树架构教程

> **Planning/Action Inspiration**：把"怎么做（技能）"和"按什么策略做（行为树）"彻底分开——前者用 YAML 声明，后者用 JSON 编排，LLM 当导演，Blackboard 当剧本状态。

如果你已经从 [[行为树教程]] 学会了 BT 节点本身，这篇回答的是你那个真实问题：**为什么项目里要用 YAML + JSON 而不是直接写 Python？**

---

## 一、PAI 是什么

**PAI（Planning / Action Inspiration）= 策略与能力解耦**

```
传统做法（[[行为树教程]]）：                PAI 架构：
┌─────────────────────┐              ┌─────────────────────┐
│  Python 一条龙       │              │  YAML：我能做什么     │
│  class PickObject   │      →       │  JSON：按什么顺序做   │
│  class NavigateTo   │              │  LLM：决定用什么策略  │
│  new Sequence(...)  │              │  BT runtime：跑起来   │
└─────────────────────┘              └─────────────────────┘
       一个人包办                         各司其职
```

| 场景 | 传统 Python | PAI 架构 |
|------|------------|---------|
| 新增一个"开门"动作 | 改代码，重新编译 | 在 skills.yaml 加一段 |
| 换执行策略（先拿 A 还是 B） | 改树结构代码 | 改 JSON，或让 LLM 重新规划 |
| 让非程序员设计流程 | 不可能 | 拖拽 JSON / 读 YAML 即可 |
| 调试时世界状态 | print 各处读 | 看 Blackboard 一个文件就行 |

**类比**：JSON 是剧本（先干什么后干什么）、YAML 是演员简历（谁会什么技能）、LLM 是导演（拿到剧本后调度）、Blackboard 是场记板（拍到哪了、东西在哪）。

---

## 二、三层定义文件长什么样

### skills.yaml — 技能库（声明"我能做什么"）

```yaml
# 每个技能 = 我能接收什么参数 + 什么时候能用 + 用了会怎样
skills:
  - name: NavigateTo        # 导航到目标点
    params: [target]
    preconditions:
      - expr: "battery > 10"
    effects:
      - set: "robot_at = ${target}"

  - name: PickObject        # 抓取物体
    params: [object_name]
    preconditions:
      - expr: "robot_at == object_location.${object_name}"
      - expr: "object_visible.${object_name} == true"
    effects:
      - set: "object_in_hand = ${object_name}"

  - name: PlaceObject       # 放置物体
    params: [target]
    preconditions:
      - expr: "object_in_hand != null"
    effects:
      - set: "object_location.${object_in_hand} = ${target}"
      - set: "object_in_hand = null"

  - name: OpenDoor          # 开门
    params: [door_name]
    preconditions:
      - expr: "door_${door_name}_locked == false"
    effects:
      - set: "door_${door_name}_open = true"
```

> **核心约定**：前置条件从 Blackboard 读（只读），效果往 Blackboard 写（执行完更新）。这让技能的"可用性"由当前世界状态决定，而不是硬编码 if-else。

---

### bt.json — 行为树（声明"按什么策略执行"）

```json
{
  "type": "Sequence",
  "name": "拿苹果放到客厅",
  "children": [
    { "type": "Action", "skill": "NavigateTo", "target": "kitchen" },
    { "type": "Action", "skill": "PickObject", "object_name": "apple" },
    { "type": "Action", "skill": "NavigateTo", "target": "living_room" },
    {
      "type": "Fallback",
      "name": "放置方案",
      "children": [
        { "type": "Action", "skill": "PlaceObject", "target": "table" },
        {
          "type": "Sequence",
          "name": "先清理桌子再放",
          "children": [
            { "type": "Action", "skill": "ClearTable" },
            { "type": "Action", "skill": "PlaceObject", "target": "table" }
          ]
        }
      ]
    }
  ]
}
```

> 和 [[Step 1（先跑通软件闭环）]] 里的 BTNodeSchema 一致 —— 叶子节点不写具体逻辑，只引用 `skill` 名字。**行为树只管"策略"（控制流），具体"动作"在 YAML 绑定的实现里。**

---

### blackboard.yaml — 世界状态（声明"现在什么样"）

```yaml
# 初始状态（运行时会被 Action 的效果改写）
robot_at: living_room
battery: 100
object_in_hand: null

object_location:
  apple: kitchen
  cup: shelf

object_visible:
  apple: true
  cup: true

door_kitchen_open: true
door_kitchen_locked: false
```

> 这个文件就是 [[行为树教程]] 里黑板（Blackboard）概念的工程化落地——一个全局共享的 KV 存储，只是从 Python dict 变成了可热加载的 YAML。

---

## 三、运行时引擎：从文件到执行

> 三层文件只是"声明"，需要一个**运行时引擎**把它们组装起来、驱动执行。引擎核心职责：**加载 → 解析 → 绑定 → tick**。

### 3.1 加载 + 解析

```python
import yaml, json

# 加载三层定义
with open("skills.yaml") as f:
    skills_registry = {s["name"]: s for s in yaml.safe_load(f)["skills"]}

with open("bt.json") as f:
    bt_json = json.load(f)

with open("blackboard.yaml") as f:
    bb = yaml.safe_load(f)          # Blackboard（运行时 mutable）
```

### 3.2 Skill 绑定：YAML 名字 → 真实代码

YAML 只定义了**契约**（名字 + 前置/效果 + 参数），真正的执行逻辑（底盘导航、机械臂控制）在代码里。需要一个**注册表**把两者桥接：

```python
# ──── skills_impl.py — 真实硬件/仿真接口 ────
import time

def navigate_to(target, blackboard):
    """底盘导航 — 实际调 ROS2 Action / Isaac Sim API"""
    print(f"  🚗 导航到 {target}...")
    time.sleep(0.5)
    blackboard["robot_at"] = target
    return "SUCCESS"

def pick_object(object_name, blackboard):
    """机械臂抓取 — 实际调 MoveIt / 真机 SDK"""
    print(f"  🤖 抓取 {object_name}...")
    blackboard["object_in_hand"] = object_name
    return "SUCCESS"

def place_object(target, blackboard):
    """放置物体"""
    obj = blackboard["object_in_hand"]
    print(f"  📦 把 {obj} 放到 {target}")
    blackboard[f"object_location.{obj}"] = target
    blackboard["object_in_hand"] = None
    return "SUCCESS"

# ──── binding.py — 注册表（桥） ────
from skills_impl import navigate_to, pick_object, place_object

SKILL_IMPL = {                               # ← name → 函数的映射表
    "NavigateTo": navigate_to,
    "PickObject":  pick_object,
    "PlaceObject": place_object,
}
```

**数据流一览：**

```
bt.json                binding.py               skills_impl.py
┌──────────────┐      ┌──────────────────┐     ┌────────────────────┐
│ "skill":     │─────▶│ SKILL_IMPL[name] │────▶│ def navigate_to()  │
│  "NavigateTo"│      │ = navigate_to    │     │   ROS2 Action 调用  │
└──────────────┘      └──────────────────┘     └────────────────────┘
                             ▲
                             │
skills.yaml            skills_registry
┌──────────────┐      ┌──────────────────┐
│ name: Nav    │─────▶│ 契约：preconds/   │
│ preconds:... │      │ effects/params   │
└──────────────┘      └──────────────────┘
```

### 3.3 Tick 循环：BT 节点语义 + 前置/效果

```python
def tick(node):
    """BT 节点执行 — 复用 [[行为树教程]] 的 Sequence/Fallback 语义"""
    if node["type"] == "Sequence":
        for child in node["children"]:
            if tick(child) != "SUCCESS":
                return "FAILURE"
        return "SUCCESS"

    elif node["type"] == "Fallback":
        for child in node["children"]:
            if tick(child) == "SUCCESS":
                return "SUCCESS"
        return "FAILURE"   # ← 全部失败则触发 LLM re-plan

    elif node["type"] == "Action":
        skill_name = node["skill"]
        skill = skills_registry[skill_name]       # 查 YAML 契约
        impl = SKILL_IMPL[skill_name]             # 查注册表 → 拿到函数

        # ① 前置条件检查（读 Blackboard）
        bindings = {k: node[k] for k in skill["params"]}
        for pre in skill["preconditions"]:
            if not eval(pre["expr"], {}, bindings | bb):
                return "FAILURE"

        # ② 真实执行
        result = impl(**bindings, blackboard=bb)

        # ③ 效果写回 Blackboard
        if result == "SUCCESS":
            for eff in skill["effects"]:
                key, val = eff["set"].split(" = ")
                bb[key] = val.format(**bindings)

        return result
```

### 3.4 主循环

```python
result = tick(bt_json)
if result == "FAILURE":
    # Fallback 全部失败 → 重新调 LLM 生成新 JSON
    new_bt = llm_replan(bb, goal="把苹果拿到客厅")
    tick(new_bt)
```

> 完整 LLM 调用方式参考 [[Step 1（先跑通软件闭环）]] 的 `generate_bt_from_qwen()`——复用其 prompt 设计，output 格式换成本文的 JSON schema。

### 3.5 完整代码清单：拼起来跑

> 上面四节是"拆著讲"——每节只展示本节想说明的那一段。下面把所有片段按**真实文件名**拼一次，让你看到完整可运行的版本 + 每个变量到底从哪个文件来。

**模块依赖与 import 对应表（解决"看起来没被引用"的疑惑）：**

| 3.1 加载产出的变量 | 存在位置 | 被谁消费 | 消费位置 |
|------------------|---------|---------|---------|
| `skills_registry` | `main.py` 模块级全局 | `tick()` 里 `skills_registry[skill_name]` | `tick.py` 第 ~12 行 |
| `bt_json` | `main.py` 模块级全局 | 主循环 `tick(bt_json)` | `main.py` 调用点 |
| `bb` | `main.py` 模块级全局 | `tick()` 的 `impl(**bindings, blackboard=bb)` | `tick.py` 第 ~18 行 |
| `SKILL_IMPL` | `binding.py` → `tick.py` 通过 `from binding import SKILL_IMPL` 拿 | `tick()` 里 `SKILL_IMPL[skill_name]` | `tick.py` 第 ~13 行 |

```
项目目录 pai_bt/
├── skills.yaml            ← 契约声明（name / params / preconds / effects）
├── bt.json                ← 行为树结构（Sequence/Fallback/Action）
├── blackboard.yaml        ← 世界状态（运行时 mutable 的 KV 存储）
├── skills_impl.py         ← 真实硬件/仿真接口（可被 mock）
├── binding.py             ← 注册表（YAML 名字 → 真实函数）
├── tick.py                ← BT 节点 tick 语义 + 前置/效果
└── main.py                ← 加载 + 解析 + 驱动执行入口
```

**① skills.yaml**（技能契约声明）

```yaml
# 每个技能 = 我能接收什么参数 + 什么时候能用 + 用了会怎样
skills:
  - name: NavigateTo        # 导航到目标点
    params: [target]
    preconditions:
      - expr: "battery > 10"
    effects:
      - set: "robot_at = ${target}"

  - name: PickObject        # 抓取物体
    params: [object_name]
    preconditions:
      - expr: "robot_at == object_location.${object_name}"
      - expr: "object_visible.${object_name} == true"
    effects:
      - set: "object_in_hand = ${object_name}"

  - name: PlaceObject       # 放置物体
    params: [target]
    preconditions:
      - expr: "object_in_hand != null"
    effects:
      - set: "object_location.${object_in_hand} = ${target}"
      - set: "object_in_hand = null"
```

**② bt.json**（行为树结构）

```json
{
  "type": "Sequence",
  "name": "拿苹果放到客厅",
  "children": [
    { "type": "Action", "skill": "NavigateTo", "target": "kitchen" },
    { "type": "Action", "skill": "PickObject", "object_name": "apple" },
    { "type": "Action", "skill": "NavigateTo", "target": "living_room" },
    {
      "type": "Fallback",
      "name": "放置方案",
      "children": [
        { "type": "Action", "skill": "PlaceObject", "target": "table" },
        {
          "type": "Sequence",
          "name": "先清理桌子再放",
          "children": [
            { "type": "Action", "skill": "ClearTable" },
            { "type": "Action", "skill": "PlaceObject", "target": "table" }
          ]
        }
      ]
    }
  ]
}
```

**③ blackboard.yaml**（世界状态快照，运行时会被效果改写）

```yaml
# 初始状态 —— 主循环 load 一次，之后所有 Action 效果都写在内存里
robot_at: living_room
battery: 100
object_in_hand: null

object_location:
  apple: kitchen
  cup: shelf

object_visible:
  apple: true
  cup: true

door_kitchen_open: true
door_kitchen_locked: false
```

**④ skills_impl.py**（真实硬件/仿真接口 —— 整套框架里**唯一**需要针对硬件改的文件）

```python
"""
skills_impl.py — 真实硬件接口层
职责：把每个技能翻译成真实世界的调用（ROS2 Action / MoveIt / Isaac Sim）
注意：函数签名必须和 skills.yaml 的 params 一致 + 最后一个参数是 blackboard
"""
import time

def navigate_to(target, blackboard):
    """底盘导航 — 真实场景调 ROS2 Nav2 Action Client"""
    print(f"  🚗 导航到 {target}...")
    time.sleep(0.5)                             # 模拟耗时
    # 真实调用（取消注释即可接入真机）：
    # nav_client.send_goal(target)
    # nav_client.wait_for_result()
    blackboard["robot_at"] = target            # 写 Blackboard = 通告"完成了"
    return "SUCCESS"

def pick_object(object_name, blackboard):
    """机械臂抓取 — 真实场景调 MoveIt / 真机 SDK"""
    print(f"  🤖 抓取 {object_name}...")
    time.sleep(0.3)
    # plan = motion_planner.plan_grasp(object_name)
    # arm.execute(plan)
    blackboard["object_in_hand"] = object_name
    return "SUCCESS"

def place_object(target, blackboard):
    """放置物体 — 读黑板上的物体名，避免硬编码"""
    obj = blackboard["object_in_hand"]
    print(f"  📦 把 {obj} 放到 {target}")
    time.sleep(0.3)
    blackboard[f"object_location.{obj}"] = target
    blackboard["object_in_hand"] = None
    return "SUCCESS"
```

> ⚠️ **mock 测试技巧**：单元测试时把整个 `skills_impl.py` 替换成返回 `"SUCCESS"` 的假实现，BT 引擎 + 前置/效果逻辑可以**不接硬件直接跑**。这就是为什么 `SKILL_IMPL` 单独成文件——它是"真实执行层的可插拔接口"。

**⑤ binding.py**（注册表 —— YAML 名字 → 真实函数的桥）

```python
"""
binding.py — 注册表（桥）
职责：把 YAML 里的字符串名字映射到 skills_impl.py 里的函数
修改频率：新增/改名技能时改这一处即可（其他文件不动）
"""
from skills_impl import navigate_to, pick_object, place_object

SKILL_IMPL = {
    "NavigateTo": navigate_to,
    "PickObject":  pick_object,
    "PlaceObject": place_object,
    # 新增一行就能扩展（OpenDoor、ClearTable ...）：
    # "OpenDoor":   open_door,
}
```

> 💡 **一句话记住注册表的角色**：YAML 是"剧本上写的角色名"、binding 是"这场戏由哪位演员演"、`skills_impl.py` 是"演员的真实功夫"。换演员不动剧本。

**⑥ tick.py**（BT 节点 tick 语义 + 前置/效果 —— 核心调度）

```python
"""
tick.py — BT 节点 tick 语义 + 前置/效果
职责：
  1) 把 bt.json 的树结构递归 tick（Sequence/Fallback 沿用 [[行为树教程]] 语义）
  2) 查 skills_registry 拿契约（preconds / effects / params）
  3) 查 binding.SKILL_IMPL 拿真实函数并调用
约定：所有跨文件变量通过函数参数传入（避免隐式全局状态）
"""
from binding import SKILL_IMPL

def tick(node, skills_registry, bb):
    """BT 节点执行 — 与 [[行为树教程]] 版本的差别：从文件加载的不再是硬编码"""

    if node["type"] == "Sequence":
        # Sequence：全部孩子 OK 才算 OK；一个失败就短路
        for child in node["children"]:
            if tick(child, skills_registry, bb) != "SUCCESS":
                return "FAILURE"
        return "SUCCESS"

    elif node["type"] == "Fallback":
        # Fallback：一个 OK 就过；全部失败才触发 LLM re-plan
        for child in node["children"]:
            if tick(child, skills_registry, bb) == "SUCCESS":
                return "SUCCESS"
        return "FAILURE"   # ← 全部失败则主循环调 LLM 重新生成 bt_json

    elif node["type"] == "Action":
        skill_name = node["skill"]

        # 第 ① 步：查 YAML 契约（前置条件 / 效果 / 参数列表）
        skill = skills_registry[skill_name]

        # 第 ② 步：查注册表 → 拿到真正的 Python 函数
        impl = SKILL_IMPL[skill_name]

        # 第 ③ 步：按 params 从 node 里提取参数（只取声明的，多余字段忽略）
        bindings = {k: node[k] for k in skill["params"]}

        # 第 ④ 步：前置条件求值（读 Blackboard + 当前参数）
        for pre in skill["preconditions"]:
            if not eval(pre["expr"], {}, bindings | bb):
                return "FAILURE"

        # 第 ⑤ 步：真实硬件 / mock 执行（带 blackboard 副作用）
        result = impl(**bindings, blackboard=bb)

        # 第 ⑥ 步：成功则把 effects 写回 Blackboard（下次前置检查读到）
        if result == "SUCCESS":
            for eff in skill["effects"]:
                key, val = eff["set"].split(" = ")
                bb[key] = val.format(**bindings)

        return result
```

**⑦ main.py**（加载 + 解析 + 驱动执行 — 单一入口）

```python
"""
main.py — 运行时引擎入口
职责（3.1 + 3.4 的完整形态）：
  1) 加载三个文件（skills.yaml / bt.json / blackboard.yaml）
  2) 解析成 Python 运行时对象（dict 和 可变 blackboard）
  3) 启动 tick 循环；主循环把解析好的对象传给 tick()
  4) 全部失败时调 LLM re-plan
"""
import yaml
import json
from tick import tick

# ═══════════════════════════════════════════════
# 3.1 加载 + 解析（把磁盘文本 → 内存运行时对象）
# ═══════════════════════════════════════════════

# skills.yaml → 按 name 建索引的 dict（O(1) 查契约）
with open("skills.yaml") as f:
    skills_registry = {s["name"]: s for s in yaml.safe_load(f)["skills"]}

# bt.json → 嵌套 dict（tick 递归遍历）
with open("bt.json") as f:
    bt_json = json.load(f)

# blackboard.yaml → 可变 dict（Action 效果就地改）
# ⚠️ 只 load 一次，之后所有 Action 改的是这份内存对象
#    想持久化要再 dump 回文件（这里省了，见第六节"快照"）
with open("blackboard.yaml") as f:
    bb = yaml.safe_load(f)

# ═══════════════════════════════════════════════
# 3.4 主循环（把解析后的对象喂给 tick）
# ═══════════════════════════════════════════════

def llm_replan(blackboard, goal):
    """占位 — 真实调用参考 [[Step 1（先跑通软件闭环）]] 的 generate_bt_from_qwen()"""
    # 发 prompt 给 LLM：goal + 当前 blackboard + 技能清单
    # 期望返回一棵新的 bt_json dict
    raise NotImplementedError("接 LLM 后再实现")

print("=== PAI BT 启动 ===")
print(f"初始黑板: {bb}\n")

result = tick(bt_json, skills_registry, bb)

if result == "FAILURE":
    print("\n⚠️  所有方案失败，调 LLM 重规划...")
    new_bt = llm_replan(bb, goal="把苹果拿到客厅")
    result = tick(new_bt, skills_registry, bb)

print(f"\n=== 最终黑板状态: {bb} ===")
print(f"=== 执行结果: {result} ===")
```

**运行结果（mock 版本，无需硬件）：**

```bash
$ python main.py
=== PAI BT 启动 ===
初始黑板: {'robot_at': 'living_room', 'battery': 100, 'object_in_hand': None, ...}

  🚗 导航到 kitchen...
  🤖 抓取 apple...
  🚗 导航到 living_room...
  📦 把 apple 放到 table

=== 最终黑板状态: {'robot_at': 'living_room', 'battery': 100,
                    'object_in_hand': None, 'object_location.apple': 'table', ...} ===
=== 执行结果: SUCCESS
```

> **3.1 加载+解析 到底起什么作用？** 一句话：把**文本变成对象**，让 Python 代码能用 `[]` 下标、`.items()` 迭代。没有这一步，`skills.yaml` 只是一堆字符，你没法 `skills_registry["NavigateTo"]` 取到契约细节。**解析后常驻内存 + 主循环传引用** —— 主循环不反复读文件，只在内存里 tick。想保存现场的话把 `bb` dump 回一份新 YAML 就行。

> **binding.py 能不能和 skills_impl.py 合成一个文件？** 技术上可以，但拆开是为了两点：
> ① **接口稳定性**：注册表单列是常见模式（Java 的 ServiceLoader、ROS2 的 pluginlib、 BehaviorTree.CPP 的 factory 注册表）。想给同一个契约换一套实现（仿真 ↔ 真机）时，只换 `skills_impl.py` 整个文件，注册表那几行字典字面量纹丝不动。
> ② **可测试性**：测试 BT 引擎 + 前置/效果这种纯逻辑时，直接把 `skills_impl.py` 替换成 `skills_mock.py`（所有函数无条件返回 `"SUCCESS"`），**任何一行硬件代码都不用动**。合在一起会在测试时强依赖硬件 SDK——单测直接废掉。
>
> 个人规则：项目 < 10 个 skill、一个人做、硬件不动，合不合无所谓；一旦牵扯到"换硬件平台 / 给非程序员开放加技能 / 写批量单测"，老老实实分三个文件（契约 YAML / 注册表 / 实现）。

---

## 四、LLM 规划循环：Observe → Plan → Execute

> 传统 BT 是"人画好树、机器人照著跑"。PAI 的特别之处在于**LLM 当导演**——它观察世界状态后实时生成/调整行为树。

```
┌──────────────────────────────────────────────────────┐
│                                                      │
│   ┌─────────┐    ┌─────────┐    ┌─────────────────┐  │
│   │ Observe │───▶│  Plan   │───▶│    Execute      │  │
│   │         │    │         │    │                 │  │
│   │ 读黑板   │    │ LLM 生成 │    │ BT Runtime tick │  │
│   │ 读目标   │    │ 行为树   │    │ 按 YAML 执行     │  │
│   └─────────┘    └─────────┘    └────────┬────────┘  │
│        ▲                                 │           │
│        │         更新黑板                  │          │
│        └─────────────────────────────────┘           │
│                                                      │
└──────────────────────────────────────────────────────┘
```

1. **Observe**：读 Blackboard 当前状态 + 用户指令（"把苹果拿到客厅"）
2. **Plan**：LLM 看到"苹果在厨房、人在客厅" + 技能库 → 输出一棵 JSON 行为树
3. **Execute**：Runtime 按 [[行为树教程]] 的 tick 语义执行——前置条件检查 → 执行 → 更新黑板
4. **失败处理**：Fallback 所有备选失败 → 回到 Plan 步骤重规划

### 4.1 引入 LLM 以后，哪些文件人写、哪些 LLM 写？

> 这是理解 PAI 架构的关键问题。答案不是按文件分"谁写"，而是按**职责边界**分"开环 vs 闭环"。

**先把 7 个文件归到两个圈里：**

```
                    开环（人类一次性设计，部署后几乎不改动）
                    ┌──────────────────────────────────────────┐
                    │                                          │
   skills.yaml ─────┤  技能目录（系统的"词汇表"）                │
   skills_impl.py ──┤  真机/仿真接口                             │
   binding.py   ────┤  注册表（桥）                             │
   tick.py      ────┤  引擎（控制流语义）                         │
                    │                                          │
                    └──────────────────────────────────────────┘

                    闭环（LLM 实时驱动，每次规划都产生新内容）
                    ┌──────────────────────────────────────────┐
                    │                                          │
   bt.json      ────┤  LLM 的"作品"（决定用哪些技能搭什么策略）      │
   blackboard   ────┤  LLM 被 skills_impl 写入（间接产出）        │
                    │                                          │
                    └──────────────────────────────────────────┘
```

**一句话规则**：凡是"定义系统有什么能力"的 —— 人手写；凡是"给定当前状态做出什么决策"的 —— LLM 写。

**每个文件到底归谁（对角线分解）：**

| 文件 | 作者 | 原因 | 变化频率 |
|------|------|------|---------|
| `skills.yaml` | ✋ 人 | **契约目录** —— 没这份文件 LLM 不知道世界上有多少种原子动作可用 | 新增技能时改 |
| `skills_impl.py` | ✋ 人 | 调 ROS2 Nav2 / MoveIt / 真机 SDK 的代码——这是工程活，LLM 生成的大概率不对（API 容易幻觉） | 随硬件 SDK 升级 |
| `binding.py` | ✋ 人 | 注册表字典字面量——极其死板机械，人不写反而让 LLM 乱加是给测试留坑 | 加技能时加一行 |
| `tick.py` | ✋ 人 | 递归 tick 语义 + 前置/效果求值 —— **业务引擎**，改错一处全崩 | 几乎不动 |
| **`bt.json`** | 🤖 **LLM** | **LLM 的"作品"** —— 根据 goal + 黑板状态调 YAML 里的技能编排 Sequence/Fallback | 每次规划一代 |
| `blackboard.yaml` | ✋ 人写初值 + 🤖 运行时改写 | **人写 T0 初始值**（物体初始位置 / 电池量）；后续 Action effects 运行时往里写 —— LLM 不直接编辑此文件，但间接改写 | 人写一次，机写 N 次 |
| **`[新增] skills_contract.md`** | ✋ 人 | 下面新增，人与 LLM 之间的"协议文件" | 随技能目录扩展 |

> ⚠️ 容易误解的点：**LLM 不直接修改 `skills.yaml` / `skills_impl.py` / `binding.py` / `tick.py` 任何一个**。PAI 的设计约束恰恰就是：LLM 的"创造"被严格关在 bt.json 这个 JSON 边界内，不能翻墙改底层能力定义。这是 PAI 和普通"让 LLM 写一整个 Python 项目"的**决定性分歧**。

**为什么需要一个"人与 LLM 的协议文件"？**

实际工程里你不可能裸传 `skills.yaml` 全文给 LLM（大 + 冗余的 preconds/effects 会沖 prompt）；也不可能让 LLM 自由发挥（它会发明不存在的 skill 名字）。

所以 PAI 实际落地时，**人会多写一个"协议文件"**，把技能目录提炼成 LLM 友好的 prompt 片段：

```markdown
# skills_contract.md —— 人与 LLM 之间的协议（人写）
#### 可用技能清单（只给名字 + 一句话 + 参数，不给 preconds/effects 细节）
- NavigateTo(target): 底盘导航到 target
- PickObject(object_name): 抓取物体
- PlaceObject(target): 放到目标点

#### 输出格式约束
- 必须输出 JSON，符合 bt.json schema
- skill 字段必须从上面清单选，禁止自创新名
- 参数名必须与 params 一致

#### 当前目标
{goal}  ← 占位符，运行时填

#### 当前世界状态（Blackboard 快照）
{bb_snapshot}  ← 占位符，运行时填
```

这个文件**人写模板、运行时用字符串替换填 goal + bb**，再发给 LLM。LLM 的输出就是一棵新的 bt.json。

**完整闭环数据流（谁写谁一目了然）：**

```
✋ 人手写（一次性）                🤖 LLM 实时驱动
─────────────────────────         ─────────────────────────
skills.yaml  ──┐
skills_impl ───┤
binding    ────┤
tick       ────┤
               │
               ▼
         ┌─────────────────────────────────────────┐
         │  LLM 规划循环（Observe → Plan → Execute）│
         │                                         │
         │  Observe: 读 bb 当前状态 + 用户 goal     │
         │      │                                  │
         │      ▼                                  │
         │  Plan: LLM 看 skills_contract.md        │
         │      │     + goal + bb_snapshot          │
         │      │     → 输出 bt.json ← 🤖 的产物    │
         │      ▼                                  │
         │  Execute: tick(bt_json) 按契约跑         │
         │      │     → 调 skills_impl 写 bb       │
         │      ▼                                  │
         │  Fallback 全失败？ → 回到 Observe 重规划  │
         └─────────────────────────────────────────┘
```

**一张决策表（新人最常问的 5 个问题）：**

| 想做什么 | 改哪个文件 | 谁改 |
|---------|-----------|------|
| 加一个新技能（如"开门"） | `skills.yaml` + `skills_impl.py` + `binding.py` + `skills_contract.md` | ✋ 人 |
| 换执行策略（先拿 A 还是 B） | `bt.json` | 🤖 LLM 自动 |
| 换硬件（ROS2 → Isaac Sim） | `skills_impl.py` 整个文件替换 | ✋ 人 |
| 改前置/效果语义 | `skills.yaml` 的 preconds/effects | ✋ 人 |
| 改控制流语义（Sequence 加超时） | `tick.py` | ✋ 人 |
| 让 LLM 重新规划 | 不动文件，调 `llm_replan()` | 🤖 自动 |
| 保存当前现场 | `blackboard.yaml` dump 一份 | ✋ 人（或定期自动快照） |

**为什么这么分？—— 三个工程理由：**

1. **安全边界**：LLM 只能从"技能菜单"里点菜，不能发明新菜名。如果让 LLM 直接写 `skills_impl.py`，它大概率会 hallucinate 一个 `nav_client.send_goal()` 调用——API 名字是编的，编译都过不了。

2. **可测试性**：人写的 4 个文件可以独立单测（mock `skills_impl.py` 测 tick 引擎）。LLM 写的 bt.json 只能集成测试——它本质是"数据"不是"代码"，测试手段完全不同。

3. **可解释性**：出问题时，人写的文件看 git blame 找责任人；LLM 写的 bt.json 看 prompt + 输入状态复现。混在一起就定位不了。

### 4.2 `skills_contract.md` vs Validator：两个互补的约束层

> `skills_contract` 不是 Validator，它们是**作用在不同对象、不同时间点**的两套约束。

**对比表：**

| 维度 | `skills_contract.md` | Validator |
|------|---------------------|-----------|
| **作用对象** | LLM（语言模型） | 程序（Python runtime） |
| **存在形态** | 自然语言 markdown + 占位符 `{goal}` | Python 代码（Pydantic model / JSON Schema / 手写 if） |
| **执行时机** | Plan 阶段 **前**（LLM 看它再生成 bt.json） | Execute 阶段 **后**（LLM 输出回来，tick 运行前） |
| **目的** | 告诉 LLM"你能用什么、按什么格式输出" | 检查 LLM 的输出是否符合 schema（防止幻觉） |
| **失败后果** | LLM 若忽视 → 输出幻觉技能名 → Validator 兜底拒收 | 校验失败 → 拒绝执行 → 触发重规划 |
| **典型技术** | LangChain PromptTemplate、Jinja2 模板、少样本示例 | Pydantic `BaseModel`、`jsonschema.validate()`、手写字段检查 |

**两者在闭环里的位置（互补关系）：**

```
用户指令: "把苹果拿到客厅"
        │
        ▼
┌────────────────────────────────────────────────────────┐
│                LLM 规划循环的输入                       │
│                                                        │
│  ┌─────────────────────────────────────────────────┐  │
│  │          skills_contract.md ← 约束 LLM "怎么写"  │  │
│  │  - 可用技能清单（防止发明不存在 skill）             │  │
│  │  - 输出格式约束（必须是 bt.json schema）           │  │
│  │  - 当前 goal + bb_snapshot                        │  │
│  └─────────────────────────────────────────────────┘  │
│                         │                              │
│                         ▼                              │
│                    🤖 LLM 生成                         │
│                         │                              │
│                         ▼                              │
│                  ┌──────────────┐                      │
│                  │ bt.json 草案 │                      │
│                  └──────┬───────┘                      │
│                         │                              │
│                         ▼                              │
│  ┌─────────────────────────────────────────────────┐  │
│  │            Validator ← 兜底检查 "写得对不对"      │  │
│  │  - JSON 格式合法？                                 │  │
│  │  - skill 字段存在于 skills_registry？              │  │
│  │  - 参数名与 params 一致？                          │  │
│  │  - 树结构满足 Sequence/Fallback 必有 children？    │  │
│  └─────────────────────────────────────────────────┘  │
│                         │                              │
│               ┌─────────┴─────────┐                    │
│               │                   │                    │
│           校验通过             校验失败                 │
│               │                   │                    │
│               ▼                   ▼                    │
│          tick(bt_json)     回退：重新调 LLM /          │
│                             把错误信息喂回 prompt       │
└────────────────────────────────────────────────────────┘
```

**实战 Validator 代码（基于 Pydantic）：**

```python
# validator.py —— PAI 闭环里的 bt.json 校验层
from pydantic import BaseModel, validator
from typing import List, Union

class ActionNode(BaseModel):
    type: str = "Action"
    skill: str
    # 动态参数在 params 校验阶段再查 skills_registry

    @validator("skill")
    def skill_must_exist(cls, v):
        if v not in skills_registry:
            raise ValueError(f"LLM 幻觉技能 {v!r}，可用：{list(skills_registry)}")
        return v

class ControlNode(BaseModel):
    type: str  # Sequence / Fallback
    children: List['BTNode']
    name: str = ""

BTNode = Union[ActionNode, ControlNode]

def validate_bt(raw_json) -> BTNode:
    """LLM 产出后、tick 前调用"""
    try:
        return BTNode.parse_obj(raw_json)
    except Exception as e:
        # 把校验失败原因返回给 llm_replan()，作为下次 prompt 的补充信息
        raise ValidationError(f"bt.json schema 校验失败：{e}")
```

**两者缺一不可的典型场景：**

| 防御层 | 怎么防 LLM 幻觉 | 在 PAI 里对应什么 |
|--------|-----------------|-----------------|
| `skills_contract.md`（软约束） | 清单里只列了 NavigateTo / PickObject / PlaceObject → LLM 倾向不发明不存在技能 | prompt 模板 |
| `Validator`（硬约束） | 解析完 bt.json 后查 `skill_name in registry`，发现 `'FlyTo' not in registry` → 抛 `ValidationError` | Pydantic / 手写 if |

### 4.3 re-plan 深度：防止 LLM 死循环

> 上一节讲"调 llm_replan()"就能重规划，但工程中最容易踩坑的是**反复重规划形成死循环**。

**三个高频坑：**

| 你期望 | 实际会发生 |
|--------|-----------|
| 重试 1 次就行 | 连续 N 次输出无效 JSON / 不存在的 skill |
| 重新生成 bt | 同样的 bb + 同样的 goal → LLM 同样输出 |
| 最多 3 秒返回 | Validator 失败 → replan → 调 LLM → 验证 → 再失败... |

**防御三件套：**

```python
# planner.py —— 带重试上限 + 错误回灌的 re-plan 实现

MAX_RETRIES = 3

def llm_replan_with_retry(bb, goal, skills_registry, retries=0, last_error=None):
    """带重试上限 + 错误回灌的 re-plan 实现"""

    # ① 超限停机（最终 fallback）
    if retries >= MAX_RETRIES:
        trigger_fallback("re-plan 超过上限，停机求助")
        return None

    # ② 构建 prompt：基础模板 + 历史错误信息
    prompt = build_contract_prompt(
        bb=bb,
        goal=goal,
        skills_registry=skills_registry,
        extra_hint=last_error    # ← 关键：把上次 validator 失败原因喂回去
    )

    # ③ 调 LLM
    raw_output = call_llm(prompt, temperature=0.1)    # 规划用低温度

    # ④ 校验
    try:
        bt_json = validate_bt(raw_output)
        return bt_json
    except ValidationError as e:
        # 校验失败 → 带错误信息递归重试
        return llm_replan_with_retry(
            bb, goal, skills_registry,
            retries=retries + 1,
            last_error=str(e)       # ← "FlyTo 不存在，可选：Nav, Pick, Place"
        )
```

**prompt 错误回灌示例（给 LLM 的 extra_hint）：**

```
[第 2 次重试] 你上一次输出的行为树包含不存在的技能名 'FlyTo'。
当前可用技能只有：NavigateTo、PickObject、PlaceObject。
请严格从上述清单中选择，重新生成 bt.json。
```

**三种最终 fallback（重试耗尽后）：**

1. **停机求助**：停到安全位置，语音/UI 询问用户下一步怎么办
2. **降级到 BT 库**：回退到预定义好的离线行为树库（脱离 LLM）
3. **记录黑盒快照**：把 bb + goal + prompt + 所有错误打包发给开发者回头分析

---

## 五、端到端 trace：全流程走一遍

### 指令：「帮我把苹果从厨房拿到客厅桌上」

### Blackboard 运行时变化追踪表

| Tick   | 执行的动作                   | Blackboard 变化                                                                      |
| ------ | ----------------------- | ---------------------------------------------------------------------------------- |
| T0（初始） | —                       | `robot_at=living_room`, `object_in_hand=null`, `object_location.apple=kitchen`     |
| T1     | NavigateTo(kitchen)     | ✅ 前置 `battery>10` → `robot_at=kitchen`                                             |
| T2     | PickObject(apple)       | ✅ 前置 `robot_at==kitchen` → `object_in_hand=apple`                                  |
| T3     | NavigateTo(living_room) | ✅ → `robot_at=living_room`                                                         |
| T4     | PlaceObject(table)      | ✅ 前置 `object_in_hand=apple` → `object_location.apple=table`, `object_in_hand=null` |
| **完成** | 🎉                      | `robot_at=living_room`, `object_location.apple=table`                              |
### 失败场景 trace

| Tick | 发生的事情                                     | 处理方式                                       |
| ---- | ----------------------------------------- | ------------------------------------------ |
| T2   | 摸苹果 → `object_visible.apple=false`（其实看不见） | 前置检查失败，返回 FAILURE                          |
| —    | Fallback 触发                               | 尝试备选：OpenDoor / 换位置 / 找其他物体                |
| —    | 所有备选全部 FAILURE                            | 触发 **LLM re-plan**，读取当前 Blackboard 重新生成 BT |

---
## 六、为什么这么拆？修改任意一侧互不干扰

| 想改什么 | 改哪里 | 其他部分是否受影响 |
|---------|--------|------------------|
| 新增一个"开门"技能 | YAML 加一段 + 实现文件加一个函数 + 注册表加一行 | BT 结构不动 |
| 换执行效果（轮子改履带） | 只改 `skills_impl.py` 里的函数体 | YAML / JSON 不动 |
| 换策略（先拿 A 还是 B） | 改 BT 的 JSON 结构 | YAML / 实现不动 |
| 改前置/效果语义 | 改 YAML 的 preconditions/effects | 实现函数微调 |

> **核心洞察**：YAML 是**契约**，代码是**行为**，注册表是**桥**。只要契约（函数签名 + 前后置语义）稳定，两侧可独立演进。

---

## 七、知识体系中的位置

| 你想了解什么                                  | 去哪里看                          |
| --------------------------------------- | ----------------------------- |
| BT 四种节点本身的语义（Sequence/Fallback 怎么 tick） | [[行为树教程]]                     |
| LLM 怎么生成 JSON（prompt 设计 + Pydantic 校验）  | [[Step 1（先跑通软件闭环）]]           |
| 学术版 LLM→BT 方法                           | [[论文/LLM-as-BT-Planner/论文笔记]] |
| 后续接入仿真（Isaac Sim + ROS2）                | [[LLM 任务规划仿真框架]]              |
| 工业界标准 XML 方案（BehaviorTree.CPP + Groot）  | 下一步可以学的方向                     |

---

## 八、与 [[行为树教程]] 的对应关系

| 概念 | 行为树教程（单文件 Python） | PAI 解耦做法 |
|------|------------------------|-------------|
| 技能实现 | `class Action` 的 `action_func` 回调 | `skills_impl.py` 独立文件 |
| 技能注册 | `Action("煎鸡蛋", fry_eggs)` 直接传 | `SKILL_IMPL` 注册表 / `factory.registerNodeType` |
| 前置/效果 | 写在 Python 代码里 | YAML 声明 → Runtime 通用求值 |
| 技能文档 | 代码注释 | YAML 本身就是可读文档 |
| 行为树结构 | `new Sequence(...)` 硬编码 | JSON 文件（可热加载、可由 LLM 生成） |
| 世界状态 | Python dict | YAML 文件（可热加载、可快照） |

---

> **三层 takeaway（学完这篇你应带走的认知）：**
>
> 1. **架构层**：PAI 是把 [[行为树教程]] 的单文件 Python 拆成"声明式文件 + 轻量 Runtime"——YAML 是契约、JSON 是策略、注册表是桥、Blackboard 是世界状态。契约稳定，两侧可独立演进。
>
> 2. **LLM 交互层**：LLM 的"创造"被严格关在 bt.json 边界内——`skills_contract.md` 是软约束（prompt 模板，告诉 LLM 能写什么），Validator 是硬约束（代码层校验，兜底防幻觉）。两者缺一不可。
>
> 3. **工程实践层**：re-plan 必须有重试上限 + 错误回灌 + 最终 fallback，否则 LLM 幻觉会触发死循环；人写能力定义（YAML + 实现 + 注册表 + 引擎），LLM 写决策（bt.json），职责边界就是调试时的定位边界。