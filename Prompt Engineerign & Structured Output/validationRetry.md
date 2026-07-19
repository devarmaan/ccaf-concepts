# Task Statement 4.4 — Validation, Retry, and Feedback Loops for Extraction Quality

*Certified Architect (Foundations) — Implementing validation, retry, and feedback loops for extraction quality*

---

## 1. Retry-with-Error-Feedback Pattern

When a retry is needed, send back **three things**:

1. The **original document**
2. The **failed extraction**
3. The **specific validation error**

> This is dramatically more effective than a naive retry. Without the specific error, the model has no guidance and typically reproduces the same mistake.

A naive retry (just asking again) gives the model no new information — it's likely to repeat the identical error.

---

## 2. Retry Effectiveness Boundary

| Retries ARE effective for | Retries are NOT effective for |
|---|---|
| Format mismatches | Information genuinely absent from the source document |
| Structural output errors | |
| Misplaced values | |
| Mathematical errors (e.g. missed line items) | |

> The exam tests whether you can tell these apart. If the source document simply doesn't contain the data, no amount of retrying will produce it — retrying in that case just wastes tokens and calls. The correct move there is a nullable/optional field (see Task Statement 4.3), not a retry loop.

---

## 3. Self-Correction Schema Fields

Design schema fields that make semantic validation possible **without external logic**:

- **`calculated_total`** — extracted/computed alongside `stated_total`, so discrepancies are flagged automatically by comparison
- **`conflict_detected`** (boolean) — flags contradictory source data, e.g. "payment due: 30 days" in one section vs "net 60" in another

These fields turn semantic checks into simple comparisons the surrounding system can act on, rather than requiring a human — or a separate LLM call — to notice the discrepancy.

---

## 4. `detected_pattern` Fields

Track **which code construct or document feature** triggered each finding.

- Enables systematic analysis of **dismissal patterns** — if developers consistently dismiss findings tied to a specific pattern, that pattern's prompt needs refinement
- Connects directly to Task Statement 4.1: this is how you'd identify *which* category is driving a high false-positive rate, so you know what to disable-and-iterate on

---

## 5. Schema Syntax Errors vs Semantic Validation Errors

| Error type | Examples | Fixed by |
|---|---|---|
| **Schema syntax errors** | Malformed JSON, missing required fields, wrong types | `tool_use` (eliminates these entirely — see Task Statement 4.3) |
| **Semantic errors** | Wrong sums, misplaced values, fabricated data | Validation logic + retry loops (this task statement) |

> `tool_use` solves the first category but not the second. The two problem types require entirely different solutions — this is a key exam distinction.

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Retrying without including the specific validation error in the follow-up
- ❌ Retrying when information is genuinely absent from the source document
- ❌ Omitting `detected_pattern` fields that would enable systematic improvement
- ❌ Relying solely on schema validation without semantic checks

---

## How This Connects to Other Task Statements

- **4.1** (explicit criteria / trust): `detected_pattern` fields provide the data needed to identify which category is causing false-positive-driven trust loss
- **4.3** (tool_use / schemas): handles syntax errors; this task statement (4.4) picks up where 4.3 leaves off — semantic errors
- **Retry vs nullable field:** if data is *malformed* → retry; if data is *absent* → nullable field, not retry