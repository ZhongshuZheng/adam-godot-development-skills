---
name: godot-git
description: 管理 Godot 项目的 Git 跟踪规则、资源移动、提交审查和远端同步，处理导入设置、UID 与导出凭据。
---

# Git 版本控制

用 `git rev-parse --show-toplevel`、`git status -sb` 和 `git remote -v` 确认仓库边界、分支、用户改动和目标远端。注意游戏目录可能位于另一个仓库下。按任务范围初始化或连接仓库，沿用现有认证，避免在聊天和仓库暴露凭据。

## 哪些文件一起提交

- 提交项目配置、场景、脚本、资源源文件及旁边的 [`.import` 导入设置](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/import_process.html)。移动资源后检查场景引用与重新导入结果。
- Godot 4.4 起，脚本和着色器旁生成的 [`.uid` 文件](https://godotengine.org/article/uid-changes-coming-to-godot-4-4/) 要随源文件提交、移动或删除。检查未跟踪文件，避免漏掉新 UID。
- Godot 4.1+ 忽略 `.godot/` 和从 CSV 生成的 `*.translation`。3.x 和 4.0 的[忽略规则](https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html)不同，尤其检查 `export_presets.cfg` 中的敏感信息。

提交前核对未暂存和已暂存差异（`git diff`、`git diff --cached`）、大文件、密钥、导出凭据、素材与插件许可、换行符及验证结果。按功能或修复组织提交，保留用户无关的工作和暂存状态。按授权目标推送、开 PR 或发布。远端有分歧时先检查历史，避免强推覆盖他人提交。报告分支、提交和未解决的冲突。
