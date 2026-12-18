# Production: cost, latency, reliability, security

## Cost and latency

- Stream responses (perceived latency).
- Prompt caching for stable prefixes (system prompt, tools, documents); keep variable data last.
- Batch API for anything not interactive (50% off).
- Route easy/high-volume traffic to small models; escalate on low confidence.
- Set `max_tokens` and effort per feature; log tokens per feature and per user.
- Retry 429/529/5xx with exponential backoff + jitter; respect `retry-after`; idempotency for
  side-effecting tools.
- Spending caps and alerts at the provider; per-user rate limits in your app.

## Security (OWASP Top 10 for LLM Applications 2025; Agentic Top 10)

- **Prompt injection (LLM01)** is unsolved: treat all retrieved, uploaded and tool content as
  untrusted data.
- **Least privilege**: tools scoped to the current user's permissions; read vs write separated;
  human confirmation for sending, paying, deleting, publishing.
- **Break the "lethal trifecta"** (private data + untrusted content + an exfiltration channel) —
  remove one leg per session; allow-list egress domains; don't render model-generated links/images
  that can carry data.
- **Output handling (LLM05)**: validate against schemas; never `eval` or pass to shell/SQL
  unparameterised; encode before rendering.
- **Secrets** never in prompts (assume system prompts leak); keys stay server-side.
- **MCP/skills supply chain**: review third-party servers and skills (they can carry hidden
  instructions); pin versions; isolate.
- **Unbounded consumption (LLM10)**: token, tool-call and cost limits per request and per user.

## Privacy

Redact PII before logging; set retention; tell users what is processed. UAE users: Federal
Decree-Law 45/2021 (PDPL) — executive regulations were still pending in late 2026; EU users: GDPR.
Prefer providers' zero-data-retention or regional options where required.
