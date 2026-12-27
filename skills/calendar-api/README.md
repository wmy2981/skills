# calendar-api

中国传统万年历与黄历查询技能，基于 [接口盒子 API](https://apihz.cn)（API ID: 278），可查询任意日期的公历、农历、干支、节气、宜忌、生肖、星座、神煞、星宿、彭祖百忌及佛道历等信息。

## 安装

```bash
npx skills add wmy2981/skills -s calendar-api
```

## 环境准备

### 依赖

```bash
pip install python-dotenv tzdata
```

### 环境变量

参考 `scripts/.env.example`，在共享配置文件 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 说明 |
|--------|------|
| `JKHZ_ID` | 接口盒子用户 ID |
| `JKHZ_KEY` | 接口盒子 API Key |

## 使用示例

```bash
# 查询今天（默认 Asia/Shanghai 时区）
python scripts/getzdday.py

# 查询指定日期（支持 1800 年至明年）
python scripts/getzdday.py 2025-06-05

# 输出原始 JSON（调试用）
python scripts/getzdday.py 2025-06-05 --json
```

在对话中直接询问“今天农历几号”“今天宜忌”“今天什么节气”等即可自动触发。
