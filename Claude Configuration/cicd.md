# Domain 3.6 — CI/CD Integration with Claude Code: Revision Summary

## 1. The -p (--print) Flag — MOST DIRECTLY TESTABLE FACT IN DOMAIN 3

- Runs Claude Code in **non-interactive mode**.
- **Without it:** the CI job **hangs indefinitely**, waiting for interactive input that will never come.
- **Usage:** `claude -p "Analyse this pull request"`
- **This is flagged as the single most directly testable fact in Domain 3** (Question 10 in the official sample set). **The answer is always `-p`.**

### Fake flags/options to recognise as distractors (none of these exist):
- **`CLAUDE_HEADLESS=true`** — sounds plausible, does **NOT** exist
- **`--batch`** — sounds plausible, does **NOT** exist
- **stdin redirection from `/dev/null`** — not the correct solution either

**If a CI pipeline is hanging, the answer is always the `-p` flag — never any of the above.**

## 2. Structured Output (Two Separate Flags)

- **`--output-format json`** — tells Claude Code to produce JSON output
- **`--json-schema`** — a **separate flag** specifying the schema/structure the JSON output should conform to
- Together, these produce **machine-parseable JSON**, essential for CI integration where output must be processed programmatically — e.g. posting inline PR comments, filtering findings by severity, tracking findings across runs.

## 3. Session Context Isolation

- The **same Claude session that generated code is LESS effective at reviewing its own changes**.
- **Why:** it **retains reasoning context** from generation, which **biases it toward its own decisions** — it's carrying forward the assumptions that led it to write the code that way, making it less likely to spot problems in its own reasoning.
- **Correct approach:** use an **independent review instance** — a **separate `claude -p` invocation** — for code review, rather than reusing the generating session.
- **This is flagged as a key exam concept.**

## 4. Incremental Review Context

- **Problem:** if a review re-runs after new commits with **no memory of the previous review**, it risks posting **duplicate comments** on issues already reported once — even if genuinely still unaddressed, repeating the same comment clutters the PR.
- **Fix:** **include prior review findings in context** when re-running the review, and **instruct Claude to report ONLY new or still-unaddressed issues**.
- **Why it matters:** duplicate comments **erode developer trust** in the automated review process — if the bot keeps repeating itself, developers start ignoring it.

## 5. CLAUDE.md for CI Context

- Claude Code reads CLAUDE.md in CI **just as it does in interactive mode** — same loading behaviour.
- **Four specific categories to document** for CI purposes:
  1. **Testing standards**
  2. **Available fixtures**
  3. **Review criteria**
  4. **Existing test coverage**
- **Without this:** CI-invoked test generation produces **low-value boilerplate** — Claude has no way to know what conventions to follow, what fixtures already exist to reuse, what the review bar is, or what's already covered.

## 6. Batch API vs Real-Time API

- **Message Batches API:** up to **24-hour processing time**, **no latency SLA**.
- **Pre-merge checks are blocking workflows needing real-time responses** — the Batch API is **unsuitable** for these; developers can't be kept waiting up to a day for a merge gate.
- **Batch API is for:** non-blocking, latency-tolerant workloads — named examples: **overnight reports**, **weekly audits**.

## 7. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Running Claude Code in CI without the -p flag | Causes indefinite hang waiting for interactive input. |
| Using the same session for code generation and review | Self-review bias — retained reasoning context skews the review toward the original decisions. |
| Not including prior review findings when re-running reviews | Produces duplicate comments, eroding developer trust. |
| Not documenting testing standards in CLAUDE.md for CI-invoked Claude Code | Produces low-value, generic boilerplate test generation. |
| Using the Batch API for pre-merge blocking checks | Up to 24-hour processing time with no SLA — incompatible with blocking, real-time-needed workflows. |

## Key Scenario Patterns (exam-style)

> "A CI pipeline running Claude Code hangs indefinitely. What's the fix?"

**Answer pattern:** Add the **`-p` flag** — without it, Claude Code waits for interactive input that never arrives in an automated pipeline.

> "A PR review bot keeps posting the same comments across multiple review cycles even after some issues are fixed. What's wrong?"

**Answer pattern:** The review isn't including **prior review findings in context**. Fix: include prior findings and instruct Claude to report **only new or still-unaddressed issues**.

> "Should you use the same Claude session to both write and review a pull request's code?"

**Answer pattern:** **No** — use an **independent review instance** (separate `claude -p` invocation), since the generating session retains biased reasoning context.

## Quick self-check questions
- What flag prevents a CI job from hanging, and what are the three named fake alternatives that do NOT exist?
- What are the two separate flags needed for machine-parseable JSON output?
- Why specifically is the same session less effective at reviewing its own generated code?
- What should be included in context when re-running a review, and what should Claude specifically be instructed to report?
- Name the four categories that should be documented in CLAUDE.md for CI purposes.
- Why is the Batch API unsuitable for pre-merge checks, and what workloads is it suited for instead?