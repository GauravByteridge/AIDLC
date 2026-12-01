STATUS: DRAFT

# [FEAT-NNN] Requirements — [Feature Name]

**Feature ID:** FEAT-NNN  
**Date:** YYYY-MM-DD  
**Author:** [Name / role]  
**Source:** `features/FEAT-NNN/brief.md` (STATUS: APPROVED)

---

## Functional Requirements

### REQ-001 — [Requirement Title]

| Field | Detail |
|---|---|
| ID | REQ-001 |
| Title | [Short title] |
| Description | [Clear description of the required behaviour] |
| Actors | [Who performs this / who is affected] |
| Pre-conditions | [What must be true before this can happen] |
| Post-conditions | [What is true after this succeeds] |
| Business rules | BR-001, BR-002 |
| Testability | [How QA will verify this — measurable outcome] |

**Happy path:**
1. [Step 1]
2. [Step 2]

**Negative / error paths:**
- [Error condition 1 → expected system behaviour]
- [Error condition 2 → expected system behaviour]

**Boundary conditions:**
- [Minimum value → behaviour]
- [Maximum value → behaviour]
- [Empty / null → behaviour]

---

<!-- Copy REQ-001 block for each additional requirement -->

---

## Business Rules

| ID | Description |
|---|---|
| BR-001 | [Business rule statement] |

---

## Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-001 | Performance | [e.g., API must respond in < 200ms at p99] |
| NFR-002 | Security | [e.g., All endpoints require authentication] |
| NFR-003 | Accessibility | [e.g., WCAG 2.1 AA compliance for all UI] |

---

## Assumptions

- ASSUMPTION: [Statement believed true but not yet confirmed]

---

## Open Questions

| ID | Question | Owner | Decision needed by |
|---|---|---|---|
| Q-001 | [Question] | [Name] | [Date] |

---

## Traceability

| REQ-ID | Source (Brief section) | Status |
|---|---|---|
| REQ-001 | Brief § [section] | DRAFT |

---

Next handoff: Business owner + BA lead approval via PR → PM for `features/FEAT-NNN/stories.md`
