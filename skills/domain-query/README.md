# domain-query

域名信息一键查询技能，基于 [接口盒子 API](https://apihz.cn) 同时查询域名的 ICP 备案与 WHOIS 注册信息。

## 安装

```bash
npx skills add wmy2981/skills -s domain-query
```

## 环境准备

### 依赖

```bash
pip install python-dotenv
```

### 环境变量

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 说明 |
|--------|------|
| `JKHZ_ID` | 接口盒子用户 ID |
| `JKHZ_KEY` | 接口盒子 API Key |

## 使用示例

```bash
# 同时查询 ICP 备案与 WHOIS
python scripts/domain_query.py example.com

# WHOIS 实时查询（跳过缓存）
python scripts/domain_query.py example.com --live

# 仅查单项
python scripts/domain_query.py example.com --only icp
python scripts/domain_query.py example.com --only whois

# 输出原始 JSON
python scripts/domain_query.py example.com --json
```
