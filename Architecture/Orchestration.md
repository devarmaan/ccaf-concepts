# Domain 1.2 — Orchestration Patterns: Revision Summary

## 1. Hub-and-Spoke Architecture

- A **coordinator** sits at the centre; **subagents** are spokes handling specialised tasks.
- **All communication flows through the coordinator.** Subagents never communicate directly with each other, and are unaware of each other's existence.
- Three benefits of this centralisation:
  1. **Observability** — one place (the coordinator) to log and monitor everything happening in the system, instead of instrumenting every subagent-to-subagent channel.
  2. **Consistent error handling** — the coordinator can apply one uniform recovery/retry policy across all subagents, rather than each subagent needing bespoke, potentially inconsistent error handling.
  3. **Controlled information flow** — the coordinator decides exactly what context each subagent receives, rather than subagents seeing everything (or things they don't need).

## 2. Critical Isolation Principle (most commonly misunderstood concept)

- Subagents do **NOT** automatically inherit the coordinator's conversation history.
- Subagents do **NOT** share memory between invocations.
- **Every** piece of information a subagent needs must be **explicitly included in its prompt**, every time.
- If the coordinator calls the same subagent twice, the second invocation has **zero knowledge** of the first.
- Practical risk of forgetting this: duplicated research/effort, wasted tokens, and potentially inconsistent or contradictory outputs if later work depends on earlier findings the subagent was never told about.

## 3. Coordinator Responsibilities

1. **Dynamic subagent selection** — analyse what the query actually requires and select which subagents to invoke; don't always route through the full pipeline regardless of complexity (a simple query may need zero subagents).
2. **Research scope partitioning** — assign distinct, non-overlapping subtopics to subagents to minimise duplication. Poor partitioning → overlapping subagent work → duplicate/inconsistent content in the final aggregated report.
3. **Iterative refinement loops** — evaluate subagent output for gaps or inconsistencies and re-delegate as needed, rather than passing incomplete results straight to the user.
4. **Centralised communication routing** — as above (observability, consistent error handling, controlled information flow).

## 4. Narrow Decomposition Failure

- Occurs when the coordinator breaks a broad topic into subtopics **too narrowly**, missing entire categories.
- **Example:** "impact of AI on creative industries" decomposed into only visual arts/graphic design subtopics — missing music, writing, film entirely.
- **Root cause tracing:** the fault lies with the **coordinator's decomposition**, never with the subagents — each subagent may do excellent, thorough work on exactly what it was assigned, and the report can still be badly incomplete.
- **Correct fix:** improve the coordinator's decomposition logic so the initial topic breakdown is comprehensive. More subagents may be a *consequence* of fixing decomposition, but simply adding subagents without fixing *how the topic was broken down* does not solve the problem.

## 5. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Direct subagent-to-subagent communication | Breaks observability, consistent error handling, and controlled information flow — defeats the purpose of hub-and-spoke. |
| Assuming subagents share context/memory across invocations | Violates the isolation principle — leads to duplicated work, missing context, inconsistent outputs. |
| Always routing through the full pipeline regardless of query complexity | Ignores dynamic subagent selection — wastes resources on queries that don't need it. |
| Adding more subagents to fix a decomposition problem | The number of subagents was never the issue — the coordinator's decomposition logic needs fixing, not the headcount of subagents. |

## Key Scenario Pattern (exam-style)

> "A multi-agent system produces an incomplete report. Each subagent did thorough work on its assigned topic. Where is the root cause?"

**Answer pattern:** Trace it to the **coordinator's decomposition** — subagents can only work on what they were assigned; if entire categories were never assigned to anyone, no subagent quality can compensate for that gap.

## Quick self-check questions
- Why can't subagents talk to each other directly, even if it might seem more "efficient"?
- If the coordinator calls the same subagent twice for related subtasks, what must the coordinator explicitly do on the second call?
- What's the difference between a partitioning failure and a decomposition failure?
- Why is "add more subagents" almost always the wrong fix for an incomplete report?