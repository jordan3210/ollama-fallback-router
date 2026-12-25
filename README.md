# Ollama Fallback Router for n8n (Free Starter)

A minimal, zero-cost n8n workflow + Docker starter to route AI prompts to local **Ollama** first and cut your LLM API bills to **$0**.

## Quick Start

1. Run `docker compose up -d`
2. Pull a fast local model: `docker exec ollama ollama pull qwen3:4b`
3. Open n8n at `http://localhost:5678` and import `ollama-starter-workflow.json`.

## Want the Full Production Stack?

Upgrade to the **Zero-Cost Local AI & Multi-Agent Stack ($29)** on Gumroad to get:
- OpenAI-compatible **Quota Router** with automatic **80% circuit breaker** & SQLite cost-savings tracker
- **1-Click Telegram Approval Gate** workflow for autonomous AI agents
- **Weekly Reddit Trend Scout** workflow (0 API keys required)
- Full `docker-compose.yml` + lifetime updates

> **Get the Full Pack ($29):** https://redabuzz.gumroad.com/l/zero-cost-ai-stack
> **Or grab the Complete Self-Hosted AI Factory Bundle ($69 — includes the Faceless Clipping Factory):** https://redabuzz.gumroad.com/l/complete-ai-factory-bundle
