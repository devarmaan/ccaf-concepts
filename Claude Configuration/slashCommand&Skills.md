# Domain 3.2 — Custom Slash Commands and Skills: Revision Summary

## 1. Unified Skills System

- Commands and skills have been **merged** — both paths can create identical `/commands`, but their **file structures differ**:
  - **A skill** = a **DIRECTORY** containing a `SKILL.md` file — e.g. `.claude/skills/deploy/SKILL.md`. The **directory name** becomes the command name.
  - **A command** = a **FLAT Markdown file** — e.g. `.claude/commands/deploy.md`. The **filename** becomes the command name.
- **Trap:** a flat file placed directly inside `.claude/skills/` (e.g. `.claude/skills/review.md`) does **NOT** create a command — it doesn't follow the required directory+SKILL.md structure.
- `.claude/skills/` is the **canonical** location going forward; `.claude/commands/` remains supported for **backward compatibility**.

## 2. Project-Scoped vs User-Scoped Commands/Skills

| | Location | Version-controlled? | Use for |
|---|---|---|---|
| **Project-scoped** | `.claude/skills/<name>/SKILL.md` or `.claude/commands/<name>.md` | **YES** — shared via git, every developer gets it on clone/pull | Team-wide workflows (`/review`, `/deploy-check`, `/lint`) |
| **User-scoped** | `~/.claude/skills/<name>/SKILL.md` or `~/.claude/commands/<name>.md` | **NO** — personal, not shared | Individual productivity workflows that don't need team standardisation |

**Rule of thumb:** if a command needs to be available to everyone, the answer is always a **project-scoped** path.

## 3. SKILL.md Frontmatter Configuration (Optional)

Skills are **on-demand, task-specific workflows** invoked when needed — **NOT** loaded automatically like CLAUDE.md. Optional frontmatter fields:

### context: fork
- Runs the skill in an **isolated sub-agent context**.
- Verbose output stays **contained**; the **main conversation remains clean**.
- **Essential for:** codebase analysis, brainstorming, and anything producing noisy output.
- **Without it:** skill output fills the main context window and **degrades subsequent responses**.

### allowed-tools
- **Exam guide's expected answer:** restricts the skill's tool access (a security boundary).
- **What current Claude Code actually does:** **pre-approves** the listed tools so they run **without a permission prompt** — more of a convenience/auto-approval mechanism than a hard restriction.
- **The actual security boundary in current Claude Code:** `disallowed-tools`.
- **Practical takeaway either way:** a read-only analysis skill should not have `Write` or `Bash` access.

### argument-hint
- **Prompts the developer for required parameters** when the skill is invoked **without arguments**.
- This happens *after* invocation, when parameters are missing — it is NOT an invocation-matching or triggering mechanism.

## 4. Skills vs CLAUDE.md — Critical Distinction

| | Skills | CLAUDE.md |
|---|---|---|
| **Loading** | On-demand — must be explicitly invoked | Always-loaded — applied automatically |
| **Use for** | Task-specific workflows | Universal standards |

- **Never put task-specific procedures in CLAUDE.md** — they'd load every time even when irrelevant, wasting context.
- **Never put universal standards in skills** — they'd only apply when someone remembers to invoke them, rather than being consistently enforced.
- If the exam asks about the **automatic** application of conventions, the answer is **CLAUDE.md or `.claude/rules/`**, never skills.

## 5. Personal Skill Customisation

- To customise a skill without affecting teammates, create a **personal variant** in `~/.claude/skills/` with a **different name** from the team's shared version.

## 6. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Putting task-specific procedures in CLAUDE.md instead of skills | Loads every time unnecessarily; wastes context. |
| Putting universal standards in skills instead of CLAUDE.md | Only applies when explicitly invoked — inconsistent enforcement. |
| Not using context: fork for verbose/exploratory skills | Noisy output pollutes the main context window, degrading later responses. |
| Placing team-shared commands in user-scoped paths (~/.claude/commands/ or ~/.claude/skills/) | Not shared via git — teammates never receive them. |
| Leaving destructive tool access open for skills that should be read-only | A read-only skill should list safe tools only; disallowed-tools is the real security boundary in current Claude Code. |

## Key Scenario Pattern (exam-style)

> "Team wants /review for everyone. A developer wants a personal /brainstorm with verbose output. Where does each go, and what config does /brainstorm need?"

**Answer pattern:**
- `/review` → **project-scoped** (`.claude/commands/review.md` or `.claude/skills/review/SKILL.md`) — shared via git so everyone gets it.
- `/brainstorm` → **user-scoped** (`~/.claude/skills/brainstorm/SKILL.md`) — personal, doesn't affect teammates.
- `/brainstorm` needs **`context: fork`** — since brainstorming produces verbose, exploratory output that would otherwise pollute the main context window.

## Quick self-check questions
- What's the structural difference between a skill and a command, and what happens if you put a flat .md file directly inside .claude/skills/?
- Why is .claude/commands/ still supported if .claude/skills/ is canonical?
- What does context: fork do, and what specifically goes wrong without it?
- What's the gap between what the exam guide says allowed-tools does and what current Claude Code actually does with it? What's the real security boundary?
- What does argument-hint actually trigger on — invocation matching, or missing parameters after invocation?
- If the exam asks about automatically-applied conventions, should the answer be a skill or CLAUDE.md?