# personal-siyuan-standards

个人思源笔记（SiYuan）使用规范技能，作为 **siyuan-note MCP** 的上层路由与约定层，负责规范新笔记的存放路径（`map.md`）、标签应用规则（`tag.md`）、语法转义、链接写法以及单轮同步工作流。

## 安装

```bash
npx skills add wmy2981/skills -s personal-siyuan-standards
```

## 前置条件与配置

本 skill 为**纯指导类 Skill**，依赖已连接的 **siyuan-note MCP** 服务。

运行时个人规范文件位于 `~/.wmyskills/personal-siyuan-standards/`：

| 文件 | 用途 |
|------|------|
| `map.md` | 新建笔记的笔记本与 `hPath` 路由映射表 |
| `tag.md` | 新建笔记的标签匹配与使用规则 |

首次运行时，若缺少上述文件，Agent 会从本目录 `references/map.example.md` 与 `references/tag.example.md` 复制初始化；之后由用户自行维护，Agent 仅在报告中提出新增建议，经确认后才写入。

## 核心规则概览

- **新建笔记**：未指定路径时查 `map.md` 并向下递归寻找最匹配子文档；正文禁止使用一级标题（`#`），按 `tag.md` 自动打标签。
- **查找 / 修改 / 移动 / 删除**：先通过搜索定位并读原文确认，修改操作不改动已有标签。
- **同步机制**：每轮操作前执行一次同步，涉及写入则在结束后再同步一次。
- **语法安全**：非公式 `$` 转义为 `\$`，非标签 `#` 转义为 `\#`；块/文档引用使用 `((id "锚文本"))`。
