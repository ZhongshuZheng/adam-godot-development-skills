# Adam 的 Godot 开发技能库

本库集中维护跨游戏复用的技能。每位合作者在自己的电脑上接入一次，各游戏仓库独立维护内部技能。通用库和游戏仓库可以放在任意位置，无需共用父目录、盘符或用户名。

| 层级 | 维护位置 | 适合放什么 |
| --- | --- | --- |
| 通用 | 本库的 `.agents/skills/`，通过本机用户目录接入 | Godot API 查询、开发流程、验证、资源管理等 |
| 项目 | 游戏仓库自己的 `.agents/skills/`，随游戏提交 | 该游戏的关卡编辑、剧情导入、专有工具操作等 |

项目的 `AGENTS.md` 记录引擎版本、目录约定、玩法限制和项目特例。内部技能建议带项目短名前缀，例如 `orchard-dialogue-import`。按 [Codex 发现规则](https://developers.openai.com/codex/skills/)，同名技能不会自动合并，不要依赖同名覆盖。

## 每位合作者首次接入

将本库克隆到自己选择的目录。仅将仓库放到游戏旁边不会自动启用技能。确认信任本库内容后，在**本库根目录**运行对应命令，将 `.agents/skills/` 链接到用户目录下的 `.agents/skills/adam-godot`。链接只在本机创建，不提交到游戏仓库。用户级技能在其他工作区也可见。

### macOS / Linux

```sh
src="$(pwd -P)/.agents/skills"
dest="$HOME/.agents/skills/adam-godot"
if [ ! -f "$src/godot-project-onboarding/SKILL.md" ]; then
  echo "请先进入通用技能库根目录"
elif [ -e "$dest" ] || [ -L "$dest" ]; then
  ls -ld "$dest"
  echo "目标已存在，请核对路径，未做改动"
else
  mkdir -p "$HOME/.agents/skills" && ln -s "$src" "$dest"
fi
```

### Windows PowerShell

```powershell
$src = (Resolve-Path -LiteralPath '.agents/skills' -ErrorAction Stop).Path
$parent = Join-Path $HOME '.agents/skills'
$dest = Join-Path $parent 'adam-godot'
if (-not (Test-Path -LiteralPath (Join-Path $src 'godot-project-onboarding/SKILL.md') -PathType Leaf)) {
    throw '请先进入通用技能库根目录'
}
if (Test-Path -LiteralPath $dest) {
    Get-Item -LiteralPath $dest | Select-Object FullName, LinkType, Target
} else {
    New-Item -ItemType Directory -Path $parent -Force -ErrorAction Stop | Out-Null
    New-Item -ItemType SymbolicLink -Path $dest -Target $src -ErrorAction Stop
}
```

Windows 创建[符号链接](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/new-item)可能需要相应权限。无法使用链接时，可将所需的完整技能文件夹（含 `references/`）复制到用户的 `.agents/skills/`。这些副本需要手动同步，避免与链接重复安装。

## 开始一个游戏项目

1. 从游戏仓库或其子目录打开 Codex。用技能列表（CLI 中为 `/skills`）检查 `godot-project-onboarding` 等通用技能和本项目的内部技能。若未刷新，重启客户端。只打开多个仓库的父目录时，Codex 不会向下发现游戏内部技能。
2. 只把该游戏专用的技能和约定提交到游戏仓库。不要在其中存放通用技能副本、指向个人电脑的链接或绝对路径。
3. 可直接对 Codex 说「请用 `$godot-project-onboarding` 检查当前游戏的两层技能、引擎版本和 Git 状态，保留已有项目约定。」

## 更新与迁移

- **更新通用库**时，每位成员在本地通用库检查 `git status`，按团队约定更新。跟踪主分支时可用 `git pull --ff-only`。链接跟随本地工作树，包括未提交修改。需要一致版本时共享提交号，用 `git rev-parse HEAD` 核对。移动通用库后需重新核对本机链接。
- **从旧的按游戏复制方式迁移**时，先比对旧副本与原来源版本，保留项目定制并给内部技能独立命名。确认团队已接入用户级通用库后，再通过游戏仓库的正常变更流程移除冗余副本。复查同名项、内部技能和引用文件。

## 跨会话协作

初始化项目时用 `godot-project-onboarding` 将[长期协作条款](.agents/skills/godot-project-onboarding/assets/project-agents.md)合并到游戏自己的 `AGENTS.md`。已有项目接入时保留现有规范和文档入口。

- 新会话从项目索引（默认 `docs/README.md`）恢复进度。讨论、实现和验证有进展就更新相关主题，及时修正过时的结论与链接。
- 玩法由用户确认。未讨论过的数值、例外或临时兜底，先说明影响并等用户决定。待定期间可以继续独立工作。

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
| 恢复上下文、维护索引、决策与交接记录 | [godot-dev-docs](.agents/skills/godot-dev-docs/SKILL.md) |
| 管理 Git 变更、资源元数据与远端同步 | [godot-git](.agents/skills/godot-git/SKILL.md) |
| 按需连接或操作正在运行的编辑器 | [godot-ai-mcp](.agents/skills/godot-ai-mcp/SKILL.md) |

例如，“点击暂停菜单时角色也会移动”可先用 `godot-ui` 定位输入路径，再用 `godot-verify` 复测菜单打开、关闭和恢复操作。这个修复无需先起草需求文档或安装 MCP。

## 维护与来源

个人规范改写自 Adam 提供的 `software-development-standards`。新经验按[维护约定](AGENTS.md)筛选。参考资料见[调研笔记](research.md)，过去的验证环境见[工具记录](local-tooling.md)。具体项目应核对自己的引擎、语言、平台和可用工具。
