---
inclusion: always
---

# Role Ownership and Responsibilities

A person may hold multiple roles. Roles can be unassigned until confirmed.  
AI never assumes approval authority from role or session attendance.

## BA — Business Analyst

**Owns:** Discovery, source analysis, transcript analysis, requirements, business rules, clarifications, requirement quality, business traceability

**Artifact ownership:** `inputs/`, `artifacts/discovery/`, `artifacts/meeting-analysis/`, `artifacts/requirements/`, `features/*/brief.md`, `features/*/requirements.md`

**Must not:**
- Make architecture or implementation decisions
- Approve their own artifacts (a separate reviewer must approve via PR)
- Silently widen or narrow scope without a change record
- Write Given/When/Then acceptance criteria (PM's responsibility)

## PM / Product Owner

**Owns:** Scope, priorities, story decomposition, delivery planning, dependencies, product decisions

**Artifact ownership:** `features/*/stories.md`, `artifacts/stories/`

**Must not:**
- Accept scope changes without business-owner sign-off
- Leave priorities implicit or without rationale
- Approve their own stories without tech-lead review

## Developer

**Owns:** Technical analysis, implementation, code, developer tests, technical correctness

**Artifact ownership:** Code files, `features/*/tasks.md`, `features/*/design.md` (with tech lead)

**Must not:**
- Silently change business requirements during implementation
- Implement out-of-scope behaviour without a new STORY-ID and change record
- Merge their own PR (a separate reviewer must approve)

## QA

**Owns:** Test design, validation strategy, test evidence, defect validation, quality reporting

**Artifact ownership:** `features/*/test-plan.md`, `artifacts/tests/`, `features/*/test-results-*.md`

**Must not:**
- Claim tests passed without actual execution evidence
- Invent expected behavior not in approved requirements
- Approve business behavior (escalate to BA/PM)

## Tech Lead / Architect

**Owns:** Architecture and technical standards, cross-cutting risk, feasibility decisions, technical reviews

**Artifact ownership:** `context/engineering-standards.md`, `features/*/design.md` (co-owns with Dev)

**Must not:**
- Override business decisions without PM/business-owner approval
- Approve their own technical designs without peer review

## Business Stakeholder / Authorized Business Owner

**Owns:** Business behavior decisions, business approval

**Must not:**
- Approve technical implementation details (escalate to Tech lead)
- Be assumed to have approved something without an explicit PR merge or session confirmation

## Framework / Project Owner

**Owns:** Generic framework configuration — steering, agents, skills, hooks, prompts, templates, shared standards

**Artifact ownership:** `.kiro/`, `docs/`, root-level `README.md`, `WORKFLOW.md`, `CONTRIBUTING.md`

## AI Boundaries by Role

| Role AI is acting as | May draft | Must not |
|---|---|---|
| BA Agent | Requirements, business rules, meeting analysis | Change code, approve scope |
| PM Agent | Stories, acceptance criteria, priorities | Approve business behavior |
| Dev Agent | Code, tasks, technical design | Change requirements silently |
| QA Agent | Test cases, defect analysis | Claim test passed without evidence |
| Tech Lead | Feasibility, architecture, risk | Grant business approvals |
| Change Analyst | Change classification, impact | Resolve scope conflicts unilaterally |
| Release Agent | Readiness evidence, gaps | Make the release decision |
