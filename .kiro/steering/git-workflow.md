---
inclusion: always
---

# Git Workflow and Contribution Policy

## Default AI Policy

By default, AI:
- ✅ Drafts and edits files within authorized scope
- ✅ Reports every file changed with a diff summary
- ✅ Suggests commit messages and branch names
- ❌ Does NOT commit, push, merge, approve a PR, or release without explicit human instruction

The human artifact owner reviews the diff and performs the commit.

## Branch Naming

| Type | Pattern | Example |
|---|---|---|
| Feature / story | `feat/STORY-NNN-short-name` | `feat/STORY-042-card-freeze` |
| Requirements | `requirements/FEAT-NNN-short-name` | `requirements/FEAT-007-card-freeze` |
| Change | `change/CHG-NNN-short-name` | `change/CHG-008-unfreeze-behavior` |
| Bug fix | `bugfix/BUG-NNN-short-name` | `bugfix/BUG-014-status-display` |
| QA / testing | `test/STORY-NNN-short-name` | `test/STORY-021-freeze-validation` |
| Framework update | `framework/short-name` | `framework/update-transcript-agent` |
| Documentation | `docs/short-name` | `docs/update-onboarding-guide` |

Never push directly to `main`. Always work on a branch.

## Commit Message Format

```
[ROLE] Brief description of what changed

[optional body — additional context, IDs]
```

Examples:
- `[BA] Add draft requirements for card freeze (FEAT-007, REQ-001–REQ-005)`
- `[PM] Refine stories and acceptance criteria (STORY-012–STORY-015)`
- `[DEV] Implement card freeze endpoint (STORY-012, TASK-003)`
- `[QA] Add freeze validation test cases (TC-021–TC-030)`
- `[CHANGE] Update requirements for unfreeze behavior (CHG-003)`
- `[FRAMEWORK] Improve transcript intake skill`

## PR Rules

- Every artifact change to `main` must go through a PR
- PR title: under 70 characters; format: `[FEAT-NNN] [ID] Short description`
- PR must include the content in `.github/PULL_REQUEST_TEMPLATE.md`
- Required reviewers must be tagged explicitly by role
- Stale PRs (open > 3 days with no activity) are flagged in standup

## Sensitive File Policy

Never commit:
- Secrets, API keys, tokens, passwords, or credentials
- PII or sensitive personal data
- Production database content or logs with real user data
- Files larger than the team's agreed limit without LFS

If a sensitive file is detected during a commit preparation, stop and report it before proceeding.

## Artifact Owner = Commit Owner

| Artifact | Commit owner |
|---|---|
| Discovery brief, requirements, business rules | BA |
| Stories, priorities, planning | PM |
| Technical design, tasks | Tech lead / Dev |
| Code and implementation tests | Developer |
| Test plan, test results, defects | QA |
| Change records | Change owner |
| Framework steering/agents/skills/hooks | Framework owner |

## Diff Summary (required before every commit)

Before the human commits, AI must report:
- Files created: [list]
- Files modified: [list with change summary]
- Files deleted: [list — confirm before proceeding]
- Sensitive file check: CLEAR / WARNING [details]
