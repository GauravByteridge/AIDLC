# PM Prompt 02 — Change Impact & Prioritisation

**Trigger:** A classified change request (CHG-ID) exists and needs a PM decision.  
**Mode:** Read BA classification; produce a prioritisation decision  
**Output:** Appended PM Decision section in `features/[FEAT-ID]/changes/[CHG-ID].md`

---

## Prompt

```
ROLE: Product Manager
GOAL: Review the BA change classification and decide: APPROVE / REJECT / DEFER / SPLIT
WORK ITEM: [CHG-ID] affecting [FEAT-ID] — [feature name]
MODE: Draft decision — append to BA change record; do not change BA analysis

SOURCE FILES (read first):
- features/[FEAT-ID]/changes/[CHG-ID].md   ← BA classification (STATUS: DRAFT)
- features/[FEAT-ID]/stories.md
- features/[FEAT-ID]/requirements.md

CONSTRAINTS:
- Do not change the BA classification section
- Out of scope: [list explicitly]

TASK:
1. Confirm the BA classification is correct — if not, state why and suggest reclassification
2. Assess product impact:
   - User value: HIGH / MEDIUM / LOW (with rationale)
   - Risk: HIGH / MEDIUM / LOW (with rationale)
   - Urgency: NOW / NEXT-SPRINT / BACKLOG
3. Assess delivery impact:
   - Stories affected: [STORY-IDs]
   - Additional stories needed: [describe or list]
   - Estimated delay to current release: [days / sprints / none]
   - Dependencies unlocked or blocked by this change
4. Decision: APPROVE / REJECT / DEFER / SPLIT
   - If APPROVE: list what must change (requirements, stories, design, tests)
   - If REJECT: state reason and what the requester should do instead
   - If DEFER: state which release and conditions for reconsideration
   - If SPLIT: describe the split and what goes into which release
5. Approval required from: [business owner / tech lead / both]

RULES:
- A CLARIFICATION that changes behaviour must be escalated as SCOPE CHANGE
- Never approve scope changes without business-owner sign-off
- Never let AI rewrite the approved baseline — changes go through PR
- Mark output STATUS: DRAFT (PM decision still needs approval via PR)

OUTPUT FORMAT:
Append a "## PM Decision" section to: features/[FEAT-ID]/changes/[CHG-ID].md
Last line: Next handoff: Business owner + tech lead approval via PR → BA to update baseline if APPROVED
```

---

## Reviewer Checklist

- [ ] Decision is explicit: APPROVE / REJECT / DEFER / SPLIT
- [ ] User value, risk, and urgency are rated with rationale
- [ ] Delivery impact assessed (delay, stories affected)
- [ ] Required approvals named
- [ ] No approved baseline was modified
- [ ] Status is DRAFT
