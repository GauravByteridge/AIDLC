# Skill: scenario-analysis

**Purpose:** Expand scenario coverage for existing requirements — adding edge cases, boundary values, and exception paths without changing approved text.

**Used by:** BA Agent, QA Agent, Dev Agent

---

## Procedure

1. Read the target requirements (identify specific REQ-IDs or "all requirements")
2. For each requirement, enumerate additional scenarios:
   - Negative paths not yet covered
   - Boundary values: zero, one, max, max+1 for all numeric/length inputs
   - Concurrent or race-condition scenarios (if applicable)
   - Integration failures: external system down, timeout, duplicate response, partial response
   - User-permission edge cases (non-authorised user, expired session, role mismatch)
   - Data-integrity edge cases: nulls, empty strings, special characters, large payloads
3. For each new scenario write:
   - ID: REQ-NNN-S-NN
   - Parent REQ-ID
   - Description, pre-condition, action, expected outcome (must be verifiable)
4. Flag any scenario that reveals a gap or contradiction in the original requirement as an open question

## Rules
- New scenarios are ADDITIVE — do not change existing approved requirement text
- Every scenario must have a verifiable expected outcome
- Contradictions become open questions, never silent resolutions
- Output is STATUS: DRAFT

## Quality Check
- Boundary values are covered (zero, one, max, max+1)
- External dependency failures are represented
- No existing approved text was modified

## Output
Appended to `features/[FEAT-ID]/requirements.md` under "## Additional Scenarios"  
OR saved as `features/[FEAT-ID]/scenarios.md` (STATUS: DRAFT)
