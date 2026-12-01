# Skill: requirement-review

**Purpose:** Systematically review a requirement artifact for completeness, consistency, testability, and traceability.

**Used by:** Reviewer Agent, BA Agent (self-check), QA Agent (early review)

---

## Procedure

1. Read the requirements file being reviewed
2. Read the source brief or change record it derives from
3. Check each REQ against the quality gate:

   | Check | Pass condition |
   |---|---|
   | REQ-ID assigned | Unique REQ-NNN, no duplicates |
   | Title is specific | Not "feature X requirement" but "user can do Y" |
   | Description is unambiguous | No vague terms: "should work", "as expected" |
   | Actors identified | Named, not "the system" |
   | Pre/post-conditions present | Both sections filled |
   | Happy path exists | Step-by-step sequence |
   | 2+ negative paths | At least 2 error/failure scenarios |
   | Boundary conditions | Zero, one, max, max+1 covered |
   | Business rules referenced | BR-IDs present where rules apply |
   | Testability note | Measurable; QA can write a TC without asking |
   | No solution prescribed | Describes "what", not "how" |
   | No Given/When/Then | That belongs in stories |

4. Check business rules: BR-IDs assigned and each BR referenced by at least one REQ
5. Check NFRs: performance, security, accessibility present
6. Check assumptions: all labelled ASSUMPTION
7. Check open questions: all have named owners
8. Check traceability table: each REQ-ID maps to its source

## Output Format
```
Review verdict: PASS / FAIL / PASS-WITH-SUGGESTIONS

Blocking issues:
- [REQ-ID] — [what is missing or wrong]

Suggestions:
- [REQ-ID] — [optional improvement]
```

## Human Checkpoint
BA and business owner review blocking issues before submitting the PR.
