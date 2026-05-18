# review-and-refine

Fetch a Jira story, display it inline, accept edits, and update via MCP.

## Trigger phrases
- "review Jira story [ID]"
- "refine last story"
- "update Jira story [ID]"
- "edit ticket [ID]"

## Instructions

1. Resolve the issue key:
   - If user gives explicit ID (e.g. "PROJECT-123") use it directly.
   - If "last story" — use the most recently created ticket ID from this session.

2. Call `mcp__jira__get_issue` with the issue key.

3. Display current state:
```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
JIRA STORY: PROJECT-123
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Summary   : <current summary>
Status    : <status>
Priority  : <priority>
Labels    : <labels>

Description:
<full description>
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
What would you like to change? (or "looks good" to close)
```

4. Accept freeform edit instructions. Map them to Jira fields:
   - "change title to X" → summary
   - "add AC: ..." → append to description AC section
   - "set priority High" → priority
   - "add label X" → labels (append, don't replace)
   - "rewrite description as ..." → full description replace

5. Before calling `mcp__jira__update_issue`, show a diff-style preview:
```
PROPOSED CHANGES:
  summary: "<old>" → "<new>"
  priority: "Medium" → "High"

Apply? (yes / no / keep editing)
```

6. On user confirmation call `mcp__jira__update_issue` with only changed fields.

7. Confirm:
```
✓ Updated PROJECT-123
  URL: https://<JIRA_URL>/browse/PROJECT-123
```

8. Ask: "Any more changes?" — loop until user says "done" / "looks good" / "close".

## Error handling
- Issue not found: print exact MCP error, verify project key and issue ID.
- Permission denied: suggest checking Jira API token scopes (needs `write:jira-work`).
