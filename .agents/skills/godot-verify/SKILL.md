---
name: godot-verify
description: 验证 Godot 功能的脚本、场景、交互、错误日志及必要的性能指标；适用于实现或修复后，按具体风险选择检查方式。
---

# 分层验证

以该需求已确认的验收场景为依据，先确认目标项目的 Godot 可执行文件和版本。对于规则计算等独立逻辑，验证正常路径、关键边界和失败路径；项目已有测试框架时优先沿用。无界面运行与脚本检查可参考 [Godot 4.7 官方命令行说明](https://docs.godotengine.org/en/4.7/tutorials/editor/command_line_tutorial.html)，其他引擎版本切换对应文档。全新检出项目若缺少导入缓存，先运行 `--headless --path <项目目录> --import`；测试脚本需明确结束并以失败退出码报告失败，不能仅凭输出文字判断通过。通过解析也不等于游戏行为正确。

场景或 UI 变更应在运行中的游戏里实际操作，检查输入、视觉反馈、切换与窗口尺寸。读 Godot 输出面板、调试器和日志，区分新错误与已有错误，并保留可复现步骤。

若目标项目已启用 Godot AI MCP，先按 `godot-ai-mcp` 核对目标会话、项目和可用工具，再读取编辑器状态与相关场景。运行项目后检查运行状态，并分别查看编辑器与游戏日志；有截图能力时可辅助观察画面，但截图不能代替交互检查。若已有适合的 GDScript 测试且工具可用，可用 `test_run` 执行，并核对通过、失败、跳过和加载错误；零个测试或 MCP 调用成功都不等于功能通过。C# 项目还需用项目的 .NET 构建流程检查编译。具体能力以安装版本为准；官方文档入口为[工具说明](https://github.com/hi-godot/godot-ai/blob/main/docs/TOOLS.md)和[测试说明](https://github.com/hi-godot/godot-ai/blob/main/docs/testing.md)。MCP 不可用时继续用编辑器、命令行和现有测试方式完成可执行的检查，并说明缺少了哪些观察。

只有当任务涉及性能或出现症状时做性能验证：固定场景、设备、分辨率与操作，记录基线和变更后数值。使用 [Profiler](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html) 与 [Debugger Monitors](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/debugger_panel.html) 看帧时间、内存与节点数量；查明瓶颈后再优化。不要为所有功能套统一性能阈值。

报告实际执行的命令或操作、结果、未执行项及原因。测试辅助代码以验证真实行为为目标，不写只重复实现的镜像测试。
