# Backlog Refinement

Trigger: user asks to "review the backlog", "check sprint readiness", "sort by epic", "find stories missing acceptance criteria or estimates", or invokes `/backlog-refinement`.

## Steps

1. **Fetch stories** — search LABS project for Open/In Progress/Backlog stories (max 100)
2. **Score each story** against 7-point readiness checklist (1 point each):
   - [ ] Summary is clear and specific (not vague)
   - [ ] Description / user story present
   - [ ] Acceptance criteria defined
   - [ ] Story points / time estimate set
   - [ ] Assignee set
   - [ ] Epic linked
   - [ ] No unresolved blockers (no "blocked" label or linked blocking issue)
3. **Classify** each story:
   - **Ready for Dev** — score 6–7
   - **Needs Refinement** — score 3–5
   - **Blocked** — has blocking issue or "blocked" label (regardless of score)
4. **Group by Epic** — within each group, sort by: priority (Highest → Lowest) then story points (smallest first)
5. **Output structured report** (format below)

## Output Format

```
## Backlog Refinement Report
Generated: <date>  |  Project: LABS  |  Total stories: N

---

### ✅ Ready for Dev (N)
| Key | Summary | Epic | Priority | Points | Score |
|-----|---------|------|----------|--------|-------|
| LABS-XXX | ... | ... | High | 3 | 7/7 |

---

### ⚠️ Needs Refinement (N)
| Key | Summary | Epic | Priority | Points | Score | Missing |
|-----|---------|------|----------|--------|-------|---------|
| LABS-XXX | ... | ... | Medium | - | 4/7 | estimates, AC |

---

### 🔴 Blocked (N)
| Key | Summary | Epic | Blocker |
|-----|---------|------|---------|
| LABS-XXX | ... | ... | LABS-YYY |

---

### By Epic Summary
| Epic | Ready | Needs Refinement | Blocked | Total |
|------|-------|-----------------|---------|-------|
| Epic Name | 3 | 2 | 1 | 6 |
```

## Rules

- Confirm `project = LABS` before fetching
- Use `mcp__jira__search_jira_issues` with JQL: `project = LABS AND statusCategory != Done ORDER BY priority ASC`
- Fetch fields: `summary, description, status, priority, assignee, story_points, epic, labels, issuelinks, issuetype`
- If story count > 50, paginate to get all
- Missing epic = grouped under "No Epic"
- After report, ask user: "Want me to open any story for refinement or create missing details?"
