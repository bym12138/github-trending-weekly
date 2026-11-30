# 🔥 GitHub AI 热点周榜

[![Weekly Report](https://github.com/bym12138/github-trending-weekly/actions/workflows/weekly.yml/badge.svg)](https://github.com/bym12138/github-trending-weekly/actions/workflows/weekly.yml)

每周一自动抓取 [GitHub Trending](https://github.com/trending?since=weekly) 周榜，**只保留与 AI、软件开发、产品相关的项目**，过滤掉翻墙代理、加密货币、外挂破解、教程合集等噪音，生成一份中文周报。

- ⏰ **更新时间**：每周一 北京时间 09:00（GitHub Actions 自动运行）
- 🎯 **关注方向**：AI Agent / 编程助手、模型与推理、AI 应用、开发者工具、产品
- 📦 **数据可复用**：每期都保留原始 JSON，方便做长期趋势分析

## 📑 分类说明

| 分类 | 包含内容 |
|---|---|
| 🤖 AI Agent / 编程助手 | Agent 框架、MCP、Claude Code / Codex / Cursor 插件与 Skills、Computer Use |
| 🧠 模型 / 训练 / 推理 | 开源模型、推理引擎、微调训练、语音 / 多模态模型 |
| ✨ AI 应用 | 基于大模型的应用、RAG、Chatbot、AIGC |
| 🛠️ 开发者工具 / 基础设施 | CLI、框架、数据库、编辑器、DevOps、工具链 |
| 📦 产品 / 应用 | 桌面 / 移动应用、自托管工具、效率产品、开源替代品 |

<!-- WEEKLY:START -->
## 📅 最新一期：2026-W49

> 生成于 2026-11-30 · 数据源 GitHub Trending (weekly) · 候选 148 个，相关 122 个，过滤 26 个 · 过滤方式：关键词规则

### 🔥 本周 Top 10

| # | 项目 | 简介 | 本周 ⭐ | 总 ⭐ |
|---|---|---|---|---|
| 1 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices. | +11.1k | 29.2k |
| 2 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。 | +5.3k | 19.0k |
| 3 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary | +4.9k | 77.8k |
| 4 | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours. | +4.5k | 73.3k |
| 5 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond. | +4.3k | 313.2k |
| 6 | [anthropics/skills](https://github.com/anthropics/skills) | Public repository for Agent Skills | +3.5k | 202.5k |
| 7 | [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Local video editor for coding agents: 42 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys. | +3.0k | 12.8k |
| 8 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini CLI, Claude Code, Cursor. | +2.4k | 14.6k |
| 9 | [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) | Open-source Grok Bot alternative with a virtual machine that bots can use | +2.4k | 29.2k |
| 10 | [n8n-io/nod](https://github.com/n8n-io/nod) | Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n. | +2.1k | 5.4k |

👉 [查看 2026-W49 完整周报（全部分类 + 已过滤项目）](reports/2026/2026-W49.md)

## 🗂️ 历史周报

- [2026-W49](reports/2026/2026-W49.md)
- [2026-W48](reports/2026/2026-W48.md)
- [2026-W47](reports/2026/2026-W47.md)
- [2026-W45](reports/2026/2026-W45.md)
- [2026-W44](reports/2026/2026-W44.md)
- [2026-W43](reports/2026/2026-W43.md)
<!-- WEEKLY:END -->

## ⚙️ 工作原理

```
GitHub Trending 周榜（总榜 + 9 个语言榜，去重约 150 个候选）
        │
        ▼
GitHub API 补充 topics / 创建时间（🆕 标记 30 天内新项目）
        │
        ▼
过滤 + 分类 ── 有 ANTHROPIC_API_KEY → Claude 判断相关性、写中文简介和趋势观察
        │      └ 没有 / 调用失败   → 关键词规则（scripts/rules.py）
        ▼
reports/年/YYYY-Www.md（周报）  data/年/YYYY-Www.json（原始数据）  README（最新一期）
```

## 📁 目录结构

```
├── .github/workflows/weekly.yml   # 定时任务：每周一运行并提交结果
├── scripts/
│   ├── trending.py                # 抓取、过滤、生成报告
│   └── rules.py                   # 抓取范围、分类关键词、排除词、白名单
├── reports/                       # 每周中文周报（Markdown）
└── data/                          # 每周原始数据（JSON）
```

## 🛠️ 自己部署

1. Fork 本仓库
2. （可选）在 `Settings → Secrets and variables → Actions` 添加 `ANTHROPIC_API_KEY`，启用 Claude 过滤和中文总结；不配置则只用关键词规则
3. 在 `Actions` 页面启用 workflow，可手动点 `Run workflow` 立即生成一期

本地运行：

```bash
pip install -r requirements.txt
GITHUB_TOKEN=$(gh auth token) python scripts/trending.py           # 有 ANTHROPIC_API_KEY 时自动用 Claude
GITHUB_TOKEN=$(gh auth token) python scripts/trending.py --no-llm  # 只用关键词规则
```

## ✏️ 自定义过滤规则

编辑 [`scripts/rules.py`](scripts/rules.py)：

- `LANGUAGES`：抓取哪些语言的周榜
- `CATEGORIES`：各分类的关键词（按顺序匹配，命中第一个即归类）
- `EXCLUDE_KEYWORDS`：噪音关键词，命中即过滤
- `ALLOW_OWNERS`：白名单组织，直接视为相关

## 📄 License

MIT
