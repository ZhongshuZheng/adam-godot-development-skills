---
name: godot-ai-mcp
description: 安装、配置或排查 hi-godot/godot-ai MCP，或通过已连接的 Godot 编辑器检查场景、编辑节点和读取日志。
---

# Godot AI MCP

## 使用已连接的编辑器

先确认目标项目根目录、插件版本和实际可用工具。用 `session_manage(op="list")` 对照项目路径，读取场景树并核对当前场景。多个编辑器共享服务时，优先逐次传入 `session_id`。`session_activate` 会改变其他客户端的默认会话，只有确需切换共享默认值时才用。目标不明确时暂停写入，继续能在项目文件中独立完成的工作。见[工具说明](https://github.com/hi-godot/godot-ai/blob/main/docs/TOOLS.md)。

编辑前检查未保存的修改，避免同时从磁盘和编辑器改同一场景。保存后核对场景树、文件和 Git 差异，再运行游戏检查行为及日志。C# 脚本还需单独构建。连接缺失时可改用项目已有的命令行或文件流程，无需为普通功能任务重配客户端。

## 首次安装或调整连接

仅在任务涉及接入时执行。按所选版本的 [README](https://github.com/hi-godot/godot-ai) 核对前提。v4 面向 Godot 4.x 中的 4.7 及以上版本，Python 服务需要 uv。

1. 先看目标游戏的 `addons/godot_ai/plugin.cfg`。已有插件用 Dock 的更新流程，避免覆盖解压。新装可用 Godot Asset Store，或从[正式发布页](https://github.com/hi-godot/godot-ai/releases)获取对应版本的 `godot-ai-v4-plugin.zip`，按该版本的清单和签名校验后解压到 `project.godot` 旁。
2. 在 Project Settings → Plugins 启用插件。先核对已有客户端条目和配置范围。CLI 默认可能写入用户配置，Configure 还可能移除其他范围的同名条目。确保变更属于任务范围，再用 Dock → Clients & Tools → Configure 生成匹配版本、端口和工具的 `godot-ai attach` 命令。裸 HTTP 地址无法完成认证。
3. 必要时刷新连接或重启客户端。打开目标场景，读回项目路径和场景树，与编辑器核对。分别说明插件、连接、读写和游戏行为中哪些已经验证。
