# Task Statement 5.5 — Human Review & Confidence Calibration

*Certified Architect (Foundations), Domain 5: Context Management & Reliability*

---

## 1. Aggregate Metrics Trap

**97% overall accuracy** can hide **40% error rates** on specific document types.

> **Example:** Standard invoices achieve 99.5%, but handwritten receipts only 60%, scanned PDFs 72%, and international documents 45%. The aggregate looks excellent because standard invoices dominate volume — the weak categories are diluted out of the headline number.

**Rule:** Always validate accuracy **by document type AND field segment** before automating anything.

---

## 2. Stratified Random Sampling

Sample from **each stratum** — document type, confidence band, field type — for ongoing verification.

> **Critical insight:** You must sample **HIGH-confidence** extractions, not just low-confidence ones.

- Low-confidence items already go to human review — they're already being checked
- **High-confidence items are automated** and are therefore the **blind spot**
- If a novel error pattern emerges in a high-confidence category, only stratified sampling that deliberately includes high-confidence items will catch it

---

## 3. Field-Level Confidence Calibration

The model outputs confidence **per field**, but raw scores are **not calibrated**.

> **Example:** A model reporting 0.90 confidence might be correct 94% of the time on date fields but only 82% on amount fields — the same raw number means different things for different field types.

**Calibration requires labelled validation sets** (ground truth data) to map reported confidence to actual accuracy — **per field type, per document type**.

---

## 4. Labelled Validation Sets

**Ground truth data** used to calibrate confidence thresholds.

> Without calibration, raw model confidence is unreliable — the model may be **systematically overconfident** on certain field types (echoes the same theme as Task Statements 4.1 §5 and 4.6 §4–5).

---

## 5. Document Type and Field Segment Accuracy

Accuracy must be broken down by **document type AND field** — not just document type alone.

> Example: a system extracting dates from invoices at 99% may only achieve 60% on handwritten receipts. **This granularity is required before any automation decision** — one-dimensional breakdowns (type only, or field only) are insufficient.

---

## 6. Reviewer Capacity Prioritisation

Human reviewers are a **limited resource**.

- Route **highest-uncertainty items first**
- **Do NOT** spread capacity evenly across all items — that wastes reviewer time on items that are already high-confidence
- Use **dynamic ordering** so each reviewer always receives the highest-uncertainty item remaining in the queue

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Using aggregate accuracy to justify automation without a per-type breakdown
- ❌ Only sampling low-confidence extractions (missing novel errors in high-confidence automated items)
- ❌ Using raw model confidence without calibration against ground truth
- ❌ Spreading reviewer capacity evenly instead of prioritising uncertainty
- ❌ Assuming consistent performance across all document types

---

## Exam Traps to Watch For

- **97% overall does NOT mean every document type achieves 97%**
- **Stratified sampling must include high-confidence items** — they are the blind spot, not an area you can skip
- **Raw confidence of 0.90 means different things** for different field-document combinations — it is not a universal, portable number
- **Reviewer capacity is limited** — prioritise by highest uncertainty, not chronological order

---

## Quick Reference — Decision Logic

1. Considering automation based on an overall accuracy figure? → Break it down by document type AND field first.
2. Setting up an ongoing sampling process? → Stratify across document type, confidence band, and field type — explicitly include high-confidence items.
3. Using the model's self-reported confidence to route work? → Calibrate it first against a labelled validation set, per field/document type.
4. Reviewers have limited time? → Route by highest uncertainty first, dynamically — never spread evenly.
5. Seeing strong aggregate performance? → Don't trust it until you've checked the weakest sub-segments.