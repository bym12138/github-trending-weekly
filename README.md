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
## 📅 最新一期：2026-W47

> 生成于 2026-11-16 · 数据源 GitHub Trending (weekly) · 候选 144 个，相关 122 个，过滤 22 个 · 过滤方式：关键词规则

### 🔥 本周 Top 10

| # | 项目 | 简介 | 本周 ⭐ | 总 ⭐ |
|---|---|---|---|---|
| 1 | [meta/astryx](https://github.com/meta/astryx) | An open source design system that's fully customizable and agent ready | +13.5k | 29.1k |
| 2 | [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | Hunt down social media accounts by username across social networks | +10.4k | 112.7k |
| 3 | [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | The best way to control Claude Code, Codex and more from any computer or phone | +9.3k | 61.9k |
| 4 | [anthropics/skills](https://github.com/anthropics/skills) | Public repository for Agent Skills | +6.1k | 195.5k |
| 5 | [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) | Keep your coding agent up to date with the latest web best practices | +5.7k | 7.5k |
| 6 | [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) | Open-source Grok Bot alternative with a virtual machine that bots can use | +5.5k | 23.7k |
| 7 | [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Open-source plugin for designing and reviewing software with agents | +5.1k | 20.0k |
| 8 | [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | Computer use CLI for AI agents | +4.7k | 24.4k |
| 9 | [we-promise/sure](https://github.com/we-promise/sure) | The personal finance app for everyone (by everyone) | +4.6k | 15.8k |
| 10 | [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。 LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-free scheduled runs. | +4.5k | 72.6k |

👉 [查看 2026-W47 完整周报（全部分类 + 已过滤项目）](reports/2026/2026-W47.md)

## 🗂️ 历史周报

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
