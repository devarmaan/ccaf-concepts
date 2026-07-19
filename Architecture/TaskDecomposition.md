# Domain 1.6 — Task Decomposition Strategies: Revision Summary

## 1. Fixed Sequential Pipelines (Prompt Chaining)

- Work is broken into **predetermined steps executed in order**. Each step takes the output of the previous step.
- **Best suited for:** predictable, structured tasks — code reviews, document processing, data extraction.
- **Advantages:** consistent, reliable, easy to debug (each step is known in advance).
- **Limitations:** **cannot adapt** to unexpected findings — anything outside the predefined steps can be missed entirely.

## 2. Dynamic Adaptive Decomposition

- Subtasks are **generated based on what is discovered at each step** — the plan **evolves** as the agent learns more, rather than being fixed upfront.
- **Best suited for:** open-ended investigation tasks — legacy system exploration, debugging unfamiliar systems, security audits.
- **Advantages:** adapts to the actual problem as it unfolds; more thorough for open-ended tasks.
- **Limitations:** less predictable; harder to estimate time/resources in advance.

## 3. Selecting the Right Pattern

| Task | Pattern |
|---|---|
| Multi-file code review | **Fixed pipeline** |
| Legacy codebase exploration | **Dynamic decomposition** |
| Document extraction | **Fixed pipeline** |
| Debugging an unfamiliar system | **Dynamic decomposition** |

Rule of thumb: if the steps are **known in advance and structured**, use a fixed pipeline. If the **scope is unknown** and depends on what's discovered along the way, use dynamic decomposition.

## 4. Attention Dilution Problem

- Occurs even *within* a correctly-chosen fixed pipeline: processing **too many items in a single pass** produces **inconsistent depth** of analysis.
- **Symptoms:**
  - Detailed feedback for early items, progressively shallower analysis for later items (e.g. thorough review of files 1-5, obvious bugs missed in files 10-14).
  - The **same pattern** treated inconsistently across items — e.g. a `forEach` loop issue **flagged** in one file but **approved** in another identical instance elsewhere, purely because of where it fell in the pass.
- **Root cause:** the agent has a limited **attention budget** for the entire pass. As more items are processed within that single continuous pass, the attention available **per item** gets diluted. This is **structural**, not a knowledge gap — the agent clearly knows the pattern is a problem (it caught it early on), it simply has less attention left by the time it reaches later items.
- **Important:** bigger context windows or better-worded prompts do **NOT** fix this — the problem isn't missing information or unclear instructions, it's a structural limitation in how attention is allocated across many items in one pass.

## 5. Multi-Pass Architecture (The Fix)

Two required components:

1. **Per-item local analysis passes** — each item (e.g. each file) gets its own pass with the **full attention budget**, so item 14 gets the same depth of analysis as item 1. Catches local issues **consistently**.
2. **Cross-item integration pass** — a separate pass that looks across all items together, checking cross-cutting concerns: data flow *between* files, pattern **consistency** across the whole set. Catches issues that only exist in the **relationship between items** — something a per-item pass can never catch, no matter how much attention it has, because it only ever sees one item at a time.

**Both are required** — neither substitutes for the other:
- Per-item passes alone → miss cross-file/cross-item relationships entirely (e.g. File A defines something File B misuses).
- Integration pass alone (without per-item passes) → loses the full-attention depth needed to catch local, single-file issues consistently.

## 6. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Single-pass review of large item sets (e.g. 14 files at once) | Causes attention dilution — inconsistent depth across items. |
| Fixed pipeline for open-ended investigation | Cannot adapt to what's discovered; misses things outside the predefined steps. |
| Dynamic decomposition for structured tasks | Introduces unnecessary unpredictability where a known, structured sequence would work fine. |
| Bigger context window / better prompt proposed as the fix for attention dilution | The problem is structural (attention allocation across many items in one pass), not an information or instruction-clarity problem. |
| Batching without a cross-item integration pass | Reduces dilution *within* each batch, but still misses cross-cutting issues that span across files/batches — batching alone is not the full fix. |

## Key Scenario Pattern (exam-style)

> "An agent reviews 14 files and produces detailed feedback for the first 5 but misses obvious bugs in files 10-14. It also flags a forEach loop in one file but approves identical code elsewhere. What is happening and what is the fix?"

**Answer pattern:** This is **attention dilution** — the agent's attention budget thinned out across the single continuous pass, producing inconsistent depth and inconsistent treatment of the same pattern. **Fix:** multi-pass architecture — per-item local analysis passes (full attention per file) **plus** a cross-item integration pass (catches cross-cutting concerns like data flow and pattern consistency across files).

## Quick self-check questions
- What's the defining difference between a fixed pipeline and dynamic decomposition — is it about task complexity, or about whether the plan can change based on what's discovered?
- Why would legacy codebase exploration be a poor fit for a fixed pipeline?
- Why does attention dilution happen even though the agent has full knowledge of the pattern it's checking for?
- Why don't bigger context windows fix attention dilution?
- Why is a cross-item integration pass necessary even after splitting into per-item passes?
- Why is "just batch the files into smaller groups" an incomplete fix on its own?