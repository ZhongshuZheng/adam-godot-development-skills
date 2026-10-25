---
name: godot-verify
description: 验证 Godot 功能的脚本、场景、交互、错误日志及必要的性能指标；适用于实现或修复后，按具体风险选择检查方式。
---

# 分层验证

以需求文档的验收场景为依据，先确认目标项目的 Godot 可执行文件和版本。对于规则计算等独立逻辑，验证正常路径、关键边界和失败路径；项目已有测试框架时优先沿用。无界面运行与脚本检查可参考 [官方命令行说明](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)。全新检出项目若缺少导入缓存，先运行 `--headless --path <项目目录> --import`；测试脚本需明确结束并以失败退出码报告失败，不能仅凭输出文字判断通过。通过解析也不等于游戏行为正确。

场景或 UI 变更应在运行中的游戏里实际操作，检查输入、视觉反馈、切换与窗口尺寸。读 Godot 输出面板、调试器和日志，区分新错误与已有错误，并保留可复现步骤。若有已连接且与当前版本兼容的 Godot MCP，可用于读取场景、驱动编辑器或运行测试；先确认它实际提供的工具，不把 MCP 的成功响应视为独立验收。[godot-ai](https://github.com/hi-godot/godot-ai) 是可选实现之一，安装条件依其当前发行说明。

只有当任务涉及性能或出现症状时做性能验证：固定场景、设备、分辨率与操作，记录基线和变更后数值。使用 [Profiler](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html) 与 [Debugger Monitors](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/debugger_panel.html) 看帧时间、内存与节点数量；查明瓶颈后再优化。不要为所有功能套统一性能阈值。

报告实际执行的命令或操作、结果、未执行项及原因。测试辅助代码以验证真实行为为目标，不写只重复实现的镜像测试。
