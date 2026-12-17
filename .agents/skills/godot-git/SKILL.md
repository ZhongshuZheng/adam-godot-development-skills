---
name: godot-git
description: 管理 Godot 项目的 Git 版本控制，在功能、修复或文档通过验证后按授权提交并推送，检查资源移动、导入设置、UID 与导出凭据。
---

# Git 版本控制

用 `git rev-parse --show-toplevel`、`git status -sb` 和 `git remote -v` 确认仓库边界、分支、用户改动和目标远端。注意游戏目录可能位于另一个仓库下。按任务范围初始化或连接仓库，沿用现有认证，避免在聊天和仓库暴露凭据。

## 哪些文件一起提交

- 提交项目配置、场景、脚本、资源源文件及旁边的 [`.import` 导入设置](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/import_process.html)。移动资源后检查场景引用与重新导入结果。
- Godot 4.4 起，脚本和着色器旁生成的 [`.uid` 文件](https://godotengine.org/article/uid-changes-coming-to-godot-4-4/) 要随源文件提交、移动或删除。检查未跟踪文件，避免漏掉新 UID。
- Godot 4.1+ 忽略 `.godot/` 和从 CSV 生成的 `*.translation`。3.x 和 4.0 的[忽略规则](https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html)不同，尤其检查 `export_presets.cfg` 中的敏感信息。

提交前核对未暂存和已暂存差异（`git diff`、`git diff --cached`）、大文件、密钥、导出凭据、素材与插件许可和换行符。按功能或修复组织提交，保留用户无关的工作和暂存状态。

## 验证后按需推送

- 用户已授权日常提交和推送时，每完成并验证一项可独立交付的改动，主动提交相关文件，核对后推送到约定的远程分支，无需每次另问。遵守本次“仅本地”等限制。安装技能或配置上游本身不代表授权。
- 验证应覆盖实际推送的版本。代码运行相关测试，界面改动检查交互，纯文档或技能改动检查内容、链接和适用的校验项。若测试依赖不会提交的本地修改，先在干净副本中复测。
- 推送前用 `git fetch` 更新目标分支，核对远端地址、分支和全部待推送提交（含之前积累的提交）。只对范围明确且验证通过的提交做普通快进推送。遇到无关提交、分支分歧或保护规则时先核查，避免强推或擅自改投其他分支。
- 推送后核对远端提交号。交付时区分已推送和仅本地提交，说明目标、验证结果及未同步原因。开 PR、打标签和发布另按授权范围处理。
