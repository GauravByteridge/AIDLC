STATUS: DRAFT

# [FEAT-NNN] Technical Design — [Feature Name]

**Feature ID:** FEAT-NNN  
**Date:** YYYY-MM-DD  
**Author:** [Name / Tech lead]  
**Source:** `features/FEAT-NNN/stories.md` (STATUS: APPROVED)

---

## Feasibility Assessment

| STORY-ID | Feasible as written? | Notes |
|---|---|---|
| STORY-001 | YES / NO / NEEDS-CLARIFICATION | [If NO or NEEDS-CLARIFICATION, explain] |

---

## Architecture Overview

[Diagram or description of which system components are affected]

---

## Data Model Changes

| Table / Entity | Change | Migration needed? |
|---|---|---|
| [table_name] | [Add field X, rename Y, new table Z] | YES / NO |

---

## API Changes

| Endpoint | Method | Change | Breaking? |
|---|---|---|---|
| `/api/[resource]` | POST | New endpoint | NO |

**Request shape:**
```json
{
  "field": "type"
}
```

**Response shape:**
```json
{
  "field": "type"
}
```

---

## Integration Points

| System | Direction | Protocol | Notes |
|---|---|---|---|
| [System name] | Inbound / Outbound | REST / Webhook / Queue | |

---

## Implementation Sequence

1. [What must be done first — migrations, shared utilities]
2. [Second]
3. [Third]

---

## Security Considerations

- [Auth required on new endpoints?]
- [Input validation rules]
- [Data exposure risks]

---

## Accessibility Considerations

- [UI changes: keyboard nav, ARIA, contrast]

---

## Open Questions for PM / BA

| ID | Question | Owner | Decision needed by |
|---|---|---|---|
| Q-001 | [Technical question needing a product decision] | [Name] | [Date] |

---

Next handoff: Tech lead + PM approval via PR → Dev `features/FEAT-NNN/tasks.md` and implementation
