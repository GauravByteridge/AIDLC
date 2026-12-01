# Skill: artifact-update

**Purpose:** Perform a controlled, traceable update to an existing approved artifact.

**Used by:** BA Agent, PM Agent, QA Agent, Dev Agent (after change approval)

---

## Prerequisites
- A CHG-ID or decision record authorising the update
- Human approval for the change is confirmed

## Rules
- Never update an APPROVED artifact without a CHG-ID and human authorization
- Preserve the original version — the diff in the PR is the audit trail
- Update the status header to `STATUS: DRAFT` while changes are pending review
- Update the traceability table to reference the CHG-ID

## Procedure

1. Confirm the authorizing decision: CHG-ID, who approved it, where it is recorded
2. Read the current approved artifact
3. Make only the changes authorized by the CHG-ID
4. Update the STATUS header to `STATUS: DRAFT`
5. Update the traceability table: add the CHG-ID as a source
6. Add a change log entry at the bottom of the artifact:
   ```
   ## Change Log
   | Date | CHG-ID | Change | Authorized by |
   |---|---|---|---|
   | YYYY-MM-DD | CHG-NNN | [brief description] | [name] |
   ```
7. Produce a diff summary: what changed, what did not change
8. Human artifact owner reviews the diff and commits on a branch
9. PR opened for required reviewers

## Quality Check
- Only changes authorized by the CHG-ID were made
- No other approved content was silently modified
- Change log entry added
- Status correctly set to DRAFT

## Human Checkpoint
Artifact owner reviews diff before committing; PR reviewer approves merge.
