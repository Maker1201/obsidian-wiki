---
type: source
area: tools
tags:
  - 来源
  - 技能
  - Obsidian
  - 代理
sources:
  - https://github.com/kepano/obsidian-skills
created: 2026-06-23
updated: 2026-07-07
lark_doc_url: https://vcnaviku1xav.feishu.cn/docx/AkXJdc8H6opv8DxvDvVc2Iwgnvc
---

*来源: [GitHub - kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)*

# Obsidian Skills

# Obsidian Skills

## 基本信息

- **来源**: [GitHub - kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)
- **Stars**: 36,902
- **Forks**: 2,615
- **许可证**: MIT
- **最后更新**: 2026-06-23

## 概述

Obsidian Skills 是一套代理技能，用于教代理使用 Obsidian CLI 和开放格式，包括 Markdown、Bases 和 JSON Canvas。这些技能遵循 [Agent Skills 规范](https://agentskills.io/specification)，可用于任何支持技能的代理，包括 Claude Code、Codex 和 Open Code。

## 包含的技能

### 1. obsidian-markdown

**描述**: 创建和编辑 Obsidian 风格的 Markdown，包括 wikilinks、embeds、callouts、properties 和其他 Obsidian 特定语法。

**功能**:
- 创建和编辑 `.md` 文件
- 使用 wikilinks (`[[Note]]`) 链接笔记
- 嵌入内容 (`![[embed]]`)
- 使用 callouts (`> [!type]`)
- 管理 frontmatter 属性

**参考文件**:
- [[.claude/skills/obsidian-markdown/references/CALLOUTS.md|CALLOUTS.md]] - Callout 类型
- [[.claude/skills/obsidian-markdown/references/EMBEDS.md|EMBEDS.md]] - 嵌入类型
- [[.claude/skills/obsidian-markdown/references/PROPERTIES.md|PROPERTIES.md]] - 属性类型

### 2. obsidian-bases

**描述**: 创建和编辑 Obsidian Bases (`.base`) 文件，包括视图、过滤器、公式和摘要。

**功能**:
- 创建和编辑 `.base` 文件
- 定义视图和过滤器
- 使用公式和摘要
- 管理数据源

**参考文件**:
- [[.claude/skills/obsidian-bases/references/FUNCTIONS_REFERENCE.md|FUNCTIONS_REFERENCE.md]] - 函数参考

### 3. json-canvas

**描述**: 创建和编辑 JSON Canvas (`.canvas`) 文件，包括节点、边、组和连接。

**功能**:
- 创建和编辑 `.canvas` 文件
- 添加节点和边
- 创建组和连接
- 可视化笔记关系

**参考文件**:
- [[.claude/skills/json-canvas/references/EXAMPLES.md|EXAMPLES.md]] - 示例

### 4. obsidian-cli

**描述**: 通过 Obsidian CLI 与 Obsidian vault 交互，包括插件和主题开发。

**功能**:
- 使用 Obsidian CLI 命令
- 管理 vault 和笔记
- 开发插件和主题
- 自动化任务

### 5. defuddle

**描述**: 使用 Defuddle 从网页中提取干净的 markdown，去除杂乱内容以节省 token。

**功能**:
- 从网页提取内容
- 转换为干净的 markdown
- 去除广告和杂乱内容
- 节省 token 使用

## 安装方式

### 方式 1: npx skills（推荐）

```bash
npx skills add https://github.com/kepano/obsidian-skills
```

### 方式 2: 手动安装

将技能文件复制到 `.claude/skills/` 目录：

```
.claude/
├── skills/
│   ├── obsidian-markdown/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── obsidian-bases/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── json-canvas/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── obsidian-cli/
│   │   └── SKILL.md
│   └── defuddle/
│       └── SKILL.md
└── plugin/
    ├── marketplace.json
    └── plugin.json
```

## 使用方法

安装后，代理会自动识别并使用这些技能。例如：

- **创建笔记**: "创建一个关于机器学习的笔记"
- **编辑笔记**: "在这个笔记中添加一个 callout"
- **链接笔记**: "将这个笔记链接到 Transformer 笔记"
- **嵌入内容**: "嵌入这个图片到笔记中"

## 相关链接

- [Agent Skills 规范](https://agentskills.io/specification)
- [Obsidian 帮助文档](https://help.obsidian.md/)
- [Obsidian CLI 文档](https://help.obsidian.md/cli)

## 相关概念

- [[概念-代理技能]]
- [[概念-Obsidian]]
- [[概念-Markdown]]

## 标签

#来源 #技能 #Obsidian #代理 #Claude Code
