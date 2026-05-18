# create-jira-story

Map extracted requirements to Jira issues and create them via MCP.

## Trigger phrases
- "create Jira story from REQ-XXX"
- "create all Jira stories"
- "create Jira story from [requirements]"
- "push to Jira"

## Prerequisites
Env vars must be set: `JIRA_URL`, `JIRA_USERNAME`, `JIRA_API_TOKEN`, `JIRA_PROJECT_KEY`.
MCP server `jira` must be active (defined in `.mcp.json`).

## Instructions

### Single story
1. Take the REQ JSON block (from extract-requirements output or user-provided).
2. Map fields to Jira schema:

| REQ field            | Jira field          |
|----------------------|---------------------|
| title                | summary             |
| user_story           | description (top)   |
| acceptance_criteria  | description (AC section, each item as bullet) |
| labels               | labels              |
| priority             | priority            |

3. Description format:
```
**User Story**
As a <role>, I want <goal>, so that <benefit>.

**Acceptance Criteria**
- Given <context>, when <action>, then <outcome>
- ...

**Notes**
<any ambiguity flags or open questions>
```

4. Call `mcp__jira__create_issue` with:
   - `project`: value of `JIRA_PROJECT_KEY` env var
   - `issuetype`: "Story"
   - `summary`: title
   - `description`: formatted description above
   - `labels`: labels array
   - `priority`: mapped priority name

5. On success print:
   ```
   ✓ Created: [PROJECT-123] <title>
     URL: https://<JIRA_URL>/browse/PROJECT-123
   ```

6. On failure, print the exact MCP error and suggest: check env vars, project key, and Jira permissions.

### Batch creation
When "create all Jira stories" — iterate every REQ block in order.
- Skip REQs with ambiguity flags unless user said "proceed anyway".
- After each creation print the single-story success line.
- Final summary:
  ```
  BATCH COMPLETE
  Created: N  |  Skipped (ambiguous): M
  Say "review Jira story PROJECT-123" to inspect any ticket.
  ```

### No MCP available
If `mcp__jira__create_issue` tool not found, print:
```
Jira MCP not active. Ensure .mcp.json exists at repo root and restart Claude Code
with `claude --mcp-config .mcp.json` or open this project in Claude Code desktop.
```
Then output the full Jira-ready JSON so user can create manually.
