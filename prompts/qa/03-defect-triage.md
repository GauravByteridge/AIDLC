# QA Prompt 03 — Defect Triage (P13)

**Trigger:** A defect has been reported and needs a structured record.  
**Mode:** Analyse and draft defect record  
**Output:** `features/[FEAT-ID]/changes/BUG-NNN.md`

---

## Prompt

```
ROLE: QA Engineer
GOAL: Analyse a reported defect, link it to the approved requirement baseline, classify severity
WORK ITEM: BUG-NNN — [short description]  |  Feature: [FEAT-ID]
MODE: Draft defect record — do not modify code or other artifacts

SOURCE FILES (read first):
- features/[FEAT-ID]/requirements.md   ← find the REQ-ID that defines correct behaviour
- features/[FEAT-ID]/stories.md
- features/[FEAT-ID]/test-plan.md      ← find the TC-ID if one covers this scenario

DEFECT REPORT:
Steps to reproduce:
1. [Step 1]
2. [Step 2]

Environment: [browser/OS/version/test data]

Expected behaviour: [from which REQ-ID or acceptance criterion]
Actual behaviour: [what actually happened]

Evidence: [log snippet / screenshot reference]

CONSTRAINTS:
- Expected behaviour must come from an approved requirement, not assumption
- Do not classify as a defect if the expected behaviour is not in an approved requirement
  (that would be a gap — invoke Change Intake instead)
- Out of scope: [list explicitly]

TASK:
1. Find the REQ-ID that defines the correct behaviour
2. Confirm actual behaviour contradicts the approved requirement
   - If unclear: escalate to BA before classifying
3. Classify severity (see quality-rules.md): CRITICAL / HIGH / MEDIUM / LOW
4. Identify STORY-IDs affected
5. Identify TC-ID if the scenario was (or should have been) covered
6. Assess regression risk: which other features or TCs could be affected?
7. Recommend owner for the fix
8. Draft the BUG record

RULES:
- Severity is based on user impact, not team impact
- Do not claim a defect is fixed without actual test evidence
- If the expected behaviour is not in any approved requirement → not a defect; invoke Change Intake
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
File: features/[FEAT-ID]/changes/BUG-NNN.md
First line: STATUS: DRAFT
Last line: Next handoff: QA lead + Dev review; fix owner assigned
```

---

## BUG Record Template

```markdown
STATUS: DRAFT

# BUG-NNN — [Short Title]

**Feature:** FEAT-NNN  
**Date:** YYYY-MM-DD  
**Reported by:** [Name / role]  
**Severity:** CRITICAL / HIGH / MEDIUM / LOW  

## Description
[What is wrong — actual vs expected]

## Steps to Reproduce
1. 
2. 

## Expected Behaviour
[Quote from REQ-ID or TC-ID]
**REQ-ID:** REQ-NNN

## Actual Behaviour
[What happened]

## Evidence
[Log snippet / screenshot reference]

## Impact
**STORY-IDs affected:** STORY-NNN  
**TC-IDs affected:** TC-NNN  
**Regression risk:** LOW / MEDIUM / HIGH — [rationale]

## Fix Owner
[Name / role]

Next handoff: QA lead + Dev review; fix owner assigned
```
