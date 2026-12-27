# freshrss

自托管 FreshRSS 阅读器管理技能，通过 Google Reader 兼容 API（GReader）读取文章、搜索历史内容、管理订阅源与分类，以及标记已读/收藏。

## 安装

```bash
npx skills add wmy2981/skills -s freshrss
```

## 环境准备

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 说明 |
|--------|------|
| `FRESHRSS_URL` | FreshRSS 实例地址（如 `http://127.0.0.1:1180`） |
| `FRESHRSS_API_USER` | API 用户名 |
| `FRESHRSS_API_PASSWORD` | API 密码 |

## 使用示例

```bash
# 查看最新 / 未读 / 收藏文章（-v 附带摘要）
python scripts/freshrss.py recent --count 10 -v
python scripts/freshrss.py unread --count 20
python scripts/freshrss.py starred --count 20

# 按订阅源或分类查看
python scripts/freshrss.py feed --url "https://example.com/rss" --count 10
python scripts/freshrss.py category --name "Technology" --count 15

# 搜索（--deep 含正文）
python scripts/freshrss.py search -k "keyword" --deep --batch 500

# 订阅与状态管理
python scripts/freshrss.py list-feeds
python scripts/freshrss.py list-categories
python scripts/freshrss.py unread-count
python scripts/freshrss.py add-feed --url "https://example.com/feed.xml" --category "News"
python scripts/freshrss.py mark-read --item-id "tag:google.com,2005:reader/item/..."
python scripts/freshrss.py star --item-id "tag:google.com,2005:reader/item/..."
```
