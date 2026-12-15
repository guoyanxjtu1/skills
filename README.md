# Codex Skills

本仓库同步本机 Codex 用户技能目录中的 263 项技能。

## 内容

- 本机同步的 21 项技能包括 `biomedical-research` 和 20 个 `nature-*` 目录，其中 `nature-shared` 提供共享参考资料。
- ToolUniverse：233 项技能，来源于 [mims-harvard/ToolUniverse](https://github.com/mims-harvard/ToolUniverse)。
- `artifact-template-scientific-presentation-designer`：科学演示文稿模板技能。
- `scientific-visualization`：科学可视化技能。

ToolUniverse 导入版本：`c2ae7d4226451e04f5206891f7066f095c900d51`。
其原始许可证保存在 [licenses/ToolUniverse-LICENSE.txt](licenses/ToolUniverse-LICENSE.txt)。
各技能所附的许可证和版权声明继续适用。

## 新增科研工作流技能

以下 7 项来自 [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)：

- `paper-lookup`
- `literature-review`
- `citation-management`
- `scientific-writing`
- `peer-review`
- `statistical-analysis`
- `scientific-slides`

导入版本：`06ce43d059369d7e1d7c3dad9f9df57c120f9368`（2026-12-14 导入）。
包含各技能的完整说明、脚本、参考资料与资源文件。
原始许可证保存在 [licenses/K-Dense-scientific-agent-skills-LICENSE.md](licenses/K-Dense-scientific-agent-skills-LICENSE.md)，来源及版本记录见 [sources/k-dense-scientific-agent-skills.json](sources/k-dense-scientific-agent-skills.json)。

`scientific-visualization` 已安装，本次保留仓库中原有版本，不覆盖为上游同名技能。

## 同步范围

本仓库保存技能说明、脚本及随附资源。Codex 自动维护的 `.system` 目录、运行缓存、本地环境和密钥配置由 `.gitignore` 排除；示例环境配置文件予以保留。

部分技能在使用时需要额外的运行环境、API 密钥或计算资源，按对应技能说明配置。
