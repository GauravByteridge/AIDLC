# AIDLC with Kiro and GitHub --- Complete Operating Framework

## 1. Purpose and vision

This document consolidates the AIDLC approach discussed for a team using
**Kiro and GitHub only**, without Jira or other project-management
tools. The goal is not simply to create folders containing prompts,
agents, skills, hooks, and steering files. The goal is to create a
reusable, guided operating framework for software delivery.

Kiro should act as an AIDLC facilitator: guide the team through the
lifecycle, help roles collaborate through shared project artifacts, read
and classify incoming material, draft and analyze work, preserve
traceability, request human feedback at meaningful checkpoints, and
clearly identify artifact owners and Git responsibilities.

**Core principle:** AI is proactive in analysis and drafting, but
conservative in authority. Humans remain accountable for decisions,
approvals, quality, commits, merges, and releases.

## 2. AI-assisted SDLC vs AIDLC

### AI-assisted SDLC

An existing SDLC is followed, while individuals use AI to help with
separate tasks. A BA may use AI to write requirements, PM may use AI to
make stories, Dev may use AI to code, and QA may use AI to write tests.
Context may be isolated in separate conversations and often has to be
copied manually between roles. Handoffs and traceability remain largely
manual.

### AIDLC-style delivery

AI collaboration is deliberately integrated across the delivery
lifecycle. Roles work from a shared, version-controlled project context.
Requirements, stories, decisions, designs, tasks, code and tests are
linked and updated as changes move through the lifecycle. AI helps
identify downstream impact and prepare updates, while human checkpoints
control decisions and approvals.

  ----------------------------------------------------------------------------------------
  Dimension               AI-assisted SDLC        AIDLC approach
  ----------------------- ----------------------- ----------------------------------------
  AI usage                Individual task helper  Integrated across lifecycle

  Context                 Often                   Shared, version-controlled artifacts
                          chat-specific/manual    

  Handoffs                People copy and explain Structured artifacts and handoffs

  Traceability            Mostly manual           Requirements-to-story/design/code/test
                                                  links

  Change handling         Roles individually      Cross-lifecycle impact analysis
                          assess                  

  Approvals               Existing process, often Explicit human gates
                          informal                

  AI authority            Task-level assistance   Guided, bounded workflow participation
  ----------------------------------------------------------------------------------------

A maturity progression (illustrative, not a formal industry
standard): 1. Traditional SDLC --- mostly manual. 2. AI-assisted SDLC
--- AI helps individuals. 3. Structured AI-driven delivery --- shared
context, artifacts, role workflows, human gates. 4. Mature AI-enabled
delivery --- reliable checks and selective automation around the
structured workflow.

Adopt gradually: start with Kiro, then shared GitHub context and role
prompts, then traceability and change impact, and finally automate
reliable checks.

## 3. Operating principles

1.  GitHub repository artifacts are the shared source of truth for
    project context.
2.  Chat history is not the official project baseline.
3.  Original source files must be preserved; never silently rewrite
    them.
4.  AI must distinguish fact, source statement, assumption, proposal,
    question, decision, and approval.
5.  AI must not invent decisions, approvals, test execution, test
    results, or evidence.
6.  Approved requirements and decisions must not be silently modified.
7.  Requirements must have stable IDs and source traceability.
8.  Stories, design, implementation, and tests should link to their
    relevant requirements.
9.  A change is classified before it is acted on.
10. Human approval is required at meaningful business, scope,
    technical-risk, quality, and release gates.
11. Each artifact has an accountable human owner.
12. By default, AI does not commit, push, merge, approve a PR, or
    release.
13. AI reports files changed and summarizes a diff before handing work
    to a human.
14. Project-specific rules must be distinguished from reusable framework
    rules.
15. Sensitive information, credentials, secrets, and inappropriate
    personal data must not be committed.

## 4. Lifecycle overview

The lifecycle should be implemented as a guided process in the
framework, with each workflow defining entry conditions, role,
agent/skill, inputs, outputs, human checkpoint, and Git owner.

### Step 0 --- Project bootstrap

**Primary:** Project Lead / Tech Lead\
Create the repository, copy the generic framework, provide project
context, technology constraints, contributors, and source documents.
Kiro audits the framework, proposes project-specific steering and setup
artifacts, and leaves unknown decisions as questions or placeholders.
Tech Lead reviews and commits the project setup.

### Step 1 --- Input intake

**Primary:** BA or person supplying material\
Accept transcripts, BRDs, requirements, email/notes, feedback, diagrams,
specifications, code, test artifacts, and other inputs. Kiro inspects
readable files, classifies them, proposes description/name/destination,
checks for duplicates and sensitive content, and recommends the next
workflow. Human confirms organization and intent where needed.

### Step 2 --- AI analysis and extraction

Kiro analyzes material in a read-only or draft mode, extracts relevant
information, flags contradictions and gaps, and links extracted
statements to source locations.

### Step 3 --- Human validation

BA, PM, business owner, Tech Lead, or QA validates the content within
their responsibility. AI does not claim that a human decision was made.

### Step 4 --- Requirements baseline

Create or update requirements with stable IDs, status, source,
acceptance criteria, owner, and traceability. Approved requirements are
changed only through controlled change workflows.

### Step 5 --- PM refinement

PM/Product Owner decomposes approved requirements into stories,
acceptance criteria, priorities, dependencies, and scope.

### Step 6 --- Technical analysis

Dev/Tech Lead evaluates feasibility, architecture, data, APIs,
dependencies, risk, and alternatives.

### Step 7 --- Human decision gates

Business, product, technical, and quality decisions are approved by
authorized humans as appropriate.

### Step 8 --- Implementation

Developer works from approved stories and design. AI drafts plans and
code within scope. Unexpected business behavior changes trigger change
intake.

### Step 9 --- QA and validation

QA prepares test design and traceability, executes tests, supplies
actual results, and uses AI to analyze evidence and defects.

### Step 10 --- PR review and integration

Human artifact owner reviews the diff and opens PR. Human reviewer
decides whether to approve and merge under repository policy.

### Step 11 --- Release readiness

AI compiles readiness evidence, risks, defects, test status,
dependencies, and missing approvals. Authorized humans make the release
decision.

### Step 12 --- Change and feedback

New requests, defects, technical changes, or stakeholder feedback return
through intake and impact analysis. Affected artifacts are updated by
their owners.

## 5. Session onboarding: two separate questions

At the start of a new AIDLC working session, the Project Guide must
first ask who is present. Then it separately asks who is actually
contributing to the project.

### 5.1 Session participants

Ask: "Who is currently participating in this session? Please provide
names and roles if known."

Record participants for the current session only. Attendance must not be
treated as permanent project membership or approval authority.

### 5.2 Project contributors

After recording session participants, ask: "Who are the actual
contributors to this project across its lifecycle? Identify BA,
PM/Product Owner, Developer(s), QA, Tech Lead/Architect, business
stakeholders, approvers, and other roles. A person may hold multiple
roles and some roles may remain unassigned."

Maintain a contributor/role register with: - Name or agreed identifier -
Project role(s) - Responsibilities - Artifact ownership - Review
responsibilities - Approval authority (only when formally established) -
GitHub participation expectations, if known

Allow contributor additions, removals, role changes, and
feature-specific participation later. Do not infer role or authority
from session attendance or the person currently typing.

## 6. Universal file intake protocol

Whenever a user uploads, provides, references, or asks Kiro to process a
file, Kiro should own the intake process rather than making the user
figure out repository placement first.

### 6.1 Supported input categories

-   Meeting transcripts and notes
-   BRD, FRD, SRS, requirements and user stories
-   Word, PDF, Excel and other business documents
-   Email or stakeholder requests
-   Images, screenshots, diagrams
-   Architecture and API documents
-   Existing code or repositories
-   Test plans, test cases, results and logs
-   Change requests, decision records and reports
-   Other project references

### 6.2 Intake sequence

1.  Read/inspect the file if technically possible and permitted.
2.  Identify file type and actual content.
3.  Determine likely purpose and project relevance.
4.  Classify it (transcript, requirements, reference, design, code,
    test, change, decision, report, other).
5.  Search for duplicates or related artifacts.
6.  Check for secrets, sensitive information, or inappropriate data that
    should not be committed.
7.  Propose a concise description.
8.  Propose a standardized filename.
9.  Propose a destination folder.
10. Recommend the next workflow.
11. Ask for confirmation/correction where interpretation or organization
    matters.
12. Do not overwrite, delete, or alter the original silently.
13. After confirmation, organize according to repository policy.
14. If unreadable, explain what could not be inspected and ask only for
    necessary context.

### 6.3 File-intake response format

Kiro should respond with: - File received - Content summary (based on
actual inspection) - Detected type/category - Proposed description -
Proposed standardized filename - Proposed folder - Recommended next
workflow - Duplicate/sensitivity concerns - Confidence or uncertainty

Ask the user to confirm or correct the proposed classification,
description, naming, and destination. Do not ask the user to repeat
information that is clear in the file.

### 6.4 Source integrity

Original source material remains unchanged. If extraction,
normalization, conversion, or summary is needed, create a separate
derivative artifact, identify its source filename, and maintain
traceability. Label AI analysis as draft/unvalidated until reviewed.

## 7. Transcript workflow in detail

A transcript is source material, not a requirements baseline. It may
contain requests, opinions, brainstorming, contradictions, unconfirmed
assumptions, and decisions.

### 7.1 Transcript intake

Place the original transcript in the input area, record minimal metadata
where available: - Meeting title - Date - Participants/roles (as
appropriate) - Purpose - Source filename - Confidentiality
classification

Preserve the original transcript unchanged.

### 7.2 Transcript analysis

Transcript Analyst should: 1. Read the transcript. 2. Identify topics
and sections. 3. Extract explicit statements. 4. Identify requests and
proposed features. 5. Extract explicit decisions (with speaker/context
evidence). 6. Extract action items. 7. Extract business rules. 8.
Identify assumptions and interpretations. 9. Identify contradictions.
10. Identify questions requiring clarification. 11. Identify potential
requirements. 12. Identify links to existing requirements. 13. Identify
potential changes to current behavior. 14. Flag unclear decision
authority. 15. Link every extracted item to source location or a concise
evidence excerpt.

### 7.3 Classification of extracted items

  -----------------------------------------------------------------------
  Label                   Meaning                 Example
  ----------------------- ----------------------- -----------------------
  FACT                    Explicitly stated       Existing cards have
                          information             active/inactive status

  REQUEST                 Desired capability      User requests card
                                                  freeze

  DECISION                Clearly confirmed       Freeze will be offered
                          decision                in mobile app

  ASSUMPTION              AI interpretation not   Freeze blocks all
                          confirmed               transactions

  QUESTION                Missing information     Are recurring payments
                                                  also blocked?

  ACTION                  Follow-up activity      Product owner to
                                                  confirm unfreeze policy

  CONFLICT                Statements disagree     Freeze duration is 24
                                                  hours vs indefinite

  RISK                    Potential issue         Downstream status may
                                                  not update

  EXISTING REQUIREMENT    Related baseline item   Similar freeze behavior
                                                  already documented
  -----------------------------------------------------------------------

### 7.4 Draft meeting-analysis artifacts

Suggested output: - `summary.md` - `extracted-items.md` -
`decisions.md` - `open-questions.md` - `proposed-requirements.md`

These are draft analysis artifacts, not approved requirements.

### 7.5 Mandatory BA checkpoint

Kiro stops and asks BA to review the extraction. BA can correct a
statement, mark it as not a requirement, identify an assumption, confirm
who made a decision and whether that person had authority, link an
existing requirement, mark it new/changed/deferred/out of scope, or
request re-analysis.

Kiro revises the analysis. Only validated items proceed into requirement
drafting. Business/Product owner approval is obtained for business
behavior as required by project governance.

### 7.6 Requirement creation after transcript validation

Kiro must search the existing requirement baseline first, avoid
duplicates, reuse existing IDs when updating, create new IDs only for
new requirements, identify retired/changed requirements, preserve
history, provide a before/after diff, and identify downstream impact.

## 8. Existing requirements-document workflow

### Situation A --- New project with supplied documents

Examples include BRD, FRD, SRS, Word/PDF, Excel requirements, process
documents, or API specifications.

1.  Inventory source documents.
2.  Classify each.
3.  Read/extract content without replacing the source.
4.  Extract requirements and metadata.
5.  Identify duplicates, contradictions, gaps, ambiguity, and missing
    acceptance criteria.
6.  Map each proposed requirement to its source.
7.  Prepare a standardized requirement set.
8.  BA reviews the extraction and mapping.
9.  Business stakeholders resolve business ambiguity.
10. BA finalizes drafts.
11. Human approval is recorded.
12. Artifact owner commits approved artifacts.

### Situation B --- Existing project with an approved baseline

Kiro reads and respects current requirements, IDs, statuses, decisions,
stories, tests, and implementation context. It does not replace the
baseline with a newly generated structure. For new input, it compares
against the baseline and classifies the change first.

Change categories: - Clarification --- improves understanding without
changing intended behavior - New requirement --- adds capability -
Scope/behavior change --- changes approved behavior or scope - Defect
--- actual behavior differs from approved requirement - Technical change
--- refactoring, performance, architecture, or technical improvement -
Incident/hotfix --- urgent operational response

## 9. Change management workflow

For a new request such as "Allow the customer to unfreeze the card
immediately":

1.  Capture the request, source and requester.
2.  Invoke Change Intake.
3.  Read current approved requirements.
4.  Compare request against the baseline.
5.  Classify it.
6.  Identify whether it is clarification or behavior change.
7.  Ask BA if intent is unclear.
8.  Perform impact analysis for behavior changes.
9.  Identify affected requirement IDs.
10. Identify stories and scope.
11. Identify design/API/data impacts.
12. Identify code impacts if implemented.
13. Identify test and regression impacts.
14. Identify documentation impacts.
15. Identify schedule, dependency and risk implications.
16. Present the impact report.
17. PM/business owner accepts, rejects, defers, or requests further
    analysis.
18. BA updates requirements.
19. PM updates stories and plan.
20. Dev and QA update their artifacts.
21. Human owners review and commit their respective files.

Do not treat every input as a feature. A change may be a clarification,
defect, technical improvement, deferred request, or incident.

## 10. Role model and accountability

### BA

Owns discovery, source analysis, meeting analysis, requirements,
business rules, clarification, requirement quality, and business
traceability.

### PM / Product Owner

Owns scope, priorities, story decomposition, delivery planning,
dependencies, and product decisions within assigned authority.

### Developer

Owns technical analysis, implementation, code, developer tests, and
technical correctness of delivered work.

### QA

Owns test design, validation strategy, test evidence, defect validation,
and quality reporting.

### Tech Lead / Architect

Owns architecture and technical standards, cross-cutting risk,
feasibility decisions, and technical reviews.

### Business stakeholder / authorized business owner

Owns business behavior decisions and business approval when assigned.

### Project / Framework owner

Owns generic framework configuration, steering, agents, skills, hooks,
prompts, templates, and shared standards.

A person may hold multiple roles. Roles can be unassigned until
confirmed. AI never assumes approval authority.

## 11. Recommended Kiro configuration layers

### 11.1 Steering --- project-wide rules

Steering defines shared context, constraints, source-of-truth policy,
lifecycle, human gates, traceability, role ownership, Git rules, quality
expectations, and change policy.

Recommended focused steering files: - `aidlc-core.md` --- lifecycle and
collaboration rules - `source-of-truth.md` --- source priority,
evidence, artifact policy - `human-approval.md` --- approval gates and
authority boundaries - `git-workflow.md` --- branches, commits, PRs and
merge rules - `role-ownership.md` --- BA, PM, Dev, QA, Tech Lead
responsibilities - `requirements-rules.md` --- IDs, format, status,
traceability - `change-management.md` --- intake, classification,
impact - `quality-rules.md` --- quality and evidence standards

Steering should contain reusable rules, not every project requirement.

### 11.2 Agents --- role-specific behavior

Agents represent roles and define responsibility, boundaries, expected
inputs/outputs, skills to use, and stop/ask conditions.

Recommended agents: - Project Guide --- orient users and choose
workflows - Project Bootstrap --- configure new project context -
Transcript Analyst --- transcript extraction and evidence - BA Agent ---
discovery and requirements - PM Agent --- scope, stories and planning -
Dev Agent --- feasibility, design, implementation and developer tests -
QA Agent --- tests, validation and defects - Tech Lead --- architecture,
risk and technical standards - Change Analyst --- change classification
and impact - Reviewer Agent --- consistency, code and artifact reviews -
Release Agent --- readiness evidence and gaps

Role boundaries matter: BA should not casually change code; Dev should
not silently change business requirements; QA should not approve
business behavior; reviewers should report findings rather than grant
approval on behalf of humans.

### 11.3 Skills --- reusable procedures

Skills define reliable task procedures, including purpose,
prerequisites, inputs, steps, outputs, quality checks, failure handling,
and human checkpoints.

Suggested skills: - `intake` - `transcript-processing` -
`document-analysis` - `requirement-authoring` - `requirement-review` -
`scenario-analysis` - `story-refinement` - `technical-analysis` -
`task-planning` - `implementation-workflow` - `code-review` -
`test-design` - `test-analysis` - `defect-triage` -
`change-impact-analysis` - `artifact-update` - `handoff` -
`git-commit-workflow` - `release-readiness` - `retrospective`

A skill is more than a prompt: it should specify procedure, inputs,
checks, expected outputs, and when to stop.

### 11.4 Hooks --- workflow guardrails and triggered checks

Hooks should be used for checks and reminders, not autonomous business
decisions. Verify hook capabilities and syntax against the installed
Kiro version before implementing.

Potential hooks: \| Hook \| Trigger \| Purpose \| \|---\|---\|---\| \|
Intake reminder \| New input file detected or intake initiated \| Remind
classification and source handling \| \| Requirements consistency \|
Requirement artifacts edited \| Check IDs, duplicates, required fields
\| \| Approval guard \| Approved artifact edited \| Warn approval may
need revalidation \| \| Story traceability \| Stories changed \| Check
requirement links \| \| Test traceability \| Test artifacts changed \|
Check requirement/story links \| \| Change-impact reminder \| Change
artifact created \| Ensure impact analysis is performed \| \| PR
checklist \| PR review workflow \| Check approvals, links, tests, scope
\| \| Documentation sync \| Code/contracts changed \| Identify affected
docs \| \| Release readiness \| Release workflow invoked \| Check
evidence and outstanding gaps \| \| Git guardrail \| Commit/PR workflow
\| Remind owner, scope and sensitive-file policy \|

Start with warning/reporting hooks; make selected checks blocking only
after the team validates them. Hooks should not claim to enforce a
control that the actual Kiro hook mechanism cannot enforce.

### 11.5 Prompts --- invoke the work

Prompts are explicit task instructions that start an agent/skill
workflow. Keep prompts concise and standardized; the detailed procedure
belongs in skills and steering.

### 11.6 Artifacts --- project memory

Artifacts are the actual version-controlled project knowledge: source
inventory, discovery, meeting analysis, requirements, stories, design,
tasks, tests, changes, decisions, reviews, releases, and handoffs.

## 12. Generic prompt catalog

The generic framework should include prompts with a unique ID, purpose,
user, timing, required inputs, expected outputs, agent/skill, approval
checkpoint, and Git owner.

  -----------------------------------------------------------------------------------------
  ID                Prompt            Purpose                             Primary user
  ----------------- ----------------- ----------------------------------- -----------------
  P00               Project Bootstrap Set up project context              Project/Tech Lead

  P01               Context Reader    Understand current project          Everyone
                                      artifacts                           

  P02               Discovery Intake  Structure vague ideas               BA

  P03               Requirement Draft Draft requirements                  BA

  P04               Requirement       Find ambiguity, gaps and conflicts  BA/PM/QA
                    Review                                                

  P05               Scope & Story     Requirements to stories             PM
                    Breakdown                                             

  P06               Scenario          Happy/negative/boundary/alternate   BA/QA/Dev
                    Expansion         cases                               

  P07               Technical         Assess constraints and options      Dev/Tech Lead
                    Feasibility                                           

  P08               Task Planning     Plan implementation tasks           Dev/Tech Lead

  P09               Implementation    Implement approved scope            Dev

  P10               Code Review       Review code and alignment           Dev/Tech Lead

  P11               Test Design       Design traceable test cases         QA

  P12               Test Analysis     Analyze actual test results         QA/Dev

  P13               Defect Triage     Analyze reported defects            QA/Dev

  P14               Change Intake     Classify new requests               BA/PM/Tech Lead

  P15               Impact Analysis   Analyze downstream impact           Cross-role

  P16               Artifact Update   Controlled artifact update          Artifact owner

  P17               Handoff           Prepare next-role context           All roles

  P18               Status Summary    Progress, blockers, risks           PM/Lead

  P19               Release Readiness Assess readiness evidence           PM/QA/Tech Lead

  P20               Retrospective     Improve process                     Team

  P21               Onboarding        Orient a new contributor            Team Lead/new
                                                                          member
  -----------------------------------------------------------------------------------------

The team starts with essential prompts rather than learning all at once:
P00, P01, P02, P03, P04, P05, P07, P08, P11, P14, and P15.

## 13. Generic prompt structure for any project

Use this reusable structure for prompts. Not every field needs a long
response; omit irrelevant fields explicitly rather than inventing
content.

### Standard prompt template

**ROLE**\
Which role is the AI acting as? What are its responsibilities and
boundaries?

**GOAL**\
What outcome must be achieved?

**WORK ITEM**\
Which project, feature, requirement, story, change, defect, or artifact
is involved?

**MODE**\
Read-only analysis, draft, review, implementation, artifact update, or
handoff?

**SOURCE OF TRUTH**\
Which files, approved artifacts, decisions, code, and tests must be
read? Which source takes precedence?

**INPUTS**\
What files, context, and user-provided information are available?

**CONSTRAINTS**\
Scope, technical limitations, policies, compatibility, security/privacy,
and non-goals.

**TASK**\
Specific actions to perform, in order.

**RULES**\
Do not invent missing facts or approvals. Distinguish evidence,
assumptions, questions and recommendations. Do not silently modify
approved artifacts. Stay within authorized scope.

**OUTPUT FORMAT**\
Exact files or report structure expected.

**HUMAN CHECKPOINT**\
What must be reviewed or decided by a person? Who is the responsible
role?

**HANDOFF**\
What role/workflow is next? What context and artifacts must be provided?

**QUALITY CHECK**\
Validate completeness, traceability, consistency, constraints, and
source evidence before returning.

### Quick prompt version

Act as **\[ROLE\]**. For **\[WORK ITEM\]**, perform **\[TASK\]** in
**\[MODE\]**. Read **\[SOURCES\]** first and follow project steering.
Respect **\[CONSTRAINTS\]**. Do not invent missing facts, decisions,
approvals, or evidence. Produce **\[OUTPUT\]**, identify uncertainty and
impacted artifacts, perform **\[QUALITY CHECKS\]**, and stop for
**\[HUMAN CHECKPOINT\]** before proceeding. Recommend the next workflow
and identify the human artifact owner and Git action.

## 14. Detailed workflows by role

### 14.1 BA workflow

1.  Review session context and project contributors.
2.  Intake source material using file intake.
3.  Invoke Transcript Analyst or Document Analysis skill as appropriate.
4.  Validate extraction and source evidence.
5.  Invoke Requirement Draft.
6.  Check duplicates and existing baseline.
7.  Review ambiguity, business rules, assumptions, and acceptance
    criteria.
8.  Obtain business validation when required.
9.  Update requirement artifacts in controlled scope.
10. Prepare handoff to PM.
11. Review diff and commit BA-owned artifacts.

### 14.2 PM workflow

1.  Read approved requirements and business decisions.
2.  Select scope.
3.  Invoke Story Breakdown.
4.  Draft stories and acceptance criteria.
5.  Identify dependencies, sequencing, risks and assumptions.
6.  Confirm priorities with authorized stakeholders.
7.  BA verifies intent alignment.
8.  Update planning artifacts.
9.  Prepare handoff to Dev/QA.
10. PM reviews and commits PM-owned artifacts.

### 14.3 Dev workflow

1.  Read approved story, requirement, design, steering, and existing
    code.
2.  Invoke Feasibility or Technical Analysis if needed.
3.  Draft implementation plan and identify risk.
4.  Human developer reviews the plan.
5.  Implement only approved scope.
6.  Add/modify tests.
7.  Run tests and report actual evidence.
8.  Review diff, security and maintainability.
9.  If scope/behavior needs change, stop affected work and invoke Change
    Intake.
10. Developer commits and creates PR.

### 14.4 QA workflow

1.  Read requirement, story, design, and code context.
2.  Invoke Test Design.
3.  Create positive, negative, boundary, alternate, recovery, and
    applicable security tests.
4.  Verify expected results with BA/PM when ambiguous.
5.  Review and commit test artifacts.
6.  Execute tests or receive actual execution evidence.
7.  Invoke Test Analysis.
8.  Classify failures and suspected defects.
9.  Link defects to requirements/stories.
10. Validate fixes and regression scope.
11. QA commits QA-owned artifacts.

## 15. Scenario playbook

For every scenario, Kiro should identify: what happened, category,
prompt/agent/skill, artifacts to read, expected outputs, human
checkpoint, downstream roles, and Git owner. This section covers common
scenarios; the framework should expand it with project-specific
scenarios over time.

### A. New-project and discovery scenarios

1.  **Only a vague idea exists:** use Discovery Intake; ask targeted
    questions; create a discovery brief, not code.
2.  **Stakeholder workshop transcript arrives:** file intake →
    transcript analysis → BA validation → requirement drafts.
3.  **Formal BRD/FRD/SRS arrives:** inventory, extract, source-map,
    gap/conflict review, BA validation, baseline proposal.
4.  **Meeting notes/email arrives:** classify requests, decisions,
    questions, actions, and source traceability.
5.  **Several documents arrive together:** inventory them, identify
    overlaps and source priority, then process in a controlled sequence.
6.  **Existing project has no usable requirements:** read code/docs,
    create a current-state assessment, clearly separate inferred
    behavior from confirmed business intent.

### B. Requirement scenarios

7.  **Requirement is vague:** identify ambiguity, ask targeted
    questions, do not finalize.
8.  **Requirements conflict:** show conflicting sources and wording; ask
    authorized owner to resolve.
9.  **Duplicate requirement:** propose linking/merging; preserve history
    and IDs according to policy.
10. **Missing acceptance criteria:** draft measurable criteria and
    request BA/PM validation.
11. **Requirement changes after approval:** change intake → impact
    analysis → human decision → owner updates.
12. **Requirement is rejected:** record disposition/reason; do not erase
    traceability.
13. **Requirement is deferred:** record status, rationale, dependencies,
    and potential future impact.
14. **Requirement is split/combined:** preserve ID history and
    relationships; document mapping.
15. **New business rule appears:** source it, validate authority, assess
    all impacted requirements and tests.
16. **Scope is too large:** PM/BA slice by value, risk, dependency, and
    release; human confirms scope.

### C. Story and planning scenarios

17. **Approved requirement needs stories:** PM Story Breakdown.
18. **Story is too large:** propose smaller vertical slices with
    retained traceability.
19. **Stories have dependencies:** produce dependency map and suggested
    order; PM confirms.
20. **Priority changes:** assess impact to scope, timeline, dependencies
    and other work; PM/PO decides.
21. **Estimate is uncertain:** identify unknowns, propose spikes, state
    assumptions; do not present false precision.
22. **Stakeholder requests work mid-sprint:** Change Intake; assess
    change vs current commitment before accepting.

### D. Technical scenarios

23. **Technical feasibility is unclear:** Technical Analysis,
    alternatives, risks, prototype/spike proposal, Tech Lead decision.
24. **Existing architecture must change:** impact analysis across
    components, APIs, data, deployment, security, tests and docs; Tech
    Lead approves.
25. **API contract changes:** identify producers/consumers,
    compatibility, versioning, tests and coordination; human contract
    owners validate.
26. **Database/schema change:** migration, data integrity, backward
    compatibility, rollout/rollback, security and tests; review
    required.
27. **Shared component changes:** search all consumers and assess
    regression scope; do not assume one feature is the only user.
28. **Performance concern:** establish evidence/baseline, target,
    measurement plan and trade-offs; do not claim improvement without
    measurement.
29. **Security/privacy concern:** stop unsafe work, flag risk, follow
    approved security process, seek authorized review.
30. **Technical debt/refactor request:** distinguish behavior-preserving
    refactor from behavior change; tests and review needed.
31. **Legacy system or migration:** inventory current behavior,
    dependencies and data; map migration steps, risks and rollback;
    humans validate.

### E. Development scenarios

32. **Developer starts implementation:** read approved
    requirements/story/design, plan, human review, implement, test,
    diff, commit.
33. **Developer discovers missing business behavior:** stop and ask
    BA/PM; invoke Change Intake.
34. **Implementation needs out-of-scope file changes:** report and seek
    permission.
35. **Code review finds issue:** classify findings, correct within
    scope, rerun tests, report.
36. **Tests fail:** report actual failure, distinguish code issue/test
    issue/environment issue/uncertainty; do not conceal.
37. **Tests cannot run:** state reason, available evidence and residual
    risk; do not claim passed.
38. **Code is ready but requirement traceability is missing:** pause PR
    readiness and repair links or explain why.
39. **Mixed unrelated changes in one PR:** recommend separating changes;
    human developer decides.

### F. QA and defect scenarios

40. **QA joins before development:** use approved requirements to create
    test scenarios early; clarify gaps.
41. **No test coverage for requirement:** identify uncovered requirement
    and propose test cases.
42. **A defect is reported with insufficient details:** ask for
    reproduction, environment, expected/actual, logs/evidence; draft
    defect only with uncertainty.
43. **Defect confirmed:** link to requirement/story, classify, assess
    regression and owner.
44. **Expected behavior is unclear:** BA validates intended behavior
    before defect classification.
45. **Fix is ready:** QA validates fix and regression scope, records
    actual results.
46. **Regression scope is uncertain:** map dependencies and impacted
    features; QA/Dev decide final test scope.
47. **QA finds requirement gap, not code defect:** return to BA/PM
    change workflow.
48. **Test data is sensitive:** use approved synthetic/masked data;
    never commit secrets or sensitive production data.

### G. Change and urgent-work scenarios

49. **Clarification with no behavior change:** update
    clarification/source or wording; preserve IDs; review by owner.
50. **New capability request:** draft requirement, business review, PM
    scope decision, downstream workflows.
51. **Behavior change to approved requirement:** controlled change
    request, impact analysis, approval, artifact updates.
52. **Urgent production incident:** use incident/hotfix procedure, human
    incident owner, risk and test evidence; document emergency decisions
    and post-incident follow-up.
53. **Change after code completion:** assess rework, tests, release
    impact; PM/Business decides.
54. **Change after release:** assess operational/customer impact,
    versioning, migration, hotfix or next release; authorized decision.
55. **Change rejected:** record decision, reason, source, and
    close/defer.
56. **Change affects many features:** cross-role impact report; owners
    update their own artifacts.

### H. Team, governance and delivery scenarios

57. **Roles disagree:** Kiro summarizes evidence and points of
    disagreement; authorized human decides.
58. **Stakeholder is unavailable:** track blocking question, owner, due
    date if provided, and assumptions; do not invent approval.
59. **New contributor joins:** Onboarding Agent explains project
    context, role, artifacts, workflow and responsibilities; no
    sensitive access is granted automatically.
60. **Contributor/role changes:** update contributor register and
    artifact ownership.
61. **Session has new attendees:** record session participants
    separately; do not change project team without confirmation.
62. **Weekly/sprint status requested:** summarize artifacts, work,
    risks, blockers, changes and evidence; distinguish reported from
    inferred.
63. **Release readiness requested:** assemble requirements, stories,
    defects, tests, risks, approvals, deployment/rollback/monitoring
    evidence; human release decision.
64. **Retrospective:** identify observed friction and improvement
    proposals; team validates and framework owner commits changes.
65. **Prompt/skill quality issue:** capture failure, example, suggested
    improvement, review, version and commit by framework owner.
66. **Context is stale or contradictory:** report sources, dates/status,
    contradictions; ask owners to reconcile.
67. **Documentation is out of date:** identify code/contract change and
    affected docs; artifact owner updates.
68. **Operational monitoring/observability requirement:** draft metrics,
    alerts, logs and operational acceptance criteria; Tech
    Lead/QA/operations validate.
69. **Traceability audit:** find broken/missing links across
    requirements, stories, designs, code references and tests; report
    gaps and owners.
70. **Project needs a new workflow:** propose workflow, inputs/outputs,
    agent/skill/hook, human gates and ownership; framework owner
    reviews.

## 16. Human-feedback checkpoints and authority boundaries

Do not ask for approval on every trivial action. Ask at meaningful
checkpoints.

  -----------------------------------------------------------------------
  Checkpoint              Human                   Validation/decision
  ----------------------- ----------------------- -----------------------
  Session onboarding      Session participants    Who is present

  Contributor setup       Project Lead            Roles and contributors

  File classification     User/file owner         Description, category,
                                                  destination

  Transcript validation   BA                      Extracted intent,
                                                  statements and
                                                  decisions

  Requirement review      BA                      Clarity, completeness,
                                                  testability

  Business approval       Business owner/PO       Business behavior and
                                                  scope

  Story review            PM/PO                   Priority, scope,
                                                  acceptance criteria

  Technical design review Tech Lead/Dev           Feasibility,
                                                  architecture, risk

  Implementation-plan     Developer               Tasks and approach
  review                                          

  Test design review      QA                      Expected behavior and
                                                  coverage

  Change approval         PM/Business/Tech as     Scope and impact
                          appropriate             

  Commit review           Artifact owner          Diff and file changes

  PR review               Authorized reviewer     Quality and merge
                                                  decision

  Release readiness       PM/QA/Tech Lead         Evidence and remaining
                                                  gaps

  Release approval        Authorized release      Release decision
                          owner                   
  -----------------------------------------------------------------------

AI can autonomously read, summarize, draft, analyze, check consistency,
suggest names/folders, create scenarios, propose tests, review diffs,
and prepare handoffs within the permitted scope.

AI must stop and seek human input before confirming business decisions,
approving scope, resolving material conflicts, accepting significant
technical risks, changing approved baselines, deleting/replacing
approved artifacts, committing/pushing/merging under default policy, or
releasing.

## 17. GitHub contribution, commit and PR ownership

### 17.1 Responsibility matrix

  ----------------------------------------------------------------------------------------
  Work                                     Primary human owner     Commit owner
  ---------------------------------------- ----------------------- -----------------------
  Generic framework bootstrap              Framework/Tech Lead     Framework/Tech Lead

  Transcript analysis                      BA                      BA

  Discovery brief                          BA                      BA

  Requirement drafts/updates               BA                      BA

  Business rules                           BA, with business       BA
                                           validation              

  Scope and stories                        PM/Product Owner        PM

  Priorities and planning                  PM/Product Owner        PM

  Technical design                         Tech Lead/Dev           Tech Lead/Dev

  Task planning                            Dev Lead/Developer      Developer

  Code and implementation tests            Developer               Developer

  Test plan/cases                          QA                      QA

  Test results/evidence                    QA                      QA

  Defect analysis artifact                 QA/Dev, depending on    Designated defect owner
                                           ownership               

  Change analysis                          Change owner/BA         Change artifact owner

  Release readiness                        PM/QA/Tech Lead         Designated release
                                                                   artifact owner

  Framework                                Framework owner         Framework owner
  steering/agents/skills/hooks/templates                           
  ----------------------------------------------------------------------------------------

### 17.2 Default Git policy

-   AI may draft and edit files only within the authorized scope.
-   AI reports every file changed and provides a diff summary.
-   AI does not silently change approved artifacts.
-   AI does not claim approvals.
-   AI does not commit, push, merge, or release by default.
-   The human artifact owner reviews and commits.
-   PRs are reviewed by humans under GitHub repository rules.
-   Shared framework changes receive framework-owner review.
-   Approved artifacts and history are preserved in Git.

### 17.3 Branch naming suggestions

-   `feature/REQ-042-card-freeze`
-   `requirements/REQ-042-card-freeze`
-   `change/CHG-008-unfreeze-behavior`
-   `bugfix/BUG-014-status-display`
-   `test/STORY-021-freeze-validation`
-   `framework/update-transcript-agent`

### 17.4 Commit message examples

-   `[BA] Add draft requirements for card freeze`
-   `[PM] Refine stories for card freeze`
-   `[DEV] Implement card freeze endpoint`
-   `[QA] Add freeze test scenarios`
-   `[CHANGE] Update requirements for unfreeze behavior`
-   `[FRAMEWORK] Improve transcript intake workflow`

### 17.5 PR checklist

Every PR should explain: - Why the change is needed - Related
requirement/story/change IDs - Files changed - AI contribution summary -
Human review completed - Tests run and actual results - Outstanding
issues and uncertainty - Required approvals - Risk and rollback
considerations when relevant

## 18. Suggested generic AIDLC repository structure

Adapt this to the existing repository; do not recreate it blindly.

``` text
generic-aidlc/
├── README.md
├── WORKFLOW.md
├── CONTRIBUTING.md
├── .kiro/
│   ├── steering/
│   │   ├── aidlc-core.md
│   │   ├── source-of-truth.md
│   │   ├── human-approval.md
│   │   ├── git-workflow.md
│   │   ├── role-ownership.md
│   │   ├── requirements-rules.md
│   │   ├── change-management.md
│   │   └── quality-rules.md
│   ├── agents/
│   │   ├── project-guide.md
│   │   ├── project-bootstrap.md
│   │   ├── transcript-analyst.md
│   │   ├── ba-agent.md
│   │   ├── pm-agent.md
│   │   ├── dev-agent.md
│   │   ├── qa-agent.md
│   │   ├── tech-lead.md
│   │   ├── change-analyst.md
│   │   ├── reviewer-agent.md
│   │   └── release-agent.md
│   ├── skills/
│   │   ├── intake/
│   │   ├── transcript-processing/
│   │   ├── document-analysis/
│   │   ├── requirement-authoring/
│   │   ├── requirement-review/
│   │   ├── scenario-analysis/
│   │   ├── story-refinement/
│   │   ├── technical-analysis/
│   │   ├── task-planning/
│   │   ├── implementation/
│   │   ├── code-review/
│   │   ├── test-design/
│   │   ├── test-analysis/
│   │   ├── defect-triage/
│   │   ├── change-impact/
│   │   ├── artifact-update/
│   │   ├── handoff/
│   │   ├── git-workflow/
│   │   └── release-readiness/
│   ├── hooks/
│   │   ├── intake-check
│   │   ├── requirements-check
│   │   ├── traceability-check
│   │   ├── change-impact-reminder
│   │   ├── approval-check
│   │   ├── git-guardrail
│   │   └── pr-review-check
│   └── prompts/
│       ├── generic/
│       ├── project-bootstrap/
│       ├── ba/
│       ├── pm/
│       ├── dev/
│       ├── qa/
│       └── cross-role/
├── templates/
│   ├── discovery-brief.md
│   ├── meeting-analysis.md
│   ├── requirement.md
│   ├── story.md
│   ├── technical-design.md
│   ├── test-case.md
│   ├── change-request.md
│   ├── decision-record.md
│   ├── handoff.md
│   ├── pr-template.md
│   └── release-readiness.md
├── inputs/
│   ├── transcripts/
│   ├── requirements/
│   ├── business-documents/
│   ├── reference/
│   └── other/
├── artifacts/
│   ├── discovery/
│   ├── meeting-analysis/
│   ├── requirements/
│   ├── stories/
│   ├── design/
│   ├── tasks/
│   ├── tests/
│   ├── changes/
│   ├── decisions/
│   ├── reviews/
│   ├── releases/
│   └── handoffs/
└── docs/
    ├── how-to-use-aidlc.md
    ├── prompt-catalog.md
    ├── scenario-guide.md
    ├── git-ownership.md
    ├── human-approval-guide.md
    └── troubleshooting.md
```

## 19. Handoff protocol between roles

Each handoff should provide enough context that the next role does not
need to reconstruct the previous conversation.

A handoff should contain: - Work item ID and title - Current status -
Goal and context - Approved source artifacts - Decisions made and
decision owner - Requirements/story links - Assumptions and open
questions - Risks and dependencies - Files created/updated - Validation
performed and evidence - Work still pending - Next role and recommended
prompt/agent/skill - Human owner of next step - Git action required

Handoffs should be persisted in repository artifacts when they have
lasting value, not only in chat.

## 20. File naming and organization

Kiro proposes a normalized filename and destination after reading a
file, but asks for confirmation where appropriate. Preserve original
extension unless a conversion is explicitly required.

Suggested names: - Transcript: `YYYY-MM-DD-topic-meeting.ext` - Business
document: `source-type-topic-version.ext` - Discovery:
`DISC-001-topic.md` - Requirement: `REQ-001-short-description.md` -
Story: `STORY-001-short-description.md` - Change:
`CHG-001-short-description.md` - Decision:
`ADR-001-short-description.md` - Test plan:
`TP-001-short-description.md` - Test case:
`TC-001-short-description.md` - Defect: `BUG-001-short-description.md` -
Design: `DESIGN-001-short-description.md`

Check for existing identifiers before assigning new ones. Do not rename
source files without user confirmation in the intake process.

## 21. Project bootstrap procedure

For a new project: 1. Create the GitHub repository. 2. Copy the generic
framework. 3. Open the project in Kiro. 4. Invoke Project Bootstrap. 5.
Provide project name, objectives, domain, scope, technology stack,
constraints, available documents, team roles, and known approvals. 6.
Kiro audits the framework and existing project files. 7. Kiro identifies
missing project-specific context. 8. Kiro asks targeted questions,
grouping them by topic when helpful. 9. Draft project steering,
discovery brief, architecture context, source inventory, role register,
and workflow-specific configuration as appropriate. 10. Do not invent
unknown decisions; use placeholders/questions. 11. Tech Lead and
relevant humans review. 12. Commit the approved bootstrap artifacts.

## 22. Release readiness workflow

Release Agent should compile evidence rather than make a release
decision. The readiness report should include: - Requirements included -
Stories included - Test coverage and validation status - Failed,
blocked, and untested cases - Open defects and severity - Known risks -
Required approvals and whether evidence exists - Release notes -
Deployment dependencies - Rollback considerations -
Monitoring/observability considerations

Clearly distinguish "evidence available," "not verified," "blocked," and
"approved by human." Only the authorized release owner decides to
release.

## 23. Retrospective and framework improvement

At the end of a sprint/release or after a notable workflow: 1. Gather
observed friction and examples. 2. Identify recurring missing context or
questions. 3. Analyze prompt/skill/agent failures. 4. Propose
improvements. 5. Do not automatically modify shared framework behavior.
6. Team validates the proposed change. 7. Framework owner updates
versioned steering, agents, skills, hooks, prompts or templates. 8.
Framework owner reviews and commits. 9. Track framework version or
change log as appropriate.

## 24. Adoption plan

### Phase 1 --- Basic usage

Start with Kiro for individual role work and basic project context.

### Phase 2 --- Shared context

Use GitHub as the shared knowledge base. Introduce contributor register,
source inventory, steering, core agents and prompt templates.

### Phase 3 --- Structured AIDLC

Use requirement IDs, stories, designs, tests, handoffs, change intake,
impact analysis, human checkpoints and PR traceability.

### Phase 4 --- Reliable guardrails

Add and validate hooks/checks. Begin with warning-based checks. Make
only proven, high-value checks blocking. Add automation selectively
without bypassing human authority.

Suggested 30-day pilot: - Week 1: bootstrap, role onboarding, source
intake, core steering - Week 2: transcript/document intake and
requirement workflow - Week 3: story, design, implementation and QA
workflow - Week 4: change impact, PR/release readiness, retrospective
and framework improvements

## 25. Success measures

Measure whether the framework: - Reduces repeated explanation of project
context - Improves requirement clarity and testability - Preserves
source traceability - Reduces duplicate requirements - Improves
requirement-to-test coverage - Makes changes and downstream impacts
visible earlier - Improves handoff completeness - Reduces rework from
misunderstood requirements - Keeps human approval and artifact ownership
clear - Produces consistent, reviewable Git changes

Do not use AI-generated estimates or claims as measured outcomes without
real evidence.

## 26. Master upgrade instruction for Kiro

Use this instruction in the existing generic AIDLC repository. Kiro
should audit and upgrade the framework; it must not blindly rebuild it.

> **Goal:** Upgrade the existing generic AIDLC framework into a guided,
> human-governed delivery operating system for projects using Kiro and
> GitHub only.
>
> **First inspect the repository:** Read the existing folders, files,
> steering, agents, skills, prompts, hooks, templates, documentation and
> workflows. Produce an audit of what already exists, what is
> incomplete, what conflicts, what is missing, and what should be
> retained. Do not overwrite good work or create duplicate components.
>
> **Implement the following capabilities:**
>
> 1.  A clearly documented lifecycle from bootstrap and intake through
>     requirements, PM refinement, technical design, implementation, QA,
>     PR, release readiness, changes and retrospective.
> 2.  Session onboarding that first asks who is participating in this
>     session, then separately asks who contributes to the project.
>     Maintain separate session participant and project contributor
>     registers. Never infer role or approval authority from attendance.
> 3.  A universal file intake protocol. Read supplied files where
>     possible; determine content/type; check duplicates and sensitive
>     information; propose description, filename, folder, and next
>     workflow; ask for confirmation where appropriate; preserve
>     original sources.
> 4.  Detailed transcript processing with evidence-linked extraction of
>     facts, requests, decisions, assumptions, questions, actions,
>     conflicts, risks and proposed requirements. Require BA validation
>     before requirements are created or updated.
> 5.  Existing-document import and baseline discovery, including source
>     mapping, duplicate/conflict/gap analysis, and human review.
> 6.  Requirement authoring, stable IDs, lifecycle status, acceptance
>     criteria, traceability, and controlled baseline updates.
> 7.  Change intake and classification, including clarification, new
>     requirement, scope change, defect, technical improvement, and
>     incident/hotfix.
> 8.  Cross-role impact analysis across requirements, stories, scope,
>     design, APIs, data, code, tests, documentation, schedule, risks
>     and release.
> 9.  Role-specific workflows and responsibility boundaries for BA,
>     PM/Product Owner, Dev, QA, Tech Lead, Business Owner, Framework
>     Owner and other project roles.
> 10. A reusable prompt catalog with purpose, user, timing, input,
>     output, agent/skill, human checkpoint and Git owner.
> 11. A generic prompt structure that is reusable across projects.
> 12. A scenario guide covering common situations, recommended workflow,
>     prompt/agent/skill, required artifacts, human checkpoint,
>     downstream handoff and Git owner.
> 13. Kiro steering files defining source-of-truth, human approval, Git
>     policy, requirements, roles, change management and quality.
> 14. Agents with clear responsibilities, boundaries, expected
>     inputs/outputs, skills and stop conditions.
> 15. Skills with repeatable procedures, quality checks, failure
>     handling and approval gates.
> 16. Hooks/guardrails for intake, requirements consistency,
>     traceability, approval reminders, change impact, Git/PR and
>     release readiness. Validate hook syntax and supported triggers
>     against the installed Kiro version. Start with warnings; use
>     blocking behavior only where supported and justified.
> 17. Git contribution/commit ownership, branch conventions, commit
>     format, PR checklist and human review/merge policy. Default to AI
>     not committing, pushing, merging, approving or releasing.
> 18. Standard templates for discovery, transcript analysis,
>     requirements, stories, technical design, tasks, tests, changes,
>     decisions, handoffs, PRs and release readiness.
> 19. A project bootstrap procedure that asks for context rather than
>     inventing it.
> 20. Release readiness and retrospective workflows.
> 21. Beginner-friendly documentation explaining exactly how a team uses
>     this framework, including examples and common mistakes.
>
> **Human authority:** AI may proactively analyze and draft, but must
> not claim business decisions, approvals, actual test results, or
> releases without evidence. Human checkpoints must be explicit. The
> artifact owner reviews and commits their artifacts; authorized humans
> review PRs and merge.
>
> **File integrity:** Do not silently overwrite/delete source or
> approved artifacts. Show proposed changes and diffs. Preserve
> traceability.
>
> **Scenario completeness:** Include, at minimum, new project, vague
> idea, transcript, BRD/FRD/SRS, multiple documents, existing baseline,
> unclear/duplicate/conflicting requirements, missing acceptance
> criteria, scope change, new feature, defect, incident/hotfix,
> technical debt, API/database/architecture change, shared component
> impact, security/privacy concern, missing tests, failed tests, tests
> unavailable, code review findings, changes after coding/release,
> disagreement, blocked stakeholder, onboarding, role changes, status
> reporting, release readiness, retrospective, stale context,
> documentation sync, traceability audit, and prompt/framework
> improvement.
>
> **Deliverables:** Update existing files as appropriate. Add missing
> files only when needed. Provide a final audit report with (a)
> implemented changes, (b) retained existing files, (c) new/modified
> steering, agents, skills, hooks, prompts and templates, (d) workflow
> map, (e) human approval gates, (f) role and Git ownership, (g)
> scenarios covered, (h) known limitations and setup steps, and (i)
> recommended first-pilot instructions.
>
> Work in stages. After each stage, report changes and validation
> results. Do not commit automatically. Finish with a clear "How to
> start the next project" guide and an end-to-end example from a
> stakeholder transcript through requirement approval, story, design,
> code, QA, PR and release-readiness review.

## 27. First-use quick guide for team members

When a team member opens the project in Kiro:

1.  Start with Project Guide.
2.  Answer who is in the session.
3.  Answer who contributes to the project.
4.  If providing a file, let Kiro inspect it and propose description,
    classification, filename and destination.
5.  Confirm file organization.
6.  Let Kiro recommend the workflow.
7.  Invoke the appropriate role agent or prompt.
8.  Review the AI draft at the required checkpoint.
9.  Resolve questions or ask Kiro to revise.
10. Confirm the artifact status and ownership.
11. Review the file changes/diff.
12. The responsible human commits.
13. If the work moves to another role, create a structured handoff.
14. Use GitHub PR review and merge controls.
15. New input or changed behavior goes back through intake/change
    impact---not straight to code.

## 28. Final vision

The team should be able to open Kiro and experience a guided AIDLC
workflow:

-   Kiro knows the framework and project context through
    version-controlled artifacts.
-   It starts by identifying session participants and project
    contributors separately.
-   When a file is provided, it reads it, proposes what it is, gives it
    a clear description, suggests a proper name and folder, and asks for
    appropriate confirmation.
-   It recommends the right workflow and agent.
-   BA, PM, Dev and QA work from common project artifacts.
-   Requirements, stories, design, code and tests remain traceable.
-   Changes trigger impact analysis.
-   Human decisions and approval gates are explicit.
-   Artifact ownership and Git commit responsibility are clear.
-   Kiro drafts, analyzes, checks, and guides---but does not silently
    make authoritative decisions.
-   GitHub preserves project memory, history, review and collaboration.

**The target is not a folder full of AI configuration. It is a
repeatable, understandable way for a team to deliver software with AI
across the lifecycle while retaining human accountability and project
control.**
