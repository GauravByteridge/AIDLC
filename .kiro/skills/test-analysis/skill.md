# Skill: test-analysis

**Purpose:** Analyse actual test execution results against the approved test plan and produce a release recommendation.

**Used by:** QA Agent

---

## Prerequisites
- Approved test plan
- Actual test execution evidence (output, logs, screenshots)

## Procedure

1. For every TC-ID in the approved test plan, record:
   - Status: PASS / FAIL / BLOCKED / NOT-RUN
   - Evidence: log output, screenshot reference, CI link
   - For FAIL: actual result vs expected result; REQ-ID of violated behaviour
   - For BLOCKED: blocker description and owner
   - For NOT-RUN: reason (time, environment, data, dependency)
2. Write a coverage summary: total TCs / PASS / FAIL / BLOCKED / NOT-RUN
3. Classify failures:
   - Code issue (bug in implementation)
   - Test issue (TC expectation was wrong — escalate to QA lead)
   - Environment issue (infra problem — owner: DevOps)
   - Unclear — do not hide; report as UNCLEAR with evidence
4. Raise defect records for confirmed code failures (invoke `defect-triage`)
5. Identify gaps: requirements or ACs with zero TC coverage
6. Produce release recommendation: GO / NO-GO / CONDITIONAL-GO (see quality-rules.md)

## Rules
- Never claim a TC passed without actual execution evidence
- Never adjust expected results to match actual results
- Do not conceal failures — report clearly even if fix seems simple
- Defect severity is based on user impact

## Human Checkpoint
PM + QA lead review before merging the results artifact.

## Output
`features/[FEAT-ID]/test-results-[YYYY-MM-DD].md` (STATUS: DRAFT)
