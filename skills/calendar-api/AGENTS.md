# AGENTS.md — calendar-api

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：Agent 触发词、字段分类与语言匹配规则
  - `scripts/getzdday.py`：CLI 主入口，调用接口盒子 API 并格式化输出
  - `scripts/.env.example`：环境变量模板（`JKHZ_ID`、`JKHZ_KEY`）
  - `references/api_doc.md`：接口盒子万年历 API 字段说明

## 开发约定

- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`。
- 日期默认按 `Asia/Shanghai` 计算（依赖 `tzdata` 兼容 Windows）。
- 脚本需保持 `--help` 无需环境变量即可运行，并确保 Windows 控制台 UTF-8 输出。
- 输出展示应与用户提问语言保持一致。

## 本地验证

```bash
python -m py_compile skills/calendar-api/scripts/getzdday.py
python skills/calendar-api/scripts/getzdday.py --help
```
