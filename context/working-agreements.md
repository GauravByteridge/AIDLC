# Working Agreements

> Team norms that every role and AI session must follow.

---

## Artifact Ownership

| Artifact | Primary author | Reviewer | Approver |
|---|---|---|---|
| Discovery Brief | BA | Business owner | Business owner (via PR) |
| Requirements | BA | Business owner + BA lead | Business owner |
| Stories + AC | PM | Tech lead + BA | PM + Tech lead (via PR) |
| Design | Dev / Tech lead | PM + Dev team | Tech lead |
| Implementation / PR | Dev | Dev reviewer | Dev reviewer (via GitHub) |
| Test Plan | QA | QA lead | QA lead |
| Test Results + Release rec. | QA | PM + QA lead | PM + QA lead (via PR) |
| Release Readiness report | QA | PM + Tech lead | PM (via PR) |

## PR Conventions

- Every artifact change goes through a PR — no direct commits to main
- PR title format: `[FEAT-NNN] [STORY/REQ/CHG-ID] Short description`
- PR must include: IDs covered, what changed, how to verify, known gaps
- Required reviewers must be tagged explicitly
- Stale PRs (open > 3 days with no activity) must be followed up in standup

## AI Usage Rules

1. AI drafts; humans approve — never accept AI output without reading it
2. Do not paste secrets, PII, or customer data into AI prompts
3. When a prompt says "read SOURCE FILES first", actually check those files are APPROVED
4. Every AI output starts as DRAFT — do not use it in production decisions until approved

## Change Management

- All changes to approved artifacts go through a CHG-ID and PR
- No "quick fixes" to requirements or stories without a change record
- Classification (CLARIFICATION / ADDITIVE / SCOPE CHANGE / DEFECT / TECHNICAL / INCIDENT) is mandatory

## Meetings & Decisions

- Decisions made in meetings must be committed to this repo within 24 hours
- If it is not in the repo, it did not happen
- Meeting decisions go into the relevant artifact or as an open question with an owner

## Definition of Done (default — override per story if needed)

- [ ] Code reviewed and approved by at least 1 dev reviewer
- [ ] All acceptance criteria covered by passing tests
- [ ] No CRITICAL or HIGH open defects
- [ ] PR merged to main
- [ ] Artifact file updated with final status
- [ ] Changelog entry added
