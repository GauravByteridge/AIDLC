# How to Use AIDLC

A practical guide for using this framework in your day-to-day work.

---

## First Time on a Project

1. Open the `AIDLC/` folder in Kiro
2. Run **P00 Project Bootstrap** (`prompts/generic/P00-project-bootstrap.md`) — Kiro will ask for context in groups
3. Fill in `context/project-context.md` with your project details
4. Add team members to `context/contributor-register.md`
5. Commit the context files via PR; Tech Lead approves

## Starting Every Session

1. Run **P01 Context Reader** (`prompts/generic/P01-context-reader.md`)
2. Kiro will tell you: current phase, what is blocked, recommended next action
3. Confirm who is in the session (Kiro will ask two questions: session participants, then project contributors)

## The Daily Loop

**Something new arrives (idea, email, transcript, document):**
→ Drop it in `inputs/[type]/` → Kiro runs the intake hook → Run P02 or the recommended workflow

**Writing requirements (BA):**
→ `prompts/ba/02-requirement-drafting.md` → review with `ba/05-requirement-review.md` → PR

**Writing stories (PM):**
→ `prompts/pm/01-scope-story-breakdown.md` → PR with tech lead + BA as reviewers

**Starting implementation (Dev):**
→ `prompts/dev/01-feasibility-design.md` → `dev/02-implementation.md` → PR

**Writing tests (QA):**
→ `prompts/qa/01-test-design.md` → `qa/02-test-result-analysis.md` → release rec

**Something changed:**
→ `prompts/ba/04-change-intake.md` → `prompts/team/01-impact-analysis.md`

## Status Labels — What They Mean

| Status | What it means | Can you depend on it? |
|---|---|---|
| DRAFT | AI or team member created; not reviewed | No — verify with source |
| IN-REVIEW | PR is open | No — wait for merge |
| APPROVED | Merged to main | Yes — this is the source of truth |
| SUPERSEDED | Replaced by a newer version | No — find the replacement |

## The One Rule That Matters Most

**AI proposes. Humans approve.**

Nothing moves to production, gets committed as APPROVED, or becomes a decision until a human reviewer merges the PR.

Kiro does not commit, push, merge, approve PRs, or release. Those are always human actions.

## Common Mistakes to Avoid

| Mistake | What to do instead |
|---|---|
| Using chat history as requirements | Commit the output to the repo as a DRAFT artifact |
| Skipping the discovery brief | Run P02 first; never go straight to requirements from a vague idea |
| Letting AI approve a story or requirement | Only a merged PR makes something APPROVED |
| Writing test cases before requirements are APPROVED | QA can start test design after stories are APPROVED |
| Changing an approved requirement without a CHG-ID | Run P14 Change Intake first |
| Assuming a conversation decision is recorded | Commit it to the repo within 24 hours |
