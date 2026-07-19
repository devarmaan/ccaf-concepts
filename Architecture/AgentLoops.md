# Domain 1.1 — Agentic Loops: Revision Summary

## 1. The Four-Step Lifecycle

1. **Send a request** to Claude via the Messages API, including the **full conversation history** (not just the latest message — Claude is stateless between calls).
2. **Inspect `stop_reason`** on the response.
3. If `stop_reason == "tool_use"` → execute the requested tool(s), **append the tool result(s) to the conversation history**, and send the updated history back to Claude (loop continues).
4. If `stop_reason == "end_turn"` → the agent is finished; return control/output to the client.

## 2. `stop_reason` — the Authoritative Signal

- It's a **structured, deterministic field** set by the API — not something inferred from Claude's prose.
- Two values relevant here:
  - `"tool_use"` → Claude wants to call one or more tools → continue the loop.
  - `"end_turn"` → Claude has finished → exit the loop.
- Replaces any need to parse natural language ("I'm done") or inspect content block types.

## 3. Tool Results Must Be Appended to History

- Claude has **no memory between API calls**.
- If a tool result isn't appended to the conversation history before the next call, Claude never "sees" it — it may repeat the tool call or hallucinate a plausible-sounding result.
- Correct flow: execute tool → format as a `tool_result` message → append to history → resend **entire** updated history.

## 4. Model-Driven Decision-Making

- Claude chooses which tool to call based on reasoning about context, not a fixed/pre-scripted decision tree.
- This gives flexibility, but can be **overridden programmatically** for critical business logic.
- Example: a refund workflow where `check_eligibility` must *always* run before `process_refund` is exposed/callable — even if Claude judges a request as "obviously straightforward." Sequencing enforced by the developer, not left to model judgement.

## 5. Three Anti-Patterns (core exam trap territory)

| Anti-pattern | Why it's wrong |
|---|---|
| **Parsing natural language** (e.g. checking if Claude said "I'm done") | Free text is ambiguous and inconsistent — no reliable way to detect completion from prose. |
| **Arbitrary iteration caps as the *primary* stop mechanism** (e.g. "stop after 10 loops") | Either cuts off genuine in-progress work, or runs pointless extra iterations. **Legitimate use**: as a safety-net/backstop against runaway loops (e.g. a bug causing Claude to never reach `end_turn`) — not as the normal way the loop ends. |
| **Checking content block type** (e.g. `response.content[0].type == "text"`) | Claude can return **text and `tool_use` in the same response** (e.g. narrating intent before calling a tool). Text presence/position tells you nothing about completion — only `stop_reason` does. |

## 6. Related Trap: `tool_choice = "any"`

- Forces Claude to **always** return a `tool_use` block on every call — it can never respond with plain text alone.
- Consequence: `stop_reason` can then **only ever be `"tool_use"`**, never `"end_turn"`.
- Result: an **infinite loop** — the opposite of the intended fix. Claude is structurally prevented from ever signalling completion.

## Quick self-check questions
- What's the difference between checking `stop_reason` and checking `content[0].type`?
- Why is an iteration cap acceptable *only* as a safety net?
- What breaks if you forget to append a tool result to history before the next API call?
- Why does `tool_choice = "any"` cause an infinite loop rather than "more thorough" work?