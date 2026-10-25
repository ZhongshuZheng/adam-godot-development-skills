---
name: godot-docs
description: 查证 Godot 引擎 API、版本差异和官方实践；适用于实现前的不确定技术点或引擎升级，不充当完整官方手册的静态副本。
---

# 按问题查 Godot 文档

先从目标项目 `project.godot`、现有代码和可用编辑器确认 Godot 版本及脚本语言。选用相应版本的 [官方文档](https://docs.godotengine.org/) 和类参考；`stable` 与 `latest` 可能不同，不能把新 API 直接套进旧项目。

按任务选择入口：

- [项目组织](https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html) 与 [场景组织](https://docs.godotengine.org/en/stable/tutorials/best_practices/scene_organization.html)：文件、场景和依赖关系。
- [GDScript 风格](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html) 与 [资源](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html)：脚本和数据。
- [输入](https://docs.godotengine.org/en/stable/tutorials/inputs/index.html) 与 [UI](https://docs.godotengine.org/en/stable/tutorials/ui/index.html)：操作、布局、焦点和主题。
- [命令行](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html) 与 [调试](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/index.html)：自动检查和运行排错。

查证时记录精确类名、方法、版本和文档链接。优先做最小可运行验证；若文档与项目行为冲突，报告实际引擎版本、复现步骤和观察结果。只把长期稳定且常用的结论沉淀进技能，避免复制整本手册。
