# Dev Prompt 01 — Feasibility & Technical Design

**Trigger:** Stories are STATUS: APPROVED. Tech lead needs to assess feasibility and produce a design.  
**Mode:** Read stories and requirements; produce technical design  
**Output file:** `features/[FEAT-ID]/design.md`

---

## Prompt

```
ROLE: Developer / Tech Lead
GOAL: Assess feasibility and produce a technical design for approved stories
WORK ITEM: [FEAT-ID] — [feature name]
MODE: Draft design — do not write implementation code yet

SOURCE FILES (read first, in order):
- features/[FEAT-ID]/stories.md        ← must be STATUS: APPROVED
- features/[FEAT-ID]/requirements.md
- context/engineering-standards.md
- context/project-context.md
- [relevant existing code paths or architecture docs — list them here]

CONSTRAINTS:
- Design must implement all MUST stories; SHOULD stories as noted
- Do not design features beyond the approved stories
- Out of scope: [list explicitly]

TASK:
1. Feasibility Assessment:
   - Is every acceptance criterion technically achievable as described? (YES / NO / NEEDS-CLARIFICATION per STORY-ID)
   - List any acceptance criteria that need rewording for technical clarity
   - Identify external dependencies: APIs, services, libraries
   - Flag any performance, security, or accessibility concerns

2. Proposed Architecture:
   - System components affected (list files or modules)
   - Data model changes (if any): tables, fields, migrations
   - API changes (if any): endpoints, request/response shape
   - Integration points: external services, event queues, caches

3. Implementation Approach:
   - Sequence of changes (what must be done first)
   - Reusable existing components
   - New components to build
   - Known risks and mitigations

4. Open Questions for PM / BA:
   - Technical questions that require a product decision
   - Assign owner and decision deadline

5. TASK breakdown preview: list top-level tasks (Dev will detail in tasks.md)

RULES:
- Do not write implementation code in the design file
- If a story is infeasible as written, flag it — do not redesign it silently
- Do not expand scope beyond the approved stories
- Security and accessibility considerations are required sections, not optional
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
File: features/[FEAT-ID]/design.md
First line: STATUS: DRAFT
Last line: Next handoff: Tech lead + PM approval via PR → Dev task planning and implementation
```

---

## Reviewer Checklist

- [ ] Every STORY-ID feasibility is addressed
- [ ] Data model changes are explicit
- [ ] API changes are explicit
- [ ] Security considerations are covered
- [ ] Accessibility considerations are covered
- [ ] Open questions have owners
- [ ] No implementation code written
- [ ] Status is DRAFT
