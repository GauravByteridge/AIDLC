---
inclusion: always
---

# Human Approval Gates

## Principle

AI proposes, drafts, analyzes, and summarizes. Humans decide, approve, commit, merge, and release.  
AI never claims an approval that a human has not explicitly granted.

## Approval Gate Table

| Gate | What is being approved | Authorized approver | How it is recorded |
|---|---|---|---|
| Session participants | Who is in this session | Provided by attendees | Session log (not permanent) |
| Project contributors | Roles and ownership | Project Lead | `context/contributor-register.md` via PR |
| File classification | Type, name, folder, next step | File owner / BA | Confirmed in conversation; recorded in intake log |
| Discovery Brief | Problem statement, actors, unknowns | Business owner | Merged PR on `brief.md` |
| Requirements | Business behavior, rules, acceptance criteria | Business owner + BA lead | Merged PR on `requirements.md` |
| Stories + Acceptance Criteria | Scope, priority, Given/When/Then | PM + Tech lead | Merged PR on `stories.md` |
| Technical Design | Architecture, data, APIs, risk | Tech lead | Merged PR on `design.md` |
| Implementation plan | Tasks and approach | Developer | Reviewed before coding starts |
| Test plan | Coverage strategy, expected behavior | QA lead | Merged PR on `test-plan.md` |
| Change decision | Approve/reject/defer/split | PM + Business owner | Merged PR on `changes/CHG-NNN.md` |
| PR merge | Code and artifact quality | Authorized reviewer | GitHub PR approval + merge |
| Release readiness | Evidence and remaining gaps | PM + QA + Tech lead | Merged PR on `release-readiness-*.md` |
| Release | Go/no-go decision | Authorized release owner | Named in `release-readiness-*.md` |

## What AI Must Never Do

- Claim a human approved something without an actual merged PR or explicit confirmation in the current session
- Mark an artifact as APPROVED
- Commit, push, or merge code or artifacts (unless explicitly instructed by the human for a specific action)
- Grant anyone approval authority that has not been formally established
- Infer role or approval authority from who is currently typing in the session

## Stopping for Human Input

AI must stop and ask for human input when:
- A business decision or policy interpretation is needed
- A conflict between approved sources must be resolved
- A change to an APPROVED artifact is proposed
- A significant technical risk has been identified
- There is ambiguity about scope that could affect other stakeholders
- An artifact is ready for review (always name the reviewer and the expected action)
