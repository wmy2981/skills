# AGENTS.md — domain-query

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：触发词、参数说明与查询项定义
  - `scripts/domain_query.py`：ICP + WHOIS 聚合查询脚本
  - `scripts/.env.example`：环境变量模板（`JKHZ_ID`、`JKHZ_KEY`）
  - `references/icp_api_doc.md`、`references/whoisall_api_doc.md`：上游接口文档

## 开发约定

- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`。
- 默认同时查询 ICP 与 WHOIS，WHOIS 默认走缓存模式，`--live` 强制实时查询。
- 保持 `--help` 无需环境变量可用，确保 Windows UTF-8 输出。

## 本地验证

```bash
python -m py_compile skills/domain-query/scripts/domain_query.py
python skills/domain-query/scripts/domain_query.py --help
```
