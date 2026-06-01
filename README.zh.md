[English](./README.md) | **中文**

---

# 个人知识库骨架

LLM 辅助维护的 Obsidian 知识库。核心理念：把来源材料转化为结构化、可导航、有证据意识的知识，优先服务人类阅读、比较和学习。

## 设计原则

- **人机协作**：LLM Agent 负责知识组织和结构维护，人类负责决策和确认
- **来源可追溯**：每条知识可追溯到原始来源，保留证据链
- **结构化分层**：抽象概念与具体实体分离，关系独立承载，主题组织页负责导航
- **原子化概念页**：概念页只保留定义和归属，复杂组织交给主题页
- **中文优先**：文件名、标题和正文默认使用中文

## 目录结构

```
knowledge_base/
├── AGENTS.md                  # Agent 行为规范与规则导航入口
├── .claude/                   # Claude Code 配置
├── .agents/                   # Agent 管理规则（画像、用户偏好、工具策略）
│
├── raw/                       # 原始资料摄入队列（文章、论文、笔记等）
│   ├── assets/                #   原始来源附件（图片等）
│   └── archived/             #   已完成摄入的来源归档
│
└── wiki/                      # 持久化知识层
    ├── index.md               #   主导航骨架
    ├── log.md                 #   操作日志
    ├── concepts/              #   抽象概念、机制、理论、方法
    ├── entities/              #   具体对象（工具、论文、人物、项目等）
    ├── relations/             #   概念/实体之间有证据的关系
    ├── sources/               #   来源摘要与影响记录
    ├── themes/                #   主题页、学习路径、比较表
    └── assets/                #   Wiki 引用的附件
```

## 知识工作流

```
来源材料 ──→ 摄入确认 ──→ 结构化知识 ──→ 归档
 (raw/)     (候选列表)    (wiki/)      (raw/archived/)
```

1. 将文章、论文、笔记等放入 `raw/`
2. Agent 阅读来源并整理候选概念、实体、关系列表
3. 用户确认候选后，Agent 在 `wiki/` 下创建或更新结构化页面
4. 在 `wiki/sources/` 记录来源贡献和 wiki 变化
5. 更新 `wiki/index.md` 和 `wiki/log.md`
6. 将已处理来源归档到 `raw/archived/`

## 页面类型

| 类型 | 目录 | 职责 |
|------|------|------|
| 概念页 | `wiki/concepts/` | 抽象定义、上下位归属、边界 |
| 实体页 | `wiki/entities/` | 具体对象的属性、关联概念 |
| 关系页 | `wiki/relations/` | 连接的解释、证据、适用范围 |
| 来源页 | `wiki/sources/` | 按主题汇总来源贡献 |
| 主题页 | `wiki/themes/` | 概念编排、学习路径、跨主题关联 |

## 使用方式

### 前置条件

- [Obsidian](https://obsidian.md/) —— 用作知识库的阅读和编辑前端
- Claude Code（可选）—— 用于 Agent 辅助的知识管理

### 快速开始

1. 克隆本仓库
2. 用 Obsidian 打开仓库根目录作为 vault
3. 将待处理的来源材料放入 `raw/` 目录
4. 使用 Claude Code 时，Agent 会按照 `AGENTS.md` 中的规则工作

### 手动使用

如果不使用 LLM Agent，也可以直接按目录结构手工维护：

- 在 `wiki/concepts/` 中写概念定义
- 在 `wiki/entities/` 中记录具体对象
- 在 `wiki/relations/` 中建立概念之间的关系
- 在 `wiki/themes/` 中组织学习路径
- 使用 Obsidian 双链 `[[]]` 连接相关页面

## 许可

MIT
