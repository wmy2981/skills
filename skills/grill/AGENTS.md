# AGENTS.md — grill

## 类型与结构

- **类型**：纯指导类 Skill（无 `scripts/`、`references/`）
- **目录结构**：
  - `SKILL.md`：核心交互协议（设计树、前沿推进、提问工具优先、事实自查与终止条件）

## 开发约定

- 本 skill 完全由 `SKILL.md` 驱动，保持措辞紧凑、指令无歧义，不堆砌冗余示例。
- 提问工具名称保持跨 Agent 兼容（如 `ask_user_question` / `AskUserQuestion` 等交互式提问工具），不绑定单一客户端。

## 本地验证

确认 `SKILL.md` YAML frontmatter 合法、正文规则自洽即可。
