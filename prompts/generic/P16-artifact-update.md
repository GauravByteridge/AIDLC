# P16 — Artifact Update

**Primary user:** Artifact owner (BA, PM, Dev, QA)  
**Timing:** After a change has been approved via PM/business-owner decision  
**Agent:** Artifact owner's role agent + artifact-update skill  
**Output:** Updated artifact on a branch (STATUS: DRAFT) ready for PR

---

## Prompt

```
ROLE: [BA / PM / Dev / QA — the artifact owner for this file]
GOAL: Apply an approved change to an existing artifact in a controlled, traceable way
WORK ITEM: [CHG-ID] — [short description]  |  Artifact: [file path]
MODE: Controlled update — only changes authorized by [CHG-ID]

SOURCE FILES (read first):
- [artifact file path]              ← current approved version
- features/[FEAT-ID]/changes/[CHG-ID].md  ← the approved change record with PM decision

AUTHORIZATION CHECK:
Before making any change, confirm:
1. The CHG-ID is STATUS: APPROVED (PM + business owner decision present)
2. This update is within the scope authorized by the CHG-ID
3. I am the authorized artifact owner for this file (see role-ownership.md)

TASK:
1. Read the current approved artifact carefully
2. Identify exactly what changes the CHG-ID authorizes
3. Make ONLY those changes — nothing outside the authorized scope
4. Update the STATUS header to STATUS: DRAFT
5. Add a Change Log entry at the bottom:
   | Date | CHG-ID | Change | Authorized by |
   |---|---|---|---|
   | YYYY-MM-DD | CHG-NNN | [brief] | [name] |
6. Update the traceability table to reference the CHG-ID
7. Report a diff summary: what changed, what was preserved

RULES:
- Do not make any change not authorized by the CHG-ID
- Do not silently modify approved text outside the authorized scope
- Do not mark the artifact APPROVED — that happens via PR review and merge
- Report every file changed before the human artifact owner commits

OUTPUT FORMAT:
Updated file at [artifact path] (STATUS: DRAFT)
Diff summary: [what changed] | [what was preserved]
Next handoff: Artifact owner reviews diff and commits on branch [CHG-NNN-short-name] → PR for required reviewers
```
