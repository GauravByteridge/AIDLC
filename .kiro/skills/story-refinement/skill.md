# Skill: story-refinement

**Purpose:** Decompose approved requirements into well-formed, prioritised, traceable user stories with measurable acceptance criteria.

**Used by:** PM Agent

---

## Prerequisites
Requirements STATUS: APPROVED

## Procedure

1. Read approved requirements, brief, and project context
2. Define IN-SCOPE and OUT-OF-SCOPE sections explicitly
3. For each story:
   - Assign stable STORY-ID (sequential per feature)
   - Write: "As a [actor], I want [goal], so that [benefit]"
   - Set MoSCoW priority: MUST / SHOULD / COULD / WON'T
   - Write one-sentence priority rationale
   - List dependencies on other STORY-IDs or external systems
   - Write at least 2 Given/When/Then acceptance criteria:
     - At least 1 success scenario
     - At least 1 failure/error scenario
   - Write a Definition of Done checklist
4. Flag any requirement that cannot form a testable story → escalate to BA
5. Flag stories too large to deliver in one sprint → propose vertical slice breakdown
6. Write traceability table: STORY-ID → REQ-ID(s)

## Quality Check
- Every story traces to at least one REQ-ID
- Every criterion is independently verifiable by QA without follow-up questions
- No story adds scope beyond approved requirements
- MoSCoW priority has a rationale
- Dependencies are explicit

## Failure Handling
- Ambiguous acceptance criterion → raise as open question to BA/PM; do not guess
- Story depends on unapproved external system → flag as dependency; do not assume availability

## Human Checkpoint
Tech lead reviews feasibility; BA verifies intent alignment; PM submits PR.

## Output
`features/[FEAT-ID]/stories.md` (STATUS: DRAFT)
