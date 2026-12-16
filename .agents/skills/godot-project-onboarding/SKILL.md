---
name: godot-project-onboarding
description: 为新建或已有的独立 Godot 游戏项目接入 Adam 技能库，选择项目技能、核对引擎和 Git 状态，检查可选的编辑器连接。
---

# 项目接入

## 确定工作目录与版本

区分技能库、游戏 Git 仓库和包含 `project.godot` 的引擎项目目录，三者可能位于不同层级。把游戏放在用户指定的独立目录。先看已有的 `AGENTS.md`、项目文件、构建说明和 Git 状态。新项目结合用户目标确定引擎版本、脚本语言、平台和首个运行目标。用实际可执行文件的 `--version` 核对版本，避免用不匹配的编辑器自动迁移已有项目。

## 按需接入

- 先确认技能来源和项目中已有的同名技能。若尚未安装，从技能库的 `.agents/skills/` 复制所需的**完整技能目录**到游戏仓库的 `.agents/skills/`，包括 `references/`。在技能库目录运行 `git rev-parse HEAD`，记录来源仓库、提交号及未提交的本地修改。更新前比较差异，保留项目定制。
- 已明确的功能可从 `godot-feature-build` 和 `godot-verify` 开始。需要讨论玩法、查 API 或沿用个人代码规范时再选 `godot-feature-spec`、`godot-docs` 或 `software-development-standards`。游戏独有的决定写入该项目自己的约定或文档。
- 按任务核对 Git 忽略规则和版本记录。只有需要编辑器联动时才接入 Godot AI，检查版本、配置范围和当前会话。接入技能本身无需新建远端、安装插件或修改全局配置。

## 交付检查

从游戏仓库或其子目录核对 [Codex 技能列表](https://developers.openai.com/codex/skills/)，例如在 CLI 用 `/skills`。若只能检查文件，明确区分“已复制”和“已发现”。按接入范围报告引擎版本、项目打开或启动结果、Git 状态及可选的 MCP 读回结果。仅接入技能时无需改动现有游戏内容。
