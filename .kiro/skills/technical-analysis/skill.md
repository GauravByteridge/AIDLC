# Skill: technical-analysis

**Purpose:** Assess technical feasibility, produce architecture and data model analysis, identify risks.

**Used by:** Tech Lead agent, Dev Agent

---

## Procedure

1. Read approved stories, requirements, and engineering standards
2. Feasibility assessment per STORY-ID:
   - Is every acceptance criterion technically achievable as described? YES / NO / NEEDS-CLARIFICATION
   - If NO or NEEDS-CLARIFICATION: explain precisely what is infeasible and propose options
3. Architecture analysis:
   - Which system components are affected?
   - Are there any shared components? Map all consumers
   - Is there an existing pattern that should be reused?
4. Data model analysis:
   - New tables or fields needed?
   - Migration required? Migration plan sketch?
   - Backward compatibility impact?
5. API analysis:
   - New endpoints or changed contracts?
   - Identify all producers and consumers
   - Versioning strategy if breaking change
6. Security assessment:
   - Auth required on new endpoints?
   - Input validation rules?
   - Data exposure risks?
   - OWASP Top 10 applicable?
7. Accessibility assessment (for UI changes)
8. Performance assessment:
   - Expected data volumes and query patterns
   - Caching opportunities
   - N+1 query risks
9. Risk register: list risks with likelihood, impact, and proposed mitigation
10. Open questions for PM/BA (technical questions needing product decisions)

## Human Checkpoint
Tech lead presents feasibility assessment and risk register. PM and Tech lead must both sign off on the design before implementation starts.

## Output
`features/[FEAT-ID]/design.md` (STATUS: DRAFT)
