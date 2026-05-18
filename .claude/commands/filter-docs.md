# filter-docs

Scan `./docs/` for requirement-bearing documents and filter by the user's keyword, tag, or doc type.

## Trigger phrases
- "filter docs for X"
- "find requirements about Y"
- "scan docs for Z"

## Instructions

1. List every file under `./docs/` recursively (all extensions: .md, .txt, .pdf, .docx, .json, .yaml, .csv, etc.).
2. Read each file's content.
3. Filter to files that contain the user's search term(s) — case-insensitive. If no term given, return all files with a brief summary.
4. For each matching file output:
   - **File path**
   - **Doc type** (inferred from extension + content)
   - **Relevance score** (High / Medium / Low) based on term density
   - **2-sentence summary** of relevant content
5. Rank results High → Medium → Low.
6. After the list, print:
   ```
   FILTERED SET READY — pass to extract-requirements by saying:
   "extract requirements from <filename>"
   ```
7. If `./docs/` is empty or missing, tell the user to add documents there and try again.

## Output format

```
FILTER RESULTS for: "<search term>"
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[HIGH] docs/auth-spec.md
  Type: Technical Spec
  Summary: Defines OAuth2 login flow and token refresh requirements. Contains 12 explicit acceptance criteria.

[MEDIUM] docs/onboarding.txt
  Type: Product Brief
  Summary: Describes user onboarding journey. Mentions auth requirements in section 3.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
2 files matched. Say "extract requirements from docs/auth-spec.md" to continue.
```
