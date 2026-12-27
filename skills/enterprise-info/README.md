# enterprise-info

中国企业工商注册信息查询技能，基于 [接口盒子 API](https://apihz.cn)，支持按完整企业名称或 18 位统一社会信用代码查询工商登记信息。

## 安装

```bash
npx skills add wmy2981/skills -s enterprise-info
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
python scripts/query.py "企业完整名称"
python scripts/query.py "91440101MA5XXXXXXX"
```

成功时输出结构化关键字段（法定代表人、注册资本、成立日期、经营状态、注册地址、经营范围、股东信息等），失败时输出错误原因。
