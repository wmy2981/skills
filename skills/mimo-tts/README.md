# mimo-tts

基于小米 MiMo-V2.5-TTS 模型的语音合成技能，支持预设音色合成（含唱歌）、自然语言风格控制与音频标签控制、文本设计音色（Voice Design）、音色克隆（Voice Clone）及流式输出。

## 安装

```bash
npx skills add wmy2981/skills -s mimo-tts
```

## 环境准备

### 依赖

普通非流式合成无需额外音频依赖；如需 `--stream` 流式输出：

```bash
pip install numpy soundfile
```

### 环境变量

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中添加：

| 变量名 | 说明 |
|--------|------|
| `MIMO_APIKEY` | 小米 MiMo API Key |

## 使用示例

建议先将文本写入文件，再通过命令替换传入脚本：

```bash
# 查看可用预设音色
python scripts/tts.py voices --format text

# 预设音色合成（配合自然语言风格控制）
python scripts/tts.py synthesize "$(cat text.txt)" --voice Bingtang --user-prompt "$(cat style.txt)"

# 文本设计音色
python scripts/tts.py design "$(cat voice_desc.txt)" --text "$(cat speech.txt)"

# 音色克隆
python scripts/tts.py clone sample.wav "$(cat text.txt)"

# 流式输出（需指定 --format pcm16）
python scripts/tts.py synthesize "$(cat text.txt)" --voice Bingtang --stream --format pcm16
```

生成的音频默认保存到 `~/.wmyskills/mimo-tts/outputs/`，可通过 `-o` / `--output` 自定义路径。
