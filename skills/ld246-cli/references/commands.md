# 命令、输出结构与排错参考

对齐上游仓库 [88250/ld246-cli](https://github.com/88250/ld246-cli)（`v0.4.0`）。

## 目录

- [一、全局参数与站点解析](#一全局参数与站点解析)
- [二、目标参数与 URL 规则](#二目标参数与-url-规则)
- [三、完整子命令清单](#三完整子命令清单)
- [四、附件上传与下载约束](#四附件上传与下载约束)
- [五、JSON 输出结构](#五json-输出结构)
- [六、常见错误与处理建议](#六常见错误与处理建议)

---

## 一、全局参数与站点解析

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `--site` | string | `ld246` | 指定站点：`ld246`（链滴）或 `liuyun`（流云）；传完整 HTTPS 链接时自动识别 |
| `--json` | bool | `false` | 输出精简 JSON（关闭 HTML 转义），适合脚本与 Agent 解析 |
| `--version` | bool | `false` | 查看版本（`ld246 version <ver>`） |
| `--help` / `-h` | bool | `false` | 查看根命令或任意子命令帮助 |

站点判定逻辑：
1. 若目标参数是完整 HTTPS 链接，优先按域名识别站点；若同时显式传了 `--site` 且与域名不一致，直接报错 `--site 与链接站点不一致`（`download` 报 `--site 与附件站点不一致`），不发起网络请求。
2. 若目标参数是纯数字 ID，或命令不接收目标链接（`auth status`、`article create`、`upload`），按 `--site` 选择站点（默认 `ld246`）。

---

## 二、目标参数与 URL 规则

命令行接受纯数字 ID 或完整 HTTPS 链接（仅支持 `https://ld246.com` 和 `https://liuyun.io`，不接受 `http://` 或含用户凭证的 URL）。

| 目标类型 | 支持的 URL 形态 | 说明 |
|----------|-----------------|------|
| 帖子（`article`） | `https://ld246.com/article/<aid>`<br>`https://ld246.com/article/<aid>#comments` | 不能包含具体回帖 ID 或 `#comment2-` 锚点 |
| 回帖（`comment`） | `https://ld246.com/article/<aid>/comment/<cid>`<br>`https://ld246.com/article/<aid>/comment/<cid>#comments`<br>`https://ld246.com/article/<aid>#<cid>` | 不能包含 `#comment2-`；若路径与锚点均含数字 ID 且不一致会报错 |
| 楼中楼（`comment2`） | `https://ld246.com/article/<aid>/comment/<cid>#comment2-<c2id>`<br>`https://ld246.com/article/<aid>#comment2-<c2id>` | 必须带 `#comment2-<数字ID>` |

> 提示：流云（`https://liuyun.io`）规则与上表完全一致。链接中含有 `#` 或 `?` 时，在所有 shell 中都应加双引号包裹。

---

## 三、完整子命令清单

### 1. 登录检查

```bash
ld246 auth status [--site ld246|liuyun] [--json]
```

### 2. 阅读

| 命令 | 必填参数 | 专属参数 | 说明 |
|------|----------|----------|------|
| `ld246 article view` | `ID\|URL` | `--comments`、`--page N`、`--all`、`--html`、`--raw`、`--download-dir DIR` | 查看帖子及可选讨论 |
| `ld246 comment view` | `ID\|URL` | `--html`、`--raw`、`--download-dir DIR` | 查看单条回帖（含其楼中楼） |
| `ld246 comment2 view` | `ID\|URL` | `--html`、`--raw`、`--download-dir DIR` | 查看单条楼中楼评论 |

阅读标志规则：
- `--page N`：正整数，默认 `1`，传入后自动开启 `--comments`；与 `--all` 互斥。
- `--all`：按总页数自动翻页读取全部回帖和楼中楼；与 `--page` 互斥。
- `--raw`：仅输出纯正文（不含标题、元信息与评论），不能与 `--json`、`--comments`、`--page`、`--all` 同用。
- `--html`：读取站点渲染后的 HTML，默认读取 Markdown 原文。
- `--download-dir DIR`：下载本次读取范围内的两站附件到 `DIR`；普通输出时将已下载数量与文件路径打印到 `stderr`，不污染 `stdout` 正文。

### 3. 发表、回复与编辑

| 命令 | 必填参数 | 必填/常用标志 | 支持附件 | 说明 |
|------|----------|---------------|----------|------|
| `ld246 article create` | 无 | `--title`、`--tags`（逗号分隔）、`-b`/`-F`（或附件） | `--image` / `--file` | 发表新帖 |
| `ld246 article edit` | `ID\|URL` | `-b`/`-F`（或附件）；`--title`/`--tags` 可选 | `--image` / `--file` | 替换帖子正文；未传标题/标签沿用原值 |
| `ld246 comment create` | `ARTICLE_ID\|URL` | `-b`/`-F`（或附件） | `--image` / `--file` | 在帖子下发新回帖 |
| `ld246 comment reply` | `COMMENT_ID\|URL` | `-b`/`-F`（或附件） | `--image` / `--file` | 发一条引用目标回帖的新回帖 |
| `ld246 comment edit` | `COMMENT_ID\|URL` | `-b`/`-F`（或附件） | `--image` / `--file` | 替换自己的回帖正文，保留原可见性 |
| `ld246 comment2 create` | `COMMENT_ID\|URL` | `-b`/`-F` | 不支持 | 在目标回帖下发楼中楼评论 |
| `ld246 comment2 edit` | `COMMENT2_ID\|URL` | `-b`/`-F` | 不支持 | 替换自己的楼中楼评论正文 |

写入标志与约束：
- `-b, --body TEXT` 与 `-F, --body-file FILE` 互斥；`-F -` 从标准输入读取。
- 正文文件最大 1 MiB，必须是合法 UTF-8；CLI 会自动去除 UTF-8 BOM 并将 `\r\n` 统一为 `\n`。
- 不能完全空内容提交（须至少提供正文或附件之一）。
- `--html` 与 `--image`、`--file` 互斥；未传 `--html` 时默认以 Markdown 提交。
- `--image FILE` 与 `--file FILE` 可多次重复并混用，按传入顺序先上传再以空行拼接在 Markdown 正文末尾。
- `article edit` 会先拉取原帖属性，保留原 `articleType`、`articleRewardContent`、`articleRewardPoint`、`articleQnAOfferPoint`；若原帖已关闭回帖（`articleCommentable == false`），CLI 会直接报错取消编辑。
- `comment2` 服务端会将正文中的换行符替换为空格，排版能力有限。
- 提交后自动回读校验（最多 5 次，间隔从 300ms 起指数退避），核对正文、回复对象、帖子标题以及已上传附件的可访问性与完整性。

### 4. 单独上传与下载

```bash
# 上传图片（位置参数）和/或普通文件（--file，可重复）
ld246 upload [IMAGE...] [--file FILE...] [--site ld246|liuyun] [--json]

# 下载单个附件（无需登录）
ld246 download URL [-o PATH] [--site ld246|liuyun] [--json]
```

---

## 四、附件上传与下载约束

### 上传限制与站外图片规范

- **禁止正文直链站外图片**：链滴社区禁止在帖子与回帖正文中直接使用第三方/站外图片 URL（防止防盗链与失效裂图）。网页端编辑器（Vditor）粘贴时会自动抓取转存，但 `ld246` 通过 `/api/v2/` 直接提交不会自动转存外链图片。
  - 若待发正文包含外部图片 URL：需先将图片下载到本地，再通过 `ld246 upload <图片>`（流云加 `--site liuyun`）上传到目标站点图床并替换为返回的官方图床链接，或直接用 `--image <本地图片>` 追加到正文末尾。
  - 链滴与流云图床独立，避免将外站或另一站点的图片链接直接写入目标站点正文。
- 单文件上限：`32 MiB`；单次命令所有文件合计上限：`64 MiB`；不允许 0 字节空文件。
- 同一批次中清理特殊字符后的文件名不可重复。
- 图片（位置参数 / `--image`）上传前本地检测 MIME 必须为 `image/*`，上传后拉取前 512 字节再次验证 `image/*`。
- 文件（`--file`）上传后会完整拉取并核对 SHA-256 哈希。
- 验证请求**不携带站点令牌**，意味着上传后的附件地址可公开访问，请勿上传涉密或私密文件。
- 站点对扩展名和大小有额外限制，日志、代码、配置文件建议打包为 `.zip` 后通过 `--file` 上传。

### 下载限制

- 允许的官方 HTTPS 附件域名与路径前缀：
  - 链滴：`https://b3logfile.com/file/...`、`https://assets.b3logfile.com/file/...`、`https://ld246.com/upload/file/...`
  - 流云：`https://assets.liuyun.io/file/...`、`https://liuyun.io/upload/file/...`
- 不携带令牌、不跟随 HTTP 重定向；返回空文件或 `text/html` 页面时判定失败并删除临时文件。
- 批量下载（`--download-dir`）会解析正文与已读取讨论中的 `a`/`img`/`audio`/`video`/`source` 的 `href`/`src`/`data-src`，跳过 `<pre>`/`<code>` 代码块中的示例链接与外站链接，并对相同 URL 去重。
- 限额：单文件 `64 MiB`，单批最多 `100` 个附件且总计不超过 `512 MiB`；超过 100 个时提示分页下载（用 `--page N` 分批）。
- 文件落盘权限 `0600`，绝不覆盖已有文件，重名时自动追加 `-1`、`-2` 等后缀。中途失败会停止，此前已保存的文件保留在磁盘上。

---

## 五、JSON 输出结构

全局加 `--json` 后，成功输出单行 JSON 到 `stdout`（失败时错误信息输出到 `stderr` 且退出码为 `1`）。

### `auth status --json`

```json
{"user":"username"}
```

### `article/comment/comment2 view --json`

```json
{
  "downloads": [{"path":"attachments/demo.gif","bytes":12345}],
  "id": "1663073488381",
  "articleId": "1663073488381",
  "commentId": "1664804353295",
  "replyTo": "1664804353295",
  "title": "帖子标题",
  "tags": "思源笔记,使用技巧",
  "author": "username",
  "time": "2026-01-01 12:00:00",
  "format": "markdown",
  "body": "正文内容",
  "page": 1,
  "pages": 3,
  "comments": [ ... ]
}
```

> 注：为空的字段带 `omitempty`，不会输出；`comments` 递归使用相同结构（回帖节点下嵌套楼中楼节点）。

### `create / edit / reply --json`

```json
{"id":"1797499518697","url":"https://ld246.com/article/1797499518697","verified":true}
```

### `upload --json`

```json
[{"name":"screenshot.png","url":"https://b3logfile.com/file/..."}]
```

### `download --json`

```json
{"path":"demo.gif","bytes":12345}
```

---

## 六、常见错误与处理建议

| 报错关键词 | 原因与处理 |
|------------|------------|
| `--site 与链接站点不一致` | 去掉多余的 `--site`，或修正为与链接匹配的站点 |
| `链接与 <kind> 操作的目标类型不一致` | 检查传入链接层级（例如把回帖链接传给了 `article view` 或把楼中楼链接传给了 `comment reply`） |
| `发帖需要 --title 和 --tags` | `article create` 必须同时提供非空 `--title` 与 `--tags` |
| `该帖已关闭回帖，现有编辑接口会重新开启，已取消编辑` | CLI 安全保护，当前不支持通过 CLI 编辑已关闭回帖的帖子 |
| `请使用 UTF-8 正文` | 检查 `-F` 文件编码并转换为 UTF-8 |
| `无法识别图片` / `附件上传失败` | 非图片文件请改用 `--file`；被站点拒收的扩展名建议打包为 `.zip` |
| `附件超过 100 个，请分页下载` | 改用 `--page 1`、`--page 2` 分页配合 `--download-dir` 下载 |
| `提交结果未确认，请先检查目标，勿重复发送` / `已提交，ID ... 尚未验证，请勿重发` | **禁止直接重试创建！** 先用 `ld246 <kind> view <ID或原帖URL>` 核对是否已成功入库或处于审核状态 |
