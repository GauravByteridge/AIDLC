# Human Approval Guide

When to ask for input, who approves what, and what it means to approve.

---

## The Principle

Do not ask for approval on every trivial action. Ask at meaningful checkpoints where a human decision changes the direction of work or commits the team to a path.

## Full Checkpoint Table

| Checkpoint | Who is asked | What they validate / decide |
|---|---|---|
| Session onboarding — participants | Session attendees | Who is present (current session only; not permanent authority) |
| Session onboarding — contributors | Project Lead | Roles, responsibilities, artifact ownership |
| File classification | File owner / BA | Description, type, destination, next workflow |
| Transcript validation | BA | Extracted intent, statements, decisions |
| Requirement review | BA | Clarity, completeness, testability |
| Business approval | Business owner / PO | Business behaviour and scope |
| Story review | PM / PO | Priority, scope, acceptance criteria |
| Technical design review | Tech Lead / Dev | Feasibility, architecture, risk |
| Implementation-plan review | Developer | Tasks and approach |
| Test design review | QA | Expected behaviour and coverage |
| Change approval | PM + Business + Tech (as needed) | Scope and impact decision |
| Commit review | Artifact owner | Diff and file changes |
| PR review | Authorized reviewer | Quality and merge decision |
| Release readiness | PM + QA + Tech Lead | Evidence and remaining gaps |
| Release approval | Authorized release owner | Release decision |

## What AI Can Do Without Asking

- Read, summarize, and cross-reference artifacts
- Draft requirements, stories, test cases, and analysis
- Check consistency and traceability
- Suggest filenames, folder destinations, and next workflows
- Review diffs and report findings
- Prepare handoff summaries

## What AI Must Stop and Ask For

- Business decisions or policy interpretations
- Approvals of any kind
- Resolution of conflicts between approved artifacts
- Significant technical risk acceptance
- Changes to any APPROVED artifact
- Deletion or replacement of any approved artifact
- Committing, pushing, merging, or releasing (default policy)

## How Approval Is Recorded

| Method | What it approves |
|---|---|
| PR merged to main | The diff — all files in the PR |
| Explicit confirmation in session | Current-session decisions only (not permanent authority unless committed) |
| CHG-ID decision record | The scope of a change |
| Contributor-register entry | A person's role and authority |

Approval is never inferred from silence, attendance, or who is currently typing.
