# QA Prompt 02 — Test Result Analysis

**Trigger:** Test execution is complete. Need a structured result report and release recommendation.  
**Mode:** Analyse results; produce report with release recommendation  
**Output file:** `features/[FEAT-ID]/test-results-[date].md`

---

## Prompt

```
ROLE: QA Engineer
GOAL: Analyse test execution results and produce a release recommendation
WORK ITEM: [FEAT-ID] — [feature name]  |  Test run date: [YYYY-MM-DD]
MODE: Analyse results — do not modify the test plan; create a new results file

SOURCE FILES (read first):
- features/[FEAT-ID]/test-plan.md      ← approved test plan
- features/[FEAT-ID]/stories.md        ← acceptance criteria
- features/[FEAT-ID]/requirements.md

TEST RESULTS INPUT:
[Paste test execution output, CI results, or describe each TC result here]

CONSTRAINTS:
- Never claim a TC passed without actual execution evidence
- Do not adjust expected results to match actual results
- Out of scope: [list explicitly]

TASK:
1. For every TC-ID in the approved test plan, record:
   - TC-ID | Status: PASS / FAIL / BLOCKED / NOT-RUN | Evidence (log line, screenshot ref)
   - For FAIL: actual result vs expected result; REQ-ID of the violated behaviour
   - For BLOCKED: blocker description and owner
   - For NOT-RUN: reason (time / environment / dependency)

2. Coverage summary:
   - Total TCs: N | PASS: N | FAIL: N | BLOCKED: N | NOT-RUN: N
   - Acceptance criteria coverage: X of Y STORY criteria fully covered

3. Defects raised:
   - Defect-ID (use CHG-ID format: CHG-NNN) | TC-ID | REQ-ID | Severity: CRITICAL/HIGH/MEDIUM/LOW
   - Description: steps to reproduce; actual vs expected

4. Gaps:
   - Requirements or acceptance criteria with zero TC coverage (if any)
   - Scenarios that could not be tested due to environment or data constraints

5. Release Recommendation (choose ONE):
   - GO: all MUST-story criteria pass; no CRITICAL or HIGH defects open
   - NO-GO: reasons listed; list what must be fixed before release
   - CONDITIONAL-GO: list conditions; named owner for each condition

RULES:
- Release recommendation must be explicit and justified
- Do not say GO if any MUST-story acceptance criterion is FAIL or NOT-RUN
- Defect severity must match impact to the user, not impact to the team
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
File: features/[FEAT-ID]/test-results-[YYYY-MM-DD].md
First line: STATUS: DRAFT
Last line: Next handoff: PM + QA lead review via PR → PM release decision
```

---

## Release Recommendation Reference

| Recommendation | Condition |
|---|---|
| GO | All MUST criteria PASS, zero CRITICAL/HIGH defects |
| CONDITIONAL-GO | SHOULD/COULD criteria fail; MUST criteria pass; defects have mitigations |
| NO-GO | Any MUST criterion FAIL or any CRITICAL defect open |
