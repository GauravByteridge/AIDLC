STATUS: DRAFT

# [FEAT-NNN] Stories — [Feature Name]

**Feature ID:** FEAT-NNN  
**Date:** YYYY-MM-DD  
**Author:** [Name / role]  
**Source:** `features/FEAT-NNN/requirements.md` (STATUS: APPROVED)

---

## Scope

**IN SCOPE:**
- [Explicit list of what is included in this release]

**OUT OF SCOPE:**
- [Explicit list of what is excluded or deferred]

---

## User Stories

### STORY-001 — [Story Title]

| Field | Detail |
|---|---|
| ID | STORY-001 |
| Title | [Short title] |
| REQ-IDs | REQ-001, REQ-002 |
| Priority | MUST / SHOULD / COULD / WON'T |
| Priority rationale | [One sentence] |
| Dependencies | [Other STORY-IDs or external systems, or "none"] |

**As a** [actor], **I want** [goal], **so that** [benefit].

**Acceptance Criteria:**

```
Scenario 1 — [name]
Given [pre-condition]
When [action]
Then [expected result]
```

```
Scenario 2 — [error/negative case]
Given [pre-condition]
When [action]
Then [expected result]
```

**Definition of Done:**
- [ ] Code reviewed and merged
- [ ] All acceptance criteria covered by passing tests
- [ ] No CRITICAL or HIGH open defects
- [ ] Changelog updated

---

<!-- Copy STORY-001 block for each additional story -->

---

## Traceability

| STORY-ID | REQ-ID(s) | Priority | Status |
|---|---|---|---|
| STORY-001 | REQ-001, REQ-002 | MUST | DRAFT |

---

Next handoff: Tech lead feasibility review + BA sign-off via PR → Dev `features/FEAT-NNN/design.md` and QA `features/FEAT-NNN/test-plan.md`
