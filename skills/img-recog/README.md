# img-recog

通过 OpenAI 兼容视觉模型进行图像识别与文本提取的技能，适用于当前模型不具备多模态能力或内置读图受限的场景。支持本地图片、网络 URL、Base64、自动压缩（WebP）、EXIF 元数据并行提取与预设提示词。

## 安装

```bash
npx skills add wmy2981/skills -s img-recog
```

## 环境准备

### 依赖

```bash
pip install -r scripts/requirements.txt
```

- `ffmpeg` / `ffprobe`：仅 `--compact` 压缩与 `--metadata` 尺寸/色彩信息需要。
- `Pillow`：已包含在 `requirements.txt` 中，用于 `--metadata` 提取 EXIF。

### 配置文件

将模板复制到运行时配置目录 `~/.wmyskills/img-recog/` 并填入实际的 API 地址与密钥：

```bash
mkdir -p ~/.wmyskills/img-recog
cp references/templates/provider.yaml.template ~/.wmyskills/img-recog/provider.yaml
cp references/templates/model.yaml.template ~/.wmyskills/img-recog/model.yaml
```

也可在 `~/.wmyskills/.env` 中通过 `img-recog_PROVIDER_FILE` / `img-recog_MODEL_FILE` 指定自定义路径。

> 注意：`provider.yaml` 包含 API Key，Agent 被明确禁止读取或展示该文件，请手动编辑维护。

## 使用示例

```bash
# 描述本地图片
python scripts/img_recog_cli.py --img screenshot.png

# 使用内置提示词预设提取中文文字
python scripts/img_recog_cli.py --img scan.png --prompt @references/prompts/extract-text-zh.txt

# 压缩至 500KB 以内并并行提取图片元数据
python scripts/img_recog_cli.py --img photo.jpg --compact 500KB --metadata

# 指定供应商与模型并输出结构化 JSON
python scripts/img_recog_cli.py --provider openai --model gpt-4o --img chart.png --json
```
