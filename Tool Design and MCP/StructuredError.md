# Domain 2.2 — Structured Error Responses: Revision Summary

## 1. The MCP isError Flag

- The MCP protocol provides an **`isError`** flag for communicating tool failures back to the agent.
- Setting **`isError: true`** tells the model that tool execution **failed**, enabling it to reason about **recovery**.
- If `isError` is left unset/false on a failed call, the model may treat the error text as a **normal successful result** and act on it incorrectly.

## 2. The Four Error Categories

| Category | Examples | Retryable? | Recovery approach |
|---|---|---|---|
| **Transient** | timeouts, service unavailability, rate limits | Yes | Retry after a brief delay |
| **Validation** | invalid input format, missing required fields | Yes | **Fix the input**, then retry (not a blind retry of the same call) |
| **Business** | policy violations, limit exceedances | **No** | Requires alternative workflow or escalation |
| **Permission** | access denied, insufficient credentials | **No** | Requires escalation or different credentials |

## 3. Structured Error Metadata (Three Required Fields)

1. **`errorCategory`** — transient / validation / business / permission
2. **`isRetryable`** — boolean
3. **`description`** — **human-readable explanation with recovery guidance** (not just a restatement of the error — it should help decide what to do next)

Without all three fields, the agent **cannot make an appropriate recovery decision** — it has no reliable basis for choosing between retry, fix-and-retry, escalate, or alternative workflow. A generic "Operation failed" message is the anti-pattern here.

## 4. Access Failure vs Valid Empty Result (MOST CRITICAL DISTINCTION)

| | Access failure | Valid empty result |
|---|---|---|
| **What happened** | Tool could **not reach** the data source (timeout, auth failure) | Tool **successfully queried** and found **no matches** |
| **`isError`** | `true` | `false` |
| **Agent behaviour** | Should **consider retrying** | Should **NOT retry** — "no results found" is the correct answer |

- **Confusing these two causes:** wasted retries (chasing a result that will never change) and incorrect escalations (treating a normal "no results" outcome as a system failure).

## 5. Error Propagation in Multi-Agent Systems

- Subagents implement **local recovery for transient failures** (e.g. retry after a short delay) rather than immediately escalating every hiccup.
- **Only propagate errors that cannot be resolved locally.**
- When propagating an error up to the coordinator, include:
  - **Partial results** — anything successfully gathered before the failure (e.g. 3 of 5 sources retrieved) should still be passed up, not discarded — discarding them is wasteful since the coordinator could still use them or decide to retry only the missing pieces.
  - **What was attempted** — so the coordinator has enough context to make an informed decision.

### Two Anti-Patterns to Avoid
- **Silently suppressing errors** — returning an empty result as if it were a success. Dangerous because it's indistinguishable from a genuine valid empty result, so the coordinator can't tell "found nothing" from "something failed and got hidden."
- **Terminating the entire workflow on a single subagent failure** — discards potentially valuable work from all the *other* subagents that succeeded. The coordinator should make an informed decision using partial results and failure context instead.

## 6. Anti-Patterns to Recognise (Summary Table)

| Anti-pattern | Why it's wrong |
|---|---|
| Generic "Operation failed" messages without structured metadata | Agent has no basis to decide retry vs escalate vs alternative workflow. |
| Retrying on valid empty results | Wastes retries chasing an outcome that will never change — the query already succeeded. |
| Treating business errors as retryable | Business errors (policy violations, limit exceedances) require escalation/alternative workflow, not retries. |
| Silently suppressing subagent errors by returning empty results as success | Indistinguishable from a genuine valid empty result — hides real failures from the coordinator. |
| Terminating entire workflows on a single subagent failure | Discards valuable partial work from other, successful subagents. |

## Key Scenario Pattern (exam-style)

> "A tool times out trying to reach a database vs a tool successfully queries a database and finds zero records. How should these be handled differently?"

**Answer pattern:** Timeout = **access failure** → `isError: true` → agent should consider retrying. Zero records = **valid empty result** → `isError: false` → agent should NOT retry, since "no results found" is the correct, final answer.

## Quick self-check questions
- What specifically can an agent NOT do if an error response lacks errorCategory, isRetryable, and description?
- Why is validation error retry different in mechanism from transient error retry?
- What is the exact difference in `isError` value and agent behaviour between an access failure and a valid empty result?
- Why should a subagent pass up partial results instead of just reporting total failure?
- Why is "return empty result as success" dangerous specifically in light of valid empty results being a legitimate outcome?