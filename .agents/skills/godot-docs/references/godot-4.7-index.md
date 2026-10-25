# Godot 4.7 官方文档主题索引

适用范围：Godot **4.7 系列**，以本机 4.7.2 为当前参照。整理于 2026-10-25。这里归纳的是已阅读的官方入门与常用教程，供查找问题，不等于通读全部手册；具体 API 仍以目标项目版本的类参考和实际运行结果为准。未来项目若改用其他版本或 C#，需切换对应文档并重新确认语言细节。

## 阅读顺序

1. 初次接触引擎：先读[核心概念](https://docs.godotengine.org/en/4.7/getting_started/introduction/key_concepts_overview.html)和[循序入门](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/index.html)。理解“节点组成场景，场景可以嵌套与实例化，信号用于通知”。
2. 准备做功能：先读下表中与场景、脚本和数据有关的条目，再根据功能选择输入、UI 或 2D 章节。
3. 遇到具体 API 或错误：由下方链接进入教程，再查看同版本类参考；记录实际类名、方法、属性及引擎观察。
4. 交付前：按“调试与性能”“版本控制与导出”核查项目运行和交付路径。

## 按问题查找

| 遇到的问题 | 先看 | 已读要点 |
| --- | --- | --- |
| 节点、场景如何分工，如何运行一小块内容？ | [节点与场景](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/nodes_and_scenes.html) | 场景是可保存、复用和嵌套的节点树；区分运行当前场景与运行项目主场景。 |
| 跨场景实例如何通信？ | [信号入门](https://docs.godotengine.org/en/4.7/getting_started/step_by_step/signals.html)、[场景组织](https://docs.godotengine.org/en/4.7/tutorials/best_practices/scene_organization.html) | 信号适合发出事件；可复用子场景尽量自足，由外部场景提供依赖，避免依靠外部固定节点路径。 |
| 节点何时可工作，怎样访问当前树？ | [SceneTree](https://docs.godotengine.org/en/4.7/tutorials/scripting/scene_tree.html) | 节点进入树后才能获得相关生命周期回调与场景树能力；排查初始化顺序先看这里。 |
| 全局状态或跨场景状态放哪里？ | [Autoload](https://docs.godotengine.org/en/4.7/tutorials/scripting/singletons_autoload.html) | Autoload 可保持跨场景状态、处理切换；它仍是场景树中的节点，不应把普通局部依赖都变成全局对象。 |
| 项目目录和文件怎么命名？ | [项目组织](https://docs.godotengine.org/en/4.7/tutorials/best_practices/project_organization.html) | Godot 不强制目录结构；素材靠近使用它的场景是可行起点。文件和文件夹一般用 `snake_case`，节点名用 `PascalCase`。 |
| GDScript 语法、类型、命名怎么查？ | [GDScript 参考](https://docs.godotengine.org/en/4.7/tutorials/scripting/gdscript/gdscript_basics.html)、[静态类型](https://docs.godotengine.org/en/4.7/tutorials/scripting/gdscript/static_typing.html)、[风格指南](https://docs.godotengine.org/en/4.7/tutorials/scripting/gdscript/gdscript_styleguide.html) | 类型标注可帮助编辑器提前发现问题并补全；风格指南重视项目内部一致性。GDScript 与 Python 是不同语言。 |
| 想让策划在 Inspector 中调参数？ | [导出属性](https://docs.godotengine.org/en/4.7/tutorials/scripting/gdscript/gdscript_exports.html)、[资源](https://docs.godotengine.org/en/4.7/tutorials/scripting/resources.html) | 节点和 Resource 可暴露属性；自定义 Resource 适合编辑器内可复用、可序列化的数据。先确认数据是配置、运行态还是存档。 |
| 图像、音频等资源如何替换和复用？ | [资源](https://docs.godotengine.org/en/4.7/tutorials/scripting/resources.html)、[导入流程](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/import_process.html) | 外部资源可由多个场景引用；源资源更新可触发重新导入。导入资源应通过资源加载器访问，避免用 FileAccess 直接读取其导入缓存。 |
| 输入动作、UI 点击、地图点击如何区分？ | [InputEvent](https://docs.godotengine.org/en/4.7/tutorials/inputs/inputevent.html) | 在 InputMap 定义动作；GUI 可以先处理事件，游戏操作常适合在 `_unhandled_input()` 中接收未被 UI 消耗的输入。 |
| 菜单如何布局、换肤和用手柄操作？ | [UI 总览](https://docs.godotengine.org/en/4.7/tutorials/ui/index.html)、[尺寸与锚点](https://docs.godotengine.org/en/4.7/tutorials/ui/size_and_anchors.html)、[容器](https://docs.godotengine.org/en/4.7/tutorials/ui/gui_containers.html)、[主题](https://docs.godotengine.org/en/4.7/tutorials/ui/gui_skinning.html)、[焦点导航](https://docs.godotengine.org/en/4.7/tutorials/ui/gui_navigation.html) | UI 由 Control 节点组成；复杂布局优先看容器，统一视觉看 Theme。容器会管理子节点位置；内置 `ui_*` 动作服务 UI 焦点，不拿来当玩法输入。 |
| 2D 瓦片地图能做什么？ | [TileSet](https://docs.godotengine.org/en/4.7/tutorials/2d/using_tilesets.html)、[TileMapLayer](https://docs.godotengine.org/en/4.7/tutorials/2d/using_tilemaps.html) | TileSet 支持方形、等距、半偏移方形和六边形；TileMapLayer 用于铺设。共享图块集可保存为外部资源；图层、碰撞、导航按实际需求配置。 |
| 项目内资源路径与玩家存档路径有何区别？ | [文件路径](https://docs.godotengine.org/en/4.7/tutorials/io/data_paths.html)、[存档教程](https://docs.godotengine.org/en/4.7/tutorials/io/saving_games.html) | `res://` 指项目资源；持久玩家数据用可写的 `user://`。存档教程展示序列化思路，具体存档结构要随游戏需求设计。 |
| 运行报错、日志、断点在哪里看？ | [调试器](https://docs.godotengine.org/en/4.7/tutorials/scripting/debug/debugger_panel.html)、[调试总览](https://docs.godotengine.org/en/4.7/tutorials/scripting/debug/index.html) | Debugger 面板含堆栈、错误、分析器等；先复现并定位，再决定是否需要额外测试。 |
| 卡顿或内存增长如何定位？ | [Profiler](https://docs.godotengine.org/en/4.7/tutorials/scripting/debug/the_profiler.html)、[自定义性能监视器](https://docs.godotengine.org/en/4.7/tutorials/scripting/debug/custom_performance_monitors.html) | 在可复现的场景中测量帧时间和资源变化，按实际瓶颈处理；分析器需主动启动，其脚本分析不支持 C#。 |
| 如何用命令行做项目检查？ | [命令行](https://docs.godotengine.org/en/4.7/tutorials/editor/command_line_tutorial.html) | `--path` 指向项目，`--headless` 允许无界面运行；具体选项、退出条件和输出要以目标 Godot 可执行文件核对。 |
| 哪些文件提交到 Git，哪些忽略？ | [版本控制](https://docs.godotengine.org/en/4.7/tutorials/best_practices/version_control_systems.html)、[导入流程](https://docs.godotengine.org/en/4.7/tutorials/assets_pipeline/import_process.html) | Godot 4.7 项目忽略生成的 `.godot/`；资产旁的 `.import` 保存导入设置，应提交。大二进制素材可按项目规模评估 Git LFS。 |
| 准备发行时从哪里开始？ | [导出总览](https://docs.godotengine.org/en/4.7/tutorials/export/index.html) | 导出以目标平台和预设为准；先确认目标平台，再阅读该平台章节并验证导出包。 |

## 需记住的边界

- **不要从索引推出项目架构。** 文档给出引擎能力和建议；场景拆分、全局状态、资源格式与目录层级要随项目规模和具体需求确定。
- **资源共享会影响替换。** 多个场景引用同一外部 Resource 时，改动会波及这些场景；有意做局部变体时先检查资源实例与覆盖关系。
- **TileMap 负责地图绘制，不自动定义战棋规则。** 六边形距离、通行代价、回合移动和寻路需要在具体游戏里明确；不要因为 TileSet 有六边形外观就假定玩法算法已经解决。
- **验证要覆盖导出场景。** 编辑器里能读取的导入资源，不代表用 FileAccess 读取导入缓存的代码能在导出包工作。

索引维护方式：每次遇到具体问题，先打开对应的 4.7 教程及同版本类参考；若目标项目换版本，切换到它的文档分支。只补充已查证、可复用的查找路径和结论，附原文链接与核对日期。
