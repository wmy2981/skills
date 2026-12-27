# AGENTS.md — mimo-tts

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：模型映射、风格控制指南（自然语言与标签）、音色设计指南与 CLI 用法
  - `scripts/tts.py`：MiMo OpenAI 兼容语音合成 CLI
  - `scripts/.env.example`：环境变量模板（`MIMO_APIKEY`）
  - `references/api_doc.md`：MiMo TTS API 接口文档

## 开发约定

- 全部子命令输出标准 JSON（成功含 `status`、`path` 与 `size_bytes`/`samples`，失败含 `error`、`status`、`message`）。
- 环境变量加载顺序：`scripts/.env` 优先于 `~/.wmyskills/.env`。
- 默认产物目录为 `~/.wmyskills/mimo-tts/outputs/`，禁止输出到 skill 目录内。
- 流式模式仅在显式使用 `--stream --format pcm16` 时才依赖 `numpy` / `soundfile`。

## 本地验证

```bash
python -m py_compile skills/mimo-tts/scripts/tts.py
python skills/mimo-tts/scripts/tts.py --help
```
