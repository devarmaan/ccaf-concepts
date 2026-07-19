# Domain 1.7 — Session State and Resumption: Revision Summary

## 1. Three Session Management Options

| Option | What it does | Best used when |
|---|---|---|
| **`--resume <session-name>`** | Continues a specific named session; **entire conversation history is restored** (all prior messages, tool results, context) | Prior context is mostly still valid **and** files have not changed significantly |
| **`fork_session`** | Creates **independent branches** from a shared analysis baseline; each fork operates independently **after the branching point** — nothing in one fork affects the other | Exploring **divergent approaches** (e.g. comparing two refactoring strategies, or testing vs documentation strategy) |
| **Fresh start with summary injection** | New session; a **structured summary of prior findings** is injected into the initial context; **no stale tool results carried over** | Tool results are stale (files changed, APIs updated) **or** context has degraded over a long session |

`fork_session` is **NOT** the same as `--resume` — fork branches for divergent exploration; resume continues the same thread of work.

## 2. The Stale Context Problem

- When resuming (`--resume`) after code has been modified, the **old tool results** (showing the code in its pre-change state) remain in the conversation history.
- The agent reasons from this **stale data alongside any new data**, with no way to distinguish which is current.
- **Two named symptoms:**
  1. **Recommending changes that have already been made** — the agent still sees the old, unfixed code in its history.
  2. **Referencing code that no longer exists** — e.g. still discussing a function that was deleted or renamed during the changes.
- Both symptoms stem from the same root cause: stale tool results sitting unmarked alongside current information.

## 3. Targeted Re-Analysis vs Full Re-Exploration

- When files change, inform the agent about the **specific files that changed** for **targeted re-analysis** — do **not** require re-exploration of the entire codebase.
- The **existing summary from the prior session remains valid and usable as-is** for everything that hasn't changed — it doesn't need to be discarded or re-derived.
- **Example:** 3 files changed in a 50-file codebase → re-analyse only those 3 files; the summary already correctly covers the other 47.

## 4. Decision Matrix

| Scenario | Correct option |
|---|---|
| No files changed, continuing work | **`--resume`** |
| Comparing two approaches | **`fork_session`** |
| Files modified since last session | **Fresh start + summary** |
| Long session with cluttered history | **Fresh start + summary** |
| Exploring testing vs documentation strategy | **`fork_session`** |

## 5. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Resuming (`--resume`) with stale tool results after file changes | Carries forward outdated data, causing contradictory advice (recommending already-made changes, referencing deleted code). |
| Full re-exploration when only a few files changed | Wasteful — the prior summary already covers unchanged files correctly; only the changed files need fresh analysis. |
| Using `fork_session` when `--resume` is appropriate (or vice versa) | Fork is for divergent exploration from a valid baseline; resume is for straightforward continuation. Mismatching the two misuses the mechanism. |
| **Using `fork_session` to handle stale context** | `fork_session` branches off the **existing** session, so it **inherits the same stale tool results** — it does not clean anything up. Fresh start + summary is the only option that actually removes stale data. |

## Key Scenario Pattern (exam-style)

> "A developer resumes a session after modifying 3 files in a 50-file codebase. The agent recommends changes that were already made and references code that no longer exists. What went wrong and what is the correct approach?"

**Answer pattern (both halves required):**
- **What went wrong:** `--resume` restored the entire conversation history, including stale tool results from before the 3 files were modified — the agent reasoned from that stale data, producing contradictory advice.
- **Correct approach:** **Fresh start with summary injection** (to drop the stale tool results) **combined with targeted re-analysis** — tell the agent specifically which 3 files changed; the summary already covers the other 47 correctly, so there's no need to re-explore the whole codebase.

## Quick self-check questions
- What exactly does `--resume` restore, and why does that make it unsuitable after file changes?
- Why doesn't `fork_session` solve a stale context problem?
- Name both symptoms of the stale context problem, using the "code no longer exists" example specifically.
- In targeted re-analysis, what happens to the summary's coverage of unchanged files — is it discarded, or does it remain valid?
- For the "3 files changed in a 50-file codebase" scenario, what are the TWO parts of the correct answer?