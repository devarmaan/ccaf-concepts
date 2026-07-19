# Domain 3.3 — Path-Specific Rules for Conditional Convention Loading: Revision Summary

## 1. The Mechanism: .claude/rules/ with YAML Frontmatter

- Rule files in `.claude/rules/` can include a **`paths`** field in their **YAML frontmatter**, specifying **glob patterns**.
- Rules only **load when editing files that match** those glob patterns.
- **Example:** `paths: ["terraform/**/*"]` — this rule loads **only** when editing Terraform files.

## 2. Glob Patterns Match Across the ENTIRE Codebase

- `**/*.test.tsx` catches **every test file**, regardless of which directory it sits in.
- **This is the critical advantage over directory-level CLAUDE.md**, which only applies to files within **one specific directory**.

## 3. Token Efficiency

- Path-scoped rules load **ONLY when editing matching files** — reducing irrelevant context and token usage compared to always-loaded instructions in root CLAUDE.md.
- **Example:** Terraform convention rules do **not** consume tokens when editing React components — they simply never load in that session.

## 4. Path-Specific Rules vs Directory-Level CLAUDE.md

- Directory-level CLAUDE.md applies to files in **one directory only**.
- For conventions that must apply to files **spread throughout many directories** (e.g. test files co-located with source files across 50+ directories), **path-specific rules with glob patterns are the correct solution**.
- The alternative — directory-level CLAUDE.md — would require creating and maintaining a **CLAUDE.md file in every single one of those 50+ directories**: massive duplication and maintenance burden. A single `.claude/rules/testing.md` with the right `paths` glob achieves the same effect in **one file**.

## 5. Path-Specific Rules vs Root CLAUDE.md

- **Root CLAUDE.md loads for every session, regardless of what files you edit** — an "always-on cost, regardless of relevance."
- **Path-specific rules load only for matching files** — a "conditional cost, only when actually relevant."
- **Example:** if Terraform conventions sit in root CLAUDE.md, they consume tokens even in a session where the developer never touches Terraform. Scoped as a path-specific rule instead, they only load (and cost tokens) during sessions that actually involve Terraform files.

## 6. Path-Specific Rules vs Skills

| | Path-specific rules | Skills |
|---|---|---|
| **Nature** | Always-in-context **background guidance** | **Task-style workflows** |
| **Trigger** | Loaded automatically when Claude reads a matching file | Explicit invocation, or the model deciding the skill description matches the prompt |
| **Effect** | Shapes **every edit** to matching files, passively | **Runs** as a discrete, multi-step procedure |

- **For background conventions that should apply every time you edit a certain file type** (e.g. test naming conventions on every `.test.tsx` edit) → **path-specific rules** are correct, because they apply automatically without anyone needing to remember to invoke anything.
- **Skills are the better fit for multi-step procedures** you want Claude to actively run — not for passive, always-on convention enforcement.
- **Exam trap:** don't invert this — automatic, always-on conventions are rules, not skills, even though both can technically use path-based configuration.

## 7. /memory for Verification

- `/memory` lets a developer **verify which memory files (including path-scoped rules) are actually loaded** in the current session — a diagnostic tool.
- Useful for debugging: e.g. a developer editing a `.test.tsx` file expects their testing rule to have loaded — `/memory` shows whether it actually did, helping catch glob pattern mismatches or file errors.
- (As covered in 3.1: `/memory` never triggers loading — it only reveals what's already loaded.)

## 8. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Using directory-level CLAUDE.md files for conventions that span many directories | Requires a separate file per directory — massive duplication for cross-cutting conventions. |
| Placing all conventions in root CLAUDE.md when they only apply to specific file types | Always loads regardless of relevance — wastes tokens on irrelevant sessions. |
| Not using glob patterns when test or config files are spread throughout the codebase | Misses files outside whichever single directory a rule/CLAUDE.md is scoped to. |
| Creating a CLAUDE.md in every directory instead of using path-specific rules | Same duplication problem as above — one path-specific rule replaces dozens of files. |

## Key Scenario Pattern (exam-style)

> "Test conventions need to apply to test files co-located with source files across 50+ directories. What's the most maintainable approach?"

**Answer pattern:** A single `.claude/rules/testing.md` file with `paths: ["**/*.test.tsx"]` (or similar glob) — it matches every test file across the entire codebase in one place, avoiding the need for a CLAUDE.md in each of the 50+ directories, and only loads tokens into context when a matching file is actually being edited.

## Quick self-check questions
- What YAML frontmatter field enables conditional loading in .claude/rules/, and what kind of value does it take?
- Why does a glob pattern like **/*.test.tsx beat directory-level CLAUDE.md for cross-directory conventions?
- What's the specific token cost difference between root CLAUDE.md and path-scoped rules?
- For automatic, always-on conventions applied to every matching file edit — is the right tool a rule or a skill? Why?
- What does /memory help verify in the context of path-specific rules?