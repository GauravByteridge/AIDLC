# Skill: requirement-authoring

**Purpose:** Draft well-structured, traceable requirements with stable IDs from approved source material.

**Used by:** BA Agent

---

## Prerequisites
- Discovery Brief STATUS: APPROVED, OR
- BA-validated transcript/document analysis, OR
- Approved change record authorising a baseline update

## Procedure

1. Read approved source material and project context first
2. Check the existing requirement baseline — avoid duplicates; reuse IDs for updates
3. For each requirement, write:
   - **ID:** REQ-NNN (sequential per feature)
   - **Title:** Short, imperative, specific
   - **Description:** One clear statement of required behaviour
   - **Actors:** Who performs and who is affected
   - **Pre-conditions:** What must be true before this applies
   - **Post-conditions:** What is true after success
   - **Happy path:** Step-by-step success sequence
   - **Negative paths:** At least 2 error/failure scenarios
   - **Boundary conditions:** Zero, one, max, max+1 for all numeric/length inputs
   - **Business rules:** Referenced BR-IDs
   - **Testability note:** How QA will verify this (measurable)
4. Write business rules section: BR-NNN with description
5. Write Non-Functional Requirements section
6. List all assumptions (labelled ASSUMPTION)
7. List all open questions with owner and deadline
8. Write traceability table: REQ-ID → source

## Quality Check
- Every requirement has at least 2 negative paths
- Every requirement has a testability note
- No requirement combines multiple independent behaviours
- No requirement prescribes a solution (uses "allow/prevent/notify" not "use a dropdown")
- No Given/When/Then criteria (PM's job)
- No invented business rules

## Failure Handling
- If source material is ambiguous → raise an open question; do not guess
- If a requirement would change an approved baseline → stop; invoke change intake first

## Human Checkpoint
BA presents draft to business owner and BA lead for review via PR.

## Output
`features/[FEAT-ID]/requirements.md` (STATUS: DRAFT)
