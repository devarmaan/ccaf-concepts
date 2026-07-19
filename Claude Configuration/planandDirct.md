# Domain 3.4 — Plan Mode vs Direct Execution: Revision Summary

## 1. Plan Mode

- For **complex tasks** involving: large-scale changes, multiple valid approaches, architectural decisions, and multi-file modifications.
- **Behaviour:** Claude **reads and analyses without modifying files** — enables safe codebase exploration and design **before committing** to any actual changes.
- **Three named examples:**
  1. Restructuring a **monolith into microservices**
  2. A **library migration affecting 45+ files**
  3. Choosing between **integration approaches with different infrastructure requirements**

## 2. Direct Execution

- For **well-understood changes** with **clear, limited scope** — no need to explore or design first, because **the correct approach is already known**.
- **Two named examples:**
  1. A **single-file bug fix with a clear stack trace**
  2. **Adding a date validation conditional**

## 3. The Decision Framework — Ambiguity, NOT Difficulty

- **The choice is about ambiguity, not how hard the task is.**
- A **difficult but well-defined** bug fix (clear stack trace, single function, known cause) is still **direct execution** — difficulty alone doesn't trigger planning.
- A **seemingly simple** feature request with **multiple valid approaches** affecting multiple modules is **plan mode** — it's the **ambiguity about the right approach**, not the apparent size of the task, that triggers planning.
- This is one of the two most exam-trap-prone ideas in this task statement — don't equate "hard" with "needs planning," or "simple-sounding" with "safe to execute directly."

## 4. The Explore Subagent

- **Isolates verbose discovery output** from the main conversation.
- **Returns summaries** to preserve main conversation context.
- **Use during multi-phase tasks** to prevent context window exhaustion.
- **Without it:** exploration output fills the context and **degrades subsequent responses** — the same underlying pattern as `context: fork` for skills (Task Statement 3.2).

## 5. The Hybrid Approach (Plan THEN Execute)

- **Plan mode for investigation and design, then direct execution for implementing the planned approach.**
- This is **common in practice and explicitly tested** on the exam.
- **Critical framing: this is plan THEN direct, not plan OR direct** — the two modes are not mutually exclusive alternatives; using both in sequence within the same task is the expected, correct pattern.

## 6. Recognising Complexity Upfront

- When the **requirements already state complexity** (e.g. "restructure the monolith into microservices"), **plan mode should be chosen immediately**.
- **Do NOT** start with direct execution and switch to plan mode only if complexity emerges later — this is a specific, named exam trap.
- **Trap scenario:** requirements say "restructure the monolith into microservices." A colleague suggests starting with direct execution and switching to plan mode "if it gets complicated." **This is incorrect** — the complexity was already known upfront from the requirements themselves, so plan mode should be the **starting choice**, not a fallback reached later.

## 7. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Using direct execution for architectural decisions without exploring first | Skips necessary design/exploration for genuinely ambiguous, high-impact decisions. |
| Using plan mode for simple, well-understood bug fixes | Wastes time exploring/designing when the approach is already known. |
| Not using the Explore subagent for verbose discovery | Causes context window exhaustion, degrading subsequent responses. |
| Ignoring the hybrid approach and treating plan/direct as mutually exclusive | Misses the common, expected plan-THEN-direct sequential pattern. |
| Starting direct execution and switching to plan only when complexity emerges (when complexity was already stated) | Requirements already signalled complexity — plan mode should have been the starting choice. |

## Key Scenario Pattern (exam-style)

> "Monolith restructuring vs single-function bug fix vs library migration across 30+ files — which mode for each?"

**Answer pattern:**
- Monolith restructuring → **plan mode** (architectural decision, multiple approaches)
- Single-function bug fix with clear stack trace → **direct execution** (approach already known, regardless of difficulty)
- Library migration across 30+ files → **plan mode** (large-scale, multi-file, likely multiple valid approaches)

> "Requirements say 'restructure the monolith into microservices.' A colleague suggests starting with direct execution and switching to plan mode if it gets complicated. Correct?"

**Answer pattern:** **No.** Complexity was already stated in the requirements — plan mode should be chosen **immediately**, not adopted reactively after starting direct execution.

## Quick self-check questions
- What are the three named examples for plan mode, and the two named examples for direct execution?
- Is the plan-vs-direct choice driven by task difficulty or by something else — what specifically?
- Give an example of a difficult task that should still be direct execution, and a simple-looking task that should be plan mode.
- What does the Explore subagent do, and what specific problem does it prevent?
- Is plan mode and direct execution an either/or choice, or can they be used together — and if so, in what order?
- If requirements already state complexity, should you start with direct execution and switch later, or start with plan mode immediately?