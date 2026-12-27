# AGENTS.md — freshrss

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：全部子命令用法与订阅推荐工作流
  - `scripts/freshrss.py`：单文件 GReader API CLI 客户端
  - `scripts/.env.example`：环境变量模板（`FRESHRSS_URL`、`FRESHRSS_API_USER`、`FRESHRSS_API_PASSWORD`）
  - `references/api_doc.md`：FreshRSS GReader API 参考文档

## 开发约定

- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`。
- 每次调用实时获取 Auth Token，不落盘缓存凭证；全部命令输出 JSON 便于 Agent 解析。
- GReader API 无原生全文搜索，`search` 为客户端侧拉取后过滤；修改默认扫描上限时注意控制请求耗时。

## 本地验证

```bash
python -m py_compile skills/freshrss/scripts/freshrss.py
python skills/freshrss/scripts/freshrss.py --help
```
