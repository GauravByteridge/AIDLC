# Prompt Catalog

Complete reference for all 22 prompts (P00–P21). Each prompt has a unique ID, purpose, timing, required inputs, expected outputs, agent/skill, human checkpoint, and git owner.

| ID | Prompt | Purpose | Primary user | Timing | Agent / Skill | Git owner |
|---|---|---|---|---|---|---|
| P00 | Project Bootstrap | Set up project context | Project/Tech Lead | Once, project start | project-bootstrap | Tech Lead |
| P01 | Context Reader | Understand current project state | Everyone | Start of any session | project-guide | None (in-session) |
| P02 | Discovery Intake | Structure vague ideas into a brief | BA | Before requirements | ba-agent + intake | BA |
| P03 | Requirement Draft | Draft functional/NF requirements | BA | After brief approved | ba-agent + requirement-authoring | BA |
| P04 | Requirement Review | Find ambiguity, gaps, conflicts | BA / PM / QA | Before PR submission | reviewer-agent + requirement-review | None (review report) |
| P05 | Scope & Story Breakdown | Turn requirements into stories | PM | After requirements approved | pm-agent + story-refinement | PM |
| P06 | Scenario Expansion | Happy/negative/boundary/alternate cases | BA / QA / Dev | Any time after requirements | ba-agent + scenario-analysis | BA |
| P07 | Technical Feasibility | Assess constraints and options | Dev / Tech Lead | After stories approved | tech-lead + technical-analysis | Tech Lead |
| P08 | Task Planning | Plan implementation tasks | Dev / Tech Lead | After design approved | dev-agent + task-planning | Dev |
| P09 | Implementation | Implement approved scope | Dev | After tasks planned | dev-agent + implementation | Dev |
| P10 | Code Review | Review code and alignment | Dev / Tech Lead | PR open | reviewer-agent + code-review | None (review report) |
| P11 | Test Design | Design traceable test cases | QA | After stories approved (early) | qa-agent + test-design | QA |
| P12 | Test Analysis | Analyse actual test results | QA / Dev | After test execution | qa-agent + test-analysis | QA |
| P13 | Defect Triage | Analyse reported defects | QA / Dev | When defect reported | qa-agent + defect-triage | QA |
| P14 | Change Intake | Classify new requests | BA / PM / Tech Lead | Any new request | change-analyst + change-impact | Change analyst |
| P15 | Impact Analysis | Analyse downstream impact | Cross-role | After change classified | change-analyst + change-impact | PM |
| P16 | Artifact Update | Controlled artifact update | Artifact owner | After change approved | Artifact owner's agent + artifact-update | Artifact owner |
| P17 | Handoff | Prepare next-role context | All roles | Between lifecycle steps | Current role agent + handoff | None (or artifact owner) |
| P18 | Status Summary | Progress, blockers, risks | PM / Lead | On demand | project-guide | None (in-session) |
| P19 | Release Readiness | Assess readiness evidence | PM / QA / Tech Lead | Before release | release-agent + release-readiness | QA or PM |
| P20 | Retrospective | Improve process | Team | End of sprint/release | project-guide | Framework owner |
| P21 | Onboarding | Orient a new contributor | Team Lead | When new member joins | project-guide | Team Lead |

## Essential Starter Set (learn these first)

P00, P01, P02, P03, P04, P05, P07, P08, P11, P14, P15

## File Locations

| Role | Folder |
|---|---|
| Generic / multi-role | `prompts/generic/` |
| BA | `prompts/ba/` |
| PM | `prompts/pm/` |
| Dev | `prompts/dev/` |
| QA | `prompts/qa/` |
| Cross-role | `prompts/cross-role/` |
