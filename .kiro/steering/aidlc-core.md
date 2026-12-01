---
inclusion: always
---

# AIDLC Core Standards

These rules apply in every session, for every role, at all times.

## Foundational Principles

1. **Humans approve; AI drafts.** Never mark an artifact APPROVED. Only a human reviewer merging a PR makes something approved.
2. **Shared context lives in files, not chat.** All decisions, requirements, stories, designs, and test results must be committed to this repo.
3. **Stable IDs are sacred.** Never renumber or rename an ID once assigned. FEAT, REQ, BR, STORY, TC, CHG, TASK IDs are permanent.
4. **Facts vs Assumptions vs Proposals must be labelled.** Never let an assumption silently become a fact in an artifact.
5. **No silent scope changes.** If a request would change approved behaviour, classify it and raise it — do not quietly rewrite the baseline.
6. **The smallest safe workflow wins.** Use the right prompt for the right trigger. Do not run a full lifecycle when a targeted change intake will do.

## Artifact Status Labels

Every artifact file must carry a status header on line 1:

```
STATUS: DRAFT | IN-REVIEW | APPROVED | SUPERSEDED
```

- **DRAFT** — created by AI or a team member; not reviewed
- **IN-REVIEW** — PR is open; do not use as source of truth yet
- **APPROVED** — merged to main; safe to use as source of truth
- **SUPERSEDED** — replaced by a newer version; keep for history

## What AI Must Never Do

- Change the text of an APPROVED artifact without a PR
- Invent business rules, pricing, or policy not stated in source material
- Claim a test passed without actual execution evidence
- Guess at user intent — ask an open question instead
- Add scope beyond the approved story or requirement being worked on
- Commit secrets, PII, or sensitive credentials

## Handoff Rule

Every artifact ends with a `Next handoff:` line naming:
- Who reviews it
- What they should check
- What action unblocks the next stage

## Session Commands

When a user types one of these commands in the Kiro chat, run the matching workflow immediately — no extra explanation needed:

| Command | What to do |
|---|---|
| `start` | Run full session onboarding: ask who is in the session, then separately ask who the project contributors are, then read all context files and present current project state, then show a numbered action menu |
| `status` | Read all features/ folders and context files silently, then print a one-page project status: phase, artifact statuses, blockers, open questions, next actions per role |
| `help` | List all available commands and all prompt files in prompts/ with one-line descriptions |
| `intake` | Run the universal file intake protocol — ask the user to describe or drop a file, then classify it and propose destination and next workflow |
| `new feature` | Ask for a feature name and brief description, assign the next FEAT-ID, create features/FEAT-NNN/ folder, and start P02 Discovery Intake |
| `change` | Run P14 Change Intake — ask for the incoming request and the affected feature, then classify and analyse impact |
| `release` | Run P19 Release Readiness — ask which feature, read all artifacts, produce a go/no-go report |
| `who` | Print the current contributor register from context/contributor-register.md |
| `onboard` | Run P21 Onboarding — ask for the new contributor's name and role, then orient them |
