# Hi, I'm Jinming (Jimmy) Shi 👋

**AI & Automation Engineer** — I build LLM-powered systems that run unattended in production, and stay running.

🔗 **Portfolio: [jinmingshi1.github.io](https://jinmingshi1.github.io)** · 📫 [lkwinderman@gmail.com](mailto:lkwinderman@gmail.com)

## What I build

- 🤖 **Multi-agent LLM research system** — two domain agents (tech & finance) on a self-managed ARM cloud VM: RSS aggregation → live market/macro data → LLM deep-research with source-citation constraints → structured reports to Discord + Notion. Running 2×/day, unattended, for months.
- 📈 **[Automated daily stock analysis](https://github.com/JinmingShi1/daily_stock_analysis)** — zero-infrastructure quant pipeline on GitHub Actions with LLM commentary; hardened the delivery layer (rate-limit backoff, report batching: 65 messages → 1).
- 🔗 **Self-hosted n8n workflows** — including a daily French-learning assistant: podcast audio → transcript scrape → LLM study guide, delivered in-app.
- 🎬 **Bilingual subtitles Chrome extension (MV3)** — fetch/XHR interception, multi-format subtitle parsing (VTT/TTML), batched LLM translation, timeline-synced overlay.
- 📊 **Quantitative backtesting engine** — Python framework with clean layering: data/cache → strategy → execution → equity curves.

## How I work

- **Production-first**: retries with backoff, idempotent publishing, deduplication, secrets hygiene — built for nobody watching.
- **LLMs beyond the API call**: context assembly, multi-source fusion, cost & rate-limit management, hallucination guardrails.
- **Cost as a constraint**: free-tier compute + open-source tooling + efficient LLM usage ≈ near-zero-cost production pipelines.

`Python` `JavaScript` `LLM APIs` `Docker` `Linux/ARM` `GitHub Actions` `n8n` `cron` `REST APIs`
