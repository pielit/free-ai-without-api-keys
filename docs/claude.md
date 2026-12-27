# 🤖 Claude — Anthropic (Dec 2026 snapshot)

Claude is Anthropic's assistant and model family. As of December 2026 it is the leading model for long-running agentic work and coding.

## Consumer plans ([claude.com/pricing](https://claude.com/pricing))

| Plan | Price | What you get |
|---|---|---|
| **Free** | $0 | Limited usage every 5h + weekly; web/desktop/mobile chat, search, files, code, Artifacts, memory, Design/Slides/Docs/Sheets |
| **Pro** | $17/mo (annual) / $20 monthly | More usage, Opus access, Claude Code, Projects, Fable via usage credits, Chrome & Microsoft 365 integration |
| **Max** | $100/mo | 5× Pro usage, Fable up to half weekly limit, **$100/mo API credits**, early access |
| **Ultra** | $200/mo | No 5-hour limit (verified accounts), 10× weekly usage, **$200/mo API credits** |

## Current model family ([platform docs](https://platform.claude.com/docs/en/about-claude/pricing))

| Model | Context | Input | Output | Notes |
|---|---|---|---|---|
| Claude Fable 5.2 | 1M | $8/MTok | $40/MTok | Flagship reasoning & long-horizon agentic work |
| Claude Opus 5.6 | 1M | $4/MTok | $20/MTok | Long-running agentic coding (Terminal-Bench #1 as of Dec 2026) |
| Claude Sonnet 5.6 | 1M | $2/MTok | $10/MTTok | Best speed/intelligence balance |
| Claude Haiku 4.5 | 200K | $1/MTok | $5/MTok | Fast & cheap |

Legacy models (Opus 4.x at $5/$25, Sonnet 4.5 at $3/$15) still available. Prompt caching: 5-min TTL reads cost ~10% of input.

**API:** no free tier and no trial credits — minimum $5 prepaid. Max/Ultra plans include monthly API credits instead.

## What Claude is best at (Dec 2026, independent boards)

- **Long jobs an AI does alone** — Arena Agent Index #1 (1,431) vs ChatGPT #2 (1,385); METR measured ~39–40 hours on autonomous tasks
- **Coding agents** — Arena Coding Index #1 (1,461); Claude Code scores 58 vs Codex 55
- **Hard new puzzles** — ARC-AGI-3: 81.2% (ChatGPT's newest untested; Gemini 65.1%)
- **Screenshot code-fixing** — Vals SWE-bench Multimodal: 70.2% vs ChatGPT 43.1%
- **Weakest at**: images & video (not supported), latency (273 s at full effort — slowest of the frontier), price ($26.54 avg per test task, vs DeepSeek $0.60)

## What the community actually talks about (real threads)

The Chinese dev community ([V2EX /go/claude](https://www.v2ex.com/go/claude), 1,493 topics) is very active on Claude — recurring themes as of late 2026:

- **Account availability friction** — threads full of users in unsupported regions fighting KYC and bans: [one tally of losses after a ban](https://www.v2ex.com/t/1267951) (subscription money seized, replacement accounts dying within 12–26 hours), [trading notes on what worked](https://www.v2ex.com/t/1267943), [Ultra bans after enabling Duet](https://www.v2ex.com/t/1267831). If you're in a supported region with a clean payment method, none of this touches you.
- **Policy strictness** — [models refusing to write anti-bot-bypass scrapers](https://www.v2ex.com/t/1267982); all frontier labs' models refuse the same things.

Bottom line from the boards: Claude's biggest real-world risk isn't quality — it's account/payment friction if you're outside supported regions.