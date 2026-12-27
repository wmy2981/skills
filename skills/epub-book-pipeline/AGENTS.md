# AGENTS.md — epub-book-pipeline

## 类型与结构

- **类型**：Python 脚本类 Skill（纯机械流水线，不含 AI 翻译/改写逻辑）
- **目录结构**：
  - `SKILL.md`：四步流水线编排与边界情况说明
  - `scripts/extract_epub.py`：解包 EPUB 为 `source.md`、`toc_original.yaml`、`terminology_candidates.md`
  - `scripts/chunk_source.py`：按 `<!-- FILE: ... -->` 边界与段落边界分块，输出 `chunk-NN.md` 与 `chunk_index.json`
  - `scripts/rebuild_epub.py`：基于原 EPUB 回填修改内容并重建 NCX/EPUB3 目录
  - `scripts/validate_epub.py`：校验 ZIP/OPF/XHTML/图片/TOC 及结构标记对齐
  - `scripts/requirements.txt`：Python 依赖
  - `references/chinese-typography.css`：中文横排排版参考样式

## 开发约定

- 必须同时兼容 EPUB2（NCX）与 EPUB3（`nav.xhtml`），原样保留 SVG 封装页、图片与内嵌字体。
- `<!-- FILE: ... -->` 标记是 `extract` → `chunk` → `rebuild` → `validate` 四脚本的契约，修改解析逻辑需同步检查全部四个脚本。
- 中间产物与输出文件由调用方通过 `--output-dir` / `--output` 指定，不得写入 skill 目录内。

## 本地验证

```bash
python -m py_compile skills/epub-book-pipeline/scripts/*.py
python skills/epub-book-pipeline/scripts/extract_epub.py --help
python skills/epub-book-pipeline/scripts/chunk_source.py --help
python skills/epub-book-pipeline/scripts/rebuild_epub.py --help
python skills/epub-book-pipeline/scripts/validate_epub.py --help
```
