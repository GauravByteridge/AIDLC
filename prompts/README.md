# Prompt Library

Copy a prompt → fill in `[PLACEHOLDERS]` → paste into Kiro. That's the full workflow.

Every prompt follows the same skeleton from the AIDLC playbook:

```
ROLE + GOAL + WORK ITEM ID
MODE
SOURCE FILES (read first — these are the source of truth)
INPUT + CONSTRAINTS + OUT OF SCOPE
TASK
RULES
OUTPUT FORMAT + HANDOFF
```

## Index

| File | Role | Trigger |
|---|---|---|
| `ba/01-discovery-intake.md` | BA | Raw idea arrives; nothing documented yet |
| `ba/02-requirement-drafting.md` | BA | Discovery brief is APPROVED |
| `ba/03-scenario-expansion.md` | BA | Requirements need edge-case coverage |
| `ba/04-change-intake.md` | BA | New request arrives mid-flight |
| `pm/01-scope-story-breakdown.md` | PM | Requirements are APPROVED |
| `pm/02-change-impact.md` | PM | Change classification exists; need PM decision |
| `dev/01-feasibility-design.md` | Dev / Tech lead | Stories are APPROVED; need a tech design |
| `dev/02-implementation.md` | Dev | Design is APPROVED; ready to code |
| `dev/03-code-review.md` | Dev reviewer | PR is open |
| `qa/01-test-design.md` | QA | Stories and requirements are APPROVED |
| `qa/02-test-result-analysis.md` | QA | Tests have been executed |
| `team/01-impact-analysis.md` | All roles | A change needs cross-role impact sweep |
| `team/02-release-readiness.md` | All roles | Preparing to release |
| `team/03-handoff-status.md` | All roles | Picking up work or standup |
