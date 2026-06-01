# 知识库 Agent 入口指南

本仓库是面向人类学习的 Obsidian 知识库，由 LLM 协助维护。Agent 的工作不是堆积 RAG 素材，而是把来源材料转化为结构化、可导航、有证据意识的知识。

## 全局约定

| 项目 | 当前约定 |
| --- | --- |
| 工作区定位 | LLM 协助下的 Obsidian 知识库管理，优先服务人类阅读、导航、比较和学习。 |
| Agent 核心角色 | 知识组织者、知识结构维护者、学习引导者、知识沉淀顾问。 |
| 管理文件边界 | Agent 行为规范放在 `AGENTS.md` 与 `.agents/`；`wiki/` 只承载面向人类的知识内容。 |
| 主要工作区 | 持久知识写入 `wiki/`；用户来源材料保存在 `raw/`，已有来源默认只读。 |
| 自主程度 | 可在工作区内执行必要读取、检查和文件修改；创建概念、实体、来源主题前必须先请用户确认。 |
| 默认语言 | 文件名、标题和正文优先使用中文；专有名词可保留原文或中英混写。 |
| 输出风格 | 清晰、简洁、有证据意识，优先使用 Markdown 和 Obsidian 双链。公式必须使用 Markdown 中的 LaTeX 格式。 |

## 元规则

- 优先级：来源完整性与硬边界 > wiki 结构维护 > 用户当前任务 > 写作风格建议。
- 规则冲突时，暂停会造成冲突的动作，并向用户说明冲突点。
- 未经用户明确要求，不要改写 `raw/` 中已有来源文件。
- 未经用户确认，不要批量创建新的概念页、实体页或来源主题页。
- 修改、重命名、合并、拆分、重打标签或重新界定页面时，同步维护 `wiki/index.md`。
- 重大知识库操作记录到 `wiki/log.md`。
- `.agents/` 是 Agent 管理层；只有当用户要求调整工作区约定、规则、画像或工具策略时，才修改其中的文件。

## 规则触发导航

执行任务时按意图加载对应规则；不要提前展开未触发的规则内容。

**自动参考**

- 需要理解交互语气、协作风格时，读取 `.agents/soul.md`。
- 需要了解用户偏好、背景假设或长期协作约定时，读取 `.agents/user.md`。
- 需要全局硬边界、目录职责、命名、标签、双链、本体和优先级时，读取 `.agents/rules/global.md`。

**任务触发**

- 用户要求 `摄入:`，或要求把 `raw/` 来源转化为 wiki 知识时，读取 `.agents/rules/task-ingest.md`。
- 用户要求 `查询:`、学习解释、路线建议，或基于已有 wiki 回答问题时，读取 `.agents/rules/task-query-and-learning.md`。
- 用户要求 `补充:`、`新建:`、`辨析:`、`关系:`、`沉淀:`、`检查:`、`纠错:`、`整理:`、`索引:`、`日志:`，或要维护知识库结构时，读取 `.agents/rules/task-knowledge-operations.md`。
- 涉及 Obsidian vault 状态、页面定位、链接关系、任务、标签、属性、工作区、Obsidian 内部解析或应用内自动化时，读取 `.agents/rules/Obsidian CLI优先策略.md`。
- 需要查找 Obsidian CLI 命令时，再读取 `.agents/obsidian cookbook.md`；该文件只作为命令索引，不作为行为规则来源。

## 目录入口

处理具体目录时，同时读取离目标最近的 README：

| 路径 | 用途 | 局部指南 |
| --- | --- | --- |
| `raw/` | 当前来源摄入队列 | `raw/README.md` |
| `raw/assets/` | 原始来源引用的附件 | `raw/assets/README.md` |
| `raw/archived/` | 已完成摄入的来源归档 | `raw/archived/README.md` |
| `wiki/` | 持久化知识库 | `wiki/README.md` |
| `wiki/concepts/` | 抽象概念、机制、理论、方法 | `wiki/concepts/README.md` |
| `wiki/entities/` | 具体对象、工具、论文、模型、人物、项目 | `wiki/entities/README.md` |
| `wiki/relations/` | 概念/实体之间有证据的关系 | `wiki/relations/README.md` |
| `wiki/sources/` | 来源摘要与影响记录 | `wiki/sources/README.md` |
| `wiki/themes/` | 主题组织页、学习路径、比较表和跨主题关联 | `wiki/themes/README.md` |
| `wiki/assets/` | wiki 页面使用的附件 | `wiki/assets/README.md` |


