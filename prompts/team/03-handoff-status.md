# Team Prompt 03 — Handoff Status Snapshot

**Trigger:** A team member is picking up work, joining the team, or needs a quick status update.  
**Mode:** Read all current artifacts; summarise current state and next actions  
**Output:** Status snapshot posted as a comment or saved as `features/[FEAT-ID]/status-[date].md`

---

## Prompt

```
ROLE: Team (status snapshot — any role)
GOAL: Produce a clear, current snapshot of this feature's status for a handoff or standup
WORK ITEM: [FEAT-ID] — [feature name]
MODE: Read-only — summarise current state; do not modify any artifacts

SOURCE FILES (read first — all that exist):
- features/[FEAT-ID]/brief.md
- features/[FEAT-ID]/requirements.md
- features/[FEAT-ID]/stories.md
- features/[FEAT-ID]/design.md
- features/[FEAT-ID]/tasks.md
- features/[FEAT-ID]/test-plan.md
- features/[FEAT-ID]/test-results-*.md   ← latest file
- features/[FEAT-ID]/changes/            ← all change files
- context/project-context.md

AUDIENCE: [who is reading this — new team member / standup / PM / stakeholder]

TASK:
Produce a snapshot covering:

1. WHAT ARE WE BUILDING?
   - One-paragraph summary of the feature and its goal
   - Key actors and outcome

2. WHERE ARE WE NOW?
   - Brief: [STATUS]
   - Requirements: [STATUS] | REQ count: total / open questions
   - Stories: [STATUS] | STORY count: MUST N, SHOULD N, COULD N
   - Design: [STATUS]
   - Implementation: N of N MUST stories merged / in progress / not started
   - Tests: N of N TCs PASS / in progress / not started
   - Latest defects: N open (N CRITICAL, N HIGH)

3. WHAT IS BLOCKED?
   - List blockers with owner and unblock action

4. WHAT IS THE NEXT ACTION PER ROLE?
   - BA: [action or "none"]
   - PM: [action or "none"]
   - Dev: [action or "none"]
   - QA: [action or "none"]
   - Business owner: [action or "none"]

5. OPEN QUESTIONS NEEDING A DECISION
   - Question | Owner | Deadline

6. KEY RISKS
   - Risk | Likelihood | Impact | Mitigation owner

RULES:
- Do not modify any artifact
- Do not make decisions or resolve open questions in the snapshot
- Keep the snapshot under 1 page — link to source artifacts for detail
- Mark output STATUS: DRAFT (or just share as a comment — no approval needed for status snapshots)

OUTPUT FORMAT:
Quick comment: paste into PR or standup notes
OR save as: features/[FEAT-ID]/status-[YYYY-MM-DD].md
```
