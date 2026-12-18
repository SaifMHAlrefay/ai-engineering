# Claude API and platform facts — VOLATILE (last verified December 2026)

Re-check docs.claude.com / platform.claude.com before hard-coding anything here.

## Models and prices (per million tokens)

| Model | Input / output | 5-min cache write / 1-h write / cache hit |
|---|---|---|
| Claude Fable 5.2 | $8 / $40 | $10 / $16 / $0.20 |
| Claude Opus 5.5 | $4 / $20 | $5 / $8 / $0.20 |
| Claude Sonnet 5.5 | $2 / $10 | $2.50 / $4 / $0.10 |
| Claude Haiku 5.5 (prompts ≤100K) | $0.10 / $0.50 | — |
| Claude Haiku 5.5 (prompts >100K) | $0.50 / $2.50 | — |
- Fable 5.2 targets demanding reasoning and long-horizon agentic work; Opus 5.5 is a common
  default starting point. Releases: Opus 5.5 (22 Sep 2026), Sonnet 5.5 (28 Sep), Haiku 5.5 (7 Oct),
  Fable/Mythos 5.2 (9 Nov 2026).
- Model IDs: `claude-opus-5-5`, `claude-haiku-5-5` confirmed on official pages;
  `claude-sonnet-5-5`, `claude-fable-5-2` follow the pattern — verify.
- Claude 4.6+ models get the full 1M-token context at standard price (Haiku 5.5 has its own
  long-prompt tier). US-only inference ×1.1. Fast mode: Fable 5.2 $16/$80, Opus 5.5 $8/$40; not
  available with Batch.

## Prompt caching

- Writes: 5-minute TTL = 1.25× base input; 1-hour (`"ttl": "1h"`) = 2×. Reads: 0.1× base (0.05× on
  Opus/Sonnet 5.5; 0.025× on Fable/Mythos 5.1–5.2).
- Break-even: 5-min cache after one read; 1-hour cache after two.
- Up to 4 breakpoints (automatic caching uses one); lookback window 20 blocks.
- Minimum cacheable prompt: 512 tokens on 5.x models (older models 1,024–4,096) — below it, the
  prompt is silently not cached.
- Changing the effort level can invalidate cached message blocks.

## Batch API

50% off input and output; up to 100,000 requests or 256 MB per batch; results within 24 hours or
expiry; separate rate limits; beta header `output-300k-2026-03-24` allows up to 300K output tokens
per batch request.

## Thinking and effort

- `output_config.effort`: low | medium | high | xhigh | max — applies to all output tokens.
  Defaults: high on most models; medium on Opus 5.5 and Haiku 5.5.
- Opus 5.5 and Fable 5.2: adaptive thinking always on — `thinking: {"type":"disabled"}` returns
  400 on Opus 5.5. Sonnet 5.5: `thinking: {"type":"between_tools"}` skips up-front thinking.
- `budget_tokens` still works but docs recommend `thinking: {type: "adaptive"}` + effort.

## Feature status

- GA: tool use, structured outputs (`output_config.format`; `strict: true` for tools), Files API.
- No beta header: tool search (regex/BM25, with `defer_loading`), programmatic tool calling
  (`code_execution_20260120`+ and `allowed_callers`), web search ($10 per 1,000 searches),
  web fetch, memory tool.
- Beta: MCP connector (`mcp-client-2025-11-20`; `mcp-client-2026-09-15` adds tool-list pinning).

## MCP

- Current spec **2026-07-28**: removes protocol-level sessions and the `Mcp-Session-Id` header;
  every request carries protocol version and client capabilities in `_meta`; mandatory
  `server/discover`; Multi Round-Trip Requests; Tasks moved to an official extension; formal
  reverse-DNS extension IDs.
- Previous 2025-11-25 added URL-mode elicitation, icons, tool calling inside sampling, OAuth
  Client ID Metadata Documents, OIDC discovery, and says input-validation errors should be returned
  as tool-execution errors. Servers built on 2025-11-25 sessions or experimental Tasks need migrating.

## Agent Skills

Open standard (agentskills.io), donated by Anthropic to the Linux Foundation's Agentic AI
Foundation (Oct 2026). Folder with `SKILL.md` (YAML frontmatter: `name` ≤64 chars, `description`
saying what and when) plus optional `scripts/`, `references/`, `assets/`. Progressive disclosure:
~100 tokens of metadata at startup, body (keep under ~500 lines / 5,000 tokens) on activation,
references on demand. Validate with `skills-ref validate`.
