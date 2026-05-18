# extract-requirements

Parse a document and extract structured requirements ready for Jira story creation.

## Trigger phrases
- "extract requirements from [doc]"
- "parse requirements in [file]"
- "get stories from [doc]"

## Instructions

1. Read the specified file (or the last filtered set if no file named).
2. Parse the content and identify:
   - **User stories** — "As a [role], I want [goal], so that [benefit]"
   - **Functional requirements** — explicit "shall / must / will" statements
   - **Acceptance criteria** — testable conditions
   - **Entities / domain terms** — nouns that represent data models or actors
   - **Implicit requirements** — behaviors described without "shall/must" framing
3. For each discovered story/requirement, produce a JSON block:

```json
{
  "id": "REQ-001",
  "title": "Short imperative title (≤10 words)",
  "user_story": "As a <role>, I want <goal>, so that <benefit>",
  "acceptance_criteria": [
    "Given <context>, when <action>, then <outcome>",
    "..."
  ],
  "labels": ["inferred-label"],
  "priority": "High | Medium | Low",
  "ambiguity_flags": []
}
```

4. **Ambiguity flags** — add a flag string for any of:
   - Missing actor ("who does this?")
   - Vague success condition ("what does 'fast' mean?")
   - No testable AC
   - Conflicting requirements
   - Dependency on undefined term

5. After all blocks, print a summary:
   ```
   EXTRACTION COMPLETE
   Stories found: N  |  Ambiguous: M
   Say "create Jira story from REQ-001" or "create all Jira stories" to continue.
   ```

6. If ambiguity flags exist, list them prominently before asking to proceed:
   ```
   ⚠ AMBIGUOUS REQUIREMENTS — review before creating tickets:
   REQ-002: Missing actor, no testable AC
   REQ-005: Vague success condition ("performant")
   Proceed anyway? Say "create all Jira stories" or "fix REQ-002 first".
   ```
