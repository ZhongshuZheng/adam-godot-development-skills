# Adam 的 Godot 开发技能库

面向个人独立游戏开发。按当前任务选用技能，游戏自己的玩法、引擎版本和目录约定保留在游戏仓库。需求明确时可以直接实现和验证，只有玩法存在分歧才需要先讨论。

## 在 Workspace 接入一个游戏

假设 `adam-godot-development-skills/` 和 `my-game/` 是两个并列仓库。[Codex 的项目技能发现规则](https://developers.openai.com/codex/skills/)是从工作目录向上查找到 Git 仓库根目录。直接打开 `Workspace/` 或 `my-game/` 时，Codex 不会自动扫描旁边的技能库。

从 `Workspace/` 开始时，可直接给 Codex 这条指令，换成自己的游戏目录名即可。

> 请读取 `adam-godot-development-skills/.agents/skills/godot-project-onboarding/SKILL.md`，给 `my-game/` 接入功能实现、验证、官方文档查询这三个技能。保留已有改动，记录来源提交，检查技能发现。

1. 从本库 `.agents/skills/` 复制所选技能的完整文件夹到游戏仓库的 `.agents/skills/`。例如 `my-game/.agents/skills/godot-docs/` 要同时包含 `SKILL.md` 和 `references/`。保留项目自己的 `AGENTS.md`。
2. 记录来源仓库和提交号，后续按差异更新。复制的版本不会随本库自动改变。同机希望跟随本库更新时，也可为单个技能目录建立符号链接，注意其他机器需要相同的可用路径。
3. 将工作目录切到游戏仓库，在 Codex 技能列表中核对名称。CLI 可用 `/skills` 查看，输入 `$` 指定技能。未刷新时重启客户端。避免从不同位置重复安装同名技能。

## 按任务选择

| 当前任务 | 技能 |
| --- | --- |
| 接入新游戏或已有项目 | [godot-project-onboarding](.agents/skills/godot-project-onboarding/SKILL.md) |
| 讨论玩家操作、规则与验收条件 | [godot-feature-spec](.agents/skills/godot-feature-spec/SKILL.md) |
| 实现已明确的功能或修复缺陷 | [godot-feature-build](.agents/skills/godot-feature-build/SKILL.md) |
| 运行测试、核查日志、交互和性能 | [godot-verify](.agents/skills/godot-verify/SKILL.md) |
| 查官方 API、教程与版本差异 | [godot-docs](.agents/skills/godot-docs/SKILL.md) · [4.7 / 4.8 主题索引](.agents/skills/godot-docs/references/godot-4-index.md) |
| 划分场景、目录与模块职责 | [godot-project-design](.agents/skills/godot-project-design/SKILL.md) |
| 处理菜单、HUD、布局、焦点和点击穿透 | [godot-ui](.agents/skills/godot-ui/SKILL.md) |
| 接入、替换或交接素材 | [godot-assets](.agents/skills/godot-assets/SKILL.md) |
| 设计可调整的配置，区分共享数据与实例状态 | [godot-game-data](.agents/skills/godot-game-data/SKILL.md) |
| 评审代码、重构和兼容性 | [software-development-standards](.agents/skills/software-development-standards/SKILL.md) |
| 维护项目文档、决策和交接记录 | [godot-dev-docs](.agents/skills/godot-dev-docs/SKILL.md) |
| 管理 Git 变更、资源元数据与远端同步 | [godot-git](.agents/skills/godot-git/SKILL.md) |
| 按需连接或操作正在运行的编辑器 | [godot-ai-mcp](.agents/skills/godot-ai-mcp/SKILL.md) |

例如，“点击暂停菜单时角色也会移动”可先用 `godot-ui` 定位输入路径，再用 `godot-verify` 复测菜单打开、关闭和恢复操作。这个修复无需先起草需求文档或安装 MCP。

## 维护与来源

个人规范改写自 Adam 提供的 `software-development-standards`。新经验按[维护约定](AGENTS.md)筛选。参考资料见[调研笔记](research.md)，过去的验证环境见[工具记录](local-tooling.md)。具体项目应核对自己的引擎、语言、平台和可用工具。
