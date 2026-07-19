# Task Statement 4.5 — Batch Processing Strategies for Production Workloads

*Certified Architect (Foundations) — Designing efficient batch processing strategies and optimising prompts for production workloads*

---

## 1. Message Batches API — Core Constraints

| Property | Detail |
|---|---|
| Cost | **50% savings** compared to synchronous API calls |
| Processing window | Up to **24 hours** |
| Latency SLA | **None** — results may arrive in minutes or take the full 24 hours |
| Multi-turn tool calling | **Not supported** within a single batch request |
| Correlation | Uses **`custom_id`** fields to match request/response pairs |

---

## 2. The Matching Rule (Most Tested Concept)

| Use case | API |
|---|---|
| Blocking workflows — something/someone is actively waiting | **Synchronous API** |
| e.g. pre-merge checks, real-time code review, real-time customer support | Synchronous API |
| Latency-tolerant workflows — results consumed later | **Batch API** |
| e.g. overnight reports, weekly audits, nightly test generation, batch document extraction | Batch API |

> The exam repeatedly tests this distinction. The deciding question is always: **is anything blocked waiting on this result right now?** If yes → synchronous. If no → batch.

---

## 3. SLA Calculation with the 24-Hour Window

When designing a batch schedule, always account for the **full 24-hour maximum** processing time — not the typical/average case.

**Worked example — 30-hour SLA:**
- 30 hours (SLA) − 24 hours (max batch window) = **6 hours buffer**
- Submit batches **every 4–6 hours** to keep a steady pipeline
- Submit **at least 30 hours before the deadline** — not 24 — to leave room for the worst case

---

## 4. Batch Failure Handling

- Identify failed documents by their **`custom_id`**
- **Resubmit only the failures**, with targeted modifications:
  - Chunking oversized documents
  - Simplifying prompts
  - Adding format-specific examples
- **Never resubmit the entire batch** — this wastes cost and time reprocessing documents that already succeeded

---

## 5. Prompt Refinement Before Batch Submission

Test prompts on a **representative 5–10 document sample set first**. Iterate on the prompt until the sample achieves high accuracy — *then* submit the full batch.

| First-pass accuracy | Retries on 1,000 documents |
|---|---|
| 90% | 100 retries |
| 60% | 400 retries — **four times the cost** |

> Refining on a small sample before scaling up is dramatically cheaper than discovering prompt weaknesses at full batch scale.

---

## 6. Multi-Turn Tool Calling Limitation

The Batch API does **not** support multi-turn tool calling within a single request.

> If the workflow requires tool execution mid-processing (e.g. the model needs to call a tool, see the result, then continue reasoning), use the **synchronous API** instead.

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Using batch processing for blocking workflows (e.g. pre-merge checks)
- ❌ Assuming batch results arrive quickly despite no latency SLA
- ❌ Resubmitting entire batches instead of just failed documents
- ❌ Skipping prompt refinement on sample sets before large batch runs
- ❌ Attempting multi-turn tool calling within batch requests

---

## Quick Reference — Decision Logic

1. Is something actively waiting on the result? → Synchronous API.
2. Is the workflow latency-tolerant (consumed later)? → Batch API.
3. Setting a batch schedule against a deadline? → Subtract 24 hours for buffer, submit well before the naive deadline.
4. Some documents failed in a batch? → Resubmit only those, by `custom_id`, with targeted fixes.
5. About to submit a large batch? → Validate the prompt on 5–10 samples first.
6. Workflow needs tool calls mid-processing? → Synchronous API, not batch.