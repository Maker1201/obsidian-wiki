---
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/GRwMdfBGyoV8Zhx328yc4vXyngz
---
- **Step 1（先跑通软件闭环）**：在本地写一个 Python 脚本，用 Prompt 调用大模型 API 生成一个任务的行为树 XML/JSON，并在 Python 中成功解析、构建出 `py_trees` 结构（打印出树状图即可，先不需要仿真器）。

- **Step 2（搭建仿真场景）**：在 Isaac Sim 中导入你的移动操作机器人（比如带机械臂的底盘），手动写一个简单的 Python 脚本控制它前后移动和机械臂抬起。
    
- **Step 3（接入行为树控制底盘）**：把 Step 1 生成的行为树，与 Step 2 仿真的底盘导航对接。实现“输入‘去桌子那’ ➔ 生成树 ➔ 机器人底盘在 Isaac Sim 里自己走过去”。
    
- **Step 4（训练 RL 抓取并嵌入 BT）**：在 Isaac Lab 中训练一个基础的抓取 Policy。训练完成后，将其打包进行为树的 `PickObject` 节点。
    
- **Step 5（加入视觉定位）**：在 Isaac Sim 中给机器人装上相机，实现通过图像检测物体，并将坐标传递给 RL 抓取节点的闭环。