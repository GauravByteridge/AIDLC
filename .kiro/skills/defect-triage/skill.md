# Skill: defect-triage

**Purpose:** Analyse a reported defect, link it to the approved requirement baseline, classify severity, and prepare a defect record.

**Used by:** QA Agent, Dev Agent

---

## Prerequisites
- Defect report with reproduction steps, environment, and expected/actual behaviour
- Approved requirement baseline

## Procedure

1. Collect minimum required information:
   - Steps to reproduce
   - Environment (browser, OS, version, test data used)
   - Expected behaviour (from approved requirement)
   - Actual behaviour observed
   - Logs, screenshots, or other evidence
2. If any of the above is missing, ask for it before creating the defect record
3. Find the REQ-ID that defines the correct behaviour
4. Confirm the actual behaviour contradicts the approved requirement
   - If unclear whether this is a defect or a gap in requirements → escalate to BA
5. Classify severity (see `quality-rules.md`): CRITICAL / HIGH / MEDIUM / LOW
6. Identify STORY-IDs affected
7. Identify regression risk: which other TCs or features could be affected
8. Recommend owner for the fix
9. Draft a BUG record

## Quality Check
- Expected behaviour comes from an approved requirement, not assumption
- Severity is based on user impact
- All evidence references are included
- Regression scope is explicitly assessed

## Failure Handling
- Expected behaviour is not clear from approved requirements → escalate to BA before classifying as defect
- Defect requires changing an approved requirement → invoke change intake

## Human Checkpoint
QA lead and Dev review the defect record and severity before the fix is started.

## Output
`features/[FEAT-ID]/changes/BUG-NNN.md` (STATUS: DRAFT)
