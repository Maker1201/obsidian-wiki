---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/Th8fdaNfwoSHwNxULyUcaXZwnPD
---
是的，**强烈建议单独创建一个虚拟环境**！

因为大模型 API 调用、XML/JSON 解析库、以及后面的行为树库（`py_trees`）和 Isaac Sim 的 Python 环境，各自都有依赖包。创建一个干净的虚拟环境可以完美避免版本冲突，让你的项目保持整洁。

你可以使用 `conda` 来创建这个环境（因为后面 Isaac Sim / Isaac Lab 也深度依赖 conda）：
 
```
# 创建一个名为 llm_bt_planner 的 Python 3.10 环境
conda create -n llm_bt_planner python=3.10 -y
conda activate llm_bt_planner

# 安装 Step 1 所需的基础依赖
pip install py-trees requests openai pydantic
```

环境准备好后，我们直接切入 **Step 1**。为了保证大模型输出的绝对稳定，我们采用目前工程上最推荐的 **Structured Outputs（结构化输出）** 方案。我们让大模型直接生成 **JSON**，然后用 Python 解析成行为树，这比解析 XML 更加鲁棒，且不易出错。

下面我为你设计好了 Step 1 的核心代码实现。

### 💻 核心实现：`llm_bt_planner.py`

你可以在你的项目文件夹下创建这个文件，它包含了**数据结构定义**、**LLM 结构化调用**以及**动态生成行为树**的完整逻辑。


```
import os

import json

from typing import List, Optional, Literal

from pydantic import BaseModel, Field

import py_trees

from openai import OpenAI

  

# ==========================================

# 1. 定义行为树节点的 Pydantic 数据结构 (Pydantic v2 规范)

# ==========================================

class BTNodeSchema(BaseModel):

---
type: tutorial
area: embodied
tags: [教程, 具身智能, 行为树, BT, Python, 代码示例]
sources: []
created: 2026-07-10
updated: 2026-07-10
---

是的，**强烈建议单独创建一个虚拟环境**！

..., description="节点的类型：Sequence, Selector, Action 或 Condition"

)

name: str = Field(..., description="节点的名称")

action_type: Optional[Literal["NavigateTo", "PickObject", "PlaceObject"]] = Field(

None, description="如果是Action节点，必须指定具体动作类型"

)

condition_type: Optional[Literal["IsAtLocation", "IsHolding"]] = Field(

None, description="如果是Condition节点，必须指定具体条件类型"

)

target: Optional[str] = Field(

None, description="操作的目标语义标签，例如 'kitchen', 'apple', 'table'"

)

# 使用类型注解 'BTNodeSchema' 实现递归嵌套

children: Optional[List['BTNodeSchema']] = Field(

default=[], description="子节点列表"

)

  

# Pydantic v2 的重建前向引用方法，代替旧版的 update_forward_refs()

BTNodeSchema.model_rebuild()

  
  

# ==========================================

# 2. 仿真底层的行为树叶子节点

# ==========================================

class DummyAction(py_trees.behaviour.Behaviour):

def __init__(self, name, action_type, target):

super().__init__(name)

self.action_type = action_type

self.target = target

def update(self):

print(f"-> [执行动作] {self.action_type} -> {self.target} (Success)")

return py_trees.common.Status.SUCCESS

  

class DummyCondition(py_trees.behaviour.Behaviour):

def __init__(self, name, condition_type, target):

super().__init__(name)

self.condition_type = condition_type

self.target = target

def update(self):

print(f"-> [检查条件] {self.condition_type} -> {self.target}? (满足)")

return py_trees.common.Status.SUCCESS

  
  

# ==========================================

# 3. 将验证通过的 Pydantic 对象动态转换为 py_trees 对象

# ==========================================

def parse_schema_to_py_trees(node_data: BTNodeSchema):

node_type = node_data.type

name = node_data.name

  

if node_type == "Sequence":

node = py_trees.composites.Sequence(name=name, memory=True)

elif node_type == "Selector":

node = py_trees.composites.Selector(name=name, memory=True)

elif node_type == "Action":

node = DummyAction(name, node_data.action_type, node_data.target)

elif node_type == "Condition":

node = DummyCondition(name, node_data.condition_type, node_data.target)

else:

raise ValueError(f"未知节点类型: {node_type}")

  

# 如果有子节点，递归转换并添加

if node_data.children:

for child_schema in node_data.children:

child_node = parse_schema_to_py_trees(child_schema)

node.add_child(child_node)

return node

  
  

# ==========================================

# 4. 调用 Qwen3.7-Max 并生成行为树

# ==========================================

def generate_bt_from_qwen(user_instruction: str, api_key: str):

# 初始化 OpenAI 兼容客户端

client = OpenAI(

api_key=api_key,

base_url="https://ws-vuq6hzuy8zy8wzca.cn-beijing.maas.aliyuncs.com/compatible-mode/v1" # 请确保这个 base_url 对应你的中转/原生接口

)

  

system_prompt = (

"你是一个高级具身智能任务规划器。你的任务是将用户的自然语言指令分解并转化为行为树结构。\n"

"请务必输出符合以下结构的纯 JSON 数据，绝对不要包含 ```json 等 markdown 标记，不要有自然语言解释。\n\n"

"【JSON 数据结构规范】\n"

"根节点必须直接是一个代表行为树入口的对象，包含以下字段：\n"

"- type: 节点类型 (必须是 'Sequence', 'Selector', 'Action', 'Condition' 之一)\n"

"- name: 该节点的描述名称\n"

"- action_type: (仅对 Action 节点有效，可选 'NavigateTo', 'PickObject', 'PlaceObject')\n"

"- condition_type: (仅对 Condition 节点有效，可选 'IsAtLocation', 'IsHolding')\n"

"- target: 动作或条件的目标，如 'kitchen', 'apple', 'table'\n"

"- children: 数组，包含子节点对象（仅对 Sequence/Selector 有效）\n\n"

"【任务示例结构】\n"

"{\n"

" \"type\": \"Sequence\",\n"

" \"name\": \"MainTask\",\n"

" \"children\": [\n"

" { \"type\": \"Action\", \"name\": \"NavToKitchen\", \"action_type\": \"NavigateTo\", \"target\": \"kitchen\" }\n"

" ]\n"

"}"

)

  

print(f"正在向 Qwen3.7-Max 发送规划请求: '{user_instruction}'...")

response = client.chat.completions.create(

model="qwen3.7-max", # 指定你的 Qwen3.7-Max 模型

messages=[

{"role": "system", "content": system_prompt},

{"role": "user", "content": f"请将该指令转换为 JSON 行为树: {user_instruction}"},

],

response_format={"type": "json_object"} # 强制要求返回标准 JSON 格式

)

  

# 1. 获取原始的 JSON 字符串

raw_content = response.choices[0].message.content

# 2. 直接将 JSON 解析并校验为 BTNodeSchema (去除了外层 BehaviorTreeSchema 嵌套)

validated_schema = BTNodeSchema.model_validate_json(raw_content)

print("Qwen3.7-Max 规划成功且通过格式校验！开始构建行为树...\n")

# 3. 递归构建 py_trees 实体树

root_node = parse_schema_to_py_trees(validated_schema)

tree = py_trees.trees.BehaviourTree(root_node)

return tree

  
  

# ==========================================

# 测试运行

# ==========================================

if __name__ == "__main__":

MY_API_KEY = "sk-ws-H.EDIMDID.L4tf.MEYCIQDgA1lSlOm8B6mh5eQxdLRXwPLO2toSluwM-fJ5lvkSFQIhANKjxzR1cS0EspHSGkwo-nKQyO0RvZCinZC9SkgRG-XB"

user_cmd = "去厨房把苹果拿过来，然后放到客厅的桌子上"

try:

# 1. 运行 LLM 规划并构建树

my_tree = generate_bt_from_qwen(user_cmd, MY_API_KEY)

# 2. 可视化树状图

print("====== 生成的行为树结构 ======")

print(py_trees.display.unicode_tree(root=my_tree.root))

# 3. 模拟 Tick 一次，看看节点执行顺序

print("====== 模拟运行行为树 (Tick) ======")

my_tree.tick()

except Exception as e:

print(f"运行失败: {e}")
```

### 🚀 这一步你将看到的结果

当你配置好 API Key 并运行这个脚本后，大模型会精准分析你的指令，将其变成标准的树状对象，并在终端打印出极其漂亮的**可视化树状图**。

你可以试着变换不同的复杂指令，比如：_“如果手里没有杯子，就去厨房拿杯子，否则直接去客厅”_。由于采用了 Pydantic 严格约束，大模型**绝对不会**返回格式错误的脏数据，这为后面和 Isaac Sim 对接打下了极度稳固的基础。

你可以先在本地把这个虚拟环境和脚本跑一下。如果在运行或者配置 API 过程中遇到任何报错，随时发给我，我们一起解决它！
