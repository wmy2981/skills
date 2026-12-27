# AGENTS.md — chinese-poetry-api

## 类型与结构

- **类型**：TypeScript（Bun）脚本类 Skill
- **目录结构**：
  - `SKILL.md`：端点映射表、参数规则与使用示例
  - `scripts/main.ts`：CLI 主入口，封装全部 REST 端点
  - `scripts/package.json`、`scripts/tsconfig.json`：Bun 依赖与类型检查配置
  - `scripts/.env.example`：环境变量模板（`POETRY_API_URL`）

## 开发约定

- 输出直接透传服务端原始 JSON，不做二次改写；非 2xx 响应向 `stderr` 输出错误并以状态码 `1` 退出。
- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`；`POETRY_API_URL` 需为完整 API 基址，代码不额外拼接前缀。
- `--char`（飞花令）仅允许单字且只能与 `--lang` 组合；非法参数应在发请求前拦截。
- Windows 下保留 `chcp 65001` 以避免控制台中文乱码。

## 本地验证

```bash
cd skills/chinese-poetry-api/scripts
bun install
bunx tsc --noEmit
bun run main.ts --help
```
