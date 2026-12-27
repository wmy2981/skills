# AGENTS.md

本仓库是一个遵循 **Vercel Skills（`npx skills` / Agent Skills）** 规范的个人 Agent Skills 集合。

## 目录结构

```text
.
├── AGENTS.md                   # 本文件：仓库级开发约定
├── README.md                   # 技能总索引（指向各 skill 的 README.md）
└── skills/
    └── <skill-name>/
        ├── SKILL.md            # 必填：Agent 触发元数据与执行指令
        ├── README.md           # 用户文档（安装、配置、用法）
        ├── AGENTS.md           # 子项目开发文档（架构、约定、验证方式）
        ├── scripts/            # 可选：脚本类 skill 的可执行脚本与 .env.example
        ├── references/         # 可选：按需加载的参考文档、接口文档或配置模板
        └── assets/             # 可选：静态资源（样式表、素材等）
```

## Skill 类型与适配

仓库包含两类 Skill，按需选用对应规范，不为纯指导类 skill 套用脚本流程。

### 1. 纯指导类 Skill（无 `scripts/`）

适用于方法论、格式提取规则、工作流约束、MCP 协作规范等（如 `grill`、`gaozhong-english-answer-parser`、`personal-siyuan-standards`）。

- 目录仅需 `SKILL.md`、`README.md`、`AGENTS.md`（以及可选的 `references/`）。
- 重点打磨触发描述（`description`）、规则边界、步骤编排与输出模板。
- 无需创建 `scripts/`、`.env.example`，也无需脚本语法或 `--help` 冒烟测试。
- 若存在用户个性化配置（如规则表、映射表），仍存放于 `~/.wmyskills/<skill-name>/`，并在 `references/` 中提供模板。

### 2. 脚本/工具类 Skill（含 `scripts/`）

适用于封装外部 API、本地服务、CLI 工具或文件处理流水线。脚本支持 **Python** 或 **TypeScript（Bun）**，同一 skill 内保持单一语言。

- **环境变量加载优先级**：优先加载局部 `scripts/.env`，再加载全局共享 `~/.wmyskills/.env`（先加载者生效，不覆盖已有值）。需要环境变量时提供 `scripts/.env.example` 模板。引导用户配置时，在 `~/.wmyskills/.env` 中增量写入，禁止直接覆盖已有文件。
  - Python：
    ```python
    load_dotenv(dotenv_path=Path(__file__).parent / ".env")
    load_dotenv(dotenv_path=Path.home() / ".wmyskills" / ".env")
    ```
  - TypeScript（Bun）：
    ```typescript
    import * as dotenv from "dotenv";
    import os from "node:os";
    import path from "node:path";

    dotenv.config({ path: path.join(import.meta.dirname, ".env") });
    dotenv.config({ path: path.join(os.homedir(), ".wmyskills", ".env") });
    ```
- **`--help` 独立可用**：先解析参数再校验环境变量，确保未配置密钥时 `--help` 正常退出。
- **Windows UTF-8 输出**：可能输出非 ASCII 字符时确保控制台编码正确：
  - Python：`sys.stdout.reconfigure(encoding="utf-8", errors="replace")`（及 `stderr`），Windows 可按需执行 `chcp 65001`。
  - TypeScript（Bun）：Windows 下按需 `execSync("chcp 65001", { stdio: "ignore" })`。
- **运行时数据隔离**：配置、缓存、模板副本及生成产物统一放在 `~/.wmyskills/<skill-name>/`，禁止写入 skill 目录或仓库内。

## 编写规范

### 语言选择

不再强制纯英文。`SKILL.md`、脚本输出、用户文档与开发文档均可按实际场景使用中文或英文（或中英混合触发词），保持单个 skill 内风格一致、表达清晰即可。

### `SKILL.md`

- 必须包含合法的 YAML frontmatter：
  - `name`（必填）：小写字母、数字与连字符，必须与目录名完全一致。
  - `description`（必填）：简洁说明功能与触发时机（不超过 1024 字符）。
  - `metadata.skill_version`（必填）：SemVer 版本号字符串（如 `"1.0.0"`）。每个加入仓库的 skill 都必须具备版本号，且对 skill 内容做变更时同步递增版本号，以配合 `npx skills update` 追踪更新（注意勿误缩进到 `description: >-` 块内）。
- 正文保持精炼（建议控制在 500 行内），大篇幅接口说明、提示词模板或样例放入 `references/` 按需读取。
- 脚本类 skill 建议在靠前位置声明**直接执行原则**：直接运行命令，出错后再排查依赖或配置，避免无意义的前置检查。

### 文档配套

每个 skill 目录下维护三份文档，职责分离：

| 文档 | 面向读者 | 内容重点 |
|------|----------|----------|
| `SKILL.md` | Agent | 触发条件、执行规则、命令与边界约束 |
| `README.md` | 用户 | 简介、`npx skills` 安装命令、配置步骤与常用示例 |
| `AGENTS.md` | 开发者 / Agent | 目录结构、Skill 类型、设计要点、运行时数据与本地验证命令 |

## 轻量开发流程

1. 在 `skills/<skill-name>/` 中新增或修改 skill 内容，确保 `SKILL.md` 的 `metadata.skill_version` 已设置或按 SemVer 递增。
2. 同步维护子项目的 `README.md` 与 `AGENTS.md`；增删 skill 时更新根目录 `README.md` 索引表。
3. 按类型执行最小必要验证：
   - **发现检查**（结构变更时）：`npx skills add . --list`
   - **Python 脚本**：`python -m py_compile skills/<name>/scripts/*.py` 与 `--help` 冒烟测试
   - **TypeScript 脚本**：在脚本目录运行 `bunx tsc --noEmit` 与 `bun run <entry>.ts --help`
   - **纯指导类 skill**：确认 `SKILL.md` frontmatter 合法、引用的 `references/` 路径存在即可
4. 按 Conventional Commits 格式提交：`type(scope): description`。
