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
## 📅 最新一期：2026-W50

> 生成于 2026-12-07 · 数据源 GitHub Trending (weekly) · 候选 134 个，相关 119 个，过滤 15 个 · 过滤方式：关键词规则

### 🔥 本周 Top 10

| # | 项目 | 简介 | 本周 ⭐ | 总 ⭐ |
|---|---|---|---|---|
| 1 | [stablyai/orca](https://github.com/stablyai/orca) | Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). Available on desktop, mobile and remote runtime. | +15.2k | 161.8k |
| 2 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | A Claude Code skill bundle for bug hunting and external red-team work - 85 skills, 16 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identity + infrastructure attack matrices. | +8.0k | 36.1k |
| 3 | [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | A collection of DESIGN.md files analysis by popular brand design systems. Drop one into your project and let coding agents generate a matching UI. | +5.9k | 136.3k |
| 4 | [obra/superpowers](https://github.com/obra/superpowers) | An agentic skills framework & software development methodology that works. | +5.6k | 334.1k |
| 5 | [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else. | +5.0k | 217.8k |
| 6 | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote. | +4.7k | 206.2k |
| 7 | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 54 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop. | +4.7k | 80.1k |
| 8 | [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | Agent skill: design any process, idea, or problem into an ICM workspace (folder structure as agent architecture), or restructure an existing folder into one | +4.5k | 7.8k |
| 9 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | Big AI models on any consumer hardware: one-click install for Windows / Linux / Mac. Strata inference engine supports all Intel, AMD, Nvidia and Apple hardware. | +4.4k | 55.2k |
| 10 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | The #1 agentic social search engine. AI agent skill that researches any topic across Reddit, X, YouTube, TikTok, HN, Polymarket & 15+ sources. | +4.2k | 81.6k |

👉 [查看 2026-W50 完整周报（全部分类 + 已过滤项目）](reports/2026/2026-W50.md)

## 🗂️ 历史周报

- [2026-W50](reports/2026/2026-W50.md)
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
