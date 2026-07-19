# Domain 2.4 — MCP Server Integration and Configuration: Revision Summary

## 1. The MCP Scoping Hierarchy

| Level | Location | Properties | Use for |
|---|---|---|---|
| **Project-level** | `.mcp.json` in the project repository root | Version-controlled, shared with everyone who clones the repo | Servers the **entire team** needs (Jira, GitHub, internal APIs) |
| **User-level** | `~/.claude.json` in the user's home directory | Personal, **NOT** version-controlled, **NOT** shared | Experimental servers or personal integrations |

- **All tools from all configured servers (both levels) are discovered at connection time and available simultaneously.**
- **There is no manual activation step** — nothing needs to be individually turned on, and neither level "takes priority" over the other; both are simply available together.

## 2. Environment Variable Expansion

- `.mcp.json` supports **`${VARIABLE_NAME}`** syntax (e.g. `${GITHUB_TOKEN}`) for referencing environment variables — keeping actual credentials out of version control.
- **Three named sources** for where a developer sets the real value locally:
  1. **Shell profile** (e.g. `.bashrc`, `.zshrc`) — runs automatically when a terminal opens
  2. **`.env` file**
  3. **Secrets manager** — dedicated software for securely storing credentials
- The config file itself only ever contains the variable **name**, never the value.
- **Four named benefits:**
  1. **Safe to commit** — nothing sensitive is ever in the file
  2. **Personal credentials** — each developer's own token resolves locally; the shared config works correctly for everyone
  3. **Token rotation without config changes** — rotate the env var locally; `.mcp.json` never needs to change
  4. **No secrets in repository history** — since a real secret is never committed, it can't be dug up from git history later

## 3. MCP Resources

- Resources expose **content catalogues** to agents **without requiring exploratory tool calls**.
- **Examples:** issue summaries, documentation hierarchies, database schemas.
- **Without a resource:** an agent exploring a database might call `list_tables` to get table names, then call `describe_table` **separately for each table** — potentially many tool calls just to understand structure, before any useful work begins.
- **With a schema resource:** that structural information is available **immediately**, with zero exploratory tool calls.
- **Core distinction:** resources give **visibility into available data**; tools let agents **act on that data**. Together they mean fewer wasted calls and more targeted operations.

## 4. The Build-vs-Use Decision

- **Use community MCP servers** for standard integrations (Jira, GitHub, Slack, Notion) — they are already **maintained, tested, and cover standard use cases**.
- **Build custom servers ONLY when:**
  - Team-specific workflows **cannot** be handled by community servers, **or**
  - Proprietary internal systems have **no community server** available at all.
- **The exam consistently favours "evaluate community servers first."**

## 5. Enhancing MCP Tool Descriptions

- If an MCP tool has a **sparse description**, the agent may prefer a **built-in tool** instead — the named example is **Grep** — because built-in tool descriptions tend to be richer, and (per Task Statement 2.1) tool descriptions are the primary mechanism driving selection. A sparsely-described MCP tool loses out even when it's actually the better-suited option.
- **The fix:** enhance the MCP tool description to include:
  1. **What the tool does**
  2. **What it returns**
  3. **When to use it**
  4. **How it compares to built-in alternatives**

**Strong example (all four elements present):**
> "Performs semantic code search across the entire repository using AST-aware indexing. Returns matching functions, classes, and methods with full context including file path, line numbers, and surrounding code. More accurate than text-based grep for finding code by intent rather than exact string match. Use this instead of Grep when searching for code by what it does rather than what it contains."

## 6. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Putting team-wide servers in `~/.claude.json` instead of `.mcp.json` | Personal config isn't shared — teammates won't get the server when they clone the repo. |
| Committing credentials directly in `.mcp.json` | Exposes secrets in version control and repository history; use `${VARIABLE_NAME}` instead. |
| Building custom servers for standard integrations | Reinvents what community servers already provide, maintained and tested. |
| Leaving MCP tool descriptions sparse | Agent may default to a richer-described built-in tool (e.g. Grep) even when the MCP tool is better suited. |
| Not exposing content catalogues as resources | Forces the agent into repeated exploratory tool calls (e.g. `list_tables` + `describe_table` per table) instead of getting the structure immediately. |

## Key Scenario Patterns (exam-style)

> "Where should a Jira MCP server used by the whole team be configured?"

**Answer pattern:** `.mcp.json` in the project root — version-controlled and shared with everyone who clones the repo.

> "An agent keeps using Grep instead of a more suitable MCP code-search tool. Why, and what's the fix?"

**Answer pattern:** The MCP tool's description is too sparse; Grep's richer built-in description wins out since descriptions drive tool selection. Fix: enhance the MCP description with what it does, what it returns, when to use it, and how it compares to Grep.

## Quick self-check questions
- What happens if servers are configured at both project and user level — does one take priority, or is there a manual step?
- Name the three places a developer might set an environment variable value locally.
- Name all four benefits of using `${VARIABLE_NAME}` syntax instead of hardcoded credentials.
- Without a schema resource, what two tool calls does an agent need, and how many times does the second one repeat?
- What's the core distinction between what a resource gives an agent and what a tool gives an agent?
- Under what two circumstances is building a custom MCP server justified?
- What four elements should an enhanced MCP tool description include?