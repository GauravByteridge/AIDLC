# BA Prompt 05 — Requirement Review (P04)

**Trigger:** A requirements file is DRAFT and ready for quality check before human review.  
**Mode:** Review only — do not modify the requirements file  
**Primary users:** BA, PM, QA  
**Output:** Review report (in-session or saved as a comment on the PR)

---

## Prompt

```
ROLE: Reviewer (BA / PM / QA perspective)
GOAL: Identify gaps, ambiguity, conflicts, and testability issues in a requirements draft
WORK ITEM: [FEAT-ID] — [feature name]
MODE: Review only — read and analyse; do not modify the requirements file

SOURCE FILES (read first):
- features/[FEAT-ID]/requirements.md   ← the draft being reviewed
- features/[FEAT-ID]/brief.md          ← the approved source
- context/project-context.md
- context/glossary.md

TASK:
Review each requirement across these dimensions:

1. COMPLETENESS
   - Does every REQ have all required fields (ID, description, actors, pre/post-conditions,
     happy path, 2+ negative paths, boundary conditions, business rules, testability note)?
   - Are all business rules assigned BR-IDs?
   - Is there an NFR section?
   - Are all assumptions labelled ASSUMPTION?
   - Do all open questions have named owners?

2. CLARITY AND CONSISTENCY
   - Any vague language ("should work", "performs well", "looks good")?
   - Any contradiction between requirements?
   - Any duplicate requirement (same behaviour described twice)?
   - Any requirement that combines multiple independent behaviours?

3. SCOPE
   - Does any requirement go beyond the approved discovery brief?
   - Any requirement that prescribes a solution ("use a dropdown") rather than a goal?

4. TESTABILITY
   - Can QA write a test case for each requirement without asking follow-up questions?
   - Any requirement whose expected outcome is not measurable?

5. TRACEABILITY
   - Is there a traceability table at the bottom?
   - Does every REQ-ID map to its source?

RULES:
- Distinguish BLOCKING issues (must fix before PR) from SUGGESTIONS
- Do not modify the requirements file — report only
- Do not invent missing information — flag gaps as open questions

OUTPUT FORMAT:
Verdict: PASS / FAIL / PASS-WITH-SUGGESTIONS

Blocking issues:
- [REQ-ID] — [description of issue]

Suggestions:
- [REQ-ID] — [optional improvement]

HUMAN CHECKPOINT:
BA addresses blocking issues before submitting the PR.
```
