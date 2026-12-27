# AGENTS.md — enterprise-info

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：触发词、输出字段表与错误处理说明
  - `scripts/query.py`：工商信息查询脚本
  - `scripts/.env.example`：环境变量模板（`JKHZ_ID`、`JKHZ_KEY`）
  - `references/api_doc.md`：接口盒子企业信息 API 文档

## 开发约定

- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`。
- 兼容企业全称与 18 位统一社会信用代码两种输入；接口返回 `code=400` 或网络异常时输出明确错误提示。
- 保持 `--help` 无需环境变量可用，确保 Windows UTF-8 输出。

## 本地验证

```bash
python -m py_compile skills/enterprise-info/scripts/query.py
python skills/enterprise-info/scripts/query.py --help
```
