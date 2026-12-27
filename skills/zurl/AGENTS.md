# AGENTS.md — zurl

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：核心业务规则、命令参数、接口清单与输出格式
  - `scripts/zurl_api.py`：Zurl REST API CLI 客户端
  - `scripts/.env.example`：环境变量模板（`ZURL_APIURL`、`ZURL_TOKEN`、`ZURL_DISPLAY_URLS`）
  - `references/openapi.json`：Zurl OpenAPI 接口定义

## 开发约定

- `ZURL_APIURL` 必须来自环境变量，严禁硬编码服务地址。
- 新建短链时标题默认留空让服务端自动抓取；`shorten`/`update`/`list`/`search` 返回 JSON 中附加基于 `ZURL_DISPLAY_URLS` 拼接的 `short_links` 列表。
- `delete-batch` 接收短码并自动跨页反查数据库 ID 后批量删除。
- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`。

## 本地验证

```bash
python -m py_compile skills/zurl/scripts/zurl_api.py
python skills/zurl/scripts/zurl_api.py --help
```
