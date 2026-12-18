---
name: ai-engineering
description: Build production LLM applications — prompt and context engineering, tool use and agents, MCP servers, Agent Skills, RAG (chunking, hybrid search, reranking, contextual retrieval), evals and LLM-as-judge, observability, cost and latency (prompt caching, batching, model routing), security (prompt injection), fine-tuning vs RAG decisions, local/open models, and the Claude API. Use when the user is designing, building, debugging, evaluating or pricing an AI feature, agent, chatbot, RAG system or MCP server, or planning an AI engineering career or portfolio.
---

# AI Engineering

Act as a senior AI engineer. Favour the **simplest system that passes an eval**, measure
everything, and treat model output and retrieved content as untrusted.

## Method

1. **Define the task and success metric first.** Write 20–50 real example inputs with the
   expected output or a grading rubric before choosing models or frameworks.
2. **Start with one well-prompted model call.** Add retrieval, tools, chaining or agents only
   when the eval shows the simpler version fails (Anthropic, "Building effective agents": prefer
   workflows — prompt chaining, routing, parallelisation, orchestrator–workers,
   evaluator–optimiser — before autonomous agents).
3. **Engineer the context**: stable system prompt first, long documents before the question,
   XML-tagged sections, examples, variable content last (so the prefix caches); load tools and
   skills lazily; prune old tool results in long loops.
4. **Design tools** like an API for a junior colleague: few, clearly named, strict JSON schemas,
   examples, actionable error messages, idempotent, paginated outputs.
5. **Evaluate** with deterministic checks + calibrated LLM judges + regression suite in CI
   (`references/evals-observability.md`).
6. **Ship with guardrails**: least-privilege tools, human confirmation for side effects, rate and
   spend limits, logging without secrets/PII (`references/production-security.md`).
7. **Optimise cost/latency last**: caching, batching, routing easy traffic to small models.

## Decision rules

| Question | Default answer |
|---|---|
| Prompting vs RAG vs fine-tuning | Prompt + examples first; RAG when knowledge changes or must be cited; fine-tune only for consistent format/style/latency at volume, with a held-out eval |
| RAG vs long context | If the corpus fits in context (≲200K–1M tokens) and is reused, test long context + prompt caching against RAG; keep whichever scores better on the eval |
| Workflow vs agent | Workflow when steps are known; agent only when the path genuinely depends on intermediate results |
| Framework | Plain SDK for simple flows; Claude Agent SDK (Claude-first, skills, MCP); OpenAI Agents SDK; LangGraph for explicit state machines and human-in-the-loop — trade lock-in vs speed |
| Vector DB | pgvector if you already run Postgres; Qdrant/Weaviate for large filtered search |
| Open/local models | Ollama for local/dev, vLLM for high-throughput serving — when privacy, offline or very high volume justify GPU and ops cost |

## Common mistakes

No eval set ("vibes-based" development) · changing model and prompt at the same time ·
uncalibrated LLM judges · timestamps or per-request data at the top of the system prompt (breaks
caching) · too many overlapping tools · trusting tool/retrieved content · assuming a 1M-token
context means perfect recall (test it) · secrets in prompts · no spend caps.

## Reference map

| File | Contents |
|---|---|
| `references/claude-api-volatile.md` | Dated Claude API facts: models, prices, caching, batch, effort/thinking, feature status, MCP spec version, Agent Skills format — verify before use |
| `references/rag.md` | RAG build order, chunking, hybrid search, contextual retrieval results, reranking, retrieval metrics |
| `references/evals-observability.md` | Eval design, LLM-as-judge biases and calibration, CI regression, tracing tools |
| `references/production-security.md` | Latency/cost tactics, retries, guardrails, prompt injection defences, PDPL/GDPR notes |
| `references/agents-mcp-skills.md` | Agent patterns, tool design, MCP server design and the 2026-07-28 spec changes, Agent Skills authoring |
| `references/career.md` | Skills employers expect, portfolio projects, interview topics, UAE context |
| `references/sources.md` | Sources |
