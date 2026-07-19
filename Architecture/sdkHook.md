# Domain 1.5 — Agent SDK Hooks: Revision Summary

## 1. Two Types of Hooks

| Hook | Timing | What it can do |
|---|---|---|
| **PostToolUse** | Runs **AFTER** the tool executes, but **BEFORE** the model processes the result | Intercepts and **transforms** the tool's output before the model sees it |
| **PreToolUse** | Runs **BEFORE** the tool executes | Intercepts the outgoing tool call and can **block, modify, or redirect** it |

This direction (before vs after execution) is the single most exam-tested distinction in this task statement.

## 2. PostToolUse — Data Normalisation

- **Use case:** different MCP tools return data in inconsistent formats. Example set the exam uses:
  - Dates: Unix timestamp vs ISO 8601 vs DD/MM/YYYY
  - Status: numeric status codes vs human-readable string statuses
- If the model receives these mixed, inconsistent formats directly, it can **misinterpret or confuse** them.
- The `PostToolUse` hook **normalises** everything before the model ever processes it:
  - Dates → standardised to **ISO 8601**
  - Numeric codes → converted to **human-readable strings**
- Result: the model receives **clean, consistent data every time**, regardless of which tool the data came from.
- The normalised output goes to the **model**, not directly to the user — the user only sees the final response after the model has reasoned over the clean data.

## 3. PreToolUse — Policy Enforcement

- **Use case:** enforcing compliance rules that must be followed 100% of the time, by intercepting the tool call *before* it runs.
- **Named examples:**
  - **Refund threshold:** block `process_refund` if the amount exceeds $500 → redirect to human escalation.
  - **AML check:** block a transfer tool until the **AML check has passed** (not "until the customer verifies AML" — until the check itself has run and returned a pass result).
- Because the hook fires before execution, it can genuinely **prevent** the action from happening at all — not just observe or fix it afterward.

## 4. Decision Framework — Hooks vs Prompts

- **Hooks = deterministic guarantees.** Use for business rules that must be followed 100% of the time.
- **Prompts = probabilistic guidance.** Use for preferences and soft rules.
- **Rule of thumb:** if the business would lose money or face legal/compliance risk from a single failure, use **hooks**. If a single failure is low-stakes/negligible, prompt-based guidance is acceptable.

## 5. Critical Distinction: Why PostToolUse Cannot Block

- `PostToolUse` runs **after** the tool has already executed.
- By the time a `PostToolUse` hook fires, the action (e.g. a refund) has **already happened** — there is nothing left to block.
- Using `PostToolUse` for blocking/policy enforcement is a fundamental timing error: the hook can only observe or transform a result that already occurred, never prevent it.
- **Correct pairing:**
  - Blocking/policy enforcement → **PreToolUse**
  - Normalisation/transformation of results → **PostToolUse**
  - Using either hook for the other's job is the core anti-pattern the exam tests.

## 6. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Using `PostToolUse` to block a policy-violating action | Too late — the action has already executed by the time the hook runs. |
| Using prompts for mandatory compliance requirements | Probabilistic, not deterministic — can reduce but never guarantee elimination of failures. |
| Not normalising heterogeneous tool outputs | Model may misinterpret inconsistent formats (mixed date formats, numeric vs string statuses). |
| Confusing hook directions (Pre vs Post) | Breaks the entire mechanism — using the wrong hook type means the enforcement/normalisation simply doesn't work as intended. |

## Key Scenario Pattern (exam-style)

> "An agent occasionally processes international transfers without AML checks. The compliance team requires 100% enforcement. Should you use a PostToolUse hook, a PreToolUse hook, or enhanced prompt instructions?"

**Answer pattern:** **PreToolUse hook** — it intercepts the transfer call before execution and can block it until the AML check has passed. `PostToolUse` would be too late (transfer already executed). Enhanced prompts are probabilistic and cannot guarantee 100% compliance.

## Quick self-check questions
- Which hook type runs before the model processes a tool's result, and which runs before the tool executes at all?
- What are the two named data-normalisation examples (formats) the exam uses?
- What are the two named PreToolUse policy-enforcement examples?
- Why exactly can't a PostToolUse hook block a refund from being processed?
- What's the business-risk rule of thumb for choosing hooks over prompts?