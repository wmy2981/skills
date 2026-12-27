# AGENTS.md — scanned-pdf-to-epub

## 类型与结构

- **类型**：混合类 Skill（Agent 视觉识图/校对编排 + Python 确定性 CLI 脚本）
- **目录结构**：
  - `SKILL.md`：全流程规则、职责边界、锚点规范与复检要求
  - `references/subagent_prompt.md`：视觉子代理提示词唯一正式来源（仅允许替换 `{占位符}`）
  - `scripts/extract.py`：PDF 逐页渲染为 PNG 及 `--check` 依赖检查
  - `scripts/check_markers.py`：检查 `PAGE`、`CHn`、`__` 标记合法性
  - `scripts/merge_batches.py`：按批次序号合并为 `draft.md` 并规范行距
  - `scripts/md_to_epub.py`：将 `book.md` 打包为带目录与可选封面的 EPUB（pandoc 优先，ebooklib 兜底）
  - `scripts/verify.py`：校验 EPUB 结构、目录跳转及标记残留
  - `evals/evals.json`：触发与输出验收样例

## 开发约定

- **职责边界**：脚本仅承担五个确定性命令，严禁在脚本中接入外部 OCR API 或写死校对逻辑。
- **提示词单一来源**：修改子代理输出规范时同步维护 `references/subagent_prompt.md` 与 `SKILL.md`，避免两处口径漂移。
- **标记契约**：`<!-- PAGE XXXX -->`、`<!-- CHn: ... -->`、`<!-- COPYRIGHT_CANDIDATE -->` 与跨页连接符 `__` 贯穿整个流水线，调整格式需同步更新 `check_markers.py`、`merge_batches.py`、`verify.py` 与提示词模板。

## 本地验证

```bash
python -m py_compile skills/scanned-pdf-to-epub/scripts/*.py
python skills/scanned-pdf-to-epub/scripts/extract.py --help
python skills/scanned-pdf-to-epub/scripts/check_markers.py --help
python skills/scanned-pdf-to-epub/scripts/merge_batches.py --help
python skills/scanned-pdf-to-epub/scripts/md_to_epub.py --help
python skills/scanned-pdf-to-epub/scripts/verify.py --help
```
