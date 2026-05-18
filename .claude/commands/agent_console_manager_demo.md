# Agent Console Manager — Demo

Trigger: user invokes `/agent_console_manager_demo`, asks to "run agent console demo", or "check demo coverage".

## Purpose

Compare the **Agentic Console Phase 1 Feature Requirements** Confluence page against one Jira epic and its child stories. Identify coverage gaps and append a dated summary to the demo tracking file.

---

## Steps

### Step 1 — Read Prior Updates Log
Read `/Users/lokendra.pushpaj/Desktop/JiraXClaude_Code/docs/agent_console_updates_demo.md`.
- If file has content: extract the last recorded date and summary. Reference this when analysing — note what changed since last run.
- If file is empty or missing: proceed without prior context, note "First run — no prior record".

### Step 2 — Read Confluence Page
Read the page using `mcp__jira__read_confluence_page` with pageId `6558679052` (space: AI), format: markdown.
Extract all scope items, features, requirements, and acceptance criteria listed on the page.
Build a **Master Scope List** — deduplicated, grouped by theme.

### Step 3 — Ask for Epic
Prompt the user:
> "Please provide the Jira epic key you want to analyse against the Agentic Console Phase 1 docs (e.g. MOBL-472)."

Wait for input.

### Step 4 — Fetch Epic and Stories
For the provided epic key:
- Read the epic using `mcp__jira__read_jira_issue`
- Search for child stories using JQL: `parent = EPIC-KEY ORDER BY created ASC` — use `mcp__jira__search_jira_issues` (fall back to `"Epic Link" = EPIC-KEY` if parent query returns nothing)

Extract from the epic + story set:
- Epic summary and in-scope items
- Story summaries and acceptance criteria

### Step 5 — Coverage Analysis
Cross-reference **Master Scope List** against the epic + stories:

For each scope item:
- **Covered** — feature/requirement appears in the epic or a story → record which story key
- **Not Covered** — no epic or story addresses it → flag as gap
- **Partially Covered** — only part of the requirement is addressed → flag with note

Consider prior run data (Step 1): if an item was previously a gap, note whether it is now covered or still outstanding.

### Step 6 — Output Coverage Table

Present to the user:

```
## Agent Console Demo Coverage Report
Date: YYYY-MM-DD  |  Page: Agentic Console Phase 1 Feature Requirements  |  Epic: EPIC-KEY  |  Stories analysed: N

### Coverage Table

| # | Work Item | Theme | Covered? | Story | Notes |
|---|-----------|-------|:--------:|-------|-------|
| 1 | <scope item> | <theme> | ✅ Yes | MOBL-xxx | |
| 2 | <scope item> | <theme> | ❌ No | — | |
| 3 | <scope item> | <theme> | ⚠️ Partial | MOBL-xxx | <note> |

### Summary

**Total scope items:** N
**Covered:** N (N%)
**Not Covered:** N (N%)
**Partially Covered:** N (N%)

**Key Gaps:**
- [gap 1]
- [gap 2]

**Changes since last run (YYYY-MM-DD):**
- [item previously uncovered now covered in STORY-XXX]
- [new gap identified]
- [no prior record] ← if first run
```

### Step 7 — Append to Tracking File

Append the following block to `/Users/lokendra.pushpaj/Desktop/JiraXClaude_Code/docs/agent_console_updates_demo.md`:

```markdown
---

## Run: YYYY-MM-DD

**Epic analysed:** EPIC-KEY
**Stories analysed:** N
**Confluence page:** Agentic Console Phase 1 Feature Requirements (pageId 6558679052)

### Coverage Table

| # | Work Item | Theme | Covered? | Story | Notes |
|---|-----------|-------|:--------:|-------|-------|
...

### Summary

- Total scope items: N
- Covered: N (N%)
- Not Covered: N (N%)
- Partially Covered: N (N%)

**Key Gaps:**
- ...

**Changes since last run:**
- ...
```

Never overwrite existing content — always append. Each run adds a new dated block.

---

## Rules

- Space must be `AI` for all Confluence reads
- Project must be `MOBL` for all Jira reads (unless user specifies otherwise)
- Do not hallucinate coverage — only mark ✅ if the scope item is explicitly addressed in epic/story text
- After appending, confirm: "Summary appended to `docs/agent_console_updates_demo.md`"
