# Contributing to This Project

How to work with the AIDLC framework as a contributor.

---

## Before You Start

1. Read `context/project-context.md` — understand what we are building
2. Read `context/working-agreements.md` — understand the team norms
3. Read `context/contributor-register.md` — confirm your role is registered
4. If you are new: ask the Project Lead to run P21 Onboarding for you

---

## How to Contribute

### As a BA
1. Run P01 Context Reader to understand the current state
2. Use prompts in `prompts/ba/` for all BA work
3. Commit requirements and brief artifacts; submit PR for business owner + BA lead review
4. Never approve your own artifacts

### As a PM
1. Wait for requirements STATUS: APPROVED before writing stories
2. Use `prompts/pm/` for story and change impact work
3. Commit stories artifacts; submit PR for tech lead + BA review
4. Confirm scope decisions with the business owner before they go in a story

### As a Developer
1. Wait for stories STATUS: APPROVED and design STATUS: APPROVED before coding
2. Use `prompts/dev/` for feasibility, tasks, and implementation work
3. Work on a branch: `feat/STORY-NNN-name`
4. Run all tests and linter before opening PR
5. Never merge your own PR

### As a QA
1. Start test design as soon as stories are APPROVED (do not wait for code)
2. Use `prompts/qa/` for test design, results, and defect work
3. Never claim a test passed without actual execution evidence
4. Commit test artifacts; submit PR for QA lead review

---

## Artifact Lifecycle — Your Responsibility

1. DRAFT — your artifact is in progress
2. Submit a PR — status changes to IN-REVIEW automatically (do not mark it yourself)
3. Reviewer approves PR — status becomes APPROVED after merge
4. Never mark an artifact APPROVED yourself

---

## Sensitive Information Policy

Never commit:
- Secrets, API keys, tokens, or passwords
- PII or personal data
- Production database content, logs, or exports
- Customer data of any kind

If you accidentally commit sensitive data, notify the Project Lead immediately.

---

## Change Management

If you discover that an APPROVED artifact needs to change:
1. Do NOT edit the file directly
2. Run P14 Change Intake
3. Get PM + business owner decision
4. Only then run P16 Artifact Update with the authorized CHG-ID

---

## Questions?

- Technical questions → ask the Tech Lead
- Scope/priority questions → ask the PM
- Requirement interpretation questions → ask the BA
- Framework questions → see `docs/how-to-use-aidlc.md` or `docs/troubleshooting.md`
