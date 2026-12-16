---
name: godot-verify
description: 验证 Godot 功能或修复，排查脚本、场景与交互故障。按风险选择无界面检查、运行测试、手动操作或性能分析。
---

# 验证 Godot 功能

从项目索引中的已确认验收场景或缺陷复现步骤出发，明确要观察的结果。优先运行项目已有的相关测试，覆盖改动涉及的正常路径、关键边界和失败路径。确认项目要求的引擎版本与实际可执行文件匹配。C# 改动还需用项目的 .NET 构建流程检查编译。

检查正常路径和兜底分支是否符合用户确认的玩法。遇到未讨论过的游戏行为，记录实际观察和待定问题，先沟通再定义正确结果。不要把现有实现直接写成验收标准。

## 命令行检查

下例使用 Godot 4.8 编辑器版，先核对目标版本的 `--help` 和[命令行文档](https://docs.godotengine.org/en/4.8/tutorials/editor/command_line_tutorial.html)。将 `godot`、项目目录和脚本路径换成实际值，按需选择命令。

```sh
godot --version
# 首次检出或需要重新导入资源
godot --headless --path "<项目目录>" --import
# 仅解析指定的 GDScript
godot --headless --path "<项目目录>" --script res://main.gd --check-only
# 运行可独立启动并自行退出的测试入口，如继承 SceneTree 的脚本
godot --headless --path "<项目目录>" --script res://tests/smoke.gd
# 有主场景时检查启动，也可增加 --scene res://路径.tscn 指定场景
godot --headless --path "<项目目录>" --quit-after 3
```

同时检查退出码、标准输出、错误流和预期结果。Godot 4.8 实测中，解析错误和运行时 `push_error()` 都可能伴随退出码 0。区分原有日志与新错误，确认预期测试确实执行。自写测试应明确结束，失败时用 [SceneTree.quit(1)](https://docs.godotengine.org/en/4.8/classes/class_scenetree.html#class-scenetree-method-quit) 等方式返回非零值。限帧启动只能观察早期加载，不用它提前截断测试并据此判定成功。

## 运行与交互

- 场景或 UI 有变动时，在游戏中实际操作相关输入，检查反馈、切换、窗口尺寸和调试器。截图只能辅助检查外观。
- 使用 Godot AI 时先核对项目路径和会话，区分编辑器与游戏日志。插件的 [`test_run`](https://github.com/hi-godot/godot-ai/blob/main/docs/testing.md) 查找 `res://tests/` 下继承 `McpTestSuite` 的 `test_*.gd`，与上面的独立脚本入口不同。核对测试数量、失败、跳过和 `load_errors`。工具不可用时继续做能独立完成的检查。
- 性能任务或出现卡顿等症状时，固定场景、设备、分辨率和操作，用 [Profiler](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html) 和 [Monitors](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/debugger_panel.html) 比较改动前后的帧时间、内存或节点数量。

报告执行过的命令或操作、实际结果和未覆盖项。无法运行图形界面时，列出仍需操作确认的步骤及预期表现。
