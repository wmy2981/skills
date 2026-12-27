# AGENTS.md — img-recog

## 类型与结构

- **类型**：Python 脚本类 Skill（模块化多文件结构）
- **目录结构**：
  - `SKILL.md`：安全边界、参数说明、预设索引与排错指南
  - `scripts/img_recog_cli.py`：CLI 入口
  - `scripts/config_loader.py`：加载 `provider.yaml` / `model.yaml` 与模型解析
  - `scripts/api_caller.py`：调用 OpenAI 兼容视觉接口，自动注入 `references/prompts/_system.md`
  - `scripts/image_handler.py`：本地/URL/Base64 读取与内存转换
  - `scripts/image_compressor.py`：基于 ffmpeg 的 WebP 目标体积压缩
  - `scripts/image_metadata.py`：ffprobe + Pillow EXIF 并行元数据提取
  - `scripts/output_formatter.py`：文本 / JSON 输出格式化
  - `scripts/requirements.txt`、`scripts/.env.example`：依赖与环境变量模板
  - `references/prompts/`：系统提示词 `_system.md`、预设索引 `index.yaml` 与各任务模板
  - `references/templates/`：`provider.yaml.template`、`model.yaml.template`

## 开发约定

- **安全红线**：`provider.yaml` 仅由脚本在运行时读取，任何文档、日志或 Agent 指令中都不得泄露其中密钥。
- **配置路径与环境变量**：默认目录 `~/.wmyskills/img-recog/`，`config_loader.py` 读取环境变量 `img-recog_PROVIDER_FILE` 与 `img-recog_MODEL_FILE`（注意 `.env.example` 与代码变量名需保持一致，改动时同步核对）。
- **路径依赖**：`api_caller.py` 通过相对路径读取 `../references/prompts/_system.md`，移动 `references/` 目录时需同步更新代码。
- 新增提示词预设时，同步更新 `references/prompts/index.yaml` 与 `SKILL.md`。

## 本地验证

```bash
python -m py_compile skills/img-recog/scripts/*.py
python skills/img-recog/scripts/img_recog_cli.py --help
```
