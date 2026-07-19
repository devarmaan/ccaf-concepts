# Domain 2.1 — Tool Interface Design: Revision Summary

## 1. Tool Descriptions Are THE Primary Mechanism

- Tool descriptions are **not supplementary metadata** — they are the **primary mechanism** an LLM uses to decide which tool to call.
- A **production-grade description** includes exactly **five elements**:
  1. **What the tool does**
  2. **What inputs it expects** (formats, types, constraints)
  3. **Example queries it handles well**
  4. **Edge cases and limitations**
  5. **Explicit boundaries** — when to use this tool versus similar tools

(Note: "output format" is **not** one of the five named elements — don't substitute it for "example queries" or "edge cases/limitations".)

## 2. The Misrouting Problem

- Two tools with **overlapping or near-identical, minimal descriptions** cause selection confusion.
- **Classic example:**
  - `get_customer` — "Retrieves customer information"
  - `lookup_order` — "Retrieves order details"
  - A query like "What's the status of my recent order?" gets misrouted to `get_customer` because the descriptions are too thin to distinguish the tools' actual boundaries.
- **The correct fix is always to expand descriptions first** — before reaching for anything more elaborate.

## 3. Why the Exam Favours Expanding Descriptions Over Alternatives

| Alternative | Why it's not the right first move |
|---|---|
| **Few-shot examples** | Adds **token overhead without fixing the root cause** — the descriptions remain ambiguous; you're patching around the problem, not fixing it. |
| **Routing classifier** | **Over-engineered as a first step**; bypasses the LLM's natural language understanding entirely. Not "never useful" — just disproportionate before trying the cheap fix. |
| **Tool consolidation** | A **valid long-term choice**, but requires **more effort** (re-engineering, merging logic, redefining input/output contracts) than simply rewriting descriptions. |

Rule of thumb: the exam consistently favours the **low-effort, high-leverage fix first** — expand descriptions before anything requiring re-engineering.

## 4. Tool Splitting

- **Problem:** an overly broad, generic tool — e.g. `analyse_document`, described only as "Analyses a document and returns results."
- **Fix:** split it into **purpose-specific tools**, each with a narrow, clearly described purpose and its own input/output contract.
- **Named example split:** `analyse_document` → `extract_data_points`, `summarise_content`, `verify_claim_against_source`.

## 5. Tool Renaming for Clarity

- Renaming a tool **eliminates functional overlap at the interface level** — even without changing the underlying implementation at all.
- **Named example:** renaming `analyse_content` to **`extract_web_results`**, paired with a web-specific description, makes the tool's purpose **unambiguous** to the LLM choosing between tools — purely through naming and description, no code changes required.

## 6. System Prompt Interactions

- Even after perfectly expanding tool descriptions, misrouting can **still occur** due to a separate, subtle factor: **keyword-sensitive instructions in the system prompt**.
- **Named example:** a system prompt saying *"always check customer details before proceeding"* can create an unintended association, causing the model to route order-related queries to `get_customer` regardless of how well `lookup_order`'s description is written.
- **Correct follow-up action:** always **review the system prompt for conflicts** after updating tool descriptions. The fix lives in revising the system prompt's wording directly — **not** in adding few-shot examples (that's the anti-pattern trap).

## 7. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Minimal descriptions (e.g. "Retrieves customer information") | Too thin to distinguish tools with overlapping purposes — root cause of misrouting. |
| Using few-shot examples to fix misrouting caused by poor descriptions | Adds token overhead without addressing the actual ambiguous descriptions. |
| Building a routing classifier as a first step | Over-engineered; bypasses natural language understanding before trying the cheap fix. |
| Consolidating tools as a first step | Valid eventually, but too high-effort to be the *first* move. |
| Ignoring system prompt wording after updating tool descriptions | Description fixes alone won't help if a system prompt instruction is independently hijacking tool selection via keyword association. |

## Key Scenario Pattern (exam-style)

> "Two tools have minimal, overlapping descriptions and the agent keeps misrouting queries between them. What's the first fix?"

**Answer pattern:** Expand both tool descriptions to include all five elements (what it does, inputs, example queries, edge cases/limitations, explicit boundaries vs the other tool) — this is lower effort than consolidation and addresses the root cause, unlike few-shot examples or a routing classifier.

> "Descriptions were expanded correctly, but misrouting persists. What else should be checked?"

**Answer pattern:** Review the **system prompt** for keyword-sensitive instructions that might be creating an unintended tool association overriding the descriptions.

## Quick self-check questions
- What are the exact five elements of a production-grade tool description?
- Why specifically is a routing classifier the wrong first step, even though it could theoretically work?
- What three tools would `analyse_document` be split into?
- What's the named renaming example, and what does renaming actually fix (interface level vs implementation)?
- If misrouting persists after fixing descriptions, what's the first place to look — and what should you NOT reach for?