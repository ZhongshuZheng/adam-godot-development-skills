---
name: godot-project-onboarding
description: 将个人 Godot 开发技能库接入一个独立的新游戏项目；适用于创建项目或首次采用工作流时，核对工具、版本控制和最小项目约定，不预设游戏类型或固定目录模板。
---

# 新项目接入

先确定目标项目目录，并确认它与技能库目录分离。本机游戏项目放在 `D:\GodotProj`；已有项目先检查 `project.godot`、Git 状态、插件和约定，保留现有可用结构。新项目明确 Godot 版本、脚本语言、目标平台与首个可运行目标；未决定的玩法留给后续逐需求讨论。

只把当前项目会用到的技能放进项目 `.agents/skills/`，并记录来源仓库与提交号，方便日后比较和更新。起步通常需要 `software-development-standards`、`godot-feature-spec`、`godot-feature-build`、`godot-verify`、`godot-docs`；架构、UI、资源、数据等技能按任务再加入。项目自己的 `AGENTS.md` 只记该游戏特有的决定，不复述通用技能。

按 `godot-git` 建立版本记录并核对 Godot 忽略规则。需要编辑器联动时，按 `godot-ai-mcp` 在此项目内安装和启用匹配版本的插件，并确认 Codex 指向正在工作的编辑器会话。不要把验证项目或其他游戏中的插件文件直接覆盖到本项目。

接入完成的证据是：目标项目能用选定的 Godot 版本打开；技能可在该项目被发现；Git 状态明确；若启用了 Godot AI，能读到该项目的会话与编辑器状态。此时即可开始讨论第一个独立需求，无须预先制定完整游戏架构。
