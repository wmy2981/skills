# AGENTS.md — linkgo

## 类型与结构

- **类型**：Python 脚本类 Skill（零第三方依赖）
- **目录结构**：
  - `SKILL.md`：子命令、卡片字段、变量替换语法与风险提示
  - `scripts/linkgo.py`：LinkGo v3 HTTP API 客户端
  - `scripts/.env.example`：环境变量模板（`LINKGO_HOST`、`LINKGO_PASSWORD`）
  - `references/api_doc.md`：LinkGo v3 完整接口与前端变量说明

## 开发约定

- 保持仅使用 Python 标准库（`urllib` 等），不引入外部依赖。
- `edit` 为增量合并更新；卡片 `id` 仅允许字母数字且创建后不可变。
- `reset-password` 仅限服务端本机 `127.0.0.1` 调用；修改或重置密码后需提醒用户更新 `LINKGO_PASSWORD`。

## 本地验证

```bash
python -m py_compile skills/linkgo/scripts/linkgo.py
python skills/linkgo/scripts/linkgo.py --help
```
