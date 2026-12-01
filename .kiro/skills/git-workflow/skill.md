# Skill: git-workflow

**Purpose:** Guide the human artifact owner through committing, branching, and PR creation following AIDLC conventions.

**Used by:** All agents before commit/PR steps

---

## Procedure

1. Identify the artifact owner (see `role-ownership.md`)
2. Report every file that was created or modified:
   - Files created: [list]
   - Files modified: [list with one-line change description]
   - Files deleted (if any): [list — confirm before proceeding]
3. Sensitive file check:
   - Any file that could contain secrets, credentials, or PII?
   - If yes: flag as 🚨 STOP — do not proceed until cleared
4. Suggest branch name following convention: `[type]/[ID]-short-name`
5. Suggest commit message: `[ROLE] Brief description (IDs)`
6. Confirm scope: "These changes implement [STORY-IDs/REQ-IDs/CHG-IDs] only. No out-of-scope files were changed."
7. Remind about PR template: `.github/PULL_REQUEST_TEMPLATE.md`
8. Remind about required reviewers for this artifact type

## AI Default Behaviour Reminder

AI does NOT commit, push, merge, or approve.  
The human artifact owner runs the git commands.

## Failure Handling
- Sensitive file detected → stop; flag; wait for explicit instruction
- Out-of-scope file detected in diff → flag; ask human to remove or explain

## Output
Diff summary + branch name + commit message suggestion — human executes
