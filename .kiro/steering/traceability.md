---
inclusion: always
---

# Traceability Standards

The traceability chain is: `Brief → REQ → STORY → TASK → Code → TC → Release`

Every artifact must maintain this chain. Breaking it creates gaps that cause rework.

## ID Format

| Type | Format | Example | Assigned by |
|---|---|---|---|
| Feature | `FEAT-NNN` | `FEAT-007` | PM at project start |
| Requirement | `REQ-NNN` | `REQ-042` | BA when writing requirements |
| Business Rule | `BR-NNN` | `BR-003` | BA when writing requirements |
| User Story | `STORY-NNN` | `STORY-012` | PM when breaking down scope |
| Dev Task | `TASK-NNN` | `TASK-005` | Dev when planning implementation |
| Test Case | `TC-NNN` | `TC-088` | QA when writing test plan |
| Change Request | `CHG-NNN` | `CHG-002` | Whoever receives the request |

All IDs start at `001` per feature. Numbers are padded to 3 digits minimum.

## Traceability Table (required in every artifact)

Each artifact file must include a traceability table at the bottom:

**Requirements file example:**
| REQ-ID | Source (Brief section / CHG-ID) | Status |
|---|---|---|
| REQ-001 | Brief § Actors | APPROVED |

**Stories file example:**
| STORY-ID | REQ-ID(s) | Status |
|---|---|---|
| STORY-001 | REQ-001, REQ-003 | APPROVED |

**Test plan example:**
| TC-ID | STORY-ID | REQ-ID | Status |
|---|---|---|---|
| TC-001 | STORY-001 | REQ-001 | PASS |

## Rules

- An ID, once assigned, never changes — even if the artifact is superseded
- Superseded artifacts stay in the repo; add `STATUS: SUPERSEDED` and a pointer to the replacement
- Change requests (CHG-IDs) must reference all REQ-IDs, STORY-IDs, and TC-IDs they affect
- Orphan IDs (a TC with no REQ-ID, or a STORY with no REQ-ID) are not permitted
