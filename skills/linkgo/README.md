# linkgo

远程管理 [LinkGo v3](https://github.com/ommi2/LinkGo) 导航页的技能，支持服务卡片增删改查、启停控制、页面配置修改、多图标上传、配置导入导出以及管理员密码管理。

## 安装

```bash
npx skills add wmy2981/skills -s linkgo
```

## 环境准备

仅依赖 Python 标准库，无需安装第三方包。

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 说明 |
|--------|------|
| `LINKGO_HOST` | LinkGo 实例地址（如 `http://192.168.1.100:80`） |
| `LINKGO_PASSWORD` | 管理员密码 |

## 使用示例

```bash
# 连通性测试与查看卡片
python scripts/linkgo.py ping
python scripts/linkgo.py list --all

# 新增 / 编辑 / 启停 / 删除卡片
python scripts/linkgo.py add '{"id":"myservice","title":"我的服务","href":"http://example.com","status":1}'
python scripts/linkgo.py edit myservice '{"title":"新标题"}'
python scripts/linkgo.py disable myservice
python scripts/linkgo.py delete myservice

# 上传图标与配置备份
python scripts/linkgo.py upload-icon /path/to/icon.svg
python scripts/linkgo.py export -o backup.json
```

> 提示：`import` 与 `reset` 会覆写全部配置，执行前请先使用 `export` 备份；修改密码后请同步更新 `.env` 中的 `LINKGO_PASSWORD`。
