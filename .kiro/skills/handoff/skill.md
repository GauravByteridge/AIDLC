# Skill: handoff

**Purpose:** Prepare a structured handoff context so the next role can pick up work without reconstructing the conversation.

**Used by:** All agents at end of their workflow

---

## Procedure

Produce a handoff record containing:

1. **Work item ID and title** — FEAT-NNN, STORY-NNN, CHG-NNN, etc.
2. **Current status** — where we are in the lifecycle
3. **Goal and context** — one paragraph; what we are building and why
4. **Approved source artifacts** — file paths and STATUS of each
5. **Decisions made** — who made each decision; where it is recorded
6. **Requirements/story links** — REQ-IDs, STORY-IDs
7. **Assumptions and open questions** — with named owners and deadlines
8. **Risks and dependencies** — with named owners
9. **Files created/updated** — list with STATUS
10. **Validation performed and evidence** — what was checked; what was not
11. **Work still pending** — what the current agent did NOT complete
12. **Next role and recommended prompt/agent/skill** — be specific
13. **Human owner of the next step** — name or role
14. **Git action required** — commit, PR open, review, merge, or none

## Rules
- Do not omit open questions — they are the most important thing to hand off
- Do not claim work was validated if it was not
- Distinguish reported evidence from inferred conclusions
- Keep the handoff under 1 page — link to source artifacts for detail

## Persistence
If the handoff has lasting value (inter-sprint, role change, new contributor), save it:
`artifacts/handoffs/YYYY-MM-DD-[FEAT-ID]-[from-role]-to-[to-role].md` (STATUS: DRAFT)

Otherwise, share in-session and do not commit.
