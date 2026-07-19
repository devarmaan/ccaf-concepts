# Domain 1.3 — Subagent Invocation and Context Passing: Revision Summary

## 1. Task Tool

- The mechanism the coordinator uses to **spawn subagents**.
- The coordinator's `allowedTools` **must** include `"Task"` — this is a **hard requirement**, not optional. Without it, the coordinator physically cannot spawn any subagents, regardless of how well the rest of the system is designed.
- Each subagent is defined by an **`AgentDefinition`** with exactly three fields:
  1. **description** — what the subagent does; used by the **coordinator** to decide which subagent to select for a given task (its "job listing").
  2. **system prompt** — the subagent's actual instructions for carrying out its role.
  3. **tool restrictions** — scoped to what that subagent's role actually needs (its own `allowedTools`).

## 2. Context Passing Rules

- **Rule 1 — Include complete findings from prior agents in the subagent prompt.**
  Subagents cannot "look up" prior results themselves (ties back to the isolation principle in 1.2 — no shared memory between agents/invocations). Anything not explicitly included in the prompt simply doesn't exist for that subagent.

- **Rule 2 — Use structured data formats that separate content from metadata.**
  Fields like `claim`, `source_url`, `document_name`, `page_number`, `confidence` — passed alongside the content, not folded into plain prose.
  Without this metadata, downstream agents (especially a synthesis agent) **cannot attribute claims to sources** — they can state the claim but not say where it came from.

- **Rule 3 — Design coordinator prompts around goals and quality criteria, not step-by-step procedures.**
  Procedural, fixed-sequence prompts lock the system into steps that may not fit every situation. Goal-oriented prompts (what to achieve + what quality bar to meet) let the coordinator and subagents adapt their approach to the actual task at hand.

## 3. Attribution Failure Pattern

- **Symptom:** A synthesis agent produces a report with unsourced/uncited claims.
- **Root cause:** The coordinator passed content **without structured metadata** (Rule 2 violation) — the synthesis agent was never given `source_url`, `document_name`, etc. to cite in the first place.
- **Correct fix:** Fix the **context passing** at the coordinator level (include metadata).
- **Wrong fixes to recognise:**
  - Modifying the synthesis agent's own prompt — doesn't help; it still has no metadata to cite.
  - Giving the synthesis agent direct tool access (e.g. letting it search the web itself) — this doesn't fix the broken context passing, it works around it by changing the synthesis agent's role into a research role, risking duplication/inconsistency (independent re-research finding different or conflicting sources for the same claim — the same problem seen in 1.2's partitioning failures).

## 4. Parallel Spawning

- Emit **multiple Task tool calls in a single coordinator response** to spawn independent subagents simultaneously.
- Applies when subagents are genuinely independent (don't depend on each other's output).
- **Anti-pattern:** sequential spawning across separate turns — introduces **unnecessary latency**, since there's no reason to wait for an unrelated subagent to finish before starting another.

## 5. `fork_session` vs `--resume`

| | Purpose |
|---|---|
| **`fork_session`** | Creates an **independent branch** from a shared analysis baseline — for exploring a **divergent approach** without disturbing the original session. |
| **`--resume`** | **Continues the same session** where it left off — for continuation, not branching. |

Rule of thumb: fork when you want an alternative path from a common starting point; resume when you just want to pick up where you already were.

## 6. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Missing `Task` in `allowedTools` | Coordinator cannot spawn subagents at all — hard blocker. |
| Passing content without metadata | Causes attribution failures — synthesis agent can't cite sources it was never given. |
| Procedural coordinator prompts instead of goal-oriented ones | Locks subagents into rigid steps that may not fit the actual task; reduces adaptability. |
| Sequential spawning of independent subagents | Introduces unnecessary latency with no benefit, since the subagents don't depend on each other. |
| Confusing `fork_session` with `--resume` | Fork = branch for divergent exploration; resume = continue the same session. Using the wrong one either loses the original session's continuity or fails to create the needed independent branch. |

## Key Scenario Pattern (exam-style)

> "A synthesis agent produces a report with unsourced claims. The web search and document analysis subagents are working correctly. Where is the root cause?"

**Answer pattern:** Root cause is the **coordinator's context passing** — it failed to include structured metadata (Rule 2) when prompting the synthesis agent. The subagents did their jobs correctly; the synthesis agent simply was never given anything to cite. Fix context passing, don't touch the synthesis agent's prompt or give it tools.

## Quick self-check questions
- What are the three `AgentDefinition` fields, and which one does the coordinator use for subagent selection?
- Why can't a subagent "look up" what a previous subagent found, even if it's the same subagent type?
- What specifically does a synthesis agent lose if it receives claims without `source_url`/`document_name`/etc.?
- Why is giving the synthesis agent its own tool access the *wrong* fix for an attribution failure?
- Why is sequential spawning of independent subagents an anti-pattern — what specifically does it cost you?
- When would you use `fork_session` instead of `--resume`?