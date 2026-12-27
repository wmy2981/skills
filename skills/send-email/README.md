# send-email

SMTP 邮件发送技能，支持纯文本、内联 HTML、文件模板 HTML、多附件以及基于本地通讯录（`contacts.yaml`）的按姓名收件人解析。

## 安装

```bash
npx skills add wmy2981/skills -s send-email
```

## 环境准备

仅依赖 Python 标准库（可选安装 `python-dotenv` 自动加载 `.env`）。

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `EMAIL_HOST` | — | SMTP 服务器地址 |
| `EMAIL_PORT` | `465` | SMTP SSL 端口（暂不支持 587 STARTTLS） |
| `EMAIL_USER` | — | 发件邮箱账号 |
| `EMAIL_AUTH` | — | SMTP 密码或应用授权码 |
| `EMAIL_NAME` | `Agent` | 发件人显示名称 |

### 运行时目录与通讯录

- `~/.wmyskills/send-email/templates/`：只读 HTML 模板目录
- `~/.wmyskills/send-email/msg/`：`--file` 模式专用待发 HTML 存放目录
- `~/.wmyskills/send-email/contacts.yaml`（可选）：姓名到邮箱映射表（`姓名: email@example.com`）

## 使用示例

```bash
# 纯文本邮件
python scripts/send.py user@example.com "主题" --text "正文内容"

# 简短内联 HTML
python scripts/send.py user@example.com "告警" --html "<b>服务异常</b>"

# 从文件发送复杂 HTML 并附带附件
python scripts/send.py user@example.com "周报" --file ~/.wmyskills/send-email/msg/report.html report.pdf
```
