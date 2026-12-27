# wmy-skills

Agent Skills Collection（遵循 [Vercel Skills](https://skills.sh) / Agent Skills 规范）

## 安装 | Install

[![Install with npx skills](https://img.shields.io/badge/Install%20with-npx%20skills-5B8DEF?logo=vercel)](https://skills.sh/wmy2981/skills)

```bash
# 安装全部技能
npx skills add wmy2981/skills --all

# 安装指定技能
npx skills add wmy2981/skills -s <name>
```

## 技能列表 | Skills

点击技能名称查看各子项目的详细使用文档（`README.md`）。

| Skill | Description | 说明 |
|------|-------------|------|
| [`calendar-api`](skills/calendar-api/README.md) | Chinese calendar query | 万年历与黄历查询 |
| [`chinese-poetry-api`](skills/chinese-poetry-api/README.md) | Chinese classical poetry REST API (Tang/Song/Yuan poems, search, authors) | 中国古诗词 REST API 查询（唐诗宋词、搜索、作者） |
| [`deepseek-balance`](skills/deepseek-balance/README.md) | DeepSeek Open Platform balance query | DeepSeek 开放平台余额查询 |
| [`domain-query`](skills/domain-query/README.md) | Domain ICP filing & WHOIS lookup | 域名 ICP 备案 + WHOIS 查询 |
| [`enterprise-info`](skills/enterprise-info/README.md) | Chinese enterprise registration info lookup | 企业工商信息查询 |
| [`epub-book-pipeline`](skills/epub-book-pipeline/README.md) | EPUB book processing pipeline | EPUB 整本书处理流水线 |
| [`freshrss`](skills/freshrss/README.md) | FreshRSS API | FreshRSS 订阅与文章管理 |
| [`fun-asr`](skills/fun-asr/README.md) | Alibaba Cloud Fun-ASR speech recognition | 阿里云百炼 Fun-ASR 语音识别 |
| [`gaozhong-english-answer-parser`](skills/gaozhong-english-answer-parser/README.md) | Gaozhong English exam answer extraction | 高中英语试卷答案提取 |
| [`gotify`](skills/gotify/README.md) | Gotify push notification and management API | Gotify 推送通知和管理 API |
| [`grill`](skills/grill/README.md) | Relentless design-tree interview to stress-test a plan, decision, or idea | 设计树式连环追问，压力测试方案、决策与想法 |
| [`im-text`](skills/im-text/README.md) | Format content into plain-text messages ready to paste into IM apps | 将内容整理为可直接复制发送到 IM 的纯文本消息 |
| [`img-recog`](skills/img-recog/README.md) | Image recognition via vision models | 图片识别（视觉模型） |
| [`ld246-cli`](skills/ld246-cli/README.md) | Full-lifecycle guide for 88250/ld246-cli (install, token setup, LD246 & Liuyun CLI usage) | 链滴与流云官方 Go CLI（ld246-cli）安装、配置与调用全链路 |
| [`linkgo`](skills/linkgo/README.md) | LinkGo v3 navigation page management | LinkGo v3 导航页管理 |
| [`mimo-tts`](skills/mimo-tts/README.md) | MiMo-V2.5-TTS speech synthesis | MiMo-V2.5-TTS 语音合成 |
| [`personal-siyuan-standards`](skills/personal-siyuan-standards/README.md) | Personal SiYuan note standards — placement routing & tagging conventions | 个人思源笔记规范（位置映射与标签约定） |
| [`plain-print-pdf`](skills/plain-print-pdf/README.md) | Plain black-and-white print-friendly PDF styling specification | 黑白朴素打印友好型 PDF 样式规范 |
| [`scanned-pdf-to-epub`](skills/scanned-pdf-to-epub/README.md) | Scanned PDF to readable EPUB conversion (OCR by vision subagent) | 扫描版 PDF 转可读 EPUB（视觉子代理识别） |
| [`send-email`](skills/send-email/README.md) | SMTP email sending | SMTP 邮件发送 |
| [`wake-on-lan`](skills/wake-on-lan/README.md) | Wake-on-LAN remote wake-up | 远程唤醒局域网计算机 |
| [`zurl`](skills/zurl/README.md) | Zurl short link service management | Zurl 短链接服务管理 |

## 开发文档

仓库规范与开发流程请见 [AGENTS.md](AGENTS.md)，各技能的详细维护说明见对应子目录下的 `AGENTS.md`。
