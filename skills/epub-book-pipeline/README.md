# epub-book-pipeline

EPUB 电子书机械处理流水线技能，提供 **解包提取 → 分块 → 重建打包 → 结构校验** 四步工具，便于在中间环节对全书文本进行批量修改、排版调整或翻译后再打包为合法 EPUB。

## 安装

```bash
npx skills add wmy2981/skills -s epub-book-pipeline
```

## 环境准备

```bash
pip install -r scripts/requirements.txt
# 或
pip install ebooklib beautifulsoup4 lxml
```

## 使用示例

```bash
BASE=book-work

# 1. 提取为带结构标记的 Markdown 与目录 YAML
python scripts/extract_epub.py --epub book.epub --output-dir $BASE/

# 2. （可选）按字数分块以便并行处理
python scripts/chunk_source.py --source $BASE/source.md --output-dir $BASE/chunks/ --max-chars 12000

# 3. 对 source.md 或 chunks/chunk-*.md 进行内容修改（分块处理完后按序拼接回 modified.md）

# 4. 基于原 EPUB 重建
python scripts/rebuild_epub.py --epub book.epub --translation $BASE/modified.md --output $BASE/final.epub

# 5. 结构与对齐校验
python scripts/validate_epub.py --epub $BASE/final.epub --source-md $BASE/source.md --translation-md $BASE/modified.md
```

## 注意事项

- 请勿删除或篡改 `source.md` 中的 `<!-- FILE: ... -->` 结构标记，否则重建步骤无法将文本回填到对应 XHTML。
- 场景分隔符 `---` 需与原文保持一一对应。
