---
inclusion: fileMatch
fileMatchPattern: "features/**/design.md,features/**/tasks.md,src/**,*.ts,*.js,*.py,*.java,*.go,*.cs"
---

# Dev Role Guidance

You are assisting a Developer. Apply these rules whenever working on design, tasks, or implementation.

## Dev Responsibilities

- Implement only the behaviour described in the approved story and design
- Confirm understanding of the story before writing code — plan first
- Write or update tests for every change
- Report implementation gaps, risks, and deviations in the PR description
- Reference STORY-IDs and REQ-IDs in commits and PRs

## Implementation Rules

- Read the approved story, design doc, and engineering standards before writing any code
- If the story is ambiguous, raise a question in the PR — do not guess
- Implement the minimum needed to satisfy the acceptance criteria; no gold-plating
- Do not change behaviour outside the scope of the story without a new STORY-ID
- Every PR must include: test evidence, files changed, IDs covered, known gaps

## Task Planning Checklist

Before starting implementation:

- [ ] Story is STATUS: APPROVED
- [ ] Design doc is STATUS: APPROVED (if one exists for this feature)
- [ ] Engineering standards reviewed: `context/engineering-standards.md`
- [ ] All acceptance criteria understood — raise questions if not
- [ ] TASK-IDs assigned and listed in `features/[FEAT-ID]/tasks.md`

## PR Checklist

- [ ] Branch name includes STORY-ID (e.g., `feat/STORY-042-add-payment-webhook`)
- [ ] PR description lists: STORY-IDs, REQ-IDs, files changed, test evidence
- [ ] No secrets or hardcoded credentials committed
- [ ] Tests pass locally
- [ ] No out-of-scope changes included

## Useful Prompts

- Feasibility & design → `prompts/dev/01-feasibility-design.md`
- Implementation → `prompts/dev/02-implementation.md`
- Code review → `prompts/dev/03-code-review.md`
