# QA Prompt 01 — Test Design

**Trigger:** Stories and requirements are STATUS: APPROVED. QA is drafting the test plan.  
**Mode:** Draft test cases traced to REQ-IDs and STORY-IDs  
**Output file:** `features/[FEAT-ID]/test-plan.md`

---

## Prompt

```
ROLE: QA Engineer
GOAL: Draft a complete test plan covering all approved stories and requirements
WORK ITEM: [FEAT-ID] — [feature name]
MODE: Draft — read approved stories and requirements; create test plan file

SOURCE FILES (read first, in order):
- features/[FEAT-ID]/stories.md        ← must be STATUS: APPROVED
- features/[FEAT-ID]/requirements.md   ← must be STATUS: APPROVED
- features/[FEAT-ID]/design.md         ← if exists and approved
- context/project-context.md

CONSTRAINTS:
- Every TC must derive from an approved requirement or acceptance criterion
- Do not test behaviour not described in approved documents
- Out of scope: [list explicitly]

TASK:
1. Flag any acceptance criterion that is ambiguous or untestable BEFORE writing TCs
   — raise these to PM/BA as open questions, not assumptions

2. For each STORY-ID and its acceptance criteria, write test cases:
   - TC-ID, title, STORY-ID, REQ-ID
   - Type: POSITIVE / NEGATIVE / BOUNDARY / INTEGRATION / REGRESSION
   - Pre-conditions
   - Test steps (numbered)
   - Expected result
   - Notes (environment, test data needed)

3. Coverage matrix:
   - Happy path: at least 1 TC per story
   - Negative paths: at least 2 per story
   - Boundary values: zero, one, max, max+1 for all numeric/length inputs
   - Integration failures: external system down, timeout, duplicate response
   - Regression: list existing TCs that must still pass

4. Test environment and data requirements

5. Traceability table: TC-ID → STORY-ID → REQ-ID

RULES:
- Never invent expected behaviour — derive it only from approved documents
- Never claim a test passed without actual execution evidence
- Unclear acceptance criteria = open question, not a guess
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
File: features/[FEAT-ID]/test-plan.md
First line: STATUS: DRAFT
Last line: Next handoff: QA lead review via PR → Dev to implement → QA to execute
```

---

## Reviewer Checklist

- [ ] Every TC traces to a STORY-ID and REQ-ID
- [ ] Happy path covered for every story
- [ ] At least 2 negative paths per story
- [ ] Boundary values covered
- [ ] Integration failure scenarios covered
- [ ] No TC tests behaviour not in approved documents
- [ ] Ambiguous criteria flagged as open questions
- [ ] Status is DRAFT
