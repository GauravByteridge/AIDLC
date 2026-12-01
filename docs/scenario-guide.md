# Scenario Guide

70 common situations and what to do in each. For every scenario: category, recommended prompt/agent/skill, artifacts to read, human checkpoint, and git owner.

---

## A. New-Project and Discovery

| # | Situation | Prompt | Agent/Skill | Human checkpoint |
|---|---|---|---|---|
| 1 | Only a vague idea exists | P02 Discovery Intake | ba-agent | Business owner approves brief |
| 2 | Stakeholder workshop transcript arrives | intake → P02 | transcript-analyst → ba-agent | BA validates extraction |
| 3 | Formal BRD/FRD/SRS arrives | intake → P03 | document-analysis → ba-agent | BA validates; business owner approves |
| 4 | Meeting notes/email arrives | intake → P02 | intake → ba-agent | BA classifies; business owner for decisions |
| 5 | Several documents arrive together | P00 / intake | intake (inventory first) | BA confirms source priority |
| 6 | Existing project has no usable requirements | P03 (read code/docs) | ba-agent + document-analysis | Tech Lead + BA validate |

## B. Requirement Scenarios

| # | Situation | Prompt | Action |
|---|---|---|---|
| 7 | Requirement is vague | P04 Requirement Review | Raise open question; do not finalize |
| 8 | Requirements conflict | P04 Requirement Review | Surface conflict; authorized owner resolves |
| 9 | Duplicate requirement | P04 Requirement Review | Propose linking/merging; preserve IDs |
| 10 | Missing acceptance criteria | P04 | Draft measurable criteria; request BA/PM validation |
| 11 | Requirement changes after approval | P14 Change Intake | Change intake → impact → human decision → owner updates |
| 12 | Requirement is rejected | P14 | Record disposition/reason; do not erase traceability |
| 13 | Requirement is deferred | P14 | Record status, rationale, potential future impact |
| 14 | Requirement is split/combined | P16 Artifact Update | Preserve ID history and relationships |
| 15 | New business rule appears | P03 / P04 | Source it, validate authority, assess impacted REQs and TCs |
| 16 | Scope is too large | P05 | PM/BA slice by value, risk, dependency; human confirms |

## C. Story and Planning Scenarios

| # | Situation | Prompt | Action |
|---|---|---|---|
| 17 | Approved requirement needs stories | P05 | PM Story Breakdown |
| 18 | Story is too large | P05 | Propose vertical slices with retained traceability |
| 19 | Stories have dependencies | P05 | Produce dependency map; PM confirms order |
| 20 | Priority changes | P15 Impact Analysis | Assess impact; PM/PO decides |
| 21 | Estimate is uncertain | P07 Technical Feasibility | Identify unknowns; propose spikes; state assumptions |
| 22 | Stakeholder requests work mid-sprint | P14 Change Intake | Assess change vs current commitment before accepting |

## D. Technical Scenarios

| # | Situation | Prompt | Human checkpoint |
|---|---|---|---|
| 23 | Technical feasibility unclear | P07 | Tech Lead decides |
| 24 | Existing architecture must change | P07 + P15 | Tech Lead approves |
| 25 | API contract changes | P07 | Contract owners validate; identify all consumers |
| 26 | Database/schema change | P07 | Migration plan reviewed; rollback confirmed |
| 27 | Shared component changes | P15 Impact Analysis | Search all consumers; assess regression scope |
| 28 | Performance concern | P07 | Evidence/baseline established; Tech Lead/PM decide |
| 29 | Security/privacy concern | — | Stop unsafe work; flag risk; authorized review |
| 30 | Technical debt/refactor request | P14 (TECHNICAL IMPROVEMENT) | Confirm behaviour-preserving; tests required |
| 31 | Legacy system/migration | P07 + P15 | Tech Lead + BA validate |

## E. Development Scenarios

| # | Situation | Prompt | Action |
|---|---|---|---|
| 32 | Developer starts implementation | P08 → P09 | Read approved story/design; plan; human review; implement |
| 33 | Developer discovers missing business behaviour | P14 Change Intake | Stop; ask BA/PM; invoke change intake |
| 34 | Implementation needs out-of-scope file changes | — | Report and seek permission |
| 35 | Code review finds issue | P10 Code Review | Classify findings; correct within scope; rerun tests |
| 36 | Tests fail | P12 Test Analysis | Report actual failure; do not conceal |
| 37 | Tests cannot run | P12 | State reason and residual risk; do not claim passed |
| 38 | Requirement traceability missing in PR | — | Pause PR readiness; repair links |
| 39 | Mixed unrelated changes in one PR | — | Recommend separating; human developer decides |

## F. QA and Defect Scenarios

| # | Situation | Prompt | Action |
|---|---|---|---|
| 40 | QA joins before development | P11 Test Design | Use approved requirements to create test scenarios early |
| 41 | No test coverage for requirement | P11 | Identify uncovered REQ; propose TCs |
| 42 | Defect reported with insufficient details | P13 Defect Triage | Ask for reproduction, environment, expected/actual, evidence |
| 43 | Defect confirmed | P13 | Link to REQ/STORY; classify; assess regression |
| 44 | Expected behaviour unclear | P13 | BA validates intended behaviour before defect classification |
| 45 | Fix is ready | P12 | QA validates fix and regression scope; records actual results |
| 46 | Regression scope uncertain | P15 | Map dependencies; QA/Dev decide final test scope |
| 47 | QA finds requirement gap, not code defect | P14 Change Intake | Return to BA/PM change workflow |
| 48 | Test data is sensitive | — | Use synthetic/masked data; never commit production data |

## G. Change and Urgent-Work Scenarios

| # | Situation | Prompt | Action |
|---|---|---|---|
| 49 | Clarification with no behaviour change | P14 | Update wording; preserve IDs; owner reviews |
| 50 | New capability request | P14 → P02 → P03 | Draft req; business review; PM scope decision |
| 51 | Behaviour change to approved requirement | P14 | Controlled change request; impact analysis; approval; artifact updates |
| 52 | Urgent production incident | P14 (INCIDENT) | Human incident owner; risk and test evidence; post-incident follow-up |
| 53 | Change after code completion | P14 + P15 | Assess rework, tests, release impact; PM/Business decides |
| 54 | Change after release | P14 | Assess operational/customer impact; versioning; authorized decision |
| 55 | Change rejected | P14 | Record decision, reason, source; close/defer |
| 56 | Change affects many features | P15 Impact Analysis | Cross-role impact report; owners update their own artifacts |

## H. Team, Governance, and Delivery Scenarios

| # | Situation | Action |
|---|---|---|
| 57 | Roles disagree | Kiro summarizes evidence; authorized human decides |
| 58 | Stakeholder unavailable | Track blocking question, owner, deadline; do not invent approval |
| 59 | New contributor joins | P21 Onboarding |
| 60 | Contributor/role changes | Update contributor-register.md |
| 61 | Session has new attendees | Record session participants separately; do not change project team |
| 62 | Weekly/sprint status requested | P18 Status Summary |
| 63 | Release readiness requested | P19 Release Readiness |
| 64 | Retrospective | P20 Retrospective |
| 65 | Prompt/skill quality issue | Capture failure; propose improvement; framework owner commits |
| 66 | Context is stale or contradictory | Report sources, dates, contradictions; ask owners to reconcile |
| 67 | Documentation is out of date | Identify changed contract; artifact owner updates |
| 68 | Operational monitoring requirement | Draft metrics, alerts, logs criteria; Tech Lead/QA validate |
| 69 | Traceability audit | Find broken links; report gaps and owners |
| 70 | Project needs a new workflow | Propose; framework owner reviews and commits |
