# Agents, tools, MCP servers and Agent Skills

## Agent patterns (Anthropic, "Building effective agents")

| Pattern | Use when |
|---|---|
| Prompt chaining | Task splits into fixed steps with checks between them |
| Routing | Inputs fall into categories needing different prompts/models |
| Parallelisation (sectioning / voting) | Independent subtasks, or multiple attempts to vote |
| Orchestrator–workers | Subtasks can't be known in advance |
| Evaluator–optimiser | Clear criteria and iterative refinement helps |
| Autonomous agent | Open-ended problems where the path depends on results; needs sandboxing, stop conditions, budgets |

Agent loop essentials: clear goal and stop condition, tool budget/step limit, checkpoints for
human approval, error recovery (tool errors returned to the model), memory/summary of progress,
logging of every step.

## Tool design checklist

Names that say what they do · one job per tool · JSON schema with descriptions, enums and
examples · validate inputs and return helpful errors (as tool errors, so the model can correct
itself) · paginate and truncate large outputs with a "next" cursor · idempotent where possible ·
dry-run mode for destructive tools · tool search/deferred loading when there are many tools.

## Building an MCP server

1. Choose transport: stdio (local tools) or Streamable HTTP (remote).
2. Use an official SDK (TypeScript, Python, others); target spec **2026-07-28** (stateless:
   protocol version and capabilities in `_meta` on each request; implement `server/discover`).
3. Expose **tools** (actions), **resources** (readable data) and **prompts** (templates) only as needed.
4. Auth for remote servers: OAuth per the spec's authorisation section; never accept tokens meant
   for other services (token passthrough).
5. Validate every input; least privilege; rate limits; audit log.
6. Test with the MCP Inspector and with real clients (Claude Code, Claude apps).
7. Document each tool's side effects.

## Authoring an Agent Skill

- Folder `<name>/SKILL.md` with frontmatter `name` (≤64 chars, lowercase-hyphen) and
  `description` (what it does + when to use it — this is what triggers it).
- Body under ~500 lines: method, rules, decision tables; long material in `references/`; scripts
  in `scripts/`; templates in `assets/`.
- Write triggers the way users actually ask; test with sample prompts; validate with
  `skills-ref validate`; keep volatile facts in a dated reference file.
