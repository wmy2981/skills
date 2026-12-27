# AGENTS.md — gotify

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：子命令文档、Token 角色区分与排错表
  - `scripts/gotify_client.py`：Gotify REST API v2.0.2 & WebSocket CLI 客户端
  - `scripts/.env.example`：环境变量模板（`GOTIFY_URL`、`GOTIFY_CLIENT_TOKEN`、`GOTIFY_APP_TOKEN`）
  - `references/api_doc_spec.json`：Gotify OpenAPI 规范文件

## 开发约定

- 严格区分 `GOTIFY_APP_TOKEN`（仅用于 `/message` 发消息）与 `GOTIFY_CLIENT_TOKEN`（其余管理接口），并支持通过 `--token` 临时覆盖。
- 核心 REST 调用保持仅依赖标准库，`websocket-client` 仅在调用 `ws-subscribe` 时按需导入。
- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`。

## 本地验证

```bash
python -m py_compile skills/gotify/scripts/gotify_client.py
python skills/gotify/scripts/gotify_client.py --help
```
