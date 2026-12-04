# Unified Test-Case Register

QA Assistant System & Smart AI-Powered Bug Triage

| Field | Value |
| :--- | :--- |
| Project | QA Assistant System & Smart AI-Powered Bug Triage |
| Team | Bug-Busters1 |
| Track | DEPI Software Tester (ONL5_SWD6_S1) |
| Prepared by | Ahmed Omar - Project Manager / Scrum Master |
| Version / date | 2.3 - 4 December 2026 |
| Scope | 65 test cases across 8 areas, traced to the functional requirements in the qa-ai-bug-triage README |
| Build under test | qa-ai-bug-triage main at 6db113b - FastAPI backend, React frontend, SQLite |

## 1. Why this file exists

Four test-case documents existed before this one, and they disagreed with each other:

| Document | What it held | Problem |
| :--- | :--- | :--- |
| `QA-KPIs/TEST_CASES.md` | 14 cases, IDs `TC_AUTH_01`, all marked Pending | Never executed and never updated; IDs in a different scheme |
| M3 test plan (29 October) | 40 planned cases, IDs `TC-AUTH-01` | Planned only: every result column empty, no execution record |
| M5 manual execution report (19 November) | 25 executed cases, IDs `TC-01` to `TC-25` | Real results, but IDs that map to nothing else |
| M6 automation report (26 November) | 37 automated tests, IDs `TC-A01` to `TC-A37` | Real results, third ID scheme, no link to the manual cases |

Read side by side they looked like four different test efforts with four different outcomes. They were not. I merged them into this file: one row per distinct testable behaviour, one stable ID per row, with the manual result from M5 and the automated test from M6 recorded against that row.

This file is the single register of test cases for the project. The M3, M5 and M6 reports stay as they are, as the evidence behind the results recorded here.

## 2. ID scheme

`TC-<AREA>-<NN>`, for example `TC-AI-04`. The area prefix groups the register by module and never changes once assigned, so an ID quoted in a defect, a report or a commit message still resolves here.

| Prefix | Area | Cases |
| :--- | :--- | ---: |
| `TC-AUTH-` | Auth | 10 |
| `TC-BUG-` | Bug | 18 |
| `TC-AI-` | AI | 16 |
| `TC-TCM-` | Test cases | 4 |
| `TC-DASH-` | Dashboard | 5 |
| `TC-REV-` | Review | 6 |
| `TC-NFR-` | Non-functional | 3 |
| `TC-SYS-` | System | 3 |

Numbers run in sequence inside an area and are never reused or renumbered. A withdrawn case is marked withdrawn rather than deleted, so the gaps stay visible.

Where an old scheme is still quoted, section 5 maps every old ID to its register ID: M5 `TC-01` to `TC-25`, M6 `TC-A01` to `TC-A37`, and the 14 `QA-KPIs` IDs. The M3 IDs are kept as they are, with one exception: `TC-TC-01` to `TC-TC-04` became `TC-TCM-01` to `TC-TCM-04`, because `TC-TC` read as a typo.

## 3. Status definitions

| Status | Meaning |
| :--- | :--- |
| Pass | The case was executed, by hand or by the automated suite, and the observed behaviour matched the expected result. The observation is recorded in M5 (API responses, status codes, screenshots) or in the M6 pytest run. |
| Fail | The case was executed and the observed behaviour differed from the expected result. A defect ID is quoted in the status cell and the defect is open in M5 or M6. |
| Blocked | The feature the case tests does not exist in the build under test, so the case could not be executed at all. The reason names the missing capability. Blocked is not a failure of the code under test; it is a gap in scope. |
| Not run | The feature exists but the case has not been executed yet, or the test needs an environment or tool the team has not used (a load generator, three browsers, a forced AI outage). The reason says which. |

A case covered by both a manual and an automated run takes the worse of the two results. A case that passes by hand but fails in the suite is recorded as Fail, because the suite found a real difference. A result recorded before a defect was fixed stays in its column as the record of that run, and the status follows the most recent run.

Type records how the case is checked: `Manual`, `Automated`, or `Manual + automated` where both a manual pass and an automated test cover it.

## 4. Register

| ID | Title | Area | Requirement | Type | Manual result (M5) | Automated test (M6) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC-AUTH-01 | Register with valid data | Auth | FR-AUTH-01 | Manual | - | - | Blocked - no registration in the build |
| TC-AUTH-02 | Register with a duplicate email | Auth | FR-AUTH-01 | Manual | - | - | Blocked - no registration in the build |
| TC-AUTH-03 | Register with a weak password or an invalid email | Auth | FR-AUTH-01 | Manual | - | - | Blocked - no registration in the build |
| TC-AUTH-04 | Log in with valid credentials | Auth | FR-AUTH-01 | Manual | - | - | Blocked - no login route |
| TC-AUTH-05 | Log in with a wrong password | Auth | FR-AUTH-01 | Manual | - | - | Blocked - no login route |
| TC-AUTH-06 | A Tester cannot open admin or leader pages | Auth | FR-AUTH-02 | Manual | - | - | Blocked - no roles in the build |
| TC-AUTH-07 | A Developer sees only the actions allowed to that role | Auth | FR-AUTH-02 | Manual | - | - | Blocked - no roles in the build |
| TC-AUTH-08 | A protected endpoint refuses a call with no token or an expired token | Auth | FR-AUTH-02 | Manual | TC-23 Blocked | - | Blocked - anonymous access (D-02) |
| TC-AUTH-09 | Update the profile | Auth | FR-AUTH-03 | Manual | - | - | Blocked - no profile route |
| TC-AUTH-10 | Logout ends the session | Auth | FR-AUTH-01 | Manual | - | - | Blocked - no session to end |
| TC-BUG-01 | Create a complete bug report through the API | Bug | FR-BUG-01 | Manual + automated | TC-01 Pass | TC-A02 Pass | Pass |
| TC-BUG-02 | Create a bug report through the UI form | Bug | FR-BUG-01 | Manual | TC-02 Pass | - | Pass |
| TC-BUG-03 | Reject a report that is missing required fields | Bug | FR-BUG-01 | Manual + automated | TC-15 Pass | TC-A03 Pass, TC-A18 Pass | Pass |
| TC-BUG-04 | Reject a whitespace-only title and description | Bug | FR-BUG-01 | Manual + automated | TC-16 Fail | TC-A20 Pass | Pass - re-run 3 December, D-01 fixed |
| TC-BUG-05 | Enforce the 200-character title boundary | Bug | FR-BUG-01 | Manual + automated | TC-17 Pass | TC-A19 Pass | Pass |
| TC-BUG-06 | Store Arabic text and a long description unchanged | Bug | FR-BUG-01 | Manual | TC-18 Pass | - | Pass |
| TC-BUG-07 | Edit the details of an existing bug | Bug | FR-BUG-01 | Manual | - | - | Blocked - no edit endpoint |
| TC-BUG-08 | Read a single bug by ID | Bug | FR-BUG-01 | Automated | - | TC-A11 Pass | Pass |
| TC-BUG-09 | Return 404 for an unknown bug ID and 422 for a malformed one | Bug | FR-BUG-03 | Manual + automated | TC-22 Pass | TC-A12 Pass, TC-A33 Pass | Pass |
| TC-BUG-10 | Move a bug through Open, Resolved and Closed | Bug | FR-BUG-02 | Manual + automated | TC-14 Pass | TC-A31 Pass | Pass |
| TC-BUG-11 | Reject an invalid status value | Bug | FR-BUG-02 | Automated | - | TC-A32 Pass | Pass |
| TC-BUG-12 | Block a status change the role is not allowed to make | Bug | FR-BUG-02 | Manual | - | - | Blocked - no roles in the build |
| TC-BUG-13 | Search bugs by keyword, case-insensitively | Bug | FR-BUG-03 | Manual + automated | TC-21 Pass | TC-A14 Pass | Pass |
| TC-BUG-14 | Filter by status, severity and review state, alone and combined | Bug | FR-BUG-03 | Manual + automated | TC-21 Pass | TC-A15 Pass | Pass |
| TC-BUG-15 | Search with no match returns an empty state, not an error | Bug | FR-BUG-03 | Manual + automated | TC-21 Pass | TC-A14 Pass | Pass |
| TC-BUG-16 | Treat a literal% in a search term as a character | Bug | FR-BUG-03 | Automated | - | TC-A17 Pass | Pass - re-run 3 December, fixed |
| TC-BUG-17 | Reject an invalid status, severity or review filter | Bug | FR-BUG-03 | Automated | - | TC-A16 Pass | Pass |
| TC-BUG-18 | List is empty on a fresh database and ordered newest first | Bug | FR-BUG-03 | Automated | - | TC-A13 Pass | Pass |
| TC-AI-01 | The AI analyses a new report and the result is stored with the bug | AI | FR-AI-01 | Manual + automated | TC-01 Pass | TC-A02 Pass | Pass |
| TC-AI-02 | A live suggestion appears before submit and nothing is saved | AI | FR-AI-01 | Manual + automated | TC-03 Pass | TC-A07 Pass, TC-A34 Pass | Pass |
| TC-AI-03 | The AI suggests a severity and a priority | AI | FR-AI-02 | Manual + automated | TC-01 Pass | TC-A02 Pass | Pass |
| TC-AI-04 | Priority always matches severity (Critical P1 to Low P4) | AI | FR-AI-02 | Manual + automated | TC-04 Pass | TC-A35 Pass | Pass |
| TC-AI-05 | Crash and data-loss wording is escalated to Critical | AI | FR-AI-02 | Manual + automated | TC-05 Pass | TC-A04 Pass | Pass |
| TC-AI-06 | The AI assigns a category to the report | AI | FR-AI-03 | Manual + automated | TC-07 Pass | TC-A05 Pass, TC-A07 Pass | Pass |
| TC-AI-07 | A security report is classified Security and routed to the Security Team | AI | FR-AI-06 | Manual + automated | TC-06 Pass | TC-A04 Pass, TC-A35 Pass | Pass |
| TC-AI-08 | A UI/UX report is routed to the Frontend Team | AI | FR-AI-06 | Manual | TC-07 Pass | - | Pass |
| TC-AI-09 | A near-identical report is flagged as a possible duplicate | AI | FR-AI-04 | Manual + automated | TC-09 Pass | TC-A06 Pass, TC-A21 Pass, TC-A36 Pass | Pass |
| TC-AI-10 | An unrelated report is not flagged as a duplicate | AI | FR-AI-04 | Manual + automated | TC-10 Pass | TC-A06 Pass, TC-A22 Pass | Pass |
| TC-AI-11 | The duplicate list holds at most three matches, highest score first | AI | FR-AI-04 | Manual + automated | TC-09 Pass | TC-A23 Pass | Pass |
| TC-AI-12 | A summary is generated and capped at 240 characters | AI | FR-AI-05 | Manual | TC-08 Pass | - | Pass |
| TC-AI-13 | The AI suggests the developer or team to assign the bug to | AI | FR-AI-06 | Manual | TC-01 Pass | - | Pass |
| TC-AI-14 | If the AI service is down the bug is still saved and the user is told | AI | FR-AI-01 | Manual | - | - | Not run - AI outage not exercised |
| TC-AI-15 | A very long or empty description is handled without a crash | AI | FR-AI-01 | Manual | TC-18 Pass | - | Pass |
| TC-AI-16 | The triage preview rejects a title shorter than 3 characters | AI | FR-AI-01 | Automated | - | TC-A37 Pass | Pass |
| TC-TCM-01 | Create a test case | Test cases | FR-TC-01 | Manual | TC-25 Blocked | - | Blocked - module not built |
| TC-TCM-02 | Edit a test case | Test cases | FR-TC-01 | Manual | - | - | Blocked - module not built |
| TC-TCM-03 | Record a result of Pass, Fail or Blocked against a test case | Test cases | FR-TC-02 | Manual | - | - | Blocked - module not built |
| TC-TCM-04 | Link a test case to the bug it found | Test cases | FR-TC-03 | Manual | - | - | Blocked - module not built |
| TC-DASH-01 | Dashboard totals match the bug list | Dashboard | FR-DASH-01 | Manual + automated | TC-20 Pass | TC-A10 Pass, TC-A29 Pass | Pass |
| TC-DASH-02 | Open, in-progress and closed counters update as bugs change | Dashboard | FR-DASH-02 | Manual + automated | TC-20 Pass | TC-A29 Pass | Pass |
| TC-DASH-03 | Charts by severity and by category | Dashboard | FR-DASH-03 | Manual | TC-24 Not run | - | Built, not re-executed. The dashboard now draws nine charts from `GET /api/analytics`. The earlier Blocked status was because no charts existed in the build; that reason no longer applies, and the case has not been executed against the charts since they landed |
| TC-DASH-04 | The acceptance-rate KPI equals accepted divided by reviewed | Dashboard | FR-DASH-04 | Manual + automated | TC-20 Pass | TC-A30 Pass | Pass |
| TC-DASH-05 | An empty database shows zero counters and no rate | Dashboard | FR-DASH-01 | Manual + automated | TC-20 Pass | TC-A28 Pass | Pass |
| TC-REV-01 | The reviewer accepts the AI suggestion | Review | FR-REV-01 | Manual + automated | TC-11 Pass | TC-A24 Pass | Pass |
| TC-REV-02 | The reviewer edits the AI suggestion | Review | FR-REV-01 | Manual + automated | TC-12 Pass | TC-A25 Pass | Pass |
| TC-REV-03 | The final human decision is stored with the reviewer and the time | Review | FR-REV-02 | Manual + automated | TC-11 Pass | TC-A24 Pass | Pass |
| TC-REV-04 | Reviewer feedback is captured for AI evaluation | Review | FR-REV-03 | Manual | - | - | Not run - no feedback endpoint |
| TC-REV-05 | An edit review with no values is rejected | Review | FR-REV-01 | Manual + automated | TC-13 Pass | TC-A27 Pass | Pass |
| TC-REV-06 | A second accept after an edit does not discard the reviewer's decision | Review | FR-REV-02 | Manual + automated | TC-12 follow-up Fail | TC-A26 Pass | Fail - D-03 open (accept after edit) |
| TC-NFR-01 | Pages and API calls answer in under 2 s with 50 concurrent users | Non-functional | NFT-01 | Manual | - | - | Not run - no load test run |
| TC-NFR-02 | SQL injection and XSS payloads are stored and rendered as text | Non-functional | NFT-03 | Manual + automated | TC-19 Pass | TC-A04 Pass | Pass |
| TC-NFR-03 | Main flows behave the same in Chrome, Edge and Firefox | Non-functional | NFT-04 | Manual | - | - | Not run - Chrome only in M5 |
| TC-SYS-01 | Health endpoint returns status ok | System | - | Automated | - | TC-A01 Pass | Pass |
| TC-SYS-02 | An unknown route returns 404 and an unsupported method returns 405 | System | - | Automated | - | TC-A16 Pass | Pass |
| TC-SYS-03 | Malformed JSON is rejected with 422 | System | - | Automated | - | TC-A18 Pass | Pass |

### 4.1 Counts by status

| Status | Cases | Share of all cases |
| :--- | ---: | ---: |
| Pass | 43 | 66.2% |
| Fail | 1 | 1.5% |
| Blocked | 16 | 24.6% |
| Not run | 5 | 7.7% |
| Total | 65 | 100% |

Executed cases: 44 of 65. Pass rate over executed cases: 97.7% (43 of 44). Pass rate over all cases: 66.2%. The shares are rounded and add to 100.0%.

### 4.2 Counts by area

| Area | Cases | Pass | Fail | Blocked | Not run |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Auth | 10 | 0 | 0 | 10 | 0 |
| Bug | 18 | 16 | 0 | 2 | 0 |
| AI | 16 | 15 | 0 | 0 | 1 |
| Test cases | 4 | 0 | 0 | 4 | 0 |
| Dashboard | 5 | 4 | 0 | 0 | 1 |
| Review | 6 | 4 | 1 | 0 | 1 |
| Non-functional | 3 | 1 | 0 | 0 | 2 |
| System | 3 | 3 | 0 | 0 | 0 |
| Total | 65 | 43 | 1 | 16 | 5 |

## 5. Cross-reference to the old ID schemes

### 5.1 M5 manual cases (25)

| M5 ID | M5 title | Result | Register ID |
| :--- | :--- | :--- | :--- |
| TC-01 | Submit a complete bug report through the API | Pass | TC-BUG-01 |
| TC-02 | Submit a bug report through the UI form | Pass | TC-BUG-02 |
| TC-03 | Live AI suggestion appears while typing, nothing saved | Pass | TC-AI-02 |
| TC-04 | AI severity maps to a consistent priority | Pass | TC-AI-04 |
| TC-05 | Crash and data-loss wording is escalated to Critical | Pass | TC-AI-05 |
| TC-06 | Security report is classified and routed to Security | Pass | TC-AI-07 |
| TC-07 | UI/UX report is classified and routed to Frontend | Pass | TC-AI-08 |
| TC-08 | AI summary is generated and length-bounded | Pass | TC-AI-12 |
| TC-09 | Duplicate detection flags a near-identical report | Pass | TC-AI-09 |
| TC-10 | Unrelated report is not flagged as a duplicate | Pass | TC-AI-10 |
| TC-11 | Reviewer accepts the AI suggestion | Pass | TC-REV-01 |
| TC-12 | Reviewer edits the AI suggestion | Pass | TC-REV-02 |
| TC-13 | Edit review with no values is rejected | Pass | TC-REV-05 |
| TC-14 | Status workflow moves through all three states | Pass | TC-BUG-10 |
| TC-15 | Required-field validation on submission | Pass | TC-BUG-03 |
| TC-16 | Whitespace-only title and description | Fail | TC-BUG-04 |
| TC-17 | Title length boundary at 200 characters | Pass | TC-BUG-05 |
| TC-18 | Arabic text and a long description | Pass | TC-BUG-06 |
| TC-19 | HTML and script payload in a bug report | Pass | TC-NFR-02 |
| TC-20 | Dashboard counters and acceptance-rate KPI | Pass | TC-DASH-01 |
| TC-21 | List view search and filters | Pass | TC-BUG-13 |
| TC-22 | Unknown bug identifier | Pass | TC-BUG-09 |
| TC-23 | Authentication and role-based access control | Blocked | TC-AUTH-08 |
| TC-24 | Dashboard charts | Not run (built, not re-executed) | TC-DASH-03 |
| TC-25 | Test-case management module | Blocked | TC-TCM-01 |

### 5.2 M6 automated tests (37 registered)

These are the 37 cases the M6 report writes up by ID. The suite itself is 108 tests: the 71 that came in with the merged team branch (`test_analytics.py`, 16, and `test_demo_mode.py`, 55) pass with the rest, but they are not given register rows here.

| M6 ID | What the test asserts | Result | Register ID |
| :--- | :--- | :--- | :--- |
| TC-A01 | GET /api/health returns ok | Pass | TC-SYS-01 |
| TC-A02 | Create returns 201 with AI severity and priority | Pass | TC-BUG-01 |
| TC-A03 | Create with only a title returns 422 | Pass | TC-BUG-03 |
| TC-A04 | Injection text gives Security/Critical; crash text gives Critical | Pass | TC-NFR-02 |
| TC-A05 | UI-style text is categorised UI/UX | Pass | TC-AI-06 |
| TC-A06 | Near-identical bug lists the first as duplicate; unrelated bug does not | Pass | TC-AI-09 |
| TC-A07 | Preview returns a category and saves nothing | Pass | TC-AI-02 |
| TC-A08 | Accept, then edit; edit with no fields returns 422 | Pass | TC-REV-01 |
| TC-A09 | Resolved status and filter; unknown id 404; invalid status 422 | Pass | TC-BUG-10 |
| TC-A10 | Stats returns total, by_severity and acceptance_rate | Pass | TC-DASH-01 |
| TC-A11 | Get by id returns every submitted field | Pass | TC-BUG-08 |
| TC-A12 | Unknown id 404; non-integer id 422 | Pass | TC-BUG-09 |
| TC-A13 | Empty list on a fresh DB; results newest first | Pass | TC-BUG-18 |
| TC-A14 | Search hits title and description, case-insensitive | Pass | TC-BUG-13 |
| TC-A15 | Review-state and severity filters use the human decision | Pass | TC-BUG-14 |
| TC-A16 | Invalid filter values 422; unknown route 404; DELETE 405 | Pass | TC-BUG-17 |
| TC-A17 | A% search matches only a literal% | Fail | TC-BUG-16 |
| TC-A18 | Seven invalid payloads and malformed JSON return 422 | Pass | TC-BUG-03 |
| TC-A19 | 3 and 200 character titles accepted; optional fields default | Pass | TC-BUG-05 |
| TC-A20 | Whitespace-only title is rejected with 422 | Fail | TC-BUG-04 |
| TC-A21 | Duplicate entry carries id, title and a score of at least 0.45 | Pass | TC-AI-09 |
| TC-A22 | Unrelated bug gets no duplicates | Pass | TC-AI-10 |
| TC-A23 | At most 3 duplicates, sorted by score descending | Pass | TC-AI-11 |
| TC-A24 | Accept copies AI values into final and sets reviewed_at | Pass | TC-REV-01 |
| TC-A25 | Single-field edit keeps the other AI values and sets edited | Pass | TC-REV-02 |
| TC-A26 | Accept after edit restores the AI values | Pass | TC-REV-06 |
| TC-A27 | Bad action, severity, priority or empty body 422; unknown bug 404 | Pass | TC-REV-05 |
| TC-A28 | Empty DB returns zero counters and a null acceptance rate | Pass | TC-DASH-05 |
| TC-A29 | Totals, by_status, pending_review, severity and category counts add up | Pass | TC-DASH-01 |
| TC-A30 | Acceptance rate is accepted / reviewed and breakdowns use the human decision | Pass | TC-DASH-04 |
| TC-A31 | Open to Resolved to Closed to Open all accepted and persisted | Pass | TC-BUG-10 |
| TC-A32 | Invalid status values 422 and leave the status unchanged | Pass | TC-BUG-11 |
| TC-A33 | Unknown bug id on status change returns 404 | Pass | TC-BUG-09 |
| TC-A34 | Preview response shape, source local-ml, repeatable output | Pass | TC-AI-02 |
| TC-A35 | Priority matches severity; Security category to Security Team | Pass | TC-AI-04 |
| TC-A36 | Preview reports a duplicate of a saved bug and saves nothing | Pass | TC-AI-09 |
| TC-A37 | Preview with a title under 3 characters returns 422 | Pass | TC-AI-16 |

### 5.3 QA-KPIs/TEST_CASES.md cases (14, superseded)

| Old ID | Old title | Register ID |
| :--- | :--- | :--- |
| `TC_AUTH_01` | Login with valid data | TC-AUTH-04 |
| `TC_AUTH_02` | Login with a wrong password | TC-AUTH-05 |
| `TC_AUTH_03` | Role permissions (QA vs Developer) | TC-AUTH-07 |
| `TC_AUTH_04` | Logout | TC-AUTH-10 |
| `TC_BUG_01` | Create a bug report with all required fields | TC-BUG-01 |
| `TC_BUG_02` | Save a bug report with a required field empty | TC-BUG-03 |
| `TC_BUG_03` | Filter bugs by status | TC-BUG-14 |
| `TC_BUG_04` | Edit the details or status of an existing bug | TC-BUG-07 |
| `TC_AI_01` | Severity and priority suggestion | TC-AI-03 |
| `TC_AI_02` | Duplicate detection | TC-AI-09 |
| `TC_AI_03` | Human review of the AI suggestion | TC-REV-01 |
| `TC_AI_04` | Concise summary generation | TC-AI-12 |
| `TC_DASH_01` | Dashboard totals match the database | TC-DASH-01 |
| `TC_DASH_02` | Charts by severity and type | TC-DASH-03 |

### 5.4 M3 cases renamed (4)

| M3 ID | M3 title | Register ID |
| :--- | :--- | :--- |
| TC-TC-01 | Create test case | TC-TCM-01 |
| TC-TC-02 | Edit test case | TC-TCM-02 |
| TC-TC-03 | Record result Pass / Fail / Blocked | TC-TCM-03 |
| TC-TC-04 | Link test case to bug | TC-TCM-04 |

## 6. Requirement coverage

Every functional requirement in the README has at least one case. The status column shows the worst result across that requirement's cases, which is the number a reader needs: a requirement with one blocked case is not covered, however many of its other cases passed.

| Requirement | Cases | Pass | Fail | Blocked | Not run | Covered by execution |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| FR-AUTH-01 | 6 | 0 | 0 | 6 | 0 | No |
| FR-AUTH-02 | 3 | 0 | 0 | 3 | 0 | No |
| FR-AUTH-03 | 1 | 0 | 0 | 1 | 0 | No |
| FR-BUG-01 | 8 | 7 | 0 | 1 | 0 | Partly |
| FR-BUG-03 | 7 | 7 | 0 | 0 | 0 | Yes |
| FR-BUG-02 | 3 | 2 | 0 | 1 | 0 | Partly |
| FR-AI-01 | 5 | 4 | 0 | 0 | 1 | Partly |
| FR-AI-02 | 3 | 3 | 0 | 0 | 0 | Yes |
| FR-AI-03 | 1 | 1 | 0 | 0 | 0 | Yes |
| FR-AI-06 | 3 | 3 | 0 | 0 | 0 | Yes |
| FR-AI-04 | 3 | 3 | 0 | 0 | 0 | Yes |
| FR-AI-05 | 1 | 1 | 0 | 0 | 0 | Yes |
| FR-TC-01 | 2 | 0 | 0 | 2 | 0 | No |
| FR-TC-02 | 1 | 0 | 0 | 1 | 0 | No |
| FR-TC-03 | 1 | 0 | 0 | 1 | 0 | No |
| FR-DASH-01 | 2 | 2 | 0 | 0 | 0 | Yes |
| FR-DASH-02 | 1 | 1 | 0 | 0 | 0 | Yes |
| FR-DASH-03 | 1 | 0 | 0 | 0 | 1 | No |
| FR-DASH-04 | 1 | 1 | 0 | 0 | 0 | Yes |
| FR-REV-01 | 3 | 3 | 0 | 0 | 0 | Yes |
| FR-REV-02 | 2 | 1 | 1 | 0 | 0 | Yes |
| FR-REV-03 | 1 | 0 | 0 | 0 | 1 | No |
| NFT-01 | 1 | 0 | 0 | 0 | 1 | No |
| NFT-03 | 1 | 1 | 0 | 0 | 0 | Yes |
| NFT-04 | 1 | 0 | 0 | 0 | 1 | No |

## 7. Notes on individual cases

TC-BUG-04 (whitespace-only title). M5 case TC-16 and M6 test TC-A20 both failed on 26 November. Three or five spaces passed the minimum-length rule and produced an empty bug that went into the review queue. The browser form blocked it, so the defect was in the API only. Logged as D-01 in the M5 report, Medium. Fixed on 3 December: the fields are trimmed before validation, and TC-A20 passes.

TC-BUG-16 (literal % in search). M6 test TC-A17 failed on 26 November: the search text went into a LIKE pattern unescaped, so `q=%` returned every bug. Logged as D-02 in the M6 report, Low. M5 did not test this, so the failure came from the automated run alone. Fixed on 3 December: the search term is escaped before it reaches the pattern, and TC-A17 passes.

TC-REV-06 (accept after edit). This is the one place where M5 and M6 disagree about the same behaviour. M6 test TC-A26 passes because it asserts what the code does: a second accept overwrites the reviewer's edited values with the AI values. M5 logged that behaviour as defect D-03, Medium, because it silently discards a human decision. The case is recorded as Fail here: a passing test is not evidence that the behaviour is right. Either the behaviour gets fixed, or the requirement is written down as intended and D-03 is closed as by design. Until one of those happens the row stays Fail.

TC-AI-14 (AI outage). Neither report exercised an AI failure. The build runs a local model with the LLM hook disabled, so there is no service to take down; the case stays Not run rather than Pass by inference.

TC-AUTH-08 (anonymous access). M5 recorded this as Blocked, and the reason is stronger than "not built": all ten API operations answer without credentials and the OpenAPI document declares no security scheme, so any client can read, create, re-triage and close bugs. Logged as D-02 in the M5 report, High, and carried as a known gap.

TC-DASH-03 (charts). Built. The dashboard now draws nine charts from `GET /api/analytics`: status donut, severity, priority, bugs created over time, category, review funnel, duplicate detection, AI-vs-human agreement and AI confidence. The case was recorded as Blocked because nothing drew the `by_severity` and `by_category` data and no chart endpoint existed. That reason no longer applies, but the case has not been re-executed against the charts, so it is recorded as Not run, not as Pass.

## 8. How this register relates to the M5 and M6 reports

| Report | What it owns | What this register takes from it |
| :--- | :--- | :--- |
| M3 - Testing, Validation & UAT Plan (29 Oct) | The planned cases and the requirement traceability | The case list and IDs. Its 40 cases are the spine of this register: 21 of them carry an execution result, 14 are Blocked and 5 are Not run. The other 25 rows are cases added from M5 and M6 for behaviour M3 did not plan separately (the UI form, boundary and edge cases, read by ID, filter validation, the health check, and the status and review paths). |
| M5 - Manual Test Execution Report (19 Nov) | The manual evidence: 25 cases, 21 Pass, 1 Fail, 3 Blocked, 6 defects | The Manual result column, one to one, with the M5 ID preserved in section 5.1. |
| M6 - Automation Test Report (26 Nov, re-run 3 Dec, re-run 4 Dec) | The automated evidence: 108 tests, 108 Pass, 0 Fail, 96% line coverage. The 37 M6 cases are the ones registered in section 5.2; the other 71 came in with the merged branch. The 26 November run of 35 Pass and 2 Fail is kept in its Appendix A.2 | The Automated test column, one to many where a test covers a case already covered by hand, with the M6 ID preserved in section 5.2. |

The two reports are not rewritten and their numbers still stand on their own terms: M5 reports 25 manual cases with a 95.5% pass rate over executed cases, M6 reports 108 automated tests: 35 Pass and 2 Fail on 26 November, 37 Pass on the 3 December re-run, and 108 Pass on 4 December once the team branch was merged. Those are different populations, which is why they looked contradictory. Here they are two columns of the same table.

## 9. Where the sources contradicted each other

| Item | What one source says | What another says | Resolution here |
| :--- | :--- | :--- | :--- |
| Test-case count | M3 plan: 40 cases | M5: 25 cases. M6: 108 tests, 37 of them registered. QA-KPIs: 14 cases | 65 register rows: 40 planned cases, plus 25 executed behaviours that M3 did not plan separately, deduplicated where a manual case and an automated test check the same thing |
| Status vocabulary | QA-KPIs: all Pending | M5: Pass / Fail / Blocked | Pass / Fail / Blocked / Not run, defined in section 3. Pending is not used: a case is either executed or the reason it was not is recorded |
| ID scheme | M3: `TC-AUTH-01`. M5: `TC-01`. M6: `TC-A01`. QA-KPIs: `TC_AUTH_01` | None of them agree | One scheme, `TC-<AREA>-<NN>`, with every old ID mapped in section 5 |
| Accept after edit | M6: TC-A26 passes | M5: D-03, a Medium defect | Recorded as Fail (TC-REV-06) and flagged in section 7 as a behaviour decision for the team |
| Authentication | README lists FR-AUTH-01 to 03 as requirements | M5: not built, every endpoint is anonymous | 10 Auth cases carried as Blocked with the missing capability named, and D-02 recorded as a known gap |
| Test-case module | README lists FR-TC-01 to 03 | M5: no route, no screen, no table | 4 cases carried as Blocked, not deleted |

---

*Prepared by Ahmed Omar - Project Manager / Scrum Master, Bug-Busters1. Results in this register come from the M5 manual execution report (19 November 2026) and the M6 automation report (26 November 2026, re-run 3 December 2026); the case list comes from the M3 test plan (29 October 2026).*
