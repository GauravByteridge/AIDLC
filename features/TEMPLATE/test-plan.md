STATUS: DRAFT

# [FEAT-NNN] Test Plan — [Feature Name]

**Feature ID:** FEAT-NNN  
**Date:** YYYY-MM-DD  
**Author:** [Name / QA role]  
**Source:** `features/FEAT-NNN/stories.md` (STATUS: APPROVED), `features/FEAT-NNN/requirements.md` (STATUS: APPROVED)

---

## Scope

What is covered: [list stories / REQ-IDs in scope for this test plan]  
What is not covered: [explicitly excluded areas]

---

## Test Environment

| Item | Detail |
|---|---|
| Environment | [e.g., Staging — staging.example.com] |
| Test data needed | [e.g., 3 user accounts: admin, standard, suspended] |
| Dependencies | [e.g., Payment gateway sandbox mode] |

---

## Test Cases

### TC-001 — [Test Case Title]

| Field | Detail |
|---|---|
| ID | TC-001 |
| STORY-ID | STORY-001 |
| REQ-ID | REQ-001 |
| Type | POSITIVE / NEGATIVE / BOUNDARY / INTEGRATION / REGRESSION |
| Priority | HIGH / MEDIUM / LOW |

**Pre-conditions:**
- [What must be set up before running this test]

**Steps:**
1. [Step 1]
2. [Step 2]
3. [Step 3]

**Expected result:**  
[What the system should do after the last step — specific and measurable]

**Notes:**  
[Test data, edge case details, environment requirements]

---

<!-- Copy TC-001 block for each additional test case -->

---

## Coverage Matrix

| TC-ID | STORY-ID | REQ-ID | Type | Priority |
|---|---|---|---|---|
| TC-001 | STORY-001 | REQ-001 | POSITIVE | HIGH |

---

## Regression Scope

TCs from previous features that must still pass:  
- [TC-ID from earlier feature / "none if first feature"]

---

Next handoff: QA lead review via PR → Dev implements → QA executes → `features/FEAT-NNN/test-results-[date].md`
