---
name: godot-ai-mcp
description: 在独立 Godot 项目中安装、连接和使用 hi-godot/godot-ai MCP；适用于需要读取或编辑运行中场景、节点和日志的任务，先核对引擎与插件版本。
---

# Godot AI MCP

先确认目标项目、Godot 版本、插件现状与运行中的编辑器会话。`godot-ai` v4 要求 Godot 4.7+；插件安装在每个游戏项目的 `addons/godot_ai/`，Python 服务通过 `uvx` 启动，Codex 连接使用 `godot-ai attach` 的 stdio 桥。不要把 MCP 插件安装进本技能库，也不要把裸 HTTP 地址写成 Codex MCP 配置。官方入口：[README](https://github.com/hi-godot/godot-ai)、[Releases](https://github.com/hi-godot/godot-ai/releases)、[发布包规范](https://github.com/hi-godot/godot-ai/blob/main/docs/packaging-distribution.md)。

首次安装时选定一个正式发布版本，使用该版本的 `godot-ai-v4-plugin.zip`、manifest 和签名做完整校验；确认项目内尚无 `addons/godot_ai/` 再解压。已有插件按其更新流程处理，不覆盖解压。启用 Project Settings → Plugins → Godot AI，并用 Dock 的 Configure 给 Codex 生成当前版本、端口和工具域匹配的连接命令。多个项目可能同时运行，先用 `session_manage(op="list")` 确认目标，再用 `session_activate` 选择会话。

优先用 MCP 读取编辑器状态、场景树和日志，再进行具体编辑；按当前连接实际暴露的工具选择操作，不假设所有工具域都已启用。MCP 创建场景或改节点后，保存并检查实际文件、场景树与 Git 差异，再按 `godot-verify` 做运行或测试验证。MCP 返回成功不代表交互和视觉结果已经验收。工具用途和限制可查官方[工具说明](https://github.com/hi-godot/godot-ai/blob/main/docs/TOOLS.md)，实际能力以安装版本为准。若当前会话刚新增或重配 MCP，刷新连接配置或重启 Codex 客户端后再检查工具是否出现。

本机安装路径由技能库的 `local-tooling.md` 单独记录；复制本技能到新游戏项目时无需复制该记录。新项目仍需单独安装插件并启用。
