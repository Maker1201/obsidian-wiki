---
type: concept
area: embodied
tags: [help-seeking, human-robot-interaction, clarification, ambiguity-resolution, LLM-planning]
sources: [raw/论文/KnowNo.md]
created: 2026-07-28
updated: 2026-07-28
---

# Help-Seeking Behavior（求助行为）

## 定义

**求助行为**（Help-Seeking Behavior）是机器人在不确定时主动请求人类澄清或指导的能力。在 KnowNo 框架中，这是[[Uncertainty Alignment]]的行为实现——当[[Conformal Prediction]]生成的预测集不是单例集时，机器人触发求助。

## 动机示例

经典场景（论文 Fig.1）：
- 指令："把碗放进微波炉"
- 问题：台面上有塑料碗和金属碗，金属碗不安全
- 正确行为：机器人识别歧义，询问"应该放哪个碗？"
- 错误行为：自信地选择金属碗，损坏设备

## KnowNo 的求助机制

### 策略 $\pi$ 的四个组件

| 步骤 | 组件 | 功能 |
|------|------|------|
| 1 | 多选生成 | LLM 生成标记为 A/B/C/D/E 的候选方案 |
| 2 | 预测集生成 | CP 选择子集 $C(\tilde{x}_t) \subseteq \mathcal{Y}$ |
| 3 | **人类帮助** | 若 $C$ 非单例，请求人类从 $C$ 中选择 |
| 4 | 底层控制 | 将选定方案转为动作执行 |

### 触发条件

```
if |C(x̃_test)| == 1:
    执行该方案  # LLM 足够确定
else:
    请求人类帮助  # 存在歧义
```

### 呈现方式

- 向人类展示预测集中的文本方案
- 可选：转化为自然语言问句（如"你喜欢花生酱吗？"）
- 人类从 $C$ 中选择，或终止操作

## 与基线方法的对比

| 方法 | 求助机制 | 可控性 | 统计保证 |
|------|----------|--------|----------|
| **KnowNo** | CP 预测集非单例 | 用户指定 $1-\epsilon$ | ✅ 形式化保证 |
| Simple Set | 累积置信度阈值 | 间接 | ❌ |
| Ensemble Set | 集成频率阈值 | 间接 | ❌ |
| Prompt Set | LLM 直接输出预测集 | ❌ 无法控制 | ❌ |
| Binary | LLM 输出 Certain/Uncertain | ❌ 无法控制 | ❌ |
| No Help | 从不求助 | — | ❌ |

## 理论保证下的求助

KnowNo 的独特之处在于求助行为带有**统计保证**：

1. **校准置信度**：在用户指定的 $1-\epsilon$ 概率下，预测集包含正确选项 → 求助确保任务成功
2. **最小帮助**：CP 最小化平均预测集大小 → 减少不必要的求助

## 多步规划中的求助

在多步设置中（论文 Section 3.3），序列级 CP 校准解决了一个关键挑战：

- 上下文 $x^t$ 之间的依赖性破坏了标准 CP 的 i.i.d. 假设
- **关键创新**：
  - 将数据提升到序列级别
  - 使用 $\min_t \hat{f}(x^t)_{y^t}$ 作为序列得分
  - 因果重建预测集（仅依赖当前和过去信息）

## 局限性

- 假设人类**忠实提供帮助**（论文 Section 6 提到未来可纳入人类建模）
- 任务完成保证假设底层控制可靠执行
- 感知和动作模块的不确定性未被纳入 CP 校准

## 相关概念

- [[Uncertainty Alignment]]：求助行为的理论框架
- [[Conformal Prediction]]：决定何时求助的统计工具
- [[论文/Inner_Monologue/Environment Feedback]]：环境反馈作为另一种信息来源
