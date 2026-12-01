# BA Prompt 03 — Scenario Expansion

**Trigger:** Requirements exist but need deeper edge-case, boundary, or exception coverage.  
**Mode:** Additive only — do not change approved requirement text  
**Output:** Append to `features/[FEAT-ID]/requirements.md` or create `features/[FEAT-ID]/scenarios.md`

---

## Prompt

```
ROLE: Business Analyst
GOAL: Expand scenario coverage for specific requirements without changing approved text
WORK ITEM: [FEAT-ID] — [feature name]
MODE: Additive — read existing requirements; append new scenarios only

SOURCE FILES (read first):
- features/[FEAT-ID]/requirements.md
- context/project-context.md
- context/glossary.md

FOCUS:
Target: [specific REQ-ID(s) OR "all requirements in the file"]
Gap identified: [describe what is missing — e.g., "concurrent users not covered", "payment gateway timeout not covered"]

CONSTRAINTS:
- Do not alter the description of any existing REQ
- New scenarios must trace back to an existing REQ-ID
- Out of scope: [list explicitly]

TASK:
For each identified requirement, enumerate additional scenarios across:
1. Negative paths not yet covered
2. Boundary values and off-by-one cases (zero, one, max, max+1)
3. Concurrent or race-condition scenarios (if applicable)
4. Integration failure scenarios: external system down, timeout, partial response, duplicate response
5. User-permission edge cases
6. Data-integrity edge cases: nulls, empty strings, special characters, large payloads

For each new scenario write:
- ID: REQ-NNN-S-NN
- Parent REQ-ID
- Description
- Pre-condition
- Action
- Expected outcome (must be verifiable)
- If this scenario reveals a gap in the original requirement: flag as ⚠ OPEN QUESTION

RULES:
- New scenarios are additive; they do not change existing approved requirement text
- Every scenario must have a verifiable expected outcome — no vague language
- Flag contradictions as open questions — do not resolve them silently
- Mark new content STATUS: DRAFT

OUTPUT FORMAT:
Append to features/[FEAT-ID]/requirements.md under "## Additional Scenarios"
OR save separately as: features/[FEAT-ID]/scenarios.md
First line: STATUS: DRAFT
Last line: Next handoff: Business owner → QA for test design
```

---

## Reviewer Checklist

- [ ] All new scenarios have parent REQ-IDs
- [ ] Boundary values covered (zero, one, max, max+1)
- [ ] External-dependency failures covered
- [ ] No existing approved text was modified
- [ ] Contradictions flagged as open questions
- [ ] Status is DRAFT
