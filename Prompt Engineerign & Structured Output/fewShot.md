# Task Statement 4.2 — Few-Shot Prompting for Output Consistency

*Certified Architect (Foundations) — Applying few-shot prompting to improve output consistency and quality*

---

## 1. Few-Shot Examples as the Most Effective Consistency Technique

When output is inconsistent, **few-shot examples** are the first tool to reach for — not more instructions, not confidence thresholds, not temperature adjustments.

The exam frequently presents a scenario where detailed instructions already exist but still produce inconsistent results, and tests whether you correctly choose "add few-shot examples" over "add more instructions."

> More instructions describe the rule in words. Examples *show* the model the pattern directly — which is far more reliable for consistency.

---

## 2. Three Triggers for Deploying Few-Shot Examples

Reach for few-shot examples when you see any of these:

1. **Inconsistent formatting** — detailed instructions alone still produce varying output (sometimes a bulleted list, sometimes a table, sometimes prose)
2. **Inconsistent judgement calls** — the model flags the same pattern differently across similar inputs (e.g. across different files)
3. **Empty/null extraction fields** — information exists in the document (often in narrative text) but the model fails to extract it

---

## 3. Construction Rules — 2–4 Targeted Examples with Reasoning

| Rule | Detail |
|---|---|
| **Minimum** | Fewer than 2 examples does not establish a pattern |
| **Maximum** | More than 4 examples wastes tokens without proportional benefit |
| **Sweet spot** | 2–4 targeted examples |
| **Critical requirement** | Each example must show **reasoning** for *why* one action was chosen over alternatives |

Reasoning is what teaches the model to generalise to novel patterns — not just match the literal cases shown.

---

## 4. Generalisation vs Pattern-Matching

| Without reasoning | With reasoning |
|---|---|
| Teaches literal pattern-matching | Teaches a general principle |
| *"Queries mentioning order numbers go to lookup_order"* | *"Specific identifiers route to specific lookup tools"* |
| Fails on novel/unseen cases | Generalises to new, unseen cases |

The model should learn the **decision principle** behind an example, not just memorise the specific case.

---

## 5. Hallucination Reduction Through Varied Document Structures

Few-shot examples that show **correct handling of different formats** — e.g. inline citations vs bibliographies, narrative text vs tables — dramatically reduce hallucination in extraction tasks and improve robustness to inconsistent document formatting.

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Adding more detailed instructions instead of few-shot examples when output is inconsistent
- ❌ Using confidence thresholds to fix consistency issues
- ❌ Providing examples without reasoning for why decisions were made
- ❌ Using too many examples (more than 4) — wastes tokens without proportional benefit

---

## Technique Comparison Table (High-Yield for Exam)

| Problem | Correct Technique |
|---|---|
| Inconsistent output formatting | **Few-shot examples** |
| Malformed JSON output | `tool_use` with JSON schemas |
| Fabricated values for missing fields | Optional/nullable schema fields |
| Wrong tool selection | Better tool descriptions **first**, then few-shot |
| Model misses information in narrative text | Few-shot examples showing narrative extraction |
| Extraction sum does not match total | Validation-retry loop |

> **Key exam trap:** Few-shot is not the universal fix. Match the *symptom* to the *correct* technique — e.g. malformed JSON is a schema problem, not a few-shot problem.