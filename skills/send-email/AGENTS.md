# AGENTS.md — send-email

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：发送模式、文件存放硬性规则、通讯录查表规则与安全红线
  - `scripts/send.py`：SMTP SSL 发信脚本（位置参数，不使用 `argparse`）
  - `scripts/.env.example`：SMTP 环境变量模板

## 开发约定

- **安全红线**：严禁读取或展示 `scripts/.env` 与 `~/.wmyskills/.env` 内容。
- **单向发信约束**：邮件正文禁止引导收件人“直接回复本邮件”。
- **运行时路径隔离**：`--file` 模式的 HTML 文件统一存放在 `~/.wmyskills/send-email/msg/`，不得写入仓库或临时目录。
- `send.py` 采用固定位置参数（`<to> <subject> <mode> <body> [attachment...]`），对 `\n`/`\t` 等转义序列使用正则解码以避免中文乱码。

## 本地验证

```bash
python -m py_compile skills/send-email/scripts/send.py
python skills/send-email/scripts/send.py
```
