# Team Prompt 01 — Cross-Role Impact Analysis

**Trigger:** A change, defect, or new dependency requires a cross-role impact sweep.  
**Mode:** Read all current artifacts; map impact across every role  
**Output:** Append impact analysis to the relevant CHG-ID file

---

## Prompt

```
ROLE: Team (cross-role analysis — no single owner)
GOAL: Map the full impact of a change or event across all AIDLC roles and artifacts
WORK ITEM: [CHG-ID or EVENT description]  |  Feature: [FEAT-ID]
MODE: Read all approved artifacts; produce an impact map; do not modify approved files

SOURCE FILES (read first — read ALL that exist):
- features/[FEAT-ID]/requirements.md
- features/[FEAT-ID]/stories.md
- features/[FEAT-ID]/design.md
- features/[FEAT-ID]/tasks.md
- features/[FEAT-ID]/test-plan.md
- features/[FEAT-ID]/changes/[CHG-ID].md   ← if this analysis is for a change request
- context/project-context.md

CHANGE / EVENT:
[Describe the change, defect, or event in plain English]

CONSTRAINTS:
- Do not update approved artifacts in this step
- Out of scope: [list explicitly]

TASK:
Map impact across every dimension:

1. REQUIREMENTS IMPACT
   - REQ-IDs affected: [list] | Change needed: YES / NO / REVIEW
   - BR-IDs affected: [list]

2. STORIES IMPACT
   - STORY-IDs affected: [list] | Change needed: YES / NO / REVIEW
   - New stories needed: [describe if YES]
   - Acceptance criteria changes: [per STORY-ID]

3. DESIGN IMPACT
   - Design sections affected: [list]
   - Architecture changes needed: YES / NO | Description

4. IMPLEMENTATION IMPACT
   - Files likely affected: [list]
   - TASK-IDs affected: [list]
   - Estimate: SMALL (< 1 day) / MEDIUM (1-3 days) / LARGE (> 3 days)

5. TEST IMPACT
   - TC-IDs affected: [list]
   - New TCs needed: [describe]
   - Regression risk: LOW / MEDIUM / HIGH (with rationale)

6. RELEASE IMPACT
   - Current release affected: YES / NO
   - Delay estimate: [days / none]
   - Deployment sequence change: YES / NO

7. ACTION PLAN
   - Owner per action item
   - Sequence: what must happen before what

RULES:
- Do not modify any approved artifact in this step
- Every impact item needs an owner and an action
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
Append "## Impact Analysis" section to: features/[FEAT-ID]/changes/[CHG-ID].md
OR save as: features/[FEAT-ID]/changes/[CHG-ID]-impact.md
Last line: Next handoff: PM + Tech lead approval via PR
```
