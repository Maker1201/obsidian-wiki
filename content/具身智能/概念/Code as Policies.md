---
type: concept
area: embodied
tags:
  - 概念
  - 机器人学
  - 任务规划
  - LLM
  - 代码生成
  - Prompt工程
sources:
  - https://gemini.google.com/app/9415ccd0c73527d9
created: 2026-07-10
updated: 2026-07-10
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/SUQ3dbM8HoPHj1xQI5Vc0sXrnUh
---

# Code as Policies（代码即策略）

将大语言模型（LLM）作为高级代码生成器，通过提示词工程将自然语言指令转化为包含逻辑判断和 API 调用的可执行代码。

## 核心架构

```
[用户自然语言指令]
       │
       ▼
[任务规划层 (LLM)] ← 结合 Prompt 实时生成含有逻辑的 Python 代码
       │
       ▼
[API 接口转换层] ← 将代码函数翻译成机器人控制指令
       │
       ▼
[底层执行层 (Robot)] ← 机械臂、视觉模型协同工作
```

## 提示词设计（Few-shot Prompting）

三要素：
1. **定义 API**：列出可用的机器人控制函数
2. **提供示例（Few-shot）**：展示 1-2 个"任务→代码"映射
3. **输入新任务**：让大模型模仿生成

## 闭环控制

大模型生成的代码应具备容错能力：

```python
# 带重试机制的闭环规划
success = grab_obj(apple_pose)
attempts = 0
while not success and attempts < 3:
    print("抓取失败，重新定位...")
    apple_pose = find_obj("apple")
    success = grab_obj(apple_pose)
    attempts += 1

if success:
    # 继续下一步
    ...
else:
    print("无法完成任务")
```

## 优缺点

| 优势 | 劣势 |
|------|------|
| 推理能力强，无需重新训练 | 安全隐患（可能生成危险代码） |
| 高度灵活，支持循环/判断 | 执行延迟（每次需调用 API） |
| 逻辑清晰，可解释 | 底层 API 难覆盖长尾动作 |

## 相关概念

- [[VLA 视觉-语言-动作模型]] — 另一种端到端方案
- [[RT-2]] — Google 的 VLA 实现
- [[世界模型]] — 另一种研究路线
