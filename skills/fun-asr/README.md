# fun-asr

基于阿里云百炼（DashScope）Fun-ASR 非实时语音识别模型的音频转文字技能，支持说话人分离、多语种识别以及纯文本、JSON、SRT 字幕三种输出格式。

## 安装

```bash
npx skills add wmy2981/skills -s fun-asr
```

## 环境准备

### 依赖

```bash
pip install -r scripts/requirements.txt
# 或
pip install boto3 requests python-dotenv
```

可选安装 `ffmpeg` / `ffprobe`：用于声道检测并将多声道音频自动转为单声道（说话人分离需要单声道输入）。

### 环境变量

参考 `scripts/.env.example`，在 `~/.wmyskills/.env`（或 `scripts/.env`，优先）中配置：

| 变量名 | 必填 | 说明 |
|--------|------|------|
| `DASHSCOPE_API_KEY` | 是 | 阿里云百炼 / DashScope API Key（也可用 `BAILIAN_APIKEY`） |
| `S3_ENDPOINT` | 是 | S3 兼容对象存储 Endpoint |
| `S3_BUCKET` | 是 | 用于中转上传音频的 Bucket 名 |
| `AWS_ACCESS_KEY_ID` | 按需 | 对象存储 Access Key |
| `AWS_SECRET_ACCESS_KEY` | 按需 | 对象存储 Secret Key |
| `S3_REGION` | 否 | 区域（默认 `us-east-1`） |
| `S3_PREFIX` | 否 | 上传路径前缀（默认 `asr-uploads`） |

## 使用示例

```bash
# 默认中文纯文本转写（开启说话人分离）
python scripts/fun_asr_cli.py meeting.mp3

# 输出带时间戳与置信度的 JSON / SRT 字幕
python scripts/fun_asr_cli.py interview.wav --format json
python scripts/fun_asr_cli.py lecture.mp3 --format srt

# 指定语种、模型或自定义输出路径
python scripts/fun_asr_cli.py japanese.mp3 --language ja --model paraformer-v2 --output transcript.txt
```

转写产物默认保存到 `~/.wmyskills/fun-asr/outputs/`，任务完成后自动清理 S3 临时文件（传入 `--keep-s3` 可保留）。
