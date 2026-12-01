# BA Prompt 04 — Change Intake

**Trigger:** A new request, clarification, or reported defect arrives after baseline approval.  
**Mode:** Classify, compare to baseline, draft change record  
**Output file:** `features/[FEAT-ID]/changes/[CHG-ID].md`

---

## Prompt

```
ROLE: Business Analyst
GOAL: Classify an incoming change request and analyse its impact on the approved baseline
WORK ITEM: [CHG-ID] affecting [FEAT-ID] — [feature name]
MODE: Read-only analysis of approved baseline → draft change record

SOURCE FILES (read first):
- features/[FEAT-ID]/requirements.md   ← approved baseline
- features/[FEAT-ID]/stories.md        ← if exists and approved
- context/project-context.md
- context/working-agreements.md

INCOMING REQUEST (paste verbatim):
[Paste the original request text here — do not paraphrase]

Reported by: [name / role]
Date received: [YYYY-MM-DD]

CONSTRAINTS:
- Do not update the approved baseline in this step
- Do not resolve ambiguities silently — capture them as open questions
- Out of scope: [list explicitly]

TASK:
1. Classify the request (choose ONE and justify):
   - CLARIFICATION: explains or restates existing approved intent; does NOT change behaviour
   - ADDITIVE: introduces new behaviour not in the baseline
   - SCOPE CHANGE: alters, removes, or replaces approved behaviour
   - DEFECT: code or test evidence contradicts approved behaviour
   - TECHNICAL IMPROVEMENT: implementation change, no product-behaviour change
   - INCIDENT: urgent production issue requiring immediate triage

2. For CLARIFICATION only:
   - Name the ambiguous REQ-ID and suggest improved wording
   - Confirm it does NOT change business behaviour

3. For ADDITIVE / SCOPE CHANGE:
   - List all REQ-IDs affected
   - List all BR-IDs affected
   - List all STORY-IDs likely affected
   - Design sections affected
   - TC-IDs affected
   - Release plan impact (delay estimate if known)

4. For DEFECT:
   - Identify the REQ-ID that defines the correct behaviour
   - Describe the gap: approved behaviour vs observed behaviour
   - Suggest regression test addition

5. List open questions with owner and decision deadline

6. Recommend next action: APPROVE / REJECT / DEFER / SPLIT (with rationale)

RULES:
- Do not rewrite the approved baseline
- Label every statement FACT, ASSUMPTION, or PROPOSAL
- A CLARIFICATION that changes behaviour must be reclassified as SCOPE CHANGE
- Scope changes require PM + business-owner approval before any implementation
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
File: features/[FEAT-ID]/changes/[CHG-ID].md
First line: STATUS: DRAFT
Last line: Next handoff: PM + Business owner for approval decision via PR
```

---

## Reviewer Checklist

- [ ] Classification is explicit and justified
- [ ] All affected REQ/STORY/TC IDs are listed
- [ ] A CLARIFICATION does not change any behaviour
- [ ] Open questions have owners and deadlines
- [ ] No approved baseline file was modified
- [ ] Status is DRAFT
