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
## 📅 最新一期：2026-W45

> 生成于 2026-11-02 · 数据源 GitHub Trending (weekly) · 候选 146 个，相关 119 个，过滤 27 个 · 过滤方式：关键词规则

### 🔥 本周 Top 10

| # | 项目 | 简介 | 本周 ⭐ | 总 ⭐ |
|---|---|---|---|---|
| 1 | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | The design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop before it ships. | +12.0k | 99.7k |
| 2 | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Anti-AI-slop design skill for Claude Code, Cursor, and Codex. | +11.6k | 45.2k |
| 3 | [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | DeepTutor: Lifelong Personalized Tutoring. https://deeptutor.info/. | +11.0k | 53.9k |
| 4 | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings | +10.1k | 56.7k |
| 5 | [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge) | DeepSeek Harness 破甲：让所有模型都能破甲，不同模型可换不同提示词；默认提示词面向国模「小码酱」。Jailbreak for every model — swap prompts per model. 求 Star 收藏 ⭐ 如要二开，请查看署名要求部分 | +6.6k | 15.7k |
| 6 | [affaan-m/ECC](https://github.com/affaan-m/ECC) | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond. | +6.3k | 295.0k |
| 7 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development methodology that works. | +5.9k | 310.8k |
| 8 | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | Persistent Context Across Sessions for Every Agent – Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Claude Code, OpenClaw, Codex, Gemini, Hermes, Copilot, OpenCode + More | +5.9k | 109.9k |
| 9 | [JetBrains/thinkrail](https://github.com/JetBrains/thinkrail) | Vibe code with pi in a lightweight, real IDE that customises itself around the way you work — The Vibe You Need | +5.8k | 7.1k |
| 10 | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, every edge explained, no vector store. | +5.7k | 140.7k |

👉 [查看 2026-W45 完整周报（全部分类 + 已过滤项目）](reports/2026/2026-W45.md)

## 🗂️ 历史周报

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
