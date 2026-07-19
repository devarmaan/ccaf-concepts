# Domain 3.1 — CLAUDE.md Hierarchy, Scoping, and Modular Organisation: Revision Summary

## 1. Three-Level CLAUDE.md Hierarchy

| Level | Location | Version-controlled? | Applies to | Use for |
|---|---|---|---|---|
| **User-level** | `~/.claude/CLAUDE.md` | **NO** — not shared via git | Only that one developer | Personal preferences (verbosity, output style) |
| **Project-level** | `.claude/CLAUDE.md` **or** root `CLAUDE.md` (both valid) | **YES** — shared through git | Everyone on the project | Team-wide standards (naming conventions, testing requirements, architecture decisions) |
| **Directory-level** | `CLAUDE.md` in a specific subdirectory | **YES** — shared through git | Only when working in **that specific directory** (not necessarily nested subdirectories) | Package-specific conventions that differ from the project root |

- A new team member cloning the repo receives **project-level** and **directory-level** config automatically (they're committed), but **misses user-level config entirely** — it only ever exists on the original developer's own machine.

## 2. The Classic Exam Trap

> "Developer A's Claude Code follows conventions. Developer B (new joiner) does not."

**Root cause is always:** the conventions were placed in **user-level** `~/.claude/CLAUDE.md` instead of **project-level**. User-level config is never shared via git, so the new joiner's fresh clone doesn't include it.

**Fix:** move the conventions into project-level `.claude/CLAUDE.md` or root `CLAUDE.md` so they're version-controlled and automatically received by everyone.

## 3. @import Syntax

- Lets a CLAUDE.md file **reference external files** rather than duplicating their content inline.
- **Core benefit:** avoids duplication. Without `@import`, if three packages each need the same API conventions, you'd have to copy-paste the content into each package's CLAUDE.md — and if the conventions ever change, you'd have to find and update every copy (easy to miss one, causing drift).
- **With `@import`** (e.g. `@standards/api-conventions.md` inside each package's CLAUDE.md), each package just **references** a single source file. Update that one file, and every importing package stays in sync automatically.
- This is what "keeps CLAUDE.md modular rather than monolithic" means: content lives in one place, referenced wherever needed.

## 4. The .claude/rules/ Directory

- Holds **topic-specific rule files**, e.g.:
  - `testing.md` — test naming, assertion patterns, fixture usage
  - `api-conventions.md` — endpoint naming, request/response schemas
  - `deployment.md` — deployment checklist, environment configuration
- **Alternative to one massive monolithic CLAUDE.md.** A single giant file covering testing + API + deployment + naming + architecture all mixed together becomes hard to **navigate** (finding the relevant section), hard to **maintain** (any edit risks touching unrelated content), and hard to **reason about**. Splitting into separate topic files fixes all three.
- Each rules file can **optionally** have **YAML frontmatter** for **path scoping** — restricting which paths/directories the rule applies to. Without scoping, a rule file applies broadly.

## 5. The /memory Command

- **What it does:** verifies **which memory files are currently loaded** in the session — it's a **diagnostic/debugging tool**.
- **What it does NOT do:** it does **NOT trigger loading** of configuration files. Configuration loads **automatically based on location** (user/project/directory level); `/memory` only ever **reveals** what's already loaded, never causes anything to load.

## 6. Scaling Beyond Directory-Level (Bridge to 3.3)

- **Scenario:** the same test conventions need to apply across 50+ directories.
- Placing a **directory-level CLAUDE.md in each of the 50+ directories** is impractical — massive duplication and maintenance burden.
- A more elegant solution: a **single `.claude/rules/` file with path scoping** (via YAML frontmatter) applied consistently across all relevant directories, rather than duplicating files or cramming everything into the root. The full mechanics of path-scoping patterns across many directories belongs to **Task Statement 3.3**.

## 7. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Placing team-wide standards in user-level config instead of project-level | Never shared via git — new team members won't receive them. |
| One massive monolithic CLAUDE.md instead of splitting into rules/ files | Hard to navigate, maintain, and reason about as the file grows. |
| Not using /memory to debug inconsistent behaviour across sessions | Misses the one purpose-built diagnostic tool for checking what's actually loaded. |
| Duplicating instructions across multiple directory-level files instead of using @import | Content drifts out of sync when it needs to change — miss one copy and it goes stale. |

## Key Scenario Pattern (exam-style)

> "Developer A's Claude Code follows team conventions; new joiner Developer B's does not, despite cloning the same repo. Why?"

**Answer pattern:** Conventions are in **user-level** config (`~/.claude/CLAUDE.md`), which is **not version-controlled** and therefore never reaches Developer B. Fix: move them to **project-level** (`.claude/CLAUDE.md` or root `CLAUDE.md`).

## Quick self-check questions
- Which of the three CLAUDE.md levels is NOT shared via git, and why does that matter for new team members?
- What are the two valid locations for project-level CLAUDE.md?
- What specific problem does @import solve, and what happens without it when shared content changes?
- Name the three example files inside .claude/rules/ and the mechanism used for path scoping.
- What does /memory do, and what is the one thing it explicitly does NOT do?
- Why doesn't directory-level CLAUDE.md scale well to 50+ directories, and what's a better alternative?