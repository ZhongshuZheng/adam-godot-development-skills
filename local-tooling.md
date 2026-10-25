# 本机 Godot AI 工具位置

核验日期：2026-10-25。本页记录当前电脑的安装状态，不是任何具体游戏的需求或架构。

| 内容 | 位置或版本 |
| --- | --- |
| Godot | `D:\SoftWares\GodotEngine\Godot_v4.7.2-stable_win64.exe`；命令行版为同目录的 `_console.exe` |
| uv / uvx | `D:\SoftWares\uv\uv.exe`、`D:\SoftWares\uv\uvx.exe`，版本 0.13.5 |
| uv 缓存 | `D:\SoftWares\uv\data`；`%LOCALAPPDATA%\uv` 是指向这里的目录联接 |
| uv 持久数据与管理的 Python | `D:\SoftWares\uv\roaming`；`%APPDATA%\uv` 是指向这里的目录联接 |
| Godot AI 验证项目 | `D:\GodotProj\godot_ai_mcp_smoke`，插件 4.3.1，含官方发布包与验证记录 |
| Codex MCP | 全局条目 `godot-ai`，运行 `D:\SoftWares\uv\uvx.exe`，连接默认 8000/9500 端口 |

验证项目的插件包通过官方发布提交对应的验证器校验了签名、版本身份、ZIP 和文件清单。MCP 初始化、工具列表、项目会话、编辑器状态和创建 `res://main.tscn` 均已通过。该项目用于接入检查；之后的游戏项目仍分别放在 `D:\GodotProj`，分别安装插件。

重启 PowerShell、Godot 或 Codex 后才会读取更新后的用户 PATH。若某项目占用不同端口或插件版本改变，使用该项目 Godot AI Dock 的 Configure 更新 Codex 条目，再刷新 MCP 连接。关闭编辑器后该项目的 MCP 工具暂时无法操作，重新打开并启用插件即可。
