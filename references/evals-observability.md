# Evals and observability

## Building an eval set

- Start from **real inputs** and real failures (logs, user reports), not invented ones.
- Cover: typical cases, edge cases, adversarial inputs (prompt injection attempts), cases that
  should be refused or answered "not found", both languages if bilingual.
- 20–50 cases to start; grow with every bug found. Version the set with the code.

## Grading

1. **Deterministic checks first**: JSON schema validity, regex, exact match, tool called with
   the right arguments, latency/cost thresholds.
2. **LLM-as-judge** for open-ended quality, with a written rubric (criteria + scale + examples).
   - Known biases (Zheng et al., "Judging LLM-as-a-Judge", NeurIPS 2023): position bias, verbosity
     bias, self-preference.
   - Mitigate: pairwise comparison with randomised order (run both orders), reference answers,
     concise rubric, a different model family as judge where possible.
   - **Calibrate** against 50–100 human labels; report agreement (Cohen's κ) before trusting it.
3. **Human review** of a sample every release.

## Process

- Run the suite in CI on every prompt, model, tool or retrieval change; block merges on
  regressions beyond a threshold.
- Change one variable at a time (model OR prompt OR retrieval).
- Offline evals before release; online evals after (sampled traces scored by judge, user feedback,
  task success rates).
- Keep a dashboard: pass rate by category, cost/latency percentiles, failure examples.

## Observability

- Trace every call: inputs (redacted), outputs, tool calls, retrieved IDs, tokens, latency, cost,
  model version, prompt version.
- Tools: Langfuse (open source, self-hostable), LangSmith, Braintrust; OpenTelemetry GenAI semantic
  conventions for vendor-neutral traces (check their stability status).
- Alert on error rates, latency spikes, cost per user/day, and judge-score drops.
