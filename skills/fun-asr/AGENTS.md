# AGENTS.md — fun-asr

## 类型与结构

- **类型**：Python 脚本类 Skill
- **目录结构**：
  - `SKILL.md`：命令行参数、退出码约定、成本与异常处理规则
  - `scripts/fun_asr_cli.py`：主 CLI（本地音频 → S3 上传 → Fun-ASR 异步提交与轮询 → 产物保存 → S3 清理）
  - `scripts/requirements.txt`、`scripts/.env.example`：依赖与环境变量模板
  - `references/api_doc.md`、`references/guide.md`：DashScope Fun-ASR 接口与实践参考

## 开发约定

- **stdout / stderr 契约**：成功时 `stdout` 仅输出 `Output file: <path>`，日志与错误信息全部走 `stderr`，避免污染 Agent 解析。
- **退出码契约**：`2` 配置/参数错误、`3` 文件错误、`4` API/网络错误、`6` 识别任务失败、`7` 轮询超时。修改脚本时须保持退出码一致。
- **运行时数据**：默认输出目录 `~/.wmyskills/fun-asr/outputs/`，不写入 skill 目录。
- 无有效语音错误（`ASR_RESPONSE_HAVE_NO_WORDS` / `SUCCESS_WITH_NO_VALID_FRAGMENT`）必须直接中止回报，不自动重试。

## 本地验证

```bash
python -m py_compile skills/fun-asr/scripts/fun_asr_cli.py
python skills/fun-asr/scripts/fun_asr_cli.py --help
```
