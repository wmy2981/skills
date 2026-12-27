# AGENTS.md — personal-siyuan-standards

## 类型与结构

- **类型**：纯指导类 Skill（无 `scripts/`，配合 siyuan-note MCP 使用）
- **目录结构**：
  - `SKILL.md`：路由规则、标签规则、转义与链接规范、单轮同步工作流及各类操作细则
  - `references/map.example.md`：`map.md` 初始化模板
  - `references/tag.example.md`：`tag.md` 初始化模板

## 开发约定

- 职责定位为“路由与规范层”，不封装底层 API 脚本，所有读写由 siyuan-note MCP 完成。
- 个人数据隔离在 `~/.wmyskills/personal-siyuan-standards/`，仓库内仅保留脱敏模板文件（`*.example.md`），严禁将个人笔记路径或隐私提交进仓库。
- 修改 `map.md` / `tag.md` 格式约定时，同步更新 `references/map.example.md` 与 `references/tag.example.md`。

## 本地验证

确认 `SKILL.md` YAML frontmatter 合法，且 `references/map.example.md`、`references/tag.example.md` 与正文说明保持一致即可。
