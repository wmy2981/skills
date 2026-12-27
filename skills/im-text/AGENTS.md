# AGENTS.md — im-text

## 类型与结构

- **类型**：纯指导类 Skill（无 `scripts/`、`references/`）
- **目录结构**：
  - `SKILL.md`：IM 纯文本消息整理步骤、排版禁令、边界情况与常见陷阱

## 开发约定

- 本 skill 完全由 `SKILL.md` 驱动，维护时保持“零 Markdown 残留、不做额外人性化润色、独立 `text` 代码块输出”的核心约束一致。
- 修改规则或步骤时同步按 SemVer 递增 `SKILL.md` frontmatter 中的 `metadata.skill_version`。

## 本地验证

确认 `SKILL.md` YAML frontmatter 合法、`name` 与目录名一致，并通过 `npx skills add . --list` 确认可正常发现。
