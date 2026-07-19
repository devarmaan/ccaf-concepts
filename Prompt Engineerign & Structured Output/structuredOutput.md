# Task Statement 4.3 — Enforcing Structured Output with tool_use and JSON Schemas

*Certified Architect (Foundations) — Enforcing structured output using tool_use and JSON schemas*

---

## 1. Reliability Hierarchy

| Approach | Reliability |
|---|---|
| Prompt-based JSON extraction (asking the model to "return JSON" in plain text) | Can produce malformed output — missing brackets, trailing commas, unquoted keys |
| `tool_use` with JSON schemas | Eliminates JSON **syntax** errors entirely — guaranteed schema-compliant structure |

> `tool_use` is the most reliable approach for guaranteed schema-compliant structured output. This is the baseline principle underlying the rest of Task Statement 4.3.

---

## 2. `tool_choice` Modes — auto vs any vs forced

| Mode | Behaviour | When to use |
|---|---|---|
| `"auto"` (default) | Model **may** return plain text instead of a tool call | No guarantee of structured output — avoid when structure is required |
| `"any"` | Model **must** call a tool, but chooses which one | Guaranteed structured output when the document/input type is unknown in advance |
| `{type: "tool", name: "..."}` (forced) | Model **must** call the specific named tool | Forces a mandatory first step, e.g. metadata extraction before anything else runs |

---

## 3. Semantic Errors Not Prevented by Schemas

`tool_use` guarantees **syntactic** validity, but does **not** prevent:

- **Sum discrepancies** — line items that don't sum to the stated total
- **Field placement errors** — correct values placed in the wrong fields
- **Fabrication** — the model invents values for required fields when the source document lacks the information

> Schema compliance ≠ semantic correctness. These are separate problems requiring separate fixes (see §4 and the 4.2 validation-retry loop for sum discrepancies).

---

## 4. Optional/Nullable Fields to Prevent Fabrication

When source documents may not contain certain information, make those fields **optional or nullable**.

- **Required fields** → pressure the model to fabricate a value rather than leave it empty
- **Nullable fields** → allow an honest `null` response when the information genuinely isn't present

---

## 5. Enum Pattern — "unclear" and "other" + Detail Field

For enum-type schema fields:

- Add **`"unclear"`** as a valid enum value for genuinely ambiguous cases
- Add **`"other"`**, paired with a freeform **detail string field**, for extensible/uncategorised cases
- Include **format normalisation rules** in the prompt text alongside the schema itself (schemas define structure; prompts define formatting conventions)

---

## Anti-Patterns to Recognise in Exam Questions

- ❌ Assuming `tool_use` prevents *all* errors, including semantic ones
- ❌ Making all fields required when source documents may lack information
- ❌ Using `tool_choice: "auto"` when guaranteed structured output is needed
- ❌ Omitting `"unclear"` or `"other"` enum options for ambiguous cases
- ❌ Relying on prompt-based JSON when schema compliance is critical

---

## Quick Reference — Decision Logic

1. Need guaranteed structure at all? → Use `tool_use`, not prompt-based JSON.
2. Don't know which tool applies? → `tool_choice: "any"`.
3. Need a specific mandatory first step? → `tool_choice: {type: "tool", name: "..."}`.
4. Field might be missing from source? → Make it nullable/optional.
5. Field is categorical but may be ambiguous or unforeseen? → Add `"unclear"` and `"other"` + detail string.
6. Values don't add up / are misplaced? → Schema won't catch this — needs a validation step (see Task Statement 4.2).