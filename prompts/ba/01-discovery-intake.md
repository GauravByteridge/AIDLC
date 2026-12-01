# BA Prompt 01 — Discovery Intake

**Trigger:** A raw idea, meeting notes, or brief has arrived. Nothing is formally documented yet.  
**Mode:** Read-only analysis → draft Discovery Brief  
**Output file:** `features/[FEAT-ID]/brief.md`

---

## Prompt (copy → fill `[PLACEHOLDERS]` → paste into Kiro)

```
ROLE: Business Analyst
GOAL: Produce a structured Discovery Brief from raw input
WORK ITEM: [FEAT-ID] — [feature name]
MODE: Read and analyse input; draft only — do not modify any approved files

SOURCE FILES (read first):
- context/project-context.md
- context/glossary.md
- context/working-agreements.md
- [path to raw notes file OR paste content below]

RAW INPUT:
[Paste the raw idea, meeting transcript, email, or notes here]

CONSTRAINTS:
- Do not invent policy, pricing, or business rules not stated in the input
- Do not write code or technical design at this stage
- Out of scope: [list anything explicitly excluded]

TASK:
1. Separate the input into four labelled buckets: FACTS | ASSUMPTIONS | PROPOSALS | UNKNOWNS
2. Identify primary users/actors and their goals
3. Identify business constraints and non-negotiable rules
4. List all open questions that must be answered before requirements can be written
   — assign a suggested owner to each question
5. Draft the Discovery Brief with these sections:
   a. Problem Statement (one paragraph — no solutions)
   b. Actors and Goals table
   c. Facts / Assumptions / Proposals / Unknowns table
   d. Constraints and Rules
   e. Open Questions (ID, question, owner, deadline)
   f. Suggested Next Steps

RULES:
- Label every statement as FACT, ASSUMPTION, or PROPOSAL — never mix them
- If you are uncertain about something, capture it as an open question; do not guess
- Do not reference or change any existing approved requirement
- Do not propose technical solutions in the brief
- Mark the output STATUS: DRAFT — only a human reviewer merging a PR makes it APPROVED

OUTPUT FORMAT:
File: features/[FEAT-ID]/brief.md
First line: STATUS: DRAFT
Last line: Next handoff: Business owner approval via PR → BA to draft requirements
```

---

## Reviewer Checklist

- [ ] Every unknown is an open question with a named owner
- [ ] No solution or technical detail leaked into the brief
- [ ] Facts and assumptions are clearly separated
- [ ] Problem statement contains no proposed solution
- [ ] Status is DRAFT
- [ ] File committed on a branch, PR opened for business-owner review
