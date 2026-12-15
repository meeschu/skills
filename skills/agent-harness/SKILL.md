---
name: agent-harness
description: Reference for agent harness engineering - the runtime around an LLM that owns the agent loop, context, tools, state, permissions, verification and observability. Use when designing, reviewing or debugging an agent harness or a repository harness (CLAUDE.md, hooks, subagents, CI gates), when evaluating an agent framework against a component checklist, when assessing prompt-injection / exfiltration risk (lethal trifecta), when setting up creator-verifier review, or when comparing runtime harness vs repository harness vs orchestrator.
license: CC BY-SA 4.0. Adapted from Florian Bruniaux, claude-code-ultimate-guide. See LICENSE.txt.
---

# Agent Harness Engineering

The full guide lives in `references/agent-harness.md` (~700 lines, ~30k tokens). Do not load it whole. Find the section you need with grep on its headings, then read only that range.

```bash
grep -n '^#' references/agent-harness.md
```

## Core frame

- Evaluate the **model-harness pair**, not either alone. Harness choice can change cost per solved task by an order of magnitude while barely moving pass rate; report the pair, the task set and the budget.
- Keep four layers apart: **model**, **runtime harness** (Claude Code, Codex: owns the loop), **repository harness** (CLAUDE.md, setup, tests, task state), **orchestrator** (schedules runs, does not own the inner loop).
- Three properties separate a harness from a wrapper: **executability** (verifies what the agent did), **inspectability** (actionable diagnostics), **statefulness** (state lives outside the context window).

## Section map

| Need | Section in the reference |
|---|---|
| Which layer a product or fix belongs to | 0. Four layers, four responsibilities |
| Evaluation checklist for a harness or framework | 2. The nine components (loop, context, tools, sub-agents, skills, persistence, prompt assembly, hooks, permissions) |
| Where Claude Code implements each component | 2. "Claude Code implementation checkpoint" |
| Prompt injection and data exfiltration risk | 3. The Lethal Trifecta: private data + untrusted content + external communication |
| Agents in CI/CD, test selection | 4. CI/CD agentic patterns |
| Testing against fake external services | 5. Digital twin testing |
| What to instrument | 6. Observability stack |
| Anti-patterns, stacking controls, behavioral evidence | 7. Test distribution and component-stacking anti-patterns |
| Reviewer agents and who owns which decision | 8. Creator-verifier pattern, Judgment allocation |
| Overall diagram | 9. Reference architecture |
| Automated harness improvement | 11. Harness optimizers and meta-harnesses |

## How to apply it

1. Name the layer the problem lives in before proposing a fix.
2. When the same correction recurs, move it into the earliest mechanical control that catches it (test, lint rule, hook, type, skill, verifier); keep prose for what cannot be enforced.
3. Prefer structural isolation (sandbox, network allowlist, scoped credentials) over more approval prompts.
4. For review, give the verifier the requirements, the artifact and the evidence, not the creator's reasoning, and ask pass/fail per requirement.
5. The guide labels its own confidence and evidence quality. Carry those labels through: practitioner talks and single-snapshot code readings are not controlled results.

## Caveats

- Snapshot of the upstream guide at commit `8517665b`; product-specific claims (Claude Code versions, hook semantics) go stale. Check current official docs before relying on them.
- Links to other pages of the upstream guide point to that pinned commit.
