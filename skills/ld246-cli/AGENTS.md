# AGENTS.md — ld246-cli

## 类型与结构

- **类型**：纯指导类 Skill（无 `scripts/`，驱动外部 Go CLI `ld246`）
- **上游项目**：`https://github.com/88250/ld246-cli`（当前对齐版本 `v0.4.0`）
- **目录结构**：
  - `SKILL.md`：核心触发描述、直接执行原则、安装/配置/高频调用与写操作安全红线
  - `README.md`：用户安装、令牌配置与使用示例
  - `references/install-and-config.md`：全平台预编译下载、SHA-256 校验、Go 源码编译与双平台环境变量读取机制
  - `references/commands.md`：全部子命令参数、URL 解析规则、JSON 输出字段与常见报错处理

## 设计要点与维护约定

- **精准对齐上游实现**：命令名、标志、互斥限制、文件大小/数量上限、Windows 注册表环境变量读取顺序等均以上游 Go 源码为准，严禁写入上游不存在的选项（例如 `--dry-run`、自动读取 `.env` 等）。
- **渐进披露**：保持 `SKILL.md` 精炼（控制在 200 行以内），将分平台安装命令、完整参数矩阵、JSON schema 和排错表留在 `references/` 中按需加载。
- **写操作安全**：因为 `ld246` 无 `--dry-run` 模式，维护时必须保留“写前确认”“编辑前先拉原文”“提交结果不明禁止重发”“附件公开可见提醒”以及“禁止正文直接使用站外图片链接、须先上传目标站点图床”五项约束。
- **版本更新**：上游发布新版本新增命令或变更限制时，同步更新 `SKILL.md` 与 `references/`，并按 SemVer 递增 `SKILL.md` frontmatter 中的 `metadata.skill_version`。

## 本地验证

1. 确认 `SKILL.md` YAML frontmatter 合法、`name` 与目录名 `ld246-cli` 一致且包含 `metadata.skill_version`。
2. 确认 `SKILL.md` 和 `README.md` 中引用的 `references/` 路径均存在。
3. 在仓库根目录执行 `npx skills add . --list` 确认 `ld246-cli` 可被正常发现。
