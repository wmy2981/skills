# deepseek-balance

查询 DeepSeek 开放平台账户余额的轻量技能。

## 安装

```bash
npx skills add wmy2981/skills -s deepseek-balance
```

## 环境准备

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 说明 |
|--------|------|
| `DEEPSEEK_APIKEY` | DeepSeek 开放平台 API Key |

## 使用示例

```bash
python scripts/check_balance.py
```

脚本直接输出 DeepSeek 余额接口的原始 JSON（包含 `is_available`、`currency`、`total_balance`、`granted_balance`、`topped_up_balance`）。在对话中直接询问“DeepSeek 余额”“查一下额度”即可触发。
