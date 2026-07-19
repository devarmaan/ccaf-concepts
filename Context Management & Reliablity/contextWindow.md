# Task Statement 5.1 — Context Window Management

*Certified Architect (Foundations), Domain 5: Context Management & Reliability*

---

## 1. Progressive Summarisation Trap

Condensing conversation history compresses **numerical values, dates, percentages, and customer-stated expectations** into vague summaries.

> **Example:**
> "Customer wants a refund of $247.83 for order #8891 placed on March 3rd"
> becomes
> "Customer wants a refund for a recent order"

**The fix:** a **persistent case facts block** — extract transactional facts into a structured block included in **every** prompt, never summarised.

---

## 2. Lost in the Middle Effect

Models reliably process information at the **beginning and end** of long inputs, but may miss findings buried in the **middle**.

**The fix is structural, not prompt-based:**
- Place key findings summaries at the **beginning** of aggregated inputs
- Use **explicit section headers** throughout

> Prompt-based reminders ("pay attention to everything") are **unreliable** — this is a well-tested exam trap.

---

## 3. Tool Result Trimming

Tool results from lookups (e.g. 40+ fields from an order lookup) consume tokens disproportionately — often only ~5 fields are actually relevant.

**The fix:** trim verbose tool outputs to relevant fields **before** they enter conversation history — using a `PostToolUse` hook, or within the tool implementation itself.

> Do not keep extra fields "just in case" — trim at the point of entry into context, not later.

---

## 4. Full Conversation History Requirement

The Claude API is **stateless**. Each request must include the **complete** conversation history.

- Omitting earlier messages breaks conversational coherence
- **Selective truncation is not safe**

---

## 5. Persistent Case Facts Block

**The single most important pattern in context window management.**

- Extract transactional facts (amounts, dates, order numbers, statuses) into a **structured block**
- Prepend this block to **every prompt**, kept **outside** any summarised history
- For **multi-issue sessions**, each issue gets its **own entry** in the block

---

## 6. Upstream Agent Optimisation

Modify upstream agents to return **structured data** (key facts, citations, relevance scores) instead of verbose reasoning chains.

- Require **metadata** in structured outputs: dates, source locations, methodological context
- Downstream agents with limited context should never have to parse verbose upstream reasoning to extract what they need

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Summarising transactional facts into vague descriptions
- ❌ Placing critical findings only in the middle of long inputs
- ❌ Appending full verbose tool results without trimming
- ❌ Omitting earlier messages from conversation history
- ❌ Allowing upstream agents to return verbose reasoning chains to downstream agents with limited context

---

## Exam Traps to Watch For

- Progressive summarisation is **not** safe for transactional data — it destroys numerical precision
- The lost-in-the-middle fix is **structural** (reorder inputs), **not prompt-based** (telling the model to pay attention)
- Tool results should be trimmed **before** entering context, not kept "just in case"
- The API is **stateless** — each request needs complete history; selective truncation breaks coherence
- **Increasing context window size does not fix any of the above** — these are structural/architectural problems, not capacity problems (same principle as attention dilution in Task Statement 4.6 §3)

---

## Quick Reference — Decision Logic

1. Session involves amounts, dates, order numbers, or stated expectations? → Persistent case facts block, never summarised.
2. Long aggregated input (multiple documents/findings)? → Key findings up front + explicit section headers, not a "pay attention" instruction.
3. Tool call returns a large payload? → Trim to relevant fields before it enters history.
4. Building a multi-turn request? → Always send full history — the API holds no state itself.
5. Upstream agent produces long reasoning chains? → Convert to structured data with metadata before passing downstream.