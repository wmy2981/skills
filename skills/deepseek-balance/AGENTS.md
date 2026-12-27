# AGENTS.md — deepseek-balance

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：触发词、字段说明与回答约束（只汇报余额，不主动估算 token 换算）
  - `scripts/check_balance.py`：余额查询脚本
  - `scripts/.env.example`：环境变量模板（`DEEPSEEK_APIKEY`）
  - `references/output_example.json`：返回 JSON 示例

## 开发约定

- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`。
- 输出紧凑原始 JSON，缺失密钥或网络异常时返回 `{"error": "..."}` 结构。
- 修改字段说明时同步核对 `references/output_example.json`。

## 本地验证

```bash
python -m py_compile skills/deepseek-balance/scripts/check_balance.py
python skills/deepseek-balance/scripts/check_balance.py --help
```
