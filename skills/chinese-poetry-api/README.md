# chinese-poetry-api

中国古诗词查询技能，封装 [chinese-poetry-api](https://github.com/palemoky/chinese-poetry-api) REST 服务，支持 37 万+ 唐诗、宋词、元曲检索、作者/朝代/体裁查询、全文搜索及飞花令随机抽诗。

## 安装

```bash
npx skills add wmy2981/skills -s chinese-poetry-api
```

## 环境准备

### 运行时与依赖

- [Bun](https://bun.sh) `>= 1.0`
- 在 `scripts/` 目录安装依赖：

```bash
cd scripts && bun install
```

### 环境变量

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中配置：

| 变量名 | 说明 |
|--------|------|
| `POETRY_API_URL` | API 完整基础地址（默认回退到上游测试实例 `https://poetry.palemoky.com/api`，正式使用建议自建） |

本地快速启动自建实例：

```bash
docker run -d -p 1279:1279 palemoky/chinese-poetry-api:latest
```

## 使用示例

```bash
bun run scripts/main.ts health
bun run scripts/main.ts stats
bun run scripts/main.ts poems --author 李白 --page 1 --page-size 10
bun run scripts/main.ts search --q 明月光 --type content
bun run scripts/main.ts random --author 李白 --type 五言绝句
bun run scripts/main.ts random --char 春
```

所有命令均支持 `--lang zh-Hans|zh-Hant` 切换简繁体。
