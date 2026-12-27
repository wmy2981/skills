---
name: ld246-cli
description: 使用 Go 命令行工具 ld246（88250/ld246-cli）操作链滴（ld246.com）和流云（liuyun.io），覆盖安装升级、令牌配置与全链路调用（登录检查、阅读帖子/回帖/楼中楼、发表与编辑、上传和下载附件）。当用户提到 ld246、ld246-cli、链滴、流云（liuyun.io）讨论链接，或需要安装配置 ld246、读写两站帖子评论及收发附件时触发。
metadata:
  skill_version: "1.1.0"
---

# ld246-cli

使用 [88250/ld246-cli](https://github.com/88250/ld246-cli)（可执行命令 `ld246`）在命令行中读写 **链滴（`ld246.com`）** 和 **流云（`liuyun.io`）** 的帖子、回帖、楼中楼评论以及附件。默认以 Markdown 读写，支持直接粘贴两站完整 HTTPS 链接。

## 直接执行原则

先直接运行目标 `ld246` 命令（或 `ld246 --version` / `ld246 auth status`）；仅在命令不存在、版本过旧或报缺少令牌环境变量时，再进入对应的安装或配置流程，不要做无意义的前置环境巡检。

## 1. 安装与升级

未找到 `ld246` 命令，或用户要求安装/升级时：

- **首选预编译二进制（无需 Go）**：从 `https://github.com/88250/ld246-cli/releases/latest` 下载对应系统与架构的压缩包（`windows`/`darwin`/`linux` × `amd64`/`arm64`），核对 `SHA256SUMS`，解压后将 `ld246.exe`（Windows）或 `ld246`（macOS/Linux）加入 `PATH`。
- **备选源码编译（需 Go 1.25+）**：运行 `go install github.com/88250/ld246-cli@latest`，或克隆仓库后 `go build` 到 `GOBIN` / `GOPATH/bin`。
- **验收**：运行 `ld246 --version` 确认可用。

完整的分平台下载、SHA-256 校验与源码编译命令见 [references/install-and-config.md](references/install-and-config.md)。

## 2. 站点与令牌配置

两站令牌完全独立，缺失时不会回退到另一站点：

| 站点 | `--site` 值 | 环境变量 | 令牌获取页面 |
|------|-------------|----------|--------------|
| 链滴（默认） | `ld246` | `LD_TOKEN` | `https://ld246.com/settings/account` |
| 流云 | `liuyun` | `LIUYUN_TOKEN` | `https://liuyun.io/settings/account` |

- **读取机制**：
  - **Windows**：`ld246` 依次读取当前进程环境变量、注册表用户环境变量（`HKCU\Environment`）和系统环境变量。写入用户环境变量后通常无需重启终端即可被 `ld246` 读取。
  - **macOS / Linux**：仅读取当前进程环境变量，不会自动读取 `.env` 或配置文件。需在 shell 配置文件（如 `~/.zshrc`、`~/.bashrc`）中 `export` 或在会话中注入。
- **验证登录**：
  ```bash
  ld246 auth status                  # 链滴
  ld246 --site liuyun auth status    # 流云
  ```
- **凭证安全**：切勿将令牌写进命令参数、仓库文件或脚本中，也不要在回复里回显或复述用户的明文令牌。若未配置令牌，引导用户在本地自行设置对应环境变量，再执行 `auth status` 验证。
- **无需令牌的操作**：仅 `ld246 download <URL>`、`ld246 --version`、`ld246 --help` 无需令牌；所有阅读、上传和写操作均要求已配置对应站点令牌。

详细配置指引与排错见 [references/install-and-config.md](references/install-and-config.md)。

## 3. 站点识别与目标参数规则

- **优先传带引号的完整 HTTPS 链接**：工具会自动识别站点（`ld246.com` / `liuyun.io`）并校验 ID 与层级关系；含 `#` 或 `?` 的链接务必用双引号包裹，避免被 shell 解析。
- **仅有数字 ID 或无链接时**：默认操作链滴（`--site ld246`）；操作流云（如 `article create`、`upload`、`auth status` 或传纯数字 ID）必须显式加 `--site liuyun`。
- **冲突保护**：显式传入的 `--site` 与链接域名不一致时，命令会在发请求前直接报错退出。
- **程序化解析**：需要结构化数据时附加全局参数 `--json`（输出精简单行 JSON，不转义 HTML）。

## 4. 高频调用速查

### 阅读帖子与讨论

```bash
ld246 article view "<帖子URL>" --all             # 阅读帖子及全部回帖与楼中楼
ld246 article view "<帖子URL>" --comments        # 仅含第一页讨论
ld246 article view "<帖子URL>" --page 2          # 指定讨论页码
ld246 article view "<帖子URL>" --raw             # 仅输出正文（编辑前拉原文推荐）
ld246 article view "<帖子URL>" --all --json      # JSON 输出
ld246 comment view "<回帖URL或ID>"               # 查看单条回帖
ld246 comment2 view "<楼中楼URL或ID>"            # 查看单条楼中楼评论
```

- 互斥限制：`--page` 与 `--all` 互斥；`--raw` 不能与 `--json`、`--comments`、`--page`、`--all` 同用。
- 默认返回 Markdown，仅在明确需要 HTML 时加 `--html`。

### 下载附件

```bash
ld246 download "<附件URL>" -o demo.gif
ld246 article view "<帖子URL>" --all --download-dir ./attachments
```

- 仅下载两站官方 HTTPS 附件（不带令牌、不跟随重定向），批量下载自动去重并跳过外站链接和代码示例。
- 同名文件自动追加 `-1`、`-2` 后缀，不覆盖已有文件；单文件上限 64 MiB，每批最多 100 个且合计不超过 512 MiB。

### 上传附件（图片必须使用本站图床）

```bash
ld246 upload screenshot.png another.png
ld246 --site liuyun upload --file demo.zip --file logs.7z
```

- **禁止正文直接使用站外图片链接**：链滴（`ld246.com`）禁止在正文中直接引用第三方/站外图床 URL（防盗链与裂图限制），且 CLI 通过 API 提交不会触发网页端编辑器的自动外链转存。正文配图必须先上传至目标站点图床：
  - 图片需插在正文指定位置：先确保图片在本地（若是外链图片需先下载），执行 `ld246 upload <图片路径>`（流云加 `--site liuyun`）获取本站图床 Markdown 后写入正文；
  - 图片只需附在正文末尾：发帖/回帖/编辑时直接传 `--image <本地图片路径>`，由 CLI 自动上传并追加。
- 位置参数按图片处理（校验 `image/*`，输出 `![name](url)`）；`--file` 按普通下载文件处理（输出 `[name](url)`），可重复使用。
- 单文件上限 32 MiB，单次合计上限 64 MiB；日志/源码等扩展名受站点限制时建议先打包为 `.zip`。上传后会自动校验图片格式或文件 SHA-256。

### 发表与编辑

```bash
ld246 article create --title "标题" --tags "标签1,标签2" -F post.md
ld246 article edit <帖子ID或URL> -F revised.md
ld246 comment create <帖子ID或URL> -F reply.md
ld246 comment reply <回帖ID或URL> -F reply.md --image shot.png --file demo.zip
ld246 comment edit <回帖ID或URL> -F revised.md
ld246 comment2 create <回帖ID或URL> -b "楼中楼评论"
ld246 comment2 edit <评论ID或URL> -b "修改后的楼中楼评论"
```

- **正文传入**：短文本可用 `-b`；多行或包含反引号、引号、特殊字符的 Markdown（尤其在 Windows PowerShell 下）优先写入 UTF-8 文件后用 `-F FILE` 传入（`-F -` 读标准输入，上限 1 MiB）。`-b` 与 `-F` 互斥。
- **发帖/回帖带附件**：`article` 和 `comment` 的 `create`/`edit`/`reply` 均支持重复和混用 `--image FILE` 与 `--file FILE`，按参数顺序追加到 Markdown 正文末尾。`comment2` 和 `--html` 不支持 `--image`/`--file`。
- **回帖 vs 楼中楼**：`comment create` 回复主帖；`comment reply` 发一条引用目标回帖的新回帖；`comment2 create` 发在回帖下的楼中楼评论（服务端会将换行转为空格，排版能力有限）。

完整命令矩阵、URL 锚点规则、JSON 字段定义与报错排错见 [references/commands.md](references/commands.md)。

## 5. 安全边界与防重发规范

1. **写前必须确认**：`ld246` **没有 `--dry-run` 模式**，`create`、`edit`、`reply` 会立即写入站点，`upload` 会立即将文件公开上传到站点图床/附件服务。仅在用户明确授权后执行；执行前向用户简要核对目标站点、目标 ID/URL、标题与标签（发帖时）、正文摘要以及待上传附件（并提醒附件可公开访问，勿上传敏感内容）。
2. **编辑前先拉取原文**：`article edit`、`comment edit`、`comment2 edit` 均会**整段替换**正文。修改已有内容前，必须先用对应 `view --raw` 获取原文，在其基础上修改后再提交。注意：已关闭回帖的帖子 `article edit` 会主动拒绝编辑；`article edit` 未传 `--title`/`--tags` 时自动保留原值。
3. **结果不明确时严禁重发**：`ld246` 写操作只提交一次，随后会自动回读核验（最多 5 次退避重试）。若遇到超时或“提交结果未确认 / 尚未验证，请勿重发”报错，**绝对不要直接重新运行创建命令**；先用 `view` 检查返回的 ID 或原帖讨论区确认是否已入库或进入审核，避免重复发帖/刷屏。
4. **严禁直接写入站外图片外链**：提交正文前检查 Markdown/HTML 中的图片链接；链滴禁止正文直接使用站外图片 URL，凡非目标站点图床的图片一律先转存本地再通过 `ld246 upload` 或 `--image` 上传到目标站点图床后引用（两站图床也不混用）。
5. **明确能力边界**：`ld246-cli` 不支持列出首页/搜索帖子、删除帖子或评论、点赞/感谢/收藏/关注、通知读取、私信、积分操作或命令行账号密码登录。遇到超出范围的请求时直接说明，不要臆造子命令或私自拼凑未文档化的 HTTP 请求。
