# AIDLC — AI-integrated Development Lifecycle
### Kiro + GitHub Team Playbook

> "Shared context is the system — not the chat."

AIDLC is a cross-role workflow where AI assists every stage of delivery and GitHub is the shared source of truth.  
**AI proposes. Humans approve.**

---

## Folder Structure

```
.kiro/
  steering/        Kiro steering files — always-on rules per role and for the whole team
  hooks/           Kiro hooks — auto-run checks on file-save and message events
  workflows/       Kiro workflow definitions for the full AIDLC lifecycle
prompts/
  ba/              Business Analyst prompts (discovery, requirements, scenarios, change intake)
  pm/              Product Manager prompts (story breakdown, change impact)
  dev/             Developer prompts (feasibility, implementation, code review)
  qa/              QA prompts (test design, result analysis)
  team/            Cross-role prompts (impact analysis, release readiness, handoff status)
context/           Project context, glossary, working agreements, engineering standards
features/
  TEMPLATE/        Blank feature folder — copy this for every new feature
.github/           GitHub PR template
```

---

## The Lifecycle

```
Discovery → Requirements → Scope & Stories → Design → Build → Test → Release
     ↑___________________________ feedback loop ________________________________↑
```

Each stage produces a **file in this repo**.  
The next role reads that file — not a chat transcript.  
Files move through GitHub PRs with required reviewers.

---

## Quick Start

1. Copy `context/project-context.md` and fill in your project details
2. Copy a prompt from `prompts/<your-role>/` into Kiro
3. Fill the `[PLACEHOLDERS]`, run the prompt, review the output
4. Commit the output file on a branch and open a PR
5. Required reviewer approves → merge → next role picks it up

---

## Traceability ID Conventions

| Prefix | Meaning |
|---|---|
| `FEAT-NNN` | Feature |
| `REQ-NNN` | Requirement |
| `BR-NNN` | Business rule |
| `STORY-NNN` | User story |
| `TC-NNN` | Test case |
| `CHG-NNN` | Change request |
| `TASK-NNN` | Dev task |

IDs are stable once assigned. Never renumber silently.

---

## Approval Matrix

| Artifact | Approver |
|---|---|
| Discovery Brief | Business owner |
| Requirements | Business owner + BA lead |
| Stories + Acceptance Criteria | PM + Tech lead |
| Design | Tech lead |
| Code / PR | Dev reviewer |
| Test report | QA lead |
| Release | PM + QA sign-off |

---

## Resources
- Kiro docs: https://kiro.dev/docs
- AWS AI-DLC Workflows: https://awslabs.github.io/aidlc-workflows/
- AIDLC on Kiro: https://awslabs.github.io/aidlc-workflows/guide/harnesses/kiro/
