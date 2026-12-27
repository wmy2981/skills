# ld246-cli

为 [88250/ld246-cli](https://github.com/88250/ld246-cli) 编写的 Agent Skill，覆盖工具安装与升级、链滴/流云双站点令牌配置，以及帖子、回帖、楼中楼与附件读写的全链路调用规范。

## 安装 Skill

```bash
npx skills add wmy2981/skills -s ld246-cli
```

## 前置准备

本 skill 为**纯指导类 Skill**，通过调用系统中的 `ld246` 命令行工具完成操作。

### 1. 安装 `ld246` CLI

从 [88250/ld246-cli Releases](https://github.com/88250/ld246-cli/releases/latest) 下载对应系统的预编译压缩包，解压后放入 `PATH` 目录，运行 `ld246 --version` 确认安装；或在已安装 Go 1.25+ 的环境下通过源码安装：

```bash
go install github.com/88250/ld246-cli@latest
```

### 2. 配置 API Token

按所用站点配置对应的环境变量（两站独立，只配需要使用的站点即可）：

| 站点 | 环境变量 | 获取地址 |
|------|----------|----------|
| 链滴（`ld246.com`） | `LD_TOKEN` | https://ld246.com/settings/account |
| 流云（`liuyun.io`） | `LIUYUN_TOKEN` | https://liuyun.io/settings/account |

配置完成后验证登录态：

```bash
ld246 auth status
ld246 --site liuyun auth status
```

## 常用示例

触发场景示例：

- “帮我安装并配置 `ld246` 命令行工具，验证一下链滴登录状态”
- “用 `ld246` 完整阅读这篇链滴帖子和所有评论：`https://ld246.com/article/1663073488381`”
- “把这篇流云帖子里的所有附件下载到 `./attachments` 目录”
- “帮我起草回复并在我确认后通过 `ld246` 回复这条回帖，附带 `screenshot.png`”

## 参考文档

- [安装、升级与令牌配置指南](references/install-and-config.md)
- [完整命令、JSON 输出与排错参考](references/commands.md)
