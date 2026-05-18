# Agent Console Manager

Trigger: user invokes `/agent_console_manager`, asks to "analyse agent console coverage", "check console epics vs docs", or "review portal agent console gaps".

## Purpose

Compare Confluence documentation for the Storable Portal Agent Console against a set of Jira epics (and their child stories), identify coverage gaps, and append a dated summary to the tracking file.

---

## Steps

### Step 1 — Read Prior Updates Log
Read `/Users/lokendra.pushpaj/Desktop/JiraXClaude_Code/docs/agent_console_updates.md`.
- If file has content: extract the last recorded date, summary, and changes. Reference this context when analysing — note what has changed since the last run.
- If file is empty or blank: skip, proceed without prior context.

### Step 2 — Read Confluence Root Page
Read the root page using `mcp__jira__read_confluence_page` with pageId `6415450168` (space: AI), format: markdown.
Extract all scope items, architecture components, integration contracts, and increment deliverables.

### Step 3 — Read All Sub-pages
Use `mcp__jira__list_confluence_page_children` with pageId `6415450168` to get all child pages.
Read each child page in parallel using `mcp__jira__read_confluence_page`.
Extract scope items, requirements, acceptance criteria, and feature descriptions from each.
Merge all extracted items into a unified **Master Scope List** — deduplicated, grouped by theme (e.g. Agent Authoring, Billing, Data Blocks, Platform/Architecture, Analytics).

### Step 4 — Ask for Epics
Prompt the user:
> "Please provide the Jira epic keys you want to analyse against the Agent Console docs (e.g. MOBL-472, MOBL-483). You can provide as many as needed."

Wait for input.

### Step 5 — Fetch Epics and Stories in Parallel
For each provided epic key:
- Read the epic using `mcp__jira__read_jira_issue`
- Search for child stories using JQL: `project = MOBL AND "Epic Link" = EPIC-KEY ORDER BY created ASC` (or `parent = EPIC-KEY` for next-gen projects) — use `mcp__jira__search_jira_issues`

Run all epic reads and story searches **in parallel**.

Extract from each epic + story set:
- Epic summary and in-scope items
- Story summaries and acceptance criteria

### Step 6 — Coverage Analysis
Cross-reference **Master Scope List** against all epics + stories:

For each scope item:
- **Covered** — if the feature/requirement appears in an epic or story → record which epic (and story key if specific)
- **Not Covered** — if no epic or story addresses it → flag as gap
- **Partially Covered** — if only part of the requirement is addressed → flag with note

Consider prior run data (Step 1): if an item was previously flagged as a gap, note whether it is now covered or still outstanding.

### Step 7 — Output Coverage Table

Present to the user:

```
## Agent Console Coverage Report
Date: YYYY-MM-DD  |  Root page: Storable Portal: Agent Console  |  Epics analysed: N  |  Stories analysed: N

### Coverage Table

| # | Work Item | Theme | Covered? | Epic | Story | Notes |
|---|-----------|-------|:--------:|------|-------|-------|
| 1 | Voice agent roster + empty state | Agent Authoring | ✅ Yes | MOBL-472 | MOBL-xxx | |
| 2 | Collections Agent management | Agent Authoring | ❌ No | — | — | Listed in Increment 1 |
| 3 | KPI dashboard / performance view | Analytics | ❌ No | — | — | Increment 1 scope |
...

### Summary

**Total scope items:** N
**Covered:** N (N%)
**Not Covered:** N (N%)
**Partially Covered:** N (N%)

**Key Gaps:**
- [gap 1]
- [gap 2]

**Changes since last run (YYYY-MM-DD):**
- [item previously uncovered now covered in EPIC-XXX]
- [new gap identified]
- [no prior record] ← if first run
```

### Step 8 — Append to Tracking File

Append the following block to `/Users/lokendra.pushpaj/Desktop/JiraXClaude_Code/docs/agent_console_updates.md`:

```markdown
---

## Run: YYYY-MM-DD

**Epics analysed:** MOBL-XXX, MOBL-YYY, ...
**Stories analysed:** N
**Confluence pages read:** N (root + N sub-pages)

### Coverage Table

| # | Work Item | Theme | Covered? | Epic | Story | Notes |
|---|-----------|-------|:--------:|------|-------|-------|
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

- Confirm space = `AI` before all Confluence reads
- Confirm project = `MOBL` before all Jira reads (unless user specifies otherwise)
- Read all sub-pages regardless of depth — use `mcp__jira__list_confluence_page_children` recursively if needed
- Run epic reads and story searches in parallel for speed
- If `agent_console_updates.md` is empty, skip prior-run diff and note "First run — no prior record"
- Do not hallucinate coverage — only mark ✅ if the scope item is explicitly addressed in epic/story text
- After appending to file, confirm: "Summary appended to `docs/agent_console_updates.md`"
