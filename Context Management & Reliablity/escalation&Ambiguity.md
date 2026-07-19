# Task Statement 5.2 — Escalation & Ambiguity Resolution

*Certified Architect (Foundations), Domain 5: Context Management & Reliability*

---

## 1. Three Valid Escalation Triggers

| Trigger | Rule |
|---|---|
| **Customer explicitly requests a human** | Honour **immediately** — do not attempt to resolve first. Absolute rule, no exceptions. |
| **Policy exceptions or gaps** | The request falls outside documented policy (e.g. competitor price matching when policy only covers own-site pricing). |
| **Inability to make meaningful progress** | Agent has attempted resolution and cannot advance — tool errors, missing system access, engineering bug. |

> **Gaps vs violations:** Policy **gaps** (policy is silent on the situation) require escalation. Policy **violations** (policy explicitly says no) have a documented answer already and do **not** require escalation.

---

## 2. Two Unreliable Triggers

| Trigger | Why it fails |
|---|---|
| **Sentiment-based escalation** | Frustration does not correlate with case complexity. A furious customer with a simple late delivery is easy to resolve; a calm customer with a genuine policy gap needs escalation regardless of tone. |
| **Self-reported confidence scores** | LLM self-confidence is poorly calibrated — often confident on hard cases and uncertain on easy ones (same principle as Task Statements 4.1 §5 and 4.6 §4). |

---

## 3. Frustration Nuance

| Scenario | Correct action |
|---|---|
| Frustrated customer, **resolvable** issue | Acknowledge the frustration, offer resolution directly. **Do not escalate.** |
| Customer **reiterates** preference for a human **after** you've offered help | **Now** escalate. |
| Customer says **"I want a human"** from the very start | Escalate **immediately** — no investigation, no offer to help first. |

> The distinguishing factor is not the emotional tone — it's whether the customer has explicitly and persistently asked for a human, or whether the underlying issue is genuinely resolvable.

---

## 4. Ambiguous Customer Matching

When multiple customers match a search query:

- **Ask for additional identifiers** — email, phone, order number
- **Never** select based on heuristics (e.g. most recent, most active) — this risks **privacy violations**

---

## 5. Explicit Escalation Criteria with Few-Shot Examples

Adding **explicit criteria with few-shot examples** to the system prompt is the **proportionate first response** to escalation calibration problems.

> **Prompt optimisation should always precede architectural changes** — e.g. deploying a classifier model or sentiment analysis system — mirroring the general principle from Task Statement 4.1/4.2: fix the prompt with explicit criteria before reaching for heavier tooling.

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Using sentiment analysis to trigger escalation
- ❌ Relying on model self-reported confidence scores
- ❌ Attempting to investigate before honouring an explicit human request
- ❌ Selecting from ambiguous customer matches using heuristics
- ❌ Deploying classifier models before trying prompt optimisation

---

## Exam Traps to Watch For

- Sentiment-based escalation *sounds* reasonable but frustration does not correlate with complexity
- Self-reported confidence is poorly calibrated — confident on hard cases, uncertain on easy ones
- **"I want a human" = escalate immediately, no investigation** — this is tested repeatedly and is an absolute rule
- Policy **gaps** (silent) require escalation; policy **violations** (documented "no") do not

---

## Quick Reference — Decision Logic

1. Customer explicitly asks for a human? → Escalate immediately, no investigation.
2. Situation not covered by documented policy at all (gap)? → Escalate.
3. Situation covered by policy, and policy says no (violation)? → Do not escalate — apply the documented answer.
4. Agent stuck due to tool/system/engineering issue? → Escalate.
5. Customer is upset but the issue itself is resolvable? → Acknowledge, resolve, do not escalate — unless they then ask for a human.
6. Multiple matching customer records? → Ask for another identifier — never guess via heuristics.
7. Escalation triggers misfiring? → Fix with explicit criteria + few-shot examples first, before introducing classifiers or sentiment analysis.