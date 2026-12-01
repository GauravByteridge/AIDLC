# Skill: test-design

**Purpose:** Design a traceable, comprehensive test plan from approved requirements and stories.

**Used by:** QA Agent

---

## Prerequisites
- Requirements STATUS: APPROVED
- Stories STATUS: APPROVED

## Procedure

1. Read approved requirements and stories first
2. Flag any acceptance criterion that is ambiguous or untestable BEFORE writing TCs → raise to PM/BA
3. For each story and its acceptance criteria, write test cases covering:
   - **POSITIVE** — happy path; at least 1 per story
   - **NEGATIVE** — error/rejection paths; at least 2 per story
   - **BOUNDARY** — zero, one, max, max+1 for all numeric/length inputs
   - **INTEGRATION** — external system down, timeout, duplicate response, partial response
   - **REGRESSION** — existing TCs that must still pass
   - **SECURITY** — applicable where req involves auth, data access, sensitive data
4. For each TC write:
   - TC-ID, title, STORY-ID, REQ-ID, type, priority
   - Pre-conditions
   - Numbered test steps
   - Expected result (measurable; not vague)
   - Notes: environment, test data needed
5. Write a coverage matrix: TC-ID → STORY-ID → REQ-ID
6. List test environment and data requirements
7. List regression scope

## Quality Check
- Every TC traces to a STORY-ID and REQ-ID
- No TC tests behaviour not in approved requirements
- Boundary values: zero, one, max, max+1 all covered
- Integration failures covered
- Expected results are measurable

## Failure Handling
- Acceptance criterion is ambiguous → raise open question before writing the TC
- Test data needs production data → use synthetic/masked data; never commit real data

## Human Checkpoint
QA lead reviews before submitting PR.

## Output
`features/[FEAT-ID]/test-plan.md` (STATUS: DRAFT)
