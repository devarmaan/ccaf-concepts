# Domain 2.3 — Tool Distribution and Tool Choice: Revision Summary

## 1. Tool Overload Degrades Selection Reliability

- Giving a single agent too many tools (e.g. 18) degrades selection reliability — **decision complexity increases with every additional tool**.
- **Optimal range: 4-5 tools per agent**, scoped to that agent's specific role.
- A synthesis agent should **NOT** have web search tools. A web search agent should **NOT** have document analysis tools.
- **Agents with tools outside their specialisation tend to misuse them** — the tools themselves aren't broken or poorly defined; the problem is the agent calling a tool it isn't suited to use, at the wrong time or in the wrong way.

## 2. The tool_choice Configuration — Three Modes

| Mode | Behaviour | Use case |
|---|---|---|
| **"auto"** (default) | Model decides whether to call a tool or return plain text | General operation — you don't know in advance if a tool call is needed |
| **"any"** | Model **must** call a tool, but chooses which one | Guaranteed structured output from one of multiple schemas — named example: **extraction pipelines with multiple document types** (e.g. invoices, receipts, contracts) |
| **Forced selection** `{type: "tool", name: "extract_metadata"}` | Model **must** call this **specific named tool** | Enforcing a **mandatory first step** — the model cannot skip or reorder the required operation (e.g. forcing `verify_identity` before anything else in a workflow) |

## 3. Scoped Cross-Role Tools

- **Problem:** if an agent frequently needs a capability from another role, routing every request through the coordinator adds **2-3 round trips** and can increase latency by **up to 40%**.
- **Solution:** give the agent a **scoped, constrained version** of the capability for simple cases.
- **Named example:** a synthesis agent gets a **scoped `verify_fact` tool** for **simple single-source lookups** — this covers the **85% case** (the majority). **Complex multi-source verifications** — the remaining **15% case** — still route through the coordinator.
- **Remember the direction:** 85% simple/local (scoped tool), 15% complex/coordinator — not the other way round.

## 4. Replacing Generic Tools with Constrained Alternatives

- Applies the **principle of least privilege** to tool design: each tool should do exactly what the agent needs and **nothing more**.
- **Named example:** instead of giving a subagent `fetch_url` (which can fetch **anything from anywhere**), give it **`load_document`**, which **validates document URLs only**.

## 5. Role-Specific Tool Scoping (Full Reference Distribution)

| Role | Tools |
|---|---|
| **Web Search agent** | `search_web`, `fetch_page`, `extract_links`, `save_snippet` |
| **Document Analysis agent** | `extract_metadata`, `extract_data_points`, `summarise_content`, `verify_claim` |
| **Synthesis agent** | `compile_report`, `verify_fact` (scoped), `format_citation`, `assess_coverage` |
| **Coordinator** | `Task`, `review_output`, `request_revision` |

Note: the coordinator is **not** tool-less — it has a small, specific set of **three** tools, consistent with the same "keep it narrow" principle applied throughout. (`Task` is the hard requirement for spawning subagents, covered in Task Statement 1.3.)

## 6. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Giving a single agent 18+ tools | Decision complexity scales with every additional tool — degrades selection reliability. |
| Agents having tools outside their specialisation | Leads to misuse of otherwise well-defined tools — not a tool design flaw, an agent-role mismatch. |
| Routing all simple operations through the coordinator | Adds unnecessary round trips (2-3) and up to 40% latency for cases that could be handled with a scoped local tool. |
| Using generic tools when constrained alternatives exist | Violates least privilege — e.g. `fetch_url` instead of `load_document`. |
| Using tool_choice "auto" when structured output is required | "auto" allows plain text responses; if you need a guaranteed tool call (e.g. for a defined schema), use "any" or forced selection instead. |

## Key Scenario Patterns (exam-style)

> "A synthesis agent needs to verify simple facts frequently, but every request routes through the coordinator, adding latency. What's the fix?"

**Answer pattern:** Give the synthesis agent a **scoped** `verify_fact` tool for the 85% simple/single-source case; keep routing only the 15% complex/multi-source case through the coordinator.

> "Why shouldn't a subagent get `fetch_url` instead of a document-specific fetch tool?"

**Answer pattern:** `fetch_url` violates least privilege — it can reach anywhere. `load_document`, which validates document URLs only, gives the agent exactly the capability it needs and nothing more.

## Quick self-check questions
- What's the optimal number of tools per agent, and what specifically increases as tool count grows?
- What happens when an agent has tools outside its specialisation — is it a tool problem or an agent-behaviour problem?
- What's the named use case for "any" mode, and how does it differ from forced selection of a specific tool?
- What are the two cost figures (round trips, latency %) for routing everything through the coordinator?
- In the scoped verify_fact example, which percentage is handled locally and which routes through the coordinator?
- What tool would you give a subagent instead of `fetch_url`, and what principle does that follow?
- Does the coordinator have zero tools, or a small specific set — and what are they?