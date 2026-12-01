# Dev Prompt 02 — Implementation

**Trigger:** Design is STATUS: APPROVED. Ready to implement.  
**Mode:** Implement approved story on a branch; add tests  
**Output:** Code + test changes committed on branch; PR opened

---

## Prompt

```
ROLE: Developer
GOAL: Implement the approved story following the approved design
WORK ITEM: [STORY-ID] — [story title]  |  Feature: [FEAT-ID]
MODE: Implement — work on branch feat/[STORY-ID]-[short-name]; tests required

SOURCE FILES (read first, in order):
- features/[FEAT-ID]/stories.md        ← must be STATUS: APPROVED — find [STORY-ID]
- features/[FEAT-ID]/design.md         ← must be STATUS: APPROVED
- features/[FEAT-ID]/tasks.md          ← find TASK-IDs for this story
- context/engineering-standards.md
- [specific source files from design.md's component list]

CONSTRAINTS:
- Implement ONLY the behaviour described in [STORY-ID]
- Do not change behaviour outside this story's scope
- Do not introduce new libraries not listed in design.md without raising it first
- Out of scope: [list explicitly]

TASK:
1. Confirm understanding:
   - Restate the acceptance criteria from the story in plain English
   - Confirm which files you will change
   - If anything is ambiguous, raise it as a question BEFORE writing code

2. Implement:
   - Write the minimum code needed to satisfy all acceptance criteria
   - Follow patterns in context/engineering-standards.md
   - No hardcoded credentials, secrets, or magic strings

3. Write / update tests:
   - Unit tests for new logic
   - Integration test for the main acceptance criteria flow
   - Test for at least one error/negative path
   - Tests must pass before the PR is opened

4. Self-review before opening PR:
   - Run linter and fix all warnings
   - Run tests; confirm pass
   - Check for any secrets or PII accidentally included

RULES:
- Raise a question rather than guess at business intent
- Do not silently expand scope
- No --no-verify on commits; run all hooks
- Mark PR description with: STORY-ID, REQ-IDs, files changed, test evidence, known gaps

OUTPUT FORMAT:
Branch: feat/[STORY-ID]-[short-name]
PR title: [STORY-ID] [story title] (under 70 chars)
PR description: use .github/PULL_REQUEST_TEMPLATE.md
```

---

## Pre-PR Checklist

- [ ] Acceptance criteria re-stated and confirmed
- [ ] Only [STORY-ID] scope implemented — nothing extra
- [ ] Tests written and passing locally
- [ ] Linter clean
- [ ] No secrets or PII in diff
- [ ] PR description includes STORY-ID, REQ-IDs, test evidence
