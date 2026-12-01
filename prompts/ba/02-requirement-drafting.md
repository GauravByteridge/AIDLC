# BA Prompt 02 — Requirement Drafting

**Trigger:** Discovery Brief is STATUS: APPROVED. Ready to write formal requirements.  
**Mode:** Draft functional and non-functional requirements  
**Output file:** `features/[FEAT-ID]/requirements.md`

---

## Prompt

```
ROLE: Business Analyst
GOAL: Draft complete, traceable requirements from an approved Discovery Brief
WORK ITEM: [FEAT-ID] — [feature name]
MODE: Draft — read approved brief; create new requirements file; do not modify approved files

SOURCE FILES (read first, in order):
- context/project-context.md
- context/glossary.md
- features/[FEAT-ID]/brief.md   ← must be STATUS: APPROVED before proceeding

CONSTRAINTS:
- Use only information from the approved brief and project context
- Do not invent acceptance criteria, edge cases, or business rules not grounded in the brief
- Out of scope: [list explicitly]

TASK:
1. Assign stable IDs: REQ-001, REQ-002 … and BR-001, BR-002 … (business rules)
2. For each requirement write:
   - ID | Title | Description
   - Actors involved
   - Pre-conditions and post-conditions
   - Happy path (step-by-step)
   - Negative / error paths (at least 2)
   - Boundary conditions
   - Business rules that apply (reference BR-IDs)
   - Testability note — how QA will verify this requirement
3. Add a Non-Functional Requirements (NFR) section: performance, security, accessibility, compatibility
4. List all assumptions made (label each ASSUMPTION)
5. List all open questions with suggested owner and decision deadline
6. Add a Traceability table at the bottom: REQ-ID → Brief section

RULES:
- Every requirement must be independently testable
- Facts vs assumptions must remain distinct and labelled
- Do not duplicate existing approved requirements — reference them by ID
- Do not silently widen or narrow scope from the approved brief
- Acceptance criteria in Given/When/Then is PM's job — do not write them here
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
File: features/[FEAT-ID]/requirements.md
First line: STATUS: DRAFT
Last line: Next handoff: Business owner + BA lead approval via PR → PM for story breakdown
```

---

## Reviewer Checklist

- [ ] All REQ-IDs and BR-IDs are assigned and stable
- [ ] Every requirement has at least one negative/boundary case
- [ ] Every requirement has a testability note
- [ ] All assumptions are labelled ASSUMPTION
- [ ] Open questions have named owners
- [ ] Traceability table is complete
- [ ] Status is DRAFT
- [ ] PR opened for business-owner and BA lead review
