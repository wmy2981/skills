# AGENTS.md — plain-print-pdf

## 类型与结构

- **类型**：纯指导类 Skill（无 `scripts/`、`references/`）
- **目录结构**：
  - `SKILL.md`：黑白朴素打印 PDF 的色彩、版式、元素表达、分页与自检规范

## 开发约定

- frontmatter 中的 `disable-model-invocation: true` 为刻意设计，确保仅在用户显式调用时生效，维护时勿误删。
- 规范保持工具无关（使用自然语言描述排版原则），不绑定特定 PDF 生成引擎（如 WeasyPrint、Typst、LaTeX 等）。

## 本地验证

确认 `SKILL.md` YAML frontmatter 合法、`name` 与目录名一致，并通过 `npx skills add . --list` 确认可正常发现。
