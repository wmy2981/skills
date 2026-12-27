# wake-on-lan

局域网远程唤醒（Wake-on-LAN / Magic Packet）技能，支持管理常用主机列表（增删改查）以及按主机名或 MAC 地址发送 UDP 魔术包开机。

## 安装

```bash
npx skills add wmy2981/skills -s wake-on-lan
```

## 环境准备

### 依赖

```bash
pip install pyyaml python-dotenv
```

### 环境变量（可选）

参考 `scripts/.env.example`，如需自定义主机配置文件路径，可在 `~/.wmyskills/.env` 中配置：

| 变量名 | 默认值 | 说明 |
|--------|--------|------|
| `WOL_CONFIG_PATH` | `~/.wmyskills/wake-on-lan/hosts.yaml` | 主机列表 YAML 文件路径 |

## 使用示例

```bash
# 管理主机配置
python scripts/wol.py list
python scripts/wol.py add my-pc AA:BB:CC:DD:EE:FF --ip 192.168.1.100
python scripts/wol.py edit my-pc --mac 00:11:22:33:44:55
python scripts/wol.py remove my-pc

# 远程唤醒
python scripts/wol.py wake my-pc
python scripts/wol.py wake my-pc --count 5
python scripts/wol.py wake-mac AA:BB:CC:DD:EE:FF --broadcast 192.168.1.255 --port 9
```

> 注意：目标主机需在 BIOS/UEFI 与网卡中启用 Wake-on-LAN，且默认仅在同局域网子网内生效。
