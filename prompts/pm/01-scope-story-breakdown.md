# PM Prompt 01 — Scope & Story Breakdown

**Trigger:** Requirements are STATUS: APPROVED. Ready to plan scope and write stories.  
**Mode:** Draft stories from approved requirements  
**Output file:** `features/[FEAT-ID]/stories.md`

---

## Prompt

```
ROLE: Product Manager
GOAL: Break approved requirements into prioritised, deliverable user stories
WORK ITEM: [FEAT-ID] — [feature name]
MODE: Draft — read approved requirements; create stories file

SOURCE FILES (read first, in order):
- features/[FEAT-ID]/requirements.md   ← must be STATUS: APPROVED
- features/[FEAT-ID]/brief.md
- context/project-context.md
- context/working-agreements.md

INPUT:
Release target: [sprint or date, if known]
Capacity note: [optional — e.g., "small team, 2-week sprint"]

CONSTRAINTS:
- Stories must trace back to at least one REQ-ID
- Do not introduce behaviour not in the approved requirements
- Out of scope: [list explicitly]
- Explicitly deferred: [items intentionally pushed to a later release]

TASK:
1. Define an IN-SCOPE and OUT-OF-SCOPE section
2. Assign stable STORY-IDs: STORY-001, STORY-002 …
3. For each story:
   - ID | Title | REQ-ID(s) it implements
   - As a [actor], I want [goal], so that [benefit]
   - Priority: MUST / SHOULD / COULD / WON'T (MoSCoW) + one-sentence rationale
   - Dependencies (other STORY-IDs or external systems)
   - Acceptance Criteria in Given / When / Then format (minimum 2 scenarios per story)
     — at least 1 success path and 1 failure/error path per story
   - Definition of Done checklist (tailored per story)
4. Flag any requirement that cannot be broken into a testable story — escalate to BA
5. Traceability table at bottom: STORY-ID → REQ-ID(s)

RULES:
- Every acceptance criterion must be measurable and unambiguous
- Do not silently add scope beyond the approved requirements
- If a requirement is ambiguous, raise an open question — do not guess
- Flag stories that depend on external teams or systems
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
File: features/[FEAT-ID]/stories.md
First line: STATUS: DRAFT
Last line: Next handoff: Tech lead feasibility review + BA sign-off via PR → Dev task planning
```

---

## Reviewer Checklist

- [ ] Every STORY traces to at least one REQ-ID
- [ ] Every story has at least 2 Given/When/Then criteria (1 success + 1 failure)
- [ ] MoSCoW priority supported by rationale
- [ ] OUT-OF-SCOPE items explicitly listed
- [ ] Dependencies named
- [ ] Traceability table complete
- [ ] Status is DRAFT
