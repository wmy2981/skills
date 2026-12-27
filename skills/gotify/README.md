# gotify

自托管 [Gotify](https://gotify.net/) 推送通知与服务管理技能，通过 REST API 发送消息、管理应用（App）和客户端（Client）、查看/批量清理历史消息、启停插件、检查服务健康状态及实时订阅 WebSocket 推送。

## 安装

```bash
npx skills add wmy2981/skills -s gotify
```

## 环境准备

### 依赖

核心功能仅依赖 Python 标准库；仅在使用 `ws-subscribe` 实时订阅时需要：

```bash
pip install websocket-client
```

### 环境变量

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 说明 |
|--------|------|
| `GOTIFY_URL` | Gotify 服务地址（如 `https://gotify.example.com`） |
| `GOTIFY_CLIENT_TOKEN` | Client Token（管理应用/客户端/消息/插件） |
| `GOTIFY_APP_TOKEN` | App Token（发送推送消息） |

## 使用示例

```bash
# 发送通知
python scripts/gotify_client.py send -t "构建完成" -m "部署已成功" -p 5

# 查看最近消息 / 批量删除旧消息
python scripts/gotify_client.py list-messages --limit 30
python scripts/gotify_client.py delete-messages --before 500

# 管理应用与客户端
python scripts/gotify_client.py list-apps
python scripts/gotify_client.py create-app --name "Backup Bot"
python scripts/gotify_client.py list-clients

# 服务状态与实时订阅
python scripts/gotify_client.py health
python scripts/gotify_client.py ws-subscribe
```
