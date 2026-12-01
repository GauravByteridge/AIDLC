# Skill: code-review

**Purpose:** Review a PR diff for correctness, design conformance, quality, and security. Report findings — never approve on behalf of a human.

**Used by:** Reviewer Agent, Dev Agent (self-review)

---

## Procedure

1. Read approved story and acceptance criteria
2. Read approved design
3. Read the full PR diff
4. Review across five dimensions:

**1. Correctness** — Does the code satisfy all acceptance criteria?
   - For each AC: COVERED / PARTIALLY / NOT COVERED
   - Are there requirement edge cases not tested?

**2. Design conformance** — Does implementation match the approved design?
   - API shape matches design.md?
   - Data model changes match design.md?
   - Deviations: list and assess whether acceptable

**3. Code quality**
   - Obvious bugs or logic errors?
   - Error handling complete and consistent?
   - Security: injection, auth bypass, insecure storage?
   - Accessibility issues in UI code?
   - Performance: N+1 queries, unbounded loops, missing indexes?

**4. Tests**
   - Unit tests for new logic?
   - Main AC flow integration-tested?
   - At least one error path tested?
   - Tests actually assert correct behaviour (not just run without error)?

**5. Repo hygiene**
   - Secrets, PII, hardcoded credentials?
   - Debug code, commented-out blocks, stray TODOs?
   - PR description complete (IDs, evidence, known gaps)?

## Output Format
```
Verdict: APPROVE / REQUEST CHANGES / COMMENT
Blocking issues: [list, or "none"]
Suggestions: [list, or "none"]
Observations: [list, or "none"]
```

## Human Checkpoint
Human reviewer reads the report, makes their own judgment, and approves or requests changes in GitHub.
