# Task Statement 5.6 — Information Provenance & Multi-Source Synthesis

*Certified Architect (Foundations), Domain 5: Context Management & Reliability*

---

## 1. Structured Claim-Source Mappings

Every finding must include **five elements**:

1. **Claim** — the specific assertion
2. **Source URL** — where it was found
3. **Document name** — title of the source
4. **Relevant excerpt** — the supporting passage
5. **Publication date** — when published or data collected

> Without all five elements, **attribution dies during summarisation** — this is the central risk this task statement addresses.

---

## 2. Conflict Handling with Dual Attribution

When two credible sources report **different statistics**:

- Do **NOT** arbitrarily select one
- Do **NOT** average them
- **Annotate both values** with full source attribution and publication dates
- **Let the consumer decide**

> Arbitrarily selecting a value destroys information and presents **false certainty** where genuine uncertainty exists.

---

## 3. Temporal Awareness

Different publication dates can fully explain different numbers.

> **Example:** Source A (2023): 8% growth. Source B (2024): 12% growth. This is **not a contradiction — it is a trend.**

**Requirement:** publication/data collection dates must be present in all structured outputs to enable correct temporal interpretation — without dates, a valid trend can be misread as conflicting data.

---

## 4. Content-Appropriate Rendering

Match the output format to the content type:

| Content type | Format |
|---|---|
| Financial data | Tables |
| News | Prose |
| Technical findings | Structured lists |

> Do **NOT** flatten everything into one uniform format (all prose, all tables, all lists) — this degrades readability.

---

## 5. Attribution Preservation Through Synthesis

Source attribution is lost during summarisation when findings are compressed **without preserving claim-source mappings**.

- The **synthesis agent** must explicitly preserve and merge mappings from upstream findings
- **Step 3 (synthesis) is the most common failure point** in multi-source pipelines — this is where attribution most often silently disappears

---

## 6. Publication and Collection Dates

**Required in all structured outputs.**

> Without them, temporal differences are misinterpreted as contradictions, and valid trends are incorrectly flagged as data quality issues.

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Compressing findings during summarisation without preserving claim-source mappings
- ❌ Selecting one value when two credible sources conflict (picking most recent, or averaging)
- ❌ Omitting publication dates, causing temporal differences to appear as contradictions
- ❌ Flattening all content into one format (all prose, all tables, all lists)
- ❌ Silently dropping attribution during multi-step synthesis

---

## Exam Traps to Watch For

- **Attribution dies during summarisation** unless explicitly preserved by the synthesis step
- **Conflicting statistics should be annotated with BOTH values**, not resolved by picking one
- **Different dates explain different numbers** — temporal differences are not automatically contradictions
- **Financial data as tables, news as prose, technical findings as lists** — never flatten everything into a single format

---

## Quick Reference — Decision Logic

1. Recording any finding? → Attach all five elements: claim, source URL, document name, excerpt, publication date.
2. Two credible sources disagree on a number? → Present both with attribution and dates — never pick or average.
3. Two sources show different numbers from different years? → Check dates before assuming contradiction — it may be a trend.
4. Building the synthesis step of a pipeline? → Explicitly preserve and merge claim-source mappings; this is the most common point attribution gets lost.
5. Choosing how to render output? → Match format to content type — don't default to one format for everything.