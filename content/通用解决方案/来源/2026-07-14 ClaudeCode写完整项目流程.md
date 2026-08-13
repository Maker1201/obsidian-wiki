---
type: source
area: tools
tags:
  - 来源
  - 工具
  - ClaudeCode
  - 开发流程
  - CLAUDE.md
sources:
  - https://mp.weixin.qq.com/s/Miz8QFW2zM7mmaeME5yRRA
created: 2026-07-14
updated: 2026-07-14
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/HPTYdJuAsoY1CGxkybQcW8gZn8f
---

*来源: [从入门到落地：ClaudeCode 写完整项目流程](https://mp.weixin.qq.com/s/Miz8QFW2zM7mmaeME5yRRA) — 作者：萝卜啊，2026-06-06*

# 从入门到落地：ClaudeCode 写完整项目流程

## 概述

作者通过三个月反复踩坑，总结出一套用 Claude Code 从零到一交付完整项目的标准化流程。核心论点：不是模型不够强，而是缺少"章法"——CLAUDE.md 是项目的长期记忆，/goal 是自我驱动力，Subagent 和 Worktree 是并行作战能力。文章最终提出 2026 年 AI 时代开发者的核心竞争力是"从写代码切换到管 Agent 团队"的思维方式。

## 核心流程（六大模块）

### 一、写好 CLAUDE.md：AI 的项目说明书

CLAUDE.md 在每次会话第一条消息前自动注入系统提示词，是项目的"入职手册"。其重要性等同于 `.gitignore`。

**基本写法**：用 `/init` 生成骨架后手动补充四类内容：
- 构建与测试命令（如 `bun run build`、`bun test`）
- 项目架构描述（目录结构、状态管理方案、路由约定）
- 代码风格约定（TypeScript 严格模式、文件命名 kebab-case、Repository 模式）
- 禁止事项（如禁止修改 `/shared` 公共类型定义）

**进阶 — 分层加载**：根目录 CLAUDE.md 控制在 200 行/2000 Token 以内，其余规则按需拆分：
- 根目录 `CLAUDE.md`：全局通用规则（技术栈、代码风格、Git 规范），防止上下文压缩时丢失关键信息
- 子目录 `CLAUDE.md`：模块级规则（如 `src/api/CLAUDE.md`）
- `.claude/rules/` 目录：多个规则文件，Claude 按需自动加载

### 二、Plan Mode 与 /goal：规划 + 验收

**Plan Mode**（`/plan`）：先把复杂任务拆成可执行步骤，输出 `plan.md`，人工审核后再执行。进阶玩法是"双模型混合"——Opus 做规划（推理更强），Sonnet 执行（速度更快、成本更低）。

**`/goal` 命令**：解决 AI Agent"活没干完就说做完了"的坏毛病。源于 Geoffrey Huntley 的无限循环脚本思路，Anthropic 11 天内将其官方化。核心创新在于"裁判分离"：
- 主模型负责执行
- 专职评估器（Haiku 模型）判断目标达成，只看对话记录中的客观证据（测试结果、构建退出码、文件数量）

**写 /goal 条件的三条铁律**：
1. 条件必须能被对话记录中的客观证据证明（测试结果、构建退出码），不能是主观判断
2. 加硬性截止条件（防止烧光 API 余额）
3. 条件 = 可衡量的终点 + 明确的检验方式 + 不能打破的约束

适用场景：模块迁移、设计文档实现、大文件拆分、Issue 积压清理。不适合探索性任务。

### 三、并行开发：Worktree + Subagent + Skill

**Git Worktree**：在同一仓库创建多个隔离的工作目录，各自检出不同分支，秒级创建、零拷贝、共享 Git 历史。推荐同时开 3-5 个 Worktree，每个跑独立 Claude Code 会话。命令：
```bash
git worktree add ../project-feature-x feature/x
git worktree add ../project-hotfix hotfix/login-bug
```

**Subagent**：把大任务拆给独立上下文的子 Agent，只返回摘要给主对话，避免临时输出污染上下文。内置三类：
- Explore（只读，Haiku，扫描搜索）
- Plan（只读，Plan Mode 自动触发）
- General-purpose（全权限，复杂任务）

支持自定义 Subagent（`.claude/agents/` 目录下 Markdown 文件），可限制为只读、锁定 Haiku 模型。

**Skill**：将高频任务封装成可复用工作流（含主指令、脚本、参考文档、素材模板的完整文件夹）。不是一段 Prompt，而是"精密操作手册"。配合 Plan Mode 先预览变更，再通过 Subagent 隔离执行。

### 四、实战案例：LLM 应用开发全流程

**前期准备**：
1. 写 `PRD.md`（用户是谁、核心工作流、六周后"好用"的标准）
2. 初始化 CLAUDE.md（`/init` + 手动补充）
3. 跑 `/plan` 生成架构方案，纠结选型时先讨论再执行

**核心编码**：
- 用 `/goal` 设阶段性目标，之后异步等待
- 用 Subagent 拆分独立子任务（如代码审查）
- 每完成子功能后：`/compact` 压缩上下文 + `git commit` 兜底

**日常开发**：`/github-issue create`、`/pr-description`、`/resolve-conflicts`、`/release-notes` 等命令辅助杂务。

**收尾**：全量代码审查（`/code-review`）→ 部署测试环境（`/deploy-staging`）→ 跑 E2E 测试（`/run-e2e-tests`）→ 生成文档与上线（`/generate-api-docs`、`/deploy-production`）。

### 五、三个救命命令

| 命令 | 用途 | 关键要点 |
|------|------|----------|
| `/compact` | 压缩对话历史，释放 Token | 每完成大模块主动执行，不要让自动压缩在关键时刻偷袭；彻底切换模块用 `/clear` |
| `/rewind` | 回退代码/对话到历史状态 | 四种选项（代码+对话/仅对话/仅代码/总结）；注意：历史与当前会话绑定，关终端即丢，必须用 Git 兜底 |
| `/cost` | 查看 Token 消耗 | 配合 `/stats`（日常趋势）和 `/insights`（月度分析报告）使用 |

### 六、Routines：云端自动化

2026 年 Anthropic 正式推出的定时/事件驱动自动化功能。提示词、代码仓库和连接器打包后运行在 Anthropic 云端，关机后仍可自动执行。典型场景：每晚从 Linear 拉 Bug 自动修复、监听 GitHub 事件自动审查 PR、每周自动生成工作报告。

## 核心观点

> 从"怎么写代码"切换到"怎么管 Agent 团队"，这就是 2026 年 AI 时代开发者最核心的竞争力。真正管好 AI 编程的，不是那个 prompt 写得最花哨的人，而是那个能把项目规则、任务边界和交付标准焊死在系统里的人。

**最佳实践备忘**：
- 把 `.claude/worktrees/` 加入 `.gitignore`
- 开新项目先花一小时写 `CLAUDE.md`，这是项目跑稳的第一块基石
- 每完成独立功能模块 `git commit` 一次，`/rewind` 丢了还有 Git 兜底

## 相关概念

- [[CLAUDE.md 配置]]
- [[Plan Mode]]
- [[/goal 命令]]
- [[Git Worktree]]
- [[Subagent]]
- [[Skill 技能系统]]
