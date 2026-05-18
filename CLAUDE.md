# JiraXClaude_Code

Claude Code project: read docs → extract requirements → create Jira stories.

## Skills (natural language triggers)

| Skill | Say |
|---|---|
| filter-docs | "filter docs for X" / "find requirements about Y" |
| extract-requirements | "extract requirements from docs/file.md" |
| create-jira-story | "create Jira story from REQ-001" / "create all Jira stories" |
| review-and-refine | "review Jira story PROJECT-123" / "refine last story" |

Full chain: filter → extract → create → review. Each skill passes output to next.

## Jira MCP

Defined in `.mcp.json` (project-scoped). Uses `@sooperset/mcp-atlassian`.

Required env vars — set in `.env` (gitignored):
- `JIRA_URL` — e.g. `https://myorg.atlassian.net`
- `JIRA_USERNAME` — 
- `JIRA_API_TOKEN` — from https://id.atlassian.com/manage-profile/security/api-tokens
- `JIRA_PROJECT_KEY` — default project (set to `LABS`)
- `JIRA_PROJECT_KEY_SECONDARY` — secondary project (set to `MOBL`)
- `CONFLUENCE_SPACE_KEY` — limits Confluence searches to specific space (set to `AI`)

## Confluence Rules

- **Always** scope page search and creation to the `AI Labs` space (`space = AI`)
- **Never** create or edit pages in other spaces without explicit user instruction
- Before creating a page, search for existing pages with same title in `AI Labs` space first
- Add `AND space = AI` to every CQL query

## Guardrails

1. Any operation touching Jira → default project = `LABS`. Use `MOBL` only when user explicitly mentions it
2. Any operation touching Confluence → confirm space = `AI Labs` before executing
3. If user references another project/space, clarify and redirect to `LABS`/`AI Labs` unless user explicitly overrides
4. On writes (create/update/transition/comment), state the target project/space in response before confirming success
5. Before creating or updating Jira stories → ask for confirmation and show summary of what will be created/changed

## Docs

Drop requirement documents into `./docs/`. All file types supported.

## Security

- `.env` and `.claude/settings.local.json` are gitignored.
- API token only via env var — never hardcode.
