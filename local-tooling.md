# 工具验证记录

下列路径和结果只描述各次验证环境。接入游戏时从项目和当前电脑重新确认版本、路径及插件状态。

## macOS · 2026-12-16

- 编辑器可执行文件为 `/Applications/Godot.app/Contents/MacOS/Godot`，`--version` 返回 `4.8.stable.official.6b1d9928d`。命令行未配置 `godot` 时可直接使用这个完整路径。
- 在独立临时项目中检查了首次导入、GDScript 解析、SceneTree 测试和限帧启动。测试成功和显式失败分别返回 0 和 1。故意制造的解析错误与运行时 `push_error()` 都有错误日志，退出码仍为 0。命令见[验证技能](.agents/skills/godot-verify/SKILL.md)。
- 用临时用户目录运行 README 中的 macOS 链接命令，通过 Codex CLI 的 `skills/list` 检查两层技能。两个临时游戏仓库的子目录各发现 13 个用户级通用技能和 1 个本项目内部技能，父目录仅发现 13 个通用技能。未在这台 Mac 验证 Godot AI 或图形交互。

## Windows · 2026-10-25

| 内容 | 位置或版本 |
| --- | --- |
| Godot | `D:\SoftWares\GodotEngine\Godot_v4.7.2-stable_win64.exe`；命令行版为同目录的 `_console.exe` |
| uv / uvx | `D:\SoftWares\uv\uv.exe`、`D:\SoftWares\uv\uvx.exe`，版本 0.13.5 |
| uv 缓存 | `D:\SoftWares\uv\data`；`%LOCALAPPDATA%\uv` 是指向这里的目录联接 |
| uv 持久数据与管理的 Python | `D:\SoftWares\uv\roaming`；`%APPDATA%\uv` 是指向这里的目录联接 |
| Godot AI 验证项目 | `D:\GodotProj\godot_ai_mcp_smoke`，插件 4.3.1，含官方发布包与验证记录 |
| Codex MCP | 全局条目 `godot-ai`，运行 `D:\SoftWares\uv\uvx.exe`，连接默认 8000/9500 端口 |

验证项目的插件包通过官方发布提交对应的验证器校验了签名、版本身份、ZIP 和文件清单。MCP 初始化、工具列表、项目会话、编辑器状态和创建 `res://main.tscn` 均已通过。该项目用于接入检查；当时使用的游戏项目根目录为 `D:\GodotProj`。
