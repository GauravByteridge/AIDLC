# Skill: implementation

**Purpose:** Implement approved scope, write tests, run checks, and prepare for PR.

**Used by:** Dev Agent

---

## Prerequisites
- Story STATUS: APPROVED
- Design STATUS: APPROVED
- Developer has reviewed the plan with Tech lead

## Procedure

1. Confirm understanding — restate acceptance criteria in plain English before coding
2. If any criterion is ambiguous, raise a question before writing code
3. Implement the minimum code needed to satisfy all acceptance criteria:
   - Follow `context/engineering-standards.md`
   - No hardcoded secrets, tokens, or credentials
   - No out-of-scope changes
4. Write tests:
   - Unit tests for new logic
   - Integration test for the main acceptance criteria flow
   - At least one error/negative path test
5. Run all tests locally — confirm passing
6. Run linter — fix all warnings
7. Self-review the diff:
   - Any secrets or PII accidentally included?
   - Any debug code, commented-out blocks, or TODOs left in?
   - Is scope strictly within the approved story?
8. Report files changed and test evidence to the human developer
9. Human developer reviews and commits; opens PR

## Rules
- If implementation requires changing business behaviour → stop; invoke Change Intake first
- Do not use `--no-verify` on commits
- Do not merge own PR

## Human Checkpoint
Developer reviews the diff and test evidence before committing. A separate reviewer approves the PR.

## Output
Branch with code changes; `features/[FEAT-ID]/tasks.md` updated with task statuses; PR ready
