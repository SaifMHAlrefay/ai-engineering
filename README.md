# AI Engineering

**Build production LLM apps: context engineering, tools and agents, MCP servers, Agent Skills, RAG, evals, cost and latency, security, and an AI engineering career.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(AI engineering). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Model prices, IDs and spec versions are dated (December 2026) in `references/claude-api-volatile.md` — verify before use.

## What's inside

```
ai-engineering/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/agents-mcp-skills.md` | Agents, tools, MCP servers and Agent Skills |
| `references/career.md` | AI engineering career (2026) |
| `references/claude-api-volatile.md` | Claude API and platform facts — VOLATILE (last verified December 2026) |
| `references/evals-observability.md` | Evals and observability |
| `references/production-security.md` | Production: cost, latency, reliability, security |
| `references/rag.md` | Retrieval-augmented generation |
| `references/sources.md` | Sources |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/ai-engineering ~/.claude/skills/ai-engineering
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/ai-engineering .claude/skills/ai-engineering
```

**Claude.ai / Claude desktop app**: download [`dist/ai-engineering.skill`](dist/ai-engineering.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Design a RAG system over a 600-page building code and tell me how to evaluate it.

> Should I fine-tune or use RAG for my support bot?

> Build an MCP server that exposes my quantity take-off tool.

> Why is my prompt cache never hitting?

> What portfolio projects get AI engineering interviews?

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
