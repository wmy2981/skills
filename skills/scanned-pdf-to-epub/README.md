# scanned-pdf-to-epub

将纯图片扫描版 PDF 书籍（无文字层）转换为带完整可点击导航目录的可读 EPUB 的端到端工作流技能。CLI 脚本负责拆页渲染、标记检查、批次合并、分章打包与校验；具备视觉能力的子代理与主代理分别负责逐页识图与全文校对。

## 安装

```bash
npx skills add wmy2981/skills -s scanned-pdf-to-epub
```

## 环境准备

- Python 3.10+ 与 `pymupdf`（`pip install pymupdf`）
- EPUB 打包工具（任选其一，脚本自动探测）：
  1. 系统 `pandoc`（推荐）
  2. `pip install pypandoc-binary`
  3. 兜底：`pip install ebooklib`

可通过以下命令检查当前环境依赖：

```bash
python scripts/extract.py --check
```

## 工作流概览

1. `extract.py`：将扫描 PDF 渲染为按页编号的 PNG（默认 300 DPI）。
2. **视觉子代理识图**：每批连续 10 页输出 `batch_XXX.md`（含 `PAGE` / `CHn` / `__` 锚点）。
3. `check_markers.py` & `merge_batches.py`：校验各批标记并合并为 `draft.md` 后复查。
4. **主代理校对**：修正 OCR 错别字（保留原书笔误）、合并跨页断行、锚点转标题、移除目录页与版权页，产出 `book.md`。
5. `md_to_epub.py` & `verify.py`：按标题层级切分章节打包为 `book.epub` 并做结构与残留校验。

在对话中直接提供扫描版 PDF 路径并要求“转成带目录的 EPUB”即可触发完整流程。
