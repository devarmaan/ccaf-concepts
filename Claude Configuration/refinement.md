# Domain 3.5 — Iterative Refinement Techniques: Revision Summary

## 1. Concrete Input/Output Examples

- **The first-line technique** when Claude Code interprets a transformation **inconsistently** (different results each time from the same prose description).
- **Fix:** provide **2-3 examples** showing exact **before/after pairs**.
- **Why this works:** the model **generalises from examples more reliably than from prose descriptions**. This beats the instinct to rewrite the prose with "more precise" language — if prose was already ambiguous enough to cause inconsistency, adding more prose usually doesn't fix it. Examples remove the ambiguity directly.

## 2. Test-Driven Iteration

- **Approach:** write tests **first**, defining expected behaviour — **happy path, edge cases, error cases** — then share **test failures** with Claude Code as feedback.
- **Why this works:** failures give **concrete, unambiguous feedback** — "Expected X, got Y" leaves no room for interpretation, unlike a vague description of what "went wrong."
- **Most effective for:** **complex transformations**, where the space of possible behaviour is large enough that examples alone might not cover everything, but a test suite pins down expected behaviour precisely.

## 3. Interview Pattern

- **Approach:** have Claude **ask questions before implementing**, rather than the developer prescribing a solution upfront.
- **Why this works:** surfaces considerations the developer **would have missed** — especially valuable in **unfamiliar domains**, where the developer themselves doesn't fully know all the requirements, edge cases, or constraints yet.
- **Critical distinction:** this is for **unfamiliar domains** (missing considerations) — **NOT** for inconsistent interpretation (that's what concrete examples are for). These are genuinely **different problems** with **different solutions**:
  - Inconsistent interpretation of a known transformation → **concrete examples**
  - Missing/unknown considerations in an unfamiliar domain → **interview pattern**
  - Don't reach for the interview pattern to fix inconsistency, and don't reach for examples to fix missing domain knowledge.

## 4. Batch vs Sequential Feedback

| | When to use | Why |
|---|---|---|
| **Single message (batch)** | Issues **interact with each other** — fixing one affects another | The model needs to see **all interacting constraints at once**, or it may fix one thing in a way that breaks another |
| **Sequential iteration** | Issues are **independent** — fixing one does not affect others | Batching independent issues together can **confuse the model** — it's harder to isolate cause and effect when unrelated fixes are bundled |

**Rule of thumb:** ask whether fixing issue A could change what "correct" looks like for issue B. If yes → batch. If no → sequential.

## 5. Example-Based Communication (Full Workflow)

When prose descriptions are producing inconsistent results, the recommended sequence is:
1. **Observe** the inconsistency (same prose, different results across attempts)
2. **Provide 2-3 before/after pairs** as concrete examples
3. **Verify generalisation** — check that the model applies the pattern correctly to new, unseen cases
4. **Add edge case examples if needed** — if generalisation breaks on edge cases, add targeted examples covering those specifically

**Two or three well-chosen examples are typically sufficient** — this isn't about providing exhaustive coverage, but about giving the model enough concrete signal to infer the underlying pattern reliably.

## 6. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Repeating prose descriptions when the model interprets them inconsistently | If prose already caused inconsistency, more/rephrased prose usually doesn't fix it — switch to examples instead. |
| Not writing tests first when iterating on complex transformations | Loses the benefit of precise "Expected X, got Y" feedback for genuinely complex cases. |
| Providing all feedback in one message when issues are independent | Can confuse the model by bundling unrelated fixes together. |
| Providing feedback sequentially when issues are interdependent | The model may fix one thing in a way that breaks another if it can't see all the interacting constraints at once. |
| Prescribing solutions in unfamiliar domains instead of using the interview pattern | Misses considerations the developer doesn't yet know to specify — better to let Claude surface them via questions. |

## Key Exam Traps

- **Inconsistent transformation interpretation → always concrete examples, never more detailed prose.** This is the most heavily tested distinction in this task statement.
- **Interdependent issues → batch in one message. Independent issues → fix sequentially.** Don't default to one approach regardless of which situation you're in.
- **Interview pattern and concrete examples solve DIFFERENT problems** — interview pattern is for unfamiliar domains (missing considerations); concrete examples are for inconsistent interpretation of an already-understood transformation. Don't conflate them.

## Key Scenario Pattern (exam-style)

> "Three issues are found: two are interdependent (error response shape affects logging format) and one is independent (naming convention). How do you deliver the feedback?"

**Answer pattern:** Batch the **two interdependent issues** (error response shape + logging format) together in a **single message**, since fixing one affects the other and the model needs to see both constraints at once. Handle the **independent naming convention issue separately/sequentially**, since it doesn't interact with the other two and bundling it in risks confusing the model about which fix relates to which problem.

## Quick self-check questions
- When Claude Code interprets the same prose transformation inconsistently, what's the first-line fix — and what should you NOT do instead?
- How many examples are typically needed, and what's the four-step process for using them?
- What's the difference between the problem the interview pattern solves and the problem concrete examples solve?
- If two issues interact and one doesn't, how do you split your feedback across messages?
- Why is test-driven iteration described as most effective for complex transformations specifically?