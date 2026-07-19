# Domain 2.5 — Built-in Tools: Revision Summary

## 1. Grep vs Glob — the Core Distinction

- **Grep** searches file **CONTENTS** for patterns. Use for: function callers, error messages, import statements, variable assignments — anything that's **text inside files**.
- **Glob** matches file **PATHS** by naming patterns. Use for: finding files by name, extension, or directory structure — e.g. `**/*.test.tsx` (test files), `**/config.*` (config files), all MDX files in a directory.
- **One-sentence summary:** Grep finds what is **INSIDE** files; Glob finds files by their **NAMES**.

| Task | Tool |
|---|---|
| Find all callers of a function | **Grep** |
| Find all `.test.tsx` files | **Glob** |
| Find an error message string | **Grep** |
| Find all `**/config.*` files | **Glob** |

## 2. Edit vs Read + Write

- **Edit** performs **targeted modifications using unique text matching** — fast and precise because it touches only the specific text identified, without loading/outputting the whole file.
- **Edit fails** specifically when the target text is **not unique** — it appears multiple times in the file.
- **Fallback when Edit fails:** **Read** (load the full file) **+ Write** (output the complete modified file).
- **Correct ordering:** always **try Edit first** (uses less context); fall back to Read + Write **only** when Edit fails due to non-unique text.
- **Anti-pattern:** defaulting to Read + Write for every modification, even when Edit would work — this **wastes context tokens unnecessarily**, since the whole file gets loaded and re-output instead of touching just the needed text. The exam specifically penalises this default.

## 3. Incremental Codebase Understanding

- **Never read all files upfront** — this is a **context-budget killer**; a large codebase (e.g. 200 files) would burn through available context before real work even starts.
- **Correct sequence (four steps):**
  1. **Grep** to find entry points (function names, error messages)
  2. **Read** to follow imports and trace flows from those specific entry points
  3. **Grep again** to trace usage if you find wrappers or re-exports
  4. **Read only what you need**, justified by what you discovered
- **The justification principle:** each file you read should be read because a **previous step gave you a concrete, traceable reason** to read it right now (e.g. "Grep showed functionA calls functionB, which is defined in utils.js") — not because it "seems generally relevant." This keeps token spend minimal while building understanding progressively.

## 4. Tracing Function Usage Across Wrapper Modules

- **Problem:** a function may be defined in one module, **re-exported through a wrapper**, and consumed elsewhere **under the wrapper's name**. A simple Grep for the original function name **misses these indirect consumers**.
- **Correct four-step approach:**
  1. **Grep** for the function definition
  2. **Read** the defining file to identify exported names
  3. **Grep** for each exported name across the codebase
  4. **If re-exported through a barrel file**, **Grep for the barrel file's module name** too

## 5. The Deprecation Scenario (Grep Then Glob)

- **Task:** find all files that call a deprecated function **AND** find test files for those callers.
- **Correct sequence:**
  1. **Grep** for the function name — **content search** — finds the actual caller files
  2. **Glob** for test files matching the caller filenames — **path matching** — finds the corresponding tests
- **Order is mandatory: Grep then Glob, never the reverse.** Glob has no way to know *which* files contain the deprecated function — it only matches paths/names, not contents. You need Grep first to identify the specific caller files by content; only then can Glob meaningfully search for their corresponding test files by name.

## 6. Anti-Patterns to Recognise

| Anti-pattern | Why it's wrong |
|---|---|
| Using Glob to find function callers | Glob searches paths, not contents — it cannot find text inside files. |
| Using Grep to find files by extension or naming pattern | Grep searches contents; matching by name/extension is Glob's job. |
| Reading all source files upfront before understanding what's relevant | Burns context budget before any real work begins. |
| Defaulting to Read + Write for every modification instead of trying Edit first | Wastes context tokens on files where a targeted Edit would have sufficed. |
| Not tracing function usage across wrapper modules | Misses indirect consumers who call the function via its re-exported name. |

## Key Scenario Pattern (exam-style)

> "Find all files that call a deprecated function AND find the test files for those callers."

**Answer pattern:** **Grep** for the function name (content search → finds callers), **then Glob** for test files matching those caller filenames (path matching → finds tests). Grep must come first — Glob can't identify callers on its own.

## Quick self-check questions
- In one sentence, what's the difference between what Grep and Glob each search?
- When exactly does Edit fail, and what's the correct two-tool fallback (in order)?
- Why does the exam penalise defaulting to Read + Write for every modification?
- What are the four steps of incremental codebase understanding, in order?
- What does a function's re-export through a wrapper module cause a plain Grep to miss, and what's the four-step fix?
- Why must Grep come before Glob in the deprecated-function-and-tests scenario, and not the other way round?