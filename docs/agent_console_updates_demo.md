
---

## Run: 2026-05-18

**Epics analysed:** MOBL-472, MOBL-483, MOBL-484, MOBL-485
**Stories analysed:** 10 (MOBL-473 to MOBL-482, all under MOBL-472; MOBL-483/484/485 have 0 child stories)
**Confluence pages read:** 3 (root: Storable Portal: Agent Console + 2 sub-pages: Agentic Console Phase 1 Feature Requirements, Console Architecture Overview)

### Coverage Table

| # | Work Item | Theme | Covered? | Epic | Story | Notes |
|---|-----------|-------|:--------:|------|-------|-------|
| 1 | Console accessible via Portal left panel ("Agents"/"Orchestration") | Account Entry & Nav | ✅ Yes | MOBL-472 | MOBL-473 | Epic AC confirms left-panel entry |
| 2 | Account name in top bar; switcher resolves account context | Account Entry & Nav | ✅ Yes | MOBL-472 | MOBL-473 | Story AC: account name shown top right; switching updates console |
| 3 | Left nav "AI Workforce" with Performance / Team / Knowledge children | Account Entry & Nav | ⚠️ Partial | MOBL-472 | — | Epic uses "Orchestration" nav label, no sub-nav stories; Phase 1 doc specifies AI Workforce → Performance/Team/Knowledge |
| 4 | Breadcrumb context within AI Workforce sections | Account Entry & Nav | ❌ No | — | — | Phase 1 doc requirement; no epic or story addresses it |
| 5 | Storable employee master account entry (select any account, write access) | Account Entry & Nav | ⚠️ Partial | MOBL-472 | — | Mentioned as primary user in epic; no dedicated story for master entry flow |
| 6 | Customer-user login (own account only, no cross-account) | Account Entry & Nav | ❌ No | — | — | MOBL-472 explicitly defers external operator access to Q3 |
| 7 | Team list view — agent cards (name, role, active status, skill count, knowledge count) | Agent Management | ✅ Yes | MOBL-472 | MOBL-474 | Story AC: 2-col card grid, name/type/description/skill count |
| 8 | Agent detail / editor view | Agent Management | ✅ Yes | MOBL-472 | MOBL-477 | Identity & Settings tab covered |
| 9 | Per-facility coverage visibility on agent card (read-only; which facilities enabled) | Agent Management | ❌ No | — | — | MOBL-472 explicitly OOS: "Which facilities an agent applies to (source system decides)" |
| 10 | Active skills displayed on agent (Phase A: Deflection, Facility Info, FAQs) | Agent Management | ✅ Yes | MOBL-472 | MOBL-478 | Story shows all 4 Phase 1 skills with locked/toggle states |
| 11 | Phase 2+ skills displayed in disabled/upcoming state | Agent Management | ❌ No | — | — | Phase 1 doc requirement; no story covers disabled upcoming skills display |
| 12 | Agent metadata: name, voice selection, role description | Agent Management | ✅ Yes | MOBL-472 | MOBL-477 | Identity & Settings tab: display name, description, voice picker |
| 13 | Disable/on-off toggle for CS agent with confirmation modal | Agent Management | ⚠️ Partial | MOBL-472 | MOBL-479 | MOBL-479 covers Archive (soft delete); Phase 1 doc requires separate on/off toggle — no explicit disable-toggle story in MOBL-472 |
| 14 | Agent creation wizard (Name → Voice → Skills → Review) | Agent Management | ✅ Yes | MOBL-472 | MOBL-476 | Full wizard AC covered including CRM push on completion |
| 15 | Archive agent (soft delete, no config push, confirmation + toast) | Agent Management | ✅ Yes | MOBL-472 | MOBL-479 | Fully covered |
| 16 | Config push to Spoke (CRM) on every save | Agent Management | ✅ Yes | MOBL-472 | MOBL-476 | Epic AC + MOBL-476 AC: config pushed to CRM on completion |
| 17 | Knowledge list view (name, type/kind, last-updated timestamp, agent attribution, facility count) | Knowledge / Data Blocks | ⚠️ Partial | MOBL-472 | MOBL-480 | MOBL-480 shows name, description, facility scope label; missing Kind/type field and last-updated timestamp |
| 18 | Search and filter knowledge blocks (by name, date, facility) | Knowledge / Data Blocks | ❌ No | — | — | Phase 1 doc requirement; no story covers search/filter on Data Blocks |
| 19 | List/grid view toggle for knowledge blocks | Knowledge / Data Blocks | ❌ No | — | — | Phase 1 doc requirement; no story covers view toggle |
| 20 | Knowledge detail view (3-panel: Overview / Content / Facilities) | Knowledge / Data Blocks | ❌ No | — | — | Phase 1 doc specifies 3-panel detail; MOBL-472 uses a modal only |
| 21 | Knowledge block Kind/type field (FAQ, Access, Promotions, Rates, etc.) | Knowledge / Data Blocks | ❌ No | — | — | MOBL-481 has Name, Description, Content, Facility Scope — no Kind/type field |
| 22 | Last-updated timestamp on every knowledge block | Knowledge / Data Blocks | ❌ No | — | — | Phase 1 doc requirement; absent from all Data Block stories |
| 23 | Data Block CRUD (create, edit, delete) | Knowledge / Data Blocks | ✅ Yes | MOBL-472 | MOBL-481, MOBL-482 | Create and edit fully covered; delete mentioned in epic AC |
| 24 | Facility scoping (defaults all; selecting facilities overrides; pill clears) | Knowledge / Data Blocks | ✅ Yes | MOBL-472 | MOBL-481 | Fully covered in story AC |
| 25 | Calls handled (total and by day) | Performance / Analytics | ❌ No | — | — | MOBL-472 explicitly OOS: "Analytics, dashboards" — no performance epic exists yet |
| 26 | Handoff rate and handoff count | Performance / Analytics | ❌ No | — | — | No epic covers this |
| 27 | Call completion rate | Performance / Analytics | ❌ No | — | — | No epic covers this |
| 28 | Token usage visibility (Storable Tokens) | Performance / Analytics | ✅ Yes | MOBL-483 | — | Fully covered by billing visibility epic; no child stories yet |
| 29 | Time-range selector (day / week / month) | Performance / Analytics | ❌ No | — | — | No epic covers this for the Performance view |
| 30 | Per-facility performance filtering | Performance / Analytics | ❌ No | — | — | MOBL-484 has per-facility billing breakdown only; not general performance metrics |
| 31 | Exportable performance reports | Performance / Analytics | ⚠️ Partial | MOBL-484 | — | MOBL-484 covers CSV export for billing usage only; general performance export not covered |
| 32 | AVA Admin API integration (501 fallback to direct DB reads) | Platform / Architecture | ❌ No | — | — | Core architecture item; no epic addresses Console→AVA API integration path |
| 33 | Redis cache invalidation on config change | Platform / Architecture | ❌ No | — | — | Critical chain item per root page; no epic covers it |
| 34 | Spoke inbound config contract (POST /api/v1/orchestration/config) | Platform / Architecture | ⚠️ Partial | MOBL-472 | MOBL-476 | Config push to CRM covered; no story for Spoke-side contract implementation or versioning |
| 35 | Spoke outbound event contract (POST CloudEvent per interaction) | Platform / Architecture | ❌ No | — | — | No epic covers event emission from Spokes to Console |
| 36 | CloudEvents ingest pipeline (validate → dedupe → enrich → route → KPI) | Platform / Architecture | ❌ No | — | — | Architecture doc details this; Activity Dashboard deferred per arch doc |
| 37 | RBAC (Implementation Team / Tier 3/4 / Facility Operators / Account Owners) | Platform / Architecture | ⚠️ Partial | MOBL-472 | — | Internal vs external user distinction in epic; no dedicated RBAC stories or role-gating stories |
| 38 | Activity Feed / Breadcrumb logging | Platform / Architecture | ❌ No | — | — | Explicitly deferred in arch doc (waiting on event bus); no epic |
| 39 | Collections Agent management | Platform / Architecture | ❌ No | — | — | Root page lists Collections Agent as Increment 1 scope; no epic created |
| 40 | Agent Assist / Chatbot as second agent type in Console roster | Platform / Architecture | ✅ Yes | MOBL-485 | — | Fully scoped in MOBL-485; no child stories yet |

### Summary

- **Total scope items:** 40
- **Covered:** 13 (33%)
- **Partially Covered:** 7 (17%)
- **Not Covered:** 20 (50%)

**Key Gaps:**

- **Performance/Analytics entirely absent:** Calls handled, handoff rate, call completion rate, time-range selector, per-facility performance filtering (items 25–27, 29–30) — MOBL-472 explicitly defers all analytics; no dedicated Performance epic exists
- **Knowledge/Data Block UX incomplete:** Search & filter, list/grid toggle, 3-panel detail view, Kind/type field, last-updated timestamp (items 18–22) — Phase 1 doc specifies these; none have stories
- **Collections Agent missing:** Root page declares it Increment 1 scope; no epic created
- **Event pipeline / Activity Observation not started:** CloudEvents ingest, Spoke outbound event contract, Activity Feed — architecture is fully designed but deferred; no epic
- **AVA Admin API integration not covered:** No epic addresses the Console→AVA API path or the 501 fallback mechanism
- **Redis cache invalidation not covered:** Critical config-mutation chain item; no epic
- **Phase 2+ skills in disabled state:** Phase 1 doc requires them; MOBL-478 only covers active Phase 1 skills
- **Customer-facing access (own account login):** Intentionally deferred to Q3 per MOBL-472
- **Breadcrumb context navigation:** Phase 1 doc requirement; no story

**Billing epics note:** MOBL-483 (Billing Visibility MVP) and MOBL-484 (Billing Actions & History) cover net-new territory (token metering, threshold alerts, billing contacts, pause agent, CSV export, historical view, audit trail) not documented in the Confluence pages — these are additive scope, not gaps.

**Changes since last run:**
- First run — no prior record

---

## Run: 2026-05-18 (MOBL-483)

**Epic analysed:** MOBL-483
**Stories analysed:** 0 (no child stories exist yet)
**Confluence page:** Agentic Console Phase 1 Feature Requirements (pageId 6558679052)

### Coverage Table

| # | Work Item | Theme | Covered? | Story | Notes |
|---|-----------|-------|:--------:|-------|-------|
| 1 | Login at portal.storable.io | Account Entry & Nav | ❌ No | — | MOBL-483 is billing-scoped only |
| 2 | Account name/selector + user avatar in top bar | Account Entry & Nav | ❌ No | — | Not addressed in MOBL-483 |
| 3 | Left nav "AI Workforce" (Performance / Team / Knowledge) | Account Entry & Nav | ❌ No | — | Not addressed in MOBL-483 |
| 4 | Breadcrumb context within AI Workforce sections | Account Entry & Nav | ❌ No | — | Not addressed in MOBL-483 |
| 5 | Storable employee master account entry (write access) | Account Entry & Nav | ❌ No | — | MOBL-483 mentions internal users but doesn't define master entry flow |
| 6 | Team list view — agent cards | Agent Management | ❌ No | — | Out of scope for MOBL-483 |
| 7 | Agent detail view | Agent Management | ❌ No | — | Out of scope for MOBL-483 |
| 8 | Per-facility coverage visibility (read-only) | Agent Management | ❌ No | — | Out of scope for MOBL-483 |
| 9 | Active skills displayed (Phase A) | Agent Management | ❌ No | — | Out of scope for MOBL-483 |
| 10 | Phase 2+ skills in disabled/upcoming state | Agent Management | ❌ No | — | Out of scope for MOBL-483 |
| 11 | Agent metadata: name, voice, role description | Agent Management | ❌ No | — | Out of scope for MOBL-483 |
| 12 | Disable toggle (on/off, confirmation modal) | Agent Management | ❌ No | — | MOBL-483 OOS: "no agent pause" explicitly |
| 13 | Knowledge list view (title, kind, timestamp, agent attribution, facility count) | Knowledge | ❌ No | — | Out of scope for MOBL-483 |
| 14 | Search and filter knowledge blocks | Knowledge | ❌ No | — | Out of scope for MOBL-483 |
| 15 | List/grid toggle | Knowledge | ❌ No | — | Out of scope for MOBL-483 |
| 16 | Knowledge detail view (3-panel) | Knowledge | ❌ No | — | Out of scope for MOBL-483 |
| 17 | Knowledge block Kind field | Knowledge | ❌ No | — | Out of scope for MOBL-483 |
| 18 | Knowledge block Scope (facility / account level) | Knowledge | ❌ No | — | Out of scope for MOBL-483 |
| 19 | Last-updated timestamp on every block | Knowledge | ❌ No | — | Out of scope for MOBL-483 |
| 20 | Calls handled (total and by day) | Performance | ❌ No | — | MOBL-483 is token/billing only; call metrics not addressed |
| 21 | Handoff rate and handoff count | Performance | ❌ No | — | Not addressed in MOBL-483 |
| 22 | Call completion rate | Performance | ❌ No | — | Not addressed in MOBL-483 |
| 23 | Token usage (Storable Tokens) | Performance | ✅ Yes | — | Core of MOBL-483: consumption vs allotment, trend, breakdown by agent, pace-to-overage, overage state |
| 24 | Time-range selector (day / week / month) | Performance | ⚠️ Partial | — | Daily trend within current period only; full day/week/month selector not explicitly scoped |
| 25 | Per-facility performance filtering | Performance | ❌ No | — | MOBL-483 explicitly OOS: "per-facility breakdown" |

### Summary

- Total scope items: 25
- Covered: 1 (4%)
- Partially Covered: 1 (4%)
- Not Covered: 23 (92%)

**Key Gaps:**
- MOBL-483 intentionally covers only token visibility (item 23); all other Phase 1 items are out of scope by design
- MOBL-483 adds significant billing scope (pace-to-overage, threshold alerting, billing contacts, overage charges) not documented in Phase 1 requirements page — additive, not gaps
- Per-facility token breakdown deferred to MOBL-484
- Time-range selector partial — current-period daily trend only

**Changes since last run:**
- No prior record for this demo tracking file — first run
