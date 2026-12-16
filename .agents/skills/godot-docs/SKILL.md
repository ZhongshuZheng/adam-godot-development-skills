---
name: godot-docs
description: 按引擎版本查证 Godot 官方教程、类参考和 API 差异，适合确认方法、属性、信号或解释与预期不符的引擎行为。
---

# 按问题查 Godot 文档

先区分项目要求和本次实际运行的版本。查项目说明、CI 或版本锁定文件，结合 `project.godot` 的 `config/features` 和脚本语言判断兼容范围。用编辑器版本信息或目标可执行文件的 `--version` 核对运行环境。不要从 `config_version` 推断引擎版本，也不要把兼容特性当作精确补丁号。

- 已知类名时直达对应版本的类参考，例如 [4.8 Node](https://docs.godotengine.org/en/4.8/classes/class_node.html)。核对签名、生命周期和语言差异。C# 还要看 .NET API 与项目构建结果。
- 按主题查教程时可用 [4.7 / 4.8 主题索引](references/godot-4-index.md)。其他版本从[官方文档](https://docs.godotengine.org/)切换分支。`stable` 会随发布变化，`latest` 可能包含目标版本尚不支持的功能。

关键结论附对应版本的原文链接。文档与实际行为有出入时，用最小例子复现，说明引擎版本、操作、观察结果和仍未确认的部分。
