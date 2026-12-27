# AGENTS.md — wake-on-lan

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：主机管理与唤醒子命令及参数说明
  - `scripts/wol.py`：主机 YAML 管理与 UDP Magic Packet 发送脚本
  - `scripts/.env.example`：环境变量模板（可选 `WOL_CONFIG_PATH`）

## 开发约定

- 全部命令输出结构化 JSON（含 `success` 字段与错误详情/可用主机列表）。
- 主机配置默认保存在 `~/.wmyskills/wake-on-lan/hosts.yaml`，首次运行自动初始化，禁止写入仓库内。
- 魔术包构造仅使用 Python 标准库 `socket`，无需额外网络库。

## 本地验证

```bash
python -m py_compile skills/wake-on-lan/scripts/wol.py
python skills/wake-on-lan/scripts/wol.py --help
```
