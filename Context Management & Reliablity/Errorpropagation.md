# Task Statement 5.3 — Error Propagation in Multi-Agent Systems

*Certified Architect (Foundations), Domain 5: Context Management & Reliability*

---

## 1. Structured Error Context

When a subagent fails, it must return **four elements**:

1. **Failure type**
   - *Transient* — timeout, rate limit
   - *Validation* — bad input
   - *Business* — rule violation
   - *Permission* — access denied
2. **What was attempted** — the specific query, parameters, target system
3. **Partial results** gathered before the failure
4. **Potential alternative approaches** the coordinator could try

> A generic "search unavailable" message hides all of this context — exam questions frequently present this as the wrong answer versus a fully structured error.

---

## 2. Silent Suppression Anti-Pattern

Returning empty results marked as **success** — e.g. catching a timeout and returning `{results: [], status: 'success'}`.

> **This is the worst anti-pattern.** It prevents ALL recovery: the coordinator believes the search succeeded and genuinely found nothing, so it never retries or tries alternatives. The output *looks* complete but silently has gaps.

- Worse than crashing outright, because a crash at least signals that something went wrong

---

## 3. Workflow Termination Anti-Pattern

Killing the **entire pipeline** when a single subagent fails.

- Wastes partial results from other subagents that completed successfully
- Provides **no recovery path**

---

## 4. Access Failure vs Valid Empty Result

| Type | Meaning | Action |
|---|---|---|
| **Access failure** | Tool could not reach the data source (timeout, connection error) | Consider **retry** |
| **Valid empty result** | Tool reached the source and found no matches | **This IS the answer** — no retry needed |

> Conflating these two causes either unnecessary retries (wasting cost/time on a genuinely empty result) or missed recovery (failing to retry a real access failure).

---

## 5. Coverage Annotations

Synthesis output should explicitly note which findings are **well-supported** versus which areas have **gaps**.

> *"Section on geothermal energy is limited due to unavailable journal access"* is far better than silently omitting the topic — silent omission hides the limitation from whoever consumes the output.

---

## 6. Local Recovery for Transient Failures

Subagents should implement **local retry logic** (retries, fallbacks, degraded responses) **before** propagating errors to the coordinator.

> Only propagate errors that **survive local recovery** — and when they are propagated, include what was attempted and any partial results (tying back to §1).

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Catching timeouts and returning empty results as success (silent suppression)
- ❌ Terminating the entire pipeline on a single failure (workflow termination)
- ❌ Returning generic "search unavailable" that hides query, partial results, and alternatives
- ❌ Treating access failures and valid empty results identically
- ❌ Silently omitting topics with gaps instead of annotating coverage limitations

---

## Exam Traps to Watch For

- Generic "search unavailable" hides context — a **structured error** with failure type, query, partial results, and alternatives is the correct design
- **Silent suppression (empty as success) is the WORST anti-pattern** — worse than crashing
- **Workflow termination** wastes completed work from other subagents that succeeded
- **Access failure** (timeout) needs retry; **valid empty result** (no matches found) does not

---

## Quick Reference — Decision Logic

1. Subagent fails — what should it return? → Structured error: failure type, what was attempted, partial results, alternatives.
2. Tempted to catch an error and return an empty success? → Never — this is silent suppression, the worst anti-pattern.
3. One subagent in a pipeline fails — kill everything? → No — preserve completed work from other subagents; propagate the structured error instead.
4. Got an empty result — retry or accept it? → Depends: access failure → retry; genuinely reached the source and found nothing → accept as the answer.
5. Synthesising results with known gaps? → Annotate coverage explicitly rather than silently omitting the gap.
6. Transient failure inside a subagent? → Attempt local recovery first; only propagate what survives that.