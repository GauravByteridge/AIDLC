# Git Ownership Reference

Who commits what, and how.

---

## Responsibility Matrix

| Artifact | Primary human owner | Commit owner | Reviewer |
|---|---|---|---|
| Generic framework bootstrap | Framework/Tech Lead | Framework/Tech Lead | Tech Lead peer |
| Transcript analysis artifacts | BA | BA | BA lead |
| Discovery brief | BA | BA | Business owner |
| Requirements, business rules | BA | BA | Business owner + BA lead |
| Stories, priorities, planning | PM/Product Owner | PM | Tech lead + BA |
| Technical design | Tech Lead/Dev | Tech Lead/Dev | Peer Tech Lead |
| Task planning | Dev Lead/Developer | Developer | Tech Lead |
| Code and implementation tests | Developer | Developer | Dev reviewer |
| Test plan/cases | QA | QA | QA lead |
| Test results/evidence | QA | QA | PM + QA lead |
| Defect analysis artifact | QA/Dev (by ownership) | Designated defect owner | QA lead |
| Change analysis | Change owner/BA | Change artifact owner | PM + business owner |
| Release readiness | PM/QA/Tech Lead | Designated release owner | PM + QA + Tech lead |
| Framework steering/agents/skills/hooks | Framework owner | Framework owner | Framework owner peer |

## Default Git Policy

- AI may draft and edit files only within authorized scope
- AI reports every file changed and provides a diff summary
- AI does NOT commit, push, merge, approve PRs, or release by default
- The human artifact owner reviews and commits
- PRs are reviewed by humans under GitHub repository rules
- Shared framework changes receive framework-owner review

## Branch Quick Reference

| Work type | Branch pattern | Example |
|---|---|---|
| Feature / story | `feat/STORY-NNN-name` | `feat/STORY-042-card-freeze` |
| Requirements | `requirements/FEAT-NNN-name` | `requirements/FEAT-007-card-freeze` |
| Change request | `change/CHG-NNN-name` | `change/CHG-008-unfreeze-behavior` |
| Bug fix | `bugfix/BUG-NNN-name` | `bugfix/BUG-014-status-display` |
| QA / testing | `test/STORY-NNN-name` | `test/STORY-021-freeze-validation` |
| Framework update | `framework/name` | `framework/update-transcript-agent` |
| Documentation | `docs/name` | `docs/update-onboarding-guide` |

## Commit Message Format

```
[ROLE] Brief description (IDs)
```

Examples:
- `[BA] Add draft requirements for card freeze (FEAT-007, REQ-001–REQ-005)`
- `[PM] Refine stories and acceptance criteria (STORY-012–STORY-015)`
- `[DEV] Implement card freeze endpoint (STORY-012, TASK-003)`
- `[QA] Add freeze validation test cases (TC-021–TC-030)`
- `[CHANGE] Update requirements for unfreeze behavior (CHG-003)`

## PR Required Reviewers (by artifact type)

| Artifact | Required reviewers |
|---|---|
| Discovery brief | Business owner |
| Requirements | Business owner + BA lead |
| Stories | Tech lead + BA |
| Design | Tech lead peer |
| Code | Dev reviewer |
| Test plan/results | QA lead |
| Change record | PM + Business owner |
| Release readiness | PM + QA + Tech lead |
| Framework changes | Framework owner + 1 peer |
