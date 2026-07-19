# Task Statement 4.1 — System Prompts with Explicit Criteria

*Certified Architect (Foundations) — Reducing false positives via explicit criteria*

---

## 1. Explicit Categorical Criteria vs Vague Instructions

Phrases like *"be conservative,"* *"only report high-confidence findings,"* or *"use your best judgement"* give the model no actionable decision boundary — they are subjective labels the model must interpret inconsistently each time.

**The fix:** define precisely **what to flag** and **what to skip**, per category.

> *"Flag bugs and security vulnerabilities. Skip style preferences and local patterns."*

This applies to every finding category individually — not one blanket instruction covering all of them.

---

## 2. False Positive Trust Destruction

Trust is **not category-specific** — it is a property of the tool as a whole, from the developer's point of view.

If one category (e.g. "documentation mismatches") is wrong 40% of the time, developers do not mentally quarantine their distrust to that category. They generalise to *"this tool is noisy"* and start skimming or ignoring **all** findings — including a "security vulnerabilities" category that is 98% accurate.

> High false positive rates in one area bleed across the entire output.

---

## 3. Temporarily Disabling High False-Positive Categories

The fix for trust destruction:

1. **Temporarily disable** the problematic category (not remove it permanently)
2. **Improve its prompt** using explicit criteria and concrete code examples (see §4)
3. **Re-enable** once precision improves

This prioritises system-wide trust over category completeness — better to have fewer, reliable categories than many noisy ones.

---

## 4. Severity Calibration with Code Examples

Severity levels must be defined with **concrete code examples**, not prose.

| Approach | Example | Problem |
|---|---|---|
| Prose (weak) | "Critical: issues that could cause system failures" | Still requires interpretation |
| Code example (strong) | An actual snippet showing unsanitised SQL input, labelled "critical" | Removes ambiguity entirely |

Same underlying principle as §1 (explicit over vague), applied specifically to severity levels.

---

## 5. Why Confidence-Based Filtering Fails

LLM self-reported confidence is **poorly calibrated**: models are often highly confident about *incorrect* findings and uncertain about *correct* ones.

**Hierarchy:**
1. Explicit categorical criteria — **primary**
2. Confidence-based routing — **secondary, minor supplement at most, never a substitute**

---

## How the Concepts Connect

- **§1 and §4** are the same principle (explicit > vague) applied to *scope* and *severity* respectively.
- **§2** explains *why* precision matters system-wide.
- **§3** is the *response* to §2, using the techniques from §1 and §4 to fix categories before re-enabling them.
- **§5** is a guardrail against a tempting but flawed shortcut — using confidence instead of doing the criteria work.

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Vague instructions: "be conservative," "only report high-confidence findings"
- ❌ Confidence-based filtering instead of categorical criteria
- ❌ Severity levels described in prose without concrete code examples
- ❌ Keeping high false-positive categories active while iterating on prompts