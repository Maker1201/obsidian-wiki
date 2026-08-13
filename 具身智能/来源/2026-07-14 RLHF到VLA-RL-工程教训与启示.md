---
type: source
area: embodied
tags:
  - 来源
  - 具身智能
  - RLHF
  - VLA
  - 强化学习
  - 工程实践
  - Agentic RL
  - Reward Hacking
  - Sim-to-Real
sources:
  - https://mp.weixin.qq.com/s/iB6AEy-NyRWIkhrQdFkYWQ
created: 2026-07-14
updated: 2026-07-14
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/W6yhdSCudoGQ8ExOVcncPMnHnHd
---

# From RLHF to VLA RL：Agentic RL 的工程教训对具身 RL 的启示

> 作者：向阳 | 知乎原文 | 青稞具身智能 2026-07-10 转载
> 原文链接：https://zhuanlan.zhihu.com/p/2057411805450866980

## 作者背景

作者在某电商大厂做智能导购的 LLM 后训练（query 改写 + 商品筛选两阶段），经历了三个 RL 阶段：
1. 两模型独立 SFT + PPO -- reward hacking（3 条 query collapse 到单一策略）
2. 用筛选后商品列表反向指导 query RL -- 趋同解决，但模型仍割裂
3. Agentic RL 联合优化 -- 合并为一个模型，中间显式 tool call，终态 reward 统一

## 文章摘要

主流 VLA（RT-2 / π0 / π0.5 / OpenVLA）均基于 imitation learning，但 **演示数据的天花板就是模型能力的天花板**，因此 RL fine-tune 是必然方向。作者从 LLM Post-training 转 VLA 的视角出发，将 Agentic RL 的 4 个工程大坑映射到 VLA-RL 领域，提出跨域对照表和一个训练策略猜想。

## 核心观点

### 四条工程教训的跨域映射

| LLM Agentic RL 坑 | VLA-RL 对应 | 本质 |
|---|---|---|
| 训推不一致（vLLM vs Torch logits 差异） | Sim-to-Real Gap（仿真→真机分布漂移） | 结构性问题，非 bug |
| 长序列 PPO 崩溃（>2K token 爆炸） | 长 horizon 操作任务（数百到数千 timestep） | Credit assignment 难度爆炸 |
| Reward Hacking（query collapse/位置重复） | 物理 Reward Hacking（推倒杯子/揉衣服/藏垃圾） | Reward 有漏洞就会被钻 |
| Agent 联合优化（两阶段→端到端） | VLA 端到端 RL（Perception→Planning→Control） | 目前主要是 imitation 端到端，尚无真正 RL 端到端 |

### VLA-RL 三条并行路线

1. **SERL 系（Sergey Levine）**：RLPD 做 off-policy + 二元判别器 reward + forward-backward 双 policy；HIL-SERL 引入人环干预；RLDG 多任务蒸馏 OpenVLA。局限：人环成本高，场景受限。
2. **PI 部署栈（π0.6 + Recap）**：训练 value function 预测归一化剩余步数，用 value 差分标记 chunk 好坏，失败轨迹也参与训练。本质是 chunk 级别的 credit assignment 信号，轻量稳定。
3. **算法创新（VLAC/EXPO-FT/dVLA-RL）**：共同主题是用中间信号解决 credit assignment -- process reward、残差编辑、denoising 路径概率。

### LLM vs VLA 的五个核心差异

| 维度 | LLM Agentic RL | VLA-RL | 后果 |
|---|---|---|---|
| Base model prior | 互联网级 pretraining | 演示级 imitation（少 6-8 个数量级） | prior 弱 → 需 dense reward |
| Action space | 离散 token（有语义） | 7-14 DoF 连续控制 | flow matching 与 PPO 兼容难 |
| 有效决策步 | ~100 关键 token | ~1000-10000 timestep | credit assignment 难度爆炸 |
| Rollout 成本 | 毫秒级 | 分钟到小时级 | on-policy / 暴力 sample 不可行 |
| Reward 信噪比 | 高（可 verify） | 低（vision-based 噪声） | 需 process reward + 副作用约束 |

**Action space 是最关键的差异**：VLA 无法像 LLM 那样优雅地解 RL，因为离散化损失语义精度、flow matching 梯度传不回 VLM。EXPO-FT 用残差、dVLA-RL 用路径概率、Recap 用 chunk indicator，都是在绕开这个根本困难。

## 核心猜想：Outcome + Process Reward 的时序切换

不要静态地补中间 reward，而是在训练时序上动态切换：
1. **早期**（critic 未收敛）：process reward 仅用于稳定训练，不主导 policy update
2. **中期**（critic 逐渐收敛）：process reward 与终态 reward 加权混合
3. **晚期**（critic 稳定）：切换到纯终态 reward + 副作用约束

背后假设：**process reward 是训练稳定性的支架，不是最终目标**。当支架撑起 critic 后应该拆除。可在 ManiSkill / RoboCasa 上做对照实验验证。

## 关键教训

1. **训推不一致是结构性问题**：LLM 中用 TIS（Truncated Importance Sampling）截断训推差异 bias；VLA 中或可借鉴，对 sim/real 的 importance ratio 做截断纠偏。
2. **长序列必须自适应 KL + advantage normalization**：固定 KL 系数会失控。
3. **Reward 链路越短越容易被钻空子**：多目标混着算等于告诉模型"重点不重要"；reward 应定义终态状态 + 无副作用约束 + 步数惩罚。
4. **Credit assignment 交给统一 trajectory 比手工拆分子目标更稳**：world model + RL（Dreamer/GR00T/Cosmos）是目前最有希望绕开采样成本的路径。
5. **Dense process reward 不是权宜之计，是采样成本约束下的必然选择**：但需警惕 process reward 本身可被 reward hacking（如 VLAC 的 progress 信号）。

## 涉及的关键论文/系统

- RT-2、π0、π0.5、OpenVLA -- imitation learning 基线
- π0.6-Recap -- PI 的 value function + conditioning 方案
- SERL / HIL-SERL -- 真机 sample-efficient RL
- RLDG -- 多任务蒸馏
- VLAC -- 通用 process reward model
- EXPO-FT -- 残差编辑网络绕开 flow matching 兼容性
- dVLA-RL -- flow matching 路径概率做 PPO
