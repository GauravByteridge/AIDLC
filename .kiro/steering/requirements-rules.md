---
inclusion: fileMatch
fileMatchPattern: "features/**/requirements.md,features/**/brief.md,artifacts/requirements/**"
---

# Requirements Rules

## ID Standards

- Format: `REQ-NNN` (3-digit minimum, zero-padded: REQ-001, REQ-042)
- Business rules: `BR-NNN`
- IDs are assigned sequentially per feature and are permanent once assigned
- Never renumber, recycle, or reuse an ID
- Retired requirements keep their ID with `STATUS: SUPERSEDED`

## Required Fields Per Requirement

Every requirement must include:

| Field | Rule |
|---|---|
| ID | Unique REQ-ID |
| Title | Short, imperative, specific |
| Description | Clear, unambiguous statement of required behaviour |
| Actors | Who performs and who is affected |
| Pre-conditions | What must be true before this applies |
| Post-conditions | What is true after success |
| Happy path | Step-by-step success sequence |
| Negative paths | At least 2 error/failure scenarios |
| Boundary conditions | Edge values (zero, one, max, max+1) |
| Business rules | Referenced BR-IDs |
| Testability note | How QA will verify (measurable, not vague) |

## Requirement Lifecycle

```
DRAFT → IN-REVIEW → APPROVED → (SUPERSEDED if replaced)
```

An APPROVED requirement can only be changed through the change management workflow with a CHG-ID.

## Traceability Requirements

- Every requirement traces to its source (brief section or CHG-ID)
- Every story traces to at least one REQ-ID
- Every test case traces to at least one REQ-ID
- Broken traceability links must be flagged and repaired before PR approval

## Quality Bars

A requirement fails quality if:
- It is untestable ("should work well", "performs acceptably", "looks good")
- It combines multiple independent behaviours in one statement — split it
- It contradicts another approved requirement — flag as conflict
- It duplicates an existing requirement — link or merge
- It is missing a negative path — draft one
- It contains a solution ("use a dropdown") rather than a goal ("allow the user to select")

## What AI Must Not Do

- Write acceptance criteria in Given/When/Then (that is PM's job)
- Invent business rules not stated in source material
- Mark a requirement APPROVED
- Silently modify an approved requirement — always flag and raise a change record
- Assign duplicate IDs
