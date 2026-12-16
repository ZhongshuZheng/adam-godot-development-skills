# 初步调研与设计依据

调查日期：2026-10-25。以下各节保留当时对公开资料的简要判断；仓库内容和 Godot API 会变化，实际开发时应重新核对目标版本。

| 来源 | 观察 | 本库的取舍 |
| --- | --- | --- |
| [hi-godot/godot-ai](https://github.com/hi-godot/godot-ai) | 提供连接运行中 Godot 编辑器的 MCP 工具，可处理场景、节点、脚本和测试调用；当时 README 的 v4 安装要求为 Godot 4.7+。 | 记录为可选集成，不在没有项目版本和编辑器环境时安装；工具结果仍需独立验证。 |
| [godot-fun/gai](https://github.com/godot-fun/gai) | 集成 Agent、媒体处理流程、脚本和 Godot 框架，技能与执行脚本分开。 | 借鉴“说明与自动化分开”的思路；当前不引入整个框架或依赖。 |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | 按 Godot 引擎、通用能力、游戏类型及工作流分层，按任务加载。 | 借鉴小技能和按需组合；不整包复制、也暂不预制战棋类型规则。 |

## Godot 官方资料入口

- [项目组织](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html)：Godot 不强制目录结构，建议让资源靠近使用它的场景；文件和目录常用 `snake_case`，节点常用 `PascalCase`。
- [场景组织](https://docs.godotengine.org/en/stable/tutorials/best_practices/scene_organization.html)：可复用场景应减少对外部节点路径的依赖。
- [GDScript 风格指南](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html)：以项目一致性为优先。
- [资源](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html)：`Resource` 是数据容器，适合用编辑器调整的配置。
- [UI](https://docs.godotengine.org/en/stable/tutorials/ui/index.html)：`Control`、容器、主题和焦点导航是界面基础。
- [版本控制](https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html)：Godot 4.1+ 通常忽略 `.godot/` 与生成的 `*.translation`；其他版本要看对应文档。
- [命令行](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html)、[调试器面板](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/debugger_panel.html)、[Profiler](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html)：支持无界面检查、运行观察和有依据的性能分析。

这是一份按任务索引的摘要，不是“通读全部 Godot 文档”的替代品；查具体 API 时使用与项目引擎版本匹配的类参考。

## 技能文件抽样复核

再次检查时，阅读了合集中的 [GDScript](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/godot/godot-gdscript/SKILL.md)、[场景节点](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/godot/godot-nodes-scenes/SKILL.md)、[UI](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/godot/godot-ui-control/SKILL.md)、[Resource](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/godot/godot-resources/SKILL.md)、[无界面测试](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/godot/godot-gdscript-headless-testing/SKILL.md)、[资源制作](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/create-game-assets/SKILL.md) 和 [存档](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/main/skills/disciplines/save-systems/SKILL.md)，以及 [godot-ai 的验证技能](https://github.com/hi-godot/godot-ai/blob/main/.claude/skills/verification/SKILL.md) 和 [gai 技能目录](https://github.com/godot-fun/gai/blob/main/.agents/skills/README.md)。

结论：无界面测试的首次导入、失败退出码，以及资源交接清单的状态与规格值得纳入本库，已用独立措辞写入。合集中的 API 示例有明确 Godot 版本前提，存档和类型专属技能应等具体项目需要时再评估；gai 的大量音视频处理技能需要其执行脚本及依赖；godot-ai 的验证技能针对该插件自身的 Python/GDScript 工程。现在下载或整合整个仓库会增加维护量，对当前跨项目工作流没有额外收益。未来若某个项目需要一个具体实现，可按固定提交版本、许可证和项目版本单独评估。

## Godot AI 接入验证

当时的 Windows 环境中，Godot 4.7.2 满足 [Godot AI v4 的最低版本](https://github.com/hi-godot/godot-ai)。选用 [v4.3.1 官方发布包](https://github.com/hi-godot/godot-ai/releases/tag/v4.3.1)的规范 v4 ZIP、清单与签名，使用发布提交对应的官方验证器校验后安装在独立验证项目。MCP 完成读写往返；安装路径和测试结果见 [工具验证记录](local-tooling.md)。
