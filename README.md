# JiraXClaude Code

**Integrating Atlassian MCP + Claude Code** — a single-connection pipeline that reads docs, extracts requirements, and creates Jira stories and Confluence pages without leaving your terminal.

---

## Why Claude Code?

- **Fast search** — Claude Code reads your entire `./docs/` folder and surfaces relevant requirements instantly; no manual ctrl+F across files.
- **Skills built and updated rapidly** — each workflow lives in `.claude/commands/` as a plain Markdown file. Add a workflow: write a file. Update it: edit a file. No code, no deploys.
- **Claude directly** — skills call Claude natively; the LLM reasons over your docs and structures the output, so you get Jira-ready stories, not raw text.

---

## Why Atlassian MCP?

- **One connection, everything covered** — `@sooperset/mcp-atlassian` exposes every Jira and Confluence API as a tool. Wire it once in `.mcp.json` and all skills share it automatically.
- **Stays up to date** — when Atlassian releases new APIs, update the MCP package (`npx mcp-atlassian@latest`) and every skill inherits the new tools. No individual function wrappers to maintain.
- **Clean pipeline** — the alternative (writing one-off Atlassian API calls per skill) fragments auth, error handling, and API versioning across every file. MCP centralises all of that.

---

## Folder Structure

```
JiraXClaude_Code/
├── .claude/
│   └── commands/                  # Skills — each file is one workflow
│       ├── agent_console_manager.md   # Demo 1: Confluence vs Jira coverage analysis
│       ├── backlog-refinement.md
│       ├── create-jira-story.md       # Step 3 of main pipeline
│       ├── extract-requirements.md    # Step 2 of main pipeline
│       ├── filter-docs.md             # Step 1 of main pipeline
│       └── review-and-refine.md       # Step 4 of main pipeline
├── docs/                          # Drop requirement documents here
│   ├── agent_console_updates.md   # Auto-appended run history
│   └── example-spec.md
├── .env                           # Your credentials (gitignored)
├── .env.example                   # Template — copy and fill in
├── .gitignore
├── .mcp.json                      # MCP server config (Atlassian)
├── CLAUDE.md                      # Project instructions for Claude
└── README.md
```

---

## Setup

### 1. Prerequisites

- [Claude Code CLI](https://claude.ai/code) installed
- Node.js ≥ 18
- An Atlassian account with API token access

### 2. Clone / download the project

```bash
cd ~/Desktop
# project folder already present at JiraXClaude_Code/
```

### 3. Create your `.env`

```bash
cp .env.example .env
```

Edit `.env` with your values (see [`.env` reference](#env-reference) below).

### 4. Install MCP package (first time only)

```bash
npx mcp-atlassian --version   # triggers install if not cached
```

### 5. Open in Claude Code

```bash
claude
```

Claude Code auto-loads `.mcp.json` on startup — no extra flags needed. Confirm the MCP server is active: you should see `jira` listed in available tools.

### 6. Drop your docs in `./docs/`

Supports `.md`, `.txt`, `.pdf`, `.docx`, `.json`, `.yaml`, `.csv`, and more.

---

## `.env` Reference

```bash
# Copy this file to .env and fill in — never commit .env

JIRA_URL=https://your-org.atlassian.net
JIRA_USERNAME=you@example.com
JIRA_API_TOKEN=your_api_token_here     # https://id.atlassian.com/manage-profile/security/api-tokens

JIRA_PROJECT_KEY=LABS                  # Default project for story creation
JIRA_PROJECT_KEY_SECONDARY=MOBL        # Secondary project (e.g. mobile)
CONFLUENCE_SPACE_KEY=AI                # Scopes all Confluence ops to this space
```

---

## Main Pipeline

Four skills chain together. Run each step by saying the trigger phrase in Claude Code.

```
filter-docs  →  extract-requirements  →  create-jira-story  →  review-and-refine
```

| Step | Skill | Say |
|------|-------|-----|
| 1 | **filter-docs** | `filter docs for <topic>` |
| 2 | **extract-requirements** | `extract requirements from docs/file.md` |
| 3 | **create-jira-story** | `create all Jira stories` |
| 4 | **review-and-refine** | `review Jira story LABS-123` |

---

## Atlassian MCP — Available Tools

### Jira

| Tool | What it does |
|------|-------------|
| `get_jira_current_user` | Fetch authenticated user profile |
| `get_jira_user` | Fetch any user by account ID |
| `list_jira_projects` | List all accessible projects |
| `read_jira_issue` | Read a single issue (fields, AC, comments) |
| `create_jira_issue` | Create story, bug, task, epic |
| `add_jira_comment` | Add comment to an issue |
| `search_jira_issues` | JQL search across issues |
| `search_issues_by_user_involvement` | Find issues assigned to / reported by user |
| `list_issues_by_user_role` | Filter by role (assignee, reporter, watcher) |
| `get_my_unresolved_issues` | Open issues for current user |
| `get_my_current_sprint_issues` | Active sprint items |
| `list_agile_boards` | List all agile boards |
| `list_sprints_for_board` | List sprints on a board |
| `get_sprint_details` | Sprint metadata and dates |
| `get_user_time_tracking` | Time logged by user |
| `get_user_activity_history` | Recent activity stream |

### Confluence

| Tool | What it does |
|------|-------------|
| `read_confluence_page` | Read page content (markdown or storage format) |
| `create_confluence_page` | Create new page in a space |
| `update_confluence_page` | Edit existing page |
| `search_confluence_pages` | CQL search across pages |
| `list_confluence_spaces` | List all spaces |
| `get_confluence_space` | Space metadata |
| `list_confluence_page_children` | Child pages of a parent |
| `list_confluence_page_ancestors` | Breadcrumb path to a page |
| `list_confluence_page_labels` | Labels on a page |
| `add_confluence_page_label` | Tag a page |
| `add_confluence_comment` | Comment on a page |
| `get_confluence_current_user` | Authenticated Confluence user |
| `get_confluence_user` | Any user by account ID |
| `find_confluence_users` | Search users by name/email |
| `get_my_recent_confluence_pages` | Pages recently viewed/edited |
| `get_confluence_pages_mentioning_me` | Pages that mention current user |
| `search_pages_by_user_involvement` | Pages created/edited by a user |
| `list_pages_created_by_user` | Pages authored by a user |
| `export_confluence_page` | Export page as PDF or Word |
| `get_page_with_attachments` | Page content + attachment list |
| `list_attachments_on_page` | All attachments on a page |
| `list_attachments_uploaded_by_user` | Attachments by uploader |
| `upload_confluence_attachment` | Attach a file to a page |
| `download_confluence_attachment` | Download an attachment |

---

## Demo 1 — Agent Console Manager

> **Purpose:** compare Confluence documentation for a feature area against a set of Jira epics, identify coverage gaps, and append a dated summary to a tracking file. Eliminates the manual process of reading docs and cross-checking tickets.

**Trigger:** `/agent_console_manager` or say `"analyse agent console coverage"`

### Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Read prior run log\ndocs/agent_console_updates.md]
    B --> C[Read Confluence root page\npageId 6415450168]
    C --> D[List + read all sub-pages\nin parallel]
    D --> E[Build Master Scope List\ngrouped by theme]
    E --> F{Ask user for\nJira epic keys}
    F --> G[Fetch epics + child stories\nin parallel via MCP]
    G --> H[Cross-reference scope\nvs epics + stories]
    H --> I[Output Coverage Table\nCovered / Partial / Gap]
    I --> J[Append dated block to\ndocs/agent_console_updates.md]
    J --> K([Done])
```

**Output:** a coverage table showing which Confluence scope items are covered, partially covered, or missing across the provided epics — plus a diff against the previous run so you see what changed.

**Why it saves time:** this analysis previously required opening Confluence, reading every sub-page, opening each epic in Jira, and manually cross-checking — typically 30–60 minutes. The skill does it in under 2 minutes.

---

## Building More Workflows

Every workflow is a Markdown file in `.claude/commands/`. The pattern is:

1. **Find something you do repeatedly** — cross-checking docs, drafting release notes, triaging incoming tickets, writing sprint summaries.
2. **Write down the steps** — what do you open, what do you read, what do you produce?
3. **Create a `.md` file** with those steps as instructions for Claude.
4. **Trigger it** by typing the phrase in Claude Code.

No new dependencies. No code changes. The MCP connection is already there — your new skill just calls the tools it needs.

**Ideas to explore:**

- `sprint-retrospective` — pull all closed stories from last sprint, generate a retro summary
- `release-notes` — find all stories merged in a version, draft formatted release notes
- `triage-inbox` — read unassigned issues, suggest priority and owner based on labels/content
- `doc-drift-check` — compare Confluence spec to Jira acceptance criteria, flag mismatches
- `onboarding-tracker` — list open onboarding tasks assigned to new team members across all projects
