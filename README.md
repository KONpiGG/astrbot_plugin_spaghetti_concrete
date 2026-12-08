# SpaghettiConcrete

一本正经胡说八道生成器 —— 基于“意大利面混凝土理论”，输出跨领域因果谬误文案。

## 指令

- `/sc <关键词>` 或 `/spaghetti <关键词>`：以关键词为因果链起点生成伪学术推理；省略关键词则随机选择起点。

本插件依赖 AstrBot 的大模型功能，请确保已正确配置。

### 配置

在插件目录下的 `_conf_schema.json` 中提供 `provider_id` 选项，用于指定 AstrBot 中已配置的 LLM 提供商。留空则使用 AstrBot 当前的默认提供商。

## Agent Skill 版本

本仓库同时提供通用 Agent Skill 版本，位于 [`skill/`](skill/) 目录，无需 AstrBot 运行时，可在支持 Skill 机制的 Agent 中直接使用。

- `skill/SKILL.md`：Skill 主文件，包含触发词（`/sc`、`/spaghetti`、“意大利面混凝土”等）、执行流程与风格红线
- `skill/references/style-guide.md`：完整风格手册，含核心原则、禁忌正反对照、原始范例、文体变体与输出前自检清单
- `skill/STYLE_SHOWCASE.md`：面向阅读的 14 种文体精选样例集（25 范例精选、变体画廊、16 种收尾速览），供快速浏览与展示

安装方式：将 `skill/` 目录复制到 Agent 的用户技能目录，并将其重命名为 `spaghetti-concrete`（需保证该目录内直接包含 `SKILL.md`）。触发方式与插件一致：`/sc <关键词>`、`/spaghetti <关键词>`，或直接说“来一段意大利面混凝土”。
