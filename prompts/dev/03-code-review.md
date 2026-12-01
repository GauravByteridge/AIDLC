# Dev Prompt 03 — Code Review

**Trigger:** A PR is open and needs a structured review.  
**Mode:** Review only — do not commit changes  
**Output:** Review comment posted on the PR

---

## Prompt

```
ROLE: Developer Reviewer
GOAL: Review this PR against the approved story and design; report findings
WORK ITEM: PR for [STORY-ID] — [story title]
MODE: Review only — read the diff and source; do not write or modify code

SOURCE FILES (read first):
- features/[FEAT-ID]/stories.md        ← find [STORY-ID]; read acceptance criteria
- features/[FEAT-ID]/design.md         ← check implementation matches design
- context/engineering-standards.md
- The PR diff (all changed files)

CONSTRAINTS:
- Do not approve the PR in this prompt — a human reviewer must approve
- Out of scope: [list any areas not to review — e.g., "do not review unrelated legacy code"]

TASK:
Review across these dimensions:

1. CORRECTNESS — Does the code satisfy all acceptance criteria in the story?
   - For each acceptance criterion: COVERED / PARTIALLY / NOT COVERED
   - Are there edge cases from the requirements that are not tested?

2. DESIGN CONFORMANCE — Does the implementation match the approved design?
   - API shape matches design.md?
   - Data model changes match design.md?
   - Components used as designed?
   - Deviations: list them and whether they are acceptable

3. CODE QUALITY
   - Are there obvious bugs or logic errors?
   - Is error handling consistent and complete?
   - Are there any security concerns: injection, auth bypass, insecure storage?
   - Are there any accessibility issues in UI code?
   - Performance: any N+1 queries, missing indexes, unbounded loops?

4. TESTS
   - Are unit tests present for new logic?
   - Is the main acceptance-criteria flow integration-tested?
   - Is at least one error/negative path tested?
   - Do tests actually assert the right behaviour (not just run without error)?

5. REPO HYGIENE
   - Any secrets, PII, or hardcoded credentials?
   - Any debug code, commented-out blocks, or TODO left in?
   - PR description complete (IDs, evidence, known gaps)?

RULES:
- Distinguish: BLOCKING issue (must fix before merge) vs SUGGESTION (optional improvement)
- Do not request changes beyond the story's scope
- Do not approve; report findings only

OUTPUT FORMAT:
Verdict: APPROVE / REQUEST CHANGES / COMMENT
Blocking issues: [list, or "none"]
Suggestions: [list, or "none"]
```

---

## Reviewer Decision Guide

| Verdict | Meaning |
|---|---|
| APPROVE | No blocking issues; story acceptance criteria fully covered |
| REQUEST CHANGES | At least one blocking issue — must be resolved before merge |
| COMMENT | No blocking issues but observations worth noting |
