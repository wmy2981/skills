# zurl

[Zurl](https://github.com/zurl) 短链接服务管理技能，支持创建、更新、按字段编辑、单个/批量删除、分页列表、关键词搜索以及网页标题/描述元数据抓取。

## 安装

```bash
npx skills add wmy2981/skills -s zurl
```

## 环境准备

### 依赖

```bash
pip install python-dotenv
```

### 环境变量

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 必填 | 说明 |
|--------|------|------|
| `ZURL_APIURL` | 是 | Zurl API 基础地址（如 `http://192.168.1.100:3088`） |
| `ZURL_TOKEN` | 按需 | API 认证 Token（服务端开启鉴权时必填） |
| `ZURL_DISPLAY_URLS` | 否 | 逗号分隔的展示域名列表，默认回退为 `ZURL_APIURL` |

## 使用示例

```bash
# 生成短链接（省略短码自动生成 4 位随机码，省略标题由服务端自动抓取）
python scripts/zurl_api.py shorten "https://example.com/very-long-url"

# 按字段增量编辑
python scripts/zurl_api.py edit 12 -o title="新标题" -o ttl_days=30

# 列表与搜索
python scripts/zurl_api.py list 1 20
python scripts/zurl_api.py search "keyword" all

# 删除与批量删除（按短码）
python scripts/zurl_api.py delete abc1
python scripts/zurl_api.py delete-batch abc1,abc2,abc3

# 获取目标网页元数据
python scripts/zurl_api.py metadata "https://example.com"
```
