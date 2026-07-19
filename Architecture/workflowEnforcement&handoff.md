# Domain 1.4 — Workflow Enforcement and Handoff: Revision Summary

## 1. The Enforcement Spectrum

Two approaches to controlling agent behaviour:

- **Prompt-based guidance** — instructions written into the system prompt. Works *most* of the time but is **probabilistic** — has a non-zero failure rate, no matter how well-crafted or emphatic the wording.
- **Programmatic enforcement** — hooks, prerequisite gates, or code-level checks that **physically block** downstream tools until prerequisites are met. Works **every time** — **deterministic**. The model has no path to bypass it, because the block exists in code, not in something the model chooses to obey.

## 2. The Decision Rule

| Operation type | Required approach |
|---|---|
| Financial (refunds, transfers, payments) | **Programmatic enforcement** |
| Security (identity verification, access control) | **Programmatic enforcement** |
| Compliance (AML checks, regulatory requirements) | **Programmatic enforcement** |
| Low-stakes (formatting, style guidelines) | Prompt-based guidance is **acceptable** |

Rule of thumb: if a single failure has real financial, security, or regulatory consequences, it **must** be enforced in code — never left to a prompt instruction alone. Remember all **three** high-stakes categories (financial, security, compliance), not just the first two that come to mind.

## 3. Prerequisite Gates

- A **programmatic check** that blocks a tool from executing until a prior condition is satisfied.
- **Example:** `process_refund` cannot execute until `get_customer` has run **and** returned a **verified** customer ID.
- The gate is **code**, not a prompt instruction — the model cannot talk, reason, or be prompted around it. It simply has no code path available to skip the prerequisite.

## 4. The 8% Failure Rate Scenario (core exam pattern)

- **Scenario:** A support agent has a clear prompt instruction to "always verify identity before processing a refund," but skips verification in 8% of cases.
- **Wrong fixes (exam traps):**
  - Enhanced/more emphatic system prompts
  - Adding few-shot examples of correct behaviour
  - Routing classifiers to catch non-compliant cases after the fact
  - Any fix that only adjusts prompting/model behaviour
  - These may **reduce** the failure rate (e.g. 8% → 3–4%) but can **never guarantee 0%**, because prompt-following remains fundamentally probabilistic.
- **Correct fix:** a **prerequisite gate** — programmatically block `process_refund` until `get_customer` returns a verified ID. Only code-level enforcement guarantees a 0% skip rate.

## 5. Multi-Concern Request Handling

When a customer raises several distinct issues in one message (e.g. billing dispute + shipping delay + address update):

1. **Decompose** the compound request into distinct items.
2. **Investigate each in parallel, using shared context** (not as isolated, unrelated requests).
3. **Synthesise a unified resolution** — one coherent response addressing all items together.

- **Do not** handle items sequentially (introduces delay, repeated back-and-forth) or forget items.
- **Why shared context matters:** without it, you risk (a) **duplicated lookups** — e.g. fetching the same customer/address record twice for two "separate" issues, and (b) **missing genuine connections** between issues — e.g. a shipping delay that's actually explained by a recent address update. Shared context lets each investigation build on what's already been established, rather than starting from zero.

## 6. Structured Handoff Protocols

- When escalating to a human agent, the human has **zero access to the conversation transcript** — not the full transcript, not even a summary, unless the AI agent explicitly constructs and hands one over.
- This is precisely why the handoff must be **self-contained** — otherwise the human agent starts blind and the customer has to re-explain everything.
- **Five required fields:**
  1. Customer ID
  2. Conversation summary
  3. Root cause analysis
  4. Refund amount (if applicable)
  5. Recommended action

Missing any of these defeats the purpose of the handoff.

## 7. Anti-Patterns / Exam Traps to Recognise

| Trap | Why it's wrong |
|---|---|
| Enhanced system prompts as the fix for high-stakes compliance failures | Reduces but never eliminates the failure rate — probabilistic, not deterministic. |
| Few-shot examples as sufficient for guaranteed compliance | Same issue — improves odds, doesn't guarantee 100%. |
| Routing classifiers proposed to fix per-agent compliance issues | Still a probabilistic layer bolted on after the fact, not a hard code-level block. |
| Incomplete handoff summaries missing critical fields | Forces the human agent to go back to the customer for information the AI already had. |

## Key Scenario Pattern (exam-style)

> "A customer support agent processes refunds without verification in 8% of cases despite clear prompt instructions. What is the fix, and why are enhanced prompts or few-shot examples insufficient?"

**Answer pattern:** Fix = **programmatic enforcement** (a prerequisite gate blocking `process_refund` until `get_customer` returns a verified ID). Enhanced prompts/few-shot examples are insufficient because they only reduce failure probability — they cannot guarantee 0%, since model compliance with prompt instructions is inherently probabilistic. This is a financial/security-adjacent operation, so per the decision rule, only deterministic code-level enforcement fully closes the gap.

## Quick self-check questions
- Name all three categories of operation that require programmatic enforcement (not just two).
- Why can no amount of prompt refinement guarantee a 0% failure rate?
- In a prerequisite gate, what exactly is blocked, and what condition must be met to unblock it?
- What specifically does shared context prevent when handling a multi-concern request?
- Does the human agent in a handoff have partial or zero access to the conversation transcript?
- Name all five required fields in a structured handoff.