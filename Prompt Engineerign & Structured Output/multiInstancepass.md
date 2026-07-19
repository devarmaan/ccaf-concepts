# Task Statement 4.6 — Multi-Instance and Multi-Pass Review Architectures

*Certified Architect (Foundations) — Designing multi-instance and multi-pass review architectures for reliable output validation*

---

## 1. Self-Review Limitation

A model reviewing its own output **in the same session** retains its reasoning context — it remembers *why* it made each decision, and is therefore less likely to question those decisions.

An **independent instance** — a separate Claude invocation without prior reasoning context — approaches the output fresh and catches more subtle issues.

> Self-review instructions ("now review your own work critically") or extended thinking within the same session are **not** sufficient substitutes for a genuinely independent instance. The context itself, not the instruction, is the problem.

---

## 2. Multi-Pass Review Architecture

Large reviews (multi-file PRs, complex pipelines) suffer from **attention dilution** in a single pass.

**Symptoms:**
- Detailed feedback on some files, superficial on others
- Obvious bugs missed in the middle of a large review
- Contradictory findings — flagging a pattern in one file while approving identical code elsewhere

**Fix — two-pass architecture:**
1. **Per-file local analysis passes** — ensures consistent depth of review per file
2. **Separate cross-file integration pass** — checks data flow issues and detects contradictions across files

---

## 3. Why Larger Context Windows Do Not Fix Attention Dilution

A larger context window does **not** prevent uneven attention across files.

> The problem is **attention quality**, not context size. Fitting more into the window doesn't guarantee the model attends to all of it evenly. Only focused, per-file passes ensure consistent depth — this is a distinct architectural fix, not a model-selection fix.

---

## 4. Confidence-Based Routing

The model self-reports a confidence level per finding:

- **High-confidence findings** → routed directly to developers
- **Low-confidence findings** → routed to human review

> However, raw self-reported confidence is **poorly calibrated** on its own (echoes the point from Task Statement 4.1 §5 — confidence is not inherently trustworthy).

---

## 5. Calibrating Confidence Thresholds

To make confidence-based routing reliable:

- Use **labelled validation sets** (where the correct answer is already known)
- Measure the actual relationship between **reported confidence** and **actual accuracy**
- **Adjust routing thresholds** based on this calibration data — not on the raw self-reported number

> Uncalibrated confidence scores are unreliable for automated decisions. Calibration against ground truth is what makes confidence-based routing usable.

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Having a model review its own output in the same session
- ❌ Processing all files in a single pass, causing attention dilution
- ❌ Using uncalibrated confidence scores for automated routing
- ❌ Skipping the cross-file integration pass after per-file analysis
- ❌ Switching to a larger context window model to fix attention dilution

---

## How This Connects to Other Task Statements

- **4.1 §5** and **4.6 §4–5**: both address the same underlying weakness — raw LLM confidence is poorly calibrated. 4.1 frames it as "criteria over confidence"; 4.6 extends it to *how* you'd calibrate confidence if you do use it for routing.
- **4.4 `detected_pattern` fields**: could feed the cross-file integration pass, helping identify systematic contradictions.

---

## Quick Reference — Decision Logic

1. Need the output reviewed critically? → Independent instance, not self-review in the same session.
2. Reviewing a large multi-file PR? → Per-file passes for depth + a separate cross-file pass for contradictions/data flow.
3. Attention dilution showing up? → Fix with multi-pass architecture, **not** a bigger context window.
4. Want to route findings automatically by confidence? → Only after calibrating thresholds against a labelled validation set.