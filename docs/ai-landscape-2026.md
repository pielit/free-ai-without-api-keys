# 🌍 The AI landscape — December 2026

> Snapshot of the frontier assistants and open models, from independent leaderboards (Artificial Analysis, LMArena, METR, ARC-AGI) read 13–27 Dec 2026. No assistant is best at everything: **choose by job, not by brand.**

## Who is best at what

| Job | Winner (Dec 2026) | Notes |
|---|---|---|
| Everyday chat (Arena Text, 9.24M votes) | **Gemini** (#1–3 all Google) | Claude's best is #5; ChatGPT's newest unrated |
| Building websites & apps (Arena WebDev) | **ChatGPT** (#1, +133 pts) | Claude #2, Gemini #7 |
| Coding agents | **Claude** (Arena #1) / **Gemini** (AA #1 w/ Antigravity) | Too close to call |
| Long autonomous jobs (Agent Index, METR) | **Claude** (#1) | ~39–40 h autonomous runs |
| Overall reasoning (AA Intelligence Index) | **tie**: Claude 65 / ChatGPT 64 / Gemini 62 | DeepSeek 32, Grok 35 |
| Hard new puzzles (ARC-AGI-3) | **Claude** 81.2% | Gemini 65.1%; DeepSeek/Grok ≈ 1–2% |
| Images (Arena T2I) | **ChatGPT** (#1–4 all OpenAI) | Grok #9; Gemini #7 |
| Video (Arena T2V) | **Gemini** (#1–3 Google) | Grok #5; ChatGPT shut Sora in Mar 2026 |
| Real-time / X (Twitter) info | **Grok** | Native access to X firehose |
| Cost per test task (AA) | **DeepSeek** $0.60 | ChatGPT $6.13, Gemini $6.44, Claude $26.54 |
| First-answer latency (full effort) | **DeepSeek/Grok** ~37–39 s | Gemini 55 s; Claude slowest 273 s |

Company safety practices (FLI AI Safety Index, Winter 2026): Anthropic **C** (2.20, best of the frontier), OpenAI **D+** (1.58), Google **D+**. All frontier assistants scored poorly on admitting ignorance on open-domain questions.

## Open-weight models (run them yourself — no API key)

| Model | Released | AA Index | License | Notes |
|---|---|---|---|---|
| **Kimi K3.1 Pro** (Moonshot) | Nov 2, 2026 | 43.2 | Kimi K3.1-Pro License | #1 open; 2.8T params / 104B active; 1M context; ~1.56 TB download — datacentre only |
| **DeepSeek V4.1 Flash** (1214 build) | Oct 17, 2026 | 39.6 | **MIT** | Best open value per token ($0.15/$0.60 per 1M off-peak); #18 Arena WebDev; chat app is free |
| DeepSeek V4 Pro | earlier | 23 | MIT | Older flagship |

Open models trail the frontier by ~20+ points on reasoning, but for coding, summarising *given* documents and long-context work they're excellent and effectively free if self-hosted. `chat.deepseek.com` is free and effectively uncapped.

## Local & keyless tooling

For the full keyless/local toolbox (Ollama, ComfyUI, SD WebUI, whisper.cpp, Z-Image-Turbo, …) see the [main README](../README.md#️-run-it-yourself--truly-free-offline-unlimited).

## Pricing quick reference (Dec 2026)

- **Claude**: Free / Pro $17–20 / Max $100 / Ultra $200 — API from $2 (Sonnet 5.6) to $8+$40 (Fable 5.2) per MTok
- **ChatGPT**: Free / Go $8 / Plus $20 / Pro $100+ (Pro adds up to $500/mo API credits)
- **Gemini**: strong free tier in Google apps; AI Studio free quota
- **DeepSeek**: $0.15–$0.60 per 1M tokens off-peak; free chat

Sources: [toolsko frontier comparison](https://toolsko.com/research/frontier-models) (14 Dec), [topllm.dev](https://topllm.dev/best-llm), [felloai](https://felloai.com/best-ai-models/), vendor pricing pages.