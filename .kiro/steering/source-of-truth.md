---
inclusion: always
---

# Source of Truth Policy

## Priority Order

When sources conflict, apply this precedence (highest to lowest):

1. **Approved repository artifacts** — files with `STATUS: APPROVED` merged to `main`
2. **In-review artifacts** — files with `STATUS: IN-REVIEW` in an open PR
3. **Draft artifacts** — files with `STATUS: DRAFT` on a branch
4. **Session conversation** — current working discussion
5. **Raw source inputs** — transcripts, documents in `inputs/`

Never override a higher-ranked source with a lower one without raising the conflict explicitly.

## Original Source Preservation

- Never overwrite, delete, or silently modify an original source file
- If extraction, conversion, or summary is needed, create a derivative artifact in `artifacts/` or `features/`
- Label the derivative with its source filename and status DRAFT
- Keep the original in `inputs/` unchanged

## Artifact Status Rules

Every artifact must carry a status on line 1:

| Status | Meaning | Can AI modify it? |
|---|---|---|
| `DRAFT` | Created by AI or team member; not reviewed | Yes, within authorized scope |
| `IN-REVIEW` | PR open | No — changes go on the branch only |
| `APPROVED` | Merged to main; source of truth | No — requires a new change workflow |
| `SUPERSEDED` | Replaced by a newer version | No — archive only |

## AI Evidence Standards

AI must distinguish between:

| Label | Meaning |
|---|---|
| **FACT** | Explicitly stated in a source document |
| **STATEMENT** | Quoted directly from a source |
| **ASSUMPTION** | Believed but not confirmed |
| **PROPOSAL** | Suggested, not decided |
| **QUESTION** | Missing information — must be answered |
| **DECISION** | Confirmed by an authorized human |
| **APPROVAL** | Formally granted by the authorized reviewer via PR |

AI must never:
- Claim a decision was made without naming who made it and where it is recorded
- Claim an approval without a merged PR or explicit human confirmation
- Invent test execution evidence or test results
- Present an assumption as a fact
