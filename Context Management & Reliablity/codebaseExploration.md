# Task Statement 5.4 — Codebase Exploration & Context Degradation

*Certified Architect (Foundations), Domain 5: Context Management & Reliability*

---

## 1. Context Degradation

In extended sessions, the model starts referencing **"typical patterns"** instead of the specific classes, methods, and file paths it discovered earlier.

> **This is NOT a token limit problem.** It is the model losing grip on specific findings as verbose discovery output (file contents, search results, directory listings) accumulates. **Increasing the context window does not fix it** — same principle as attention dilution in Task Statement 4.6 §3 and 5.1.

---

## 2. Scratchpad Files

**The primary mitigation.**

- The agent writes key findings (class names, file paths, dependency chains) to a **file**
- It **reads the file back** before subsequent exploration steps
- This persists knowledge **outside the conversation context**, making it immune to context degradation

> This should be a **deliberate strategy from the start** of an extended session — not a fallback used only once problems appear.

---

## 3. Subagent Delegation

Spawn subagents for specific investigation tasks — e.g. find test files, trace dependency chains, identify external integrations. Each subagent operates with **isolated context**.

> **The primary benefit is context isolation** — keeping the main agent's context clean — **not** just parallelisation. Parallel speed is a secondary bonus, not the main reason to delegate.

---

## 4. Summary Injection Between Phases

**Summarise Phase 1 findings** before spawning Phase 2 subagents, then **inject these summaries into Phase 2's initial context**.

> This prevents the **cold-start problem**, where Phase 2 agents duplicate Phase 1's exploration because they have no knowledge of what was already found.

---

## 5. `/compact` Command

A Claude Code command for reducing context usage during extended sessions.

> Use it **proactively** to maintain context quality — not just when hitting limits. This mirrors the general principle across Domain 5: manage context deliberately and early, not reactively once problems surface.

---

## 6. Crash Recovery via Structured State Manifests

Each agent exports **structured state** to a manifest file:

- Explored paths
- Key findings
- Next steps

**On resume:** the coordinator loads the manifest and **injects it into agent prompts**, enabling pickup from the last checkpoint rather than starting over.

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Running extended sessions without scratchpad files
- ❌ Having the main agent do all exploration directly (filling context with verbose output)
- ❌ Not summarising between phases before spawning new subagents
- ❌ Lacking crash recovery mechanisms
- ❌ Using `/compact` only when hitting limits instead of proactively

---

## Exam Traps to Watch For

- Context degradation is **NOT** about running out of tokens — it is about **losing grip on earlier findings**
- **Scratchpad files** are the primary mitigation, **not** increasing context window size
- Subagent delegation is primarily for **context isolation**, not just parallelisation
- `/compact` is for **proactively maintaining context quality**, not just a last resort

---

## Quick Reference — Decision Logic

1. Model starts describing "typical patterns" instead of specifics it found earlier? → Context degradation — not a token limit issue.
2. Extended exploration session planned? → Use scratchpad files from the start, deliberately.
3. Need to investigate several distinct areas of a codebase? → Delegate to subagents for context isolation (parallelisation is a bonus, not the main reason).
4. Multi-phase investigation? → Summarise each phase and inject into the next phase's context to avoid cold-start duplication.
5. Session might crash or need to resume later? → Export structured state manifests per agent for checkpointed recovery.
6. Managing context during a long Claude Code session? → Use `/compact` proactively, not only once limits are hit.