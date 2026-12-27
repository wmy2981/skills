# 安装、升级与令牌配置指南

对齐上游仓库 [88250/ld246-cli](https://github.com/88250/ld246-cli)（`v0.4.0`）。

## 目录

- [一、预编译二进制安装（推荐）](#一预编译二进制安装推荐)
- [二、从源码编译安装（Go 1.25+）](#二从源码编译安装go-125)
- [三、升级与卸载](#三升级与卸载)
- [四、令牌获取与环境变量配置](#四令牌获取与环境变量配置)
- [五、验证与常见配置排错](#五验证与常见配置排错)

---

## 一、预编译二进制安装（推荐）

官方 Release 提供 6 个平台的单文件静态二进制压缩包，无需安装 Go 运行环境。

### 1. 安装包对照表

下载基址：`https://github.com/88250/ld246-cli/releases/latest/download/`

| 系统 | 架构 | 压缩包文件名 | 包内可执行文件 |
|------|------|--------------|----------------|
| Windows | x64（amd64） | `ld246-windows-amd64.zip` | `ld246.exe` |
| Windows | ARM64 | `ld246-windows-arm64.zip` | `ld246.exe` |
| macOS | Intel（amd64） | `ld246-darwin-amd64.tar.gz` | `ld246` |
| macOS | Apple Silicon（arm64） | `ld246-darwin-arm64.tar.gz` | `ld246` |
| Linux | x64（amd64） | `ld246-linux-amd64.tar.gz` | `ld246` |
| Linux | ARM64 | `ld246-linux-arm64.tar.gz` | `ld246` |
| 全平台 | SHA-256 校验清单 | `SHA256SUMS` | — |

### 2. Windows（PowerShell）

```powershell
# 1. 自动判断架构并下载最新安装包与校验文件
$arch = if ([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture -eq 'Arm64') { 'arm64' } else { 'amd64' }
$asset = "ld246-windows-$arch.zip"
$base = "https://github.com/88250/ld246-cli/releases/latest/download"
$tmp = Join-Path $env:TEMP "ld246-install"
New-Item -ItemType Directory -Force $tmp | Out-Null

Invoke-WebRequest "$base/$asset" -OutFile (Join-Path $tmp $asset)
Invoke-WebRequest "$base/SHA256SUMS" -OutFile (Join-Path $tmp "SHA256SUMS")

# 2. 校验 SHA-256
$expected = (Get-Content (Join-Path $tmp "SHA256SUMS") | Select-String " $asset$").Line.Split()[0].ToLower()
$actual = (Get-FileHash (Join-Path $tmp $asset) -Algorithm SHA256).Hash.ToLower()
if ($actual -ne $expected) { throw "SHA-256 校验失败: $actual != $expected" }

# 3. 解压并安装到用户目录
$installDir = Join-Path $env:LOCALAPPDATA "Programs\ld246"
New-Item -ItemType Directory -Force $installDir | Out-Null
Expand-Archive -Path (Join-Path $tmp $asset) -DestinationPath $tmp -Force
Copy-Item (Join-Path $tmp "ld246.exe") (Join-Path $installDir "ld246.exe") -Force

# 4. 如未在用户 PATH 中则追加（新开终端生效，当前会话同步注入）
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if (-not (($userPath -split ';') -contains $installDir)) {
    $newPath = if ($userPath) { "$userPath;$installDir" } else { $installDir }
    [Environment]::SetEnvironmentVariable("Path", $newPath, "User")
}
if (-not (($env:Path -split ';') -contains $installDir)) {
    $env:Path = "$env:Path;$installDir"
}

# 5. 清理临时目录并验证
Remove-Item $tmp -Recurse -Force
ld246 --version
```

> 若已登录 GitHub CLI，也可用 `gh release download --repo 88250/ld246-cli --pattern "$asset" --pattern "SHA256SUMS" --dir "$tmp"` 替代 `Invoke-WebRequest`。

### 3. macOS / Linux（bash / zsh）

```bash
set -euo pipefail

# 1. 检测平台与架构
os="$(uname -s | tr '[:upper:]' '[:lower:]')"
case "$(uname -m)" in
  x86_64|amd64) arch="amd64" ;;
  arm64|aarch64) arch="arm64" ;;
  *) echo "不支持的架构: $(uname -m)" >&2; exit 1 ;;
esac

asset="ld246-${os}-${arch}.tar.gz"
base="https://github.com/88250/ld246-cli/releases/latest/download"
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT

# 2. 下载与校验 SHA-256
curl -fsSL "$base/$asset" -o "$tmp/$asset"
curl -fsSL "$base/SHA256SUMS" -o "$tmp/SHA256SUMS"

if command -v sha256sum >/dev/null 2>&1; then
  (cd "$tmp" && grep " $asset\$" SHA256SUMS | sha256sum -c -)
else
  (cd "$tmp" && grep " $asset\$" SHA256SUMS | shasum -a 256 -c -)
fi

# 3. 解压并安装到 ~/.local/bin
mkdir -p "$HOME/.local/bin"
tar -xzf "$tmp/$asset" -C "$tmp"
install -m 0755 "$tmp/ld246" "$HOME/.local/bin/ld246"

# 若 ~/.local/bin 不在 PATH 中，将其加入 ~/.zshrc 或 ~/.bashrc
export PATH="$HOME/.local/bin:$PATH"
ld246 --version
```

---

## 二、从源码编译安装（Go 1.25+）

需确认 `go version` 不低于 `go1.25.0`，且 `GOBIN`（或 `GOPATH/bin`）已在 `PATH` 中。

### 方式 1：直接 `go install`

```bash
go install github.com/88250/ld246-cli@latest
ld246 --version
```

### 方式 2：克隆仓库本地构建

Windows PowerShell：

```powershell
git clone https://github.com/88250/ld246-cli.git
cd ld246-cli
$bin = go env GOBIN
if (!$bin) { $bin = Join-Path (go env GOPATH) bin }
New-Item -ItemType Directory -Force $bin | Out-Null
go build -o (Join-Path $bin ld246.exe) .
ld246 --version
```

macOS / Linux：

```sh
git clone https://github.com/88250/ld246-cli.git
cd ld246-cli
bin="$(go env GOBIN)"
bin="${bin:-$(go env GOPATH)/bin}"
mkdir -p "$bin"
go build -o "$bin/ld246" .
ld246 --version
```

> 说明：直接 `go build` 编译出的二进制 `ld246 --version` 显示 `ld246 version dev`；如需正式版本号，使用预编译 Release 或传入 `-ldflags="-s -w -X main.version=v0.4.0"`。

---

## 三、升级与卸载

- **升级**：重复上述“预编译二进制安装”覆盖旧的 `ld246` / `ld246.exe`，或重新执行 `go install github.com/88250/ld246-cli@latest`，然后运行 `ld246 --version` 核对版本号。
- **卸载**：删除 `PATH` 中的 `ld246` / `ld246.exe`（可用 `which ld246` 或 `Get-Command ld246` 定位），并按需移除 `LD_TOKEN` / `LIUYUN_TOKEN` 环境变量。

---

## 四、令牌获取与环境变量配置

### 1. 获取 API Token

- **链滴（`ld246.com`）**：浏览器登录 `https://ld246.com/settings/account`，生成或复制 API Token，对应变量名 `LD_TOKEN`。
- **流云（`liuyun.io`）**：浏览器登录 `https://liuyun.io/settings/account`，生成或复制 API Token，对应变量名 `LIUYUN_TOKEN`。

只需配置实际使用的站点令牌；两站令牌互不回退。

### 2. 读取优先级（按源码实现）

- **Windows**（`token_windows.go`）：
  1. 当前进程环境变量（`$env:LD_TOKEN` / `$env:LIUYUN_TOKEN`）
  2. 注册表用户环境变量：`HKCU\Environment`
  3. 注册表系统环境变量：`HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment`
  > 因为 `ld246` 会在进程环境变量为空时主动查询 Windows 注册表，用户通过“系统属性 -> 环境变量”或 PowerShell 写入用户级环境变量后，当前终端通常无需重启即可直接使用 `ld246`。
- **macOS / Linux**（`token_other.go`）：
  - 仅读取当前进程环境变量（`os.Getenv`），**不会**自动读取 `.env` 文件或任何本地配置文件。

### 3. 推荐配置方式（避免泄露明文令牌）

- **Windows**：
  - 图形界面：打开“编辑账户的环境变量”，新增用户变量 `LD_TOKEN` 和/或 `LIUYUN_TOKEN`。
  - 或由用户在本地终端交互式输入（不把令牌写进命令行历史或对话）：
    ```powershell
    $sec = Read-Host "输入 LD_TOKEN" -AsSecureString
    $ptr = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($sec)
    try {
        [Environment]::SetEnvironmentVariable("LD_TOKEN", [Runtime.InteropServices.Marshal]::PtrToStringBSTR($ptr), "User")
    } finally {
        [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($ptr)
    }
    ```
- **macOS / Linux**：
  - 将 `export LD_TOKEN="..."`（或 `export LIUYUN_TOKEN="..."`）写入权限为 `600` 的私人环境文件（如 `~/.config/ld246/env`），再在 `~/.zshrc` / `~/.bashrc` 中 `source` 该文件。
  - 重新加载 shell 配置后生效（`source ~/.zshrc` 或 `source ~/.bashrc`）。

---

## 五、验证与常见配置排错

### 1. 验证命令

```bash
ld246 auth status
ld246 auth status --json
ld246 --site liuyun auth status
```

正常输出示例：
- 普通输出：`https://ld246.com 已登录 @<username>`
- JSON 输出：`{"user":"<username>"}`

### 2. 常见报错排查

| 报错信息 | 原因 | 处理方式 |
|----------|------|----------|
| `请设置 LD_TOKEN 环境变量` / `请设置 LIUYUN_TOKEN 环境变量` | 未配置对应站点令牌，或 macOS/Linux 当前 shell 未加载该变量 | 配置对应站点的环境变量；流云操作检查是否误漏 `--site liuyun` |
| `站点未返回有效的 API JSON 数据，请检查登录状态或网络` | 令牌失效、站点返回登录页/网关页或网络受限 | 检查网络连通性并重新核对 API Token |
| `https://... GET /api/v2/user 返回 HTTP 401` | API Token 无效、过期或包含多余字符 | 重新从站点账户设置页获取并更新令牌 |
| `ld246: command not found` / 无法识别 `ld246` | 二进制目录未加入 `PATH` 或终端未刷新 | 检查 `which ld246` / `Get-Command ld246`，确认安装目录在 `PATH` 中 |
