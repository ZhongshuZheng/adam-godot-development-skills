# Adam 的 Godot 开发技能库

这是面向个人独立游戏开发的 Agent Skills 初版。核心工作方式是：提出一个小功能 → 明确玩法和验收条件 → 在现有 Godot 项目中实现 → 验证 → 记录决策。技能只规定协作方法，不预设第一款游戏一定是战棋，也不要求一次加载全部技能。

## 使用

- 把本仓库作为 Codex 的工作目录时，按任务选择 `.agents/skills/` 中相关的技能；也可以显式指定技能名。
- 在别的 Godot 项目中使用时，复制所需的技能文件夹到该项目的 `.agents/skills/`；项目特有的约定写在该项目自己的 `AGENTS.md`，不要改成通用规则。
- 新建独立游戏项目时从 `godot-project-onboarding` 开始，只接入当前需要的技能，并记录本库提交号；每个功能仍独立讨论，不使用固定需求表单。
- 通常从 `godot-feature-spec` 开始，需求稳定后使用 `godot-feature-build`，完成时使用 `godot-verify` 和 `godot-dev-docs`。其余技能按实际工作调用。
- 每个项目先确定 Godot 主版本、脚本语言、目标平台和已有目录；技能不能替代这些项目决定。引擎 API 以项目版本对应的官方文档为准。

| 技能 | 何时用 |
| --- | --- |
| `godot-feature-spec` | 把口头功能想法整理成可验收的需求 |
| `godot-project-onboarding` | 让新的独立游戏目录接入技能、Git 与可选的 Godot AI |
| `software-development-standards` | 控制代码改动范围、设计和兼容性 |
| `godot-docs` | 查证 Godot API、版本差异和官方实践 |
| `godot-project-design` | 设计目录、场景与模块边界 |
| `godot-feature-build` | 实现一个已明确的功能切片 |
| `godot-verify` | 检查脚本、场景、交互、日志和性能 |
| `godot-ai-mcp` | 将当前 Godot 项目的编辑器连接到 Codex |
| `godot-dev-docs` | 维护架构、决策与交接文档 |
| `godot-ui` | 制作或修改游戏内界面与输入 |
| `godot-assets` | 接入可替换的美术、音频和字体资源 |
| `godot-game-data` | 设计策划可调整的配置数据 |
| `godot-git` | 用 Git 管理变更并在提供远端后连接 GitHub |

## 起步范围与暂缓项

这些技能覆盖了第一批原型最常遇到的协作问题。六边形坐标、回合顺序、寻路、视线、存档、战斗 AI、发布等，应在具体游戏需求出现后再加入专门技能。性能测试也从可复现的场景和基线开始，不先规定统一的内存或 FPS 数值。

本机现已安装并验证 `godot-ai` MCP；它作为每个游戏项目单独启用的编辑器工具使用，不替代游戏行为测试。安装位置见 [本机工具记录](local-tooling.md)。

已阅读并整理常用官方章节：[Godot 4.7 主题索引](.agents/skills/godot-docs/references/godot-4.7-index.md)。索引按开发问题导航，使用时仍需核对目标项目的引擎版本。

## 调研来源与取舍

参见 [调研笔记](research.md)。本库以独立编写为主，软件开发规范改写自用户提供的个人技能；引擎行为优先依据 Godot 官方文档。
