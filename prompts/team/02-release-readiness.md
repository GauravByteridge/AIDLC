# Team Prompt 02 — Release Readiness Audit

**Trigger:** Preparing to release a feature. Need a go/no-go readiness check.  
**Mode:** Read all artifacts; produce a release readiness report  
**Output file:** `features/[FEAT-ID]/release-readiness-[date].md`

---

## Prompt

```
ROLE: Team (release readiness audit)
GOAL: Assess whether the feature is ready to release; produce a go/no-go report
WORK ITEM: [FEAT-ID] — [feature name]  |  Target release: [date or sprint]
MODE: Read-only audit of all artifacts and evidence

SOURCE FILES (read first — ALL that exist):
- features/[FEAT-ID]/requirements.md
- features/[FEAT-ID]/stories.md
- features/[FEAT-ID]/design.md
- features/[FEAT-ID]/test-plan.md
- features/[FEAT-ID]/test-results-[latest date].md
- context/working-agreements.md
- context/engineering-standards.md

CONSTRAINTS:
- This audit does not approve the release — a human PM and QA lead must do that
- Out of scope: [list explicitly]

TASK:
Audit each gate below and mark: ✅ PASS | ⚠ CONDITIONAL | ❌ FAIL | ➖ NOT APPLICABLE

1. REQUIREMENTS GATE
   - All requirements are STATUS: APPROVED
   - No open questions without an owner
   - No unapproved scope changes pending

2. STORIES GATE
   - All MUST stories are STATUS: APPROVED
   - All MUST stories have all acceptance criteria marked PASS in the latest test results

3. CODE GATE
   - All MUST story PRs are merged to main
   - Linter and build pass on main
   - No secrets or PII committed

4. TEST GATE
   - Test plan is STATUS: APPROVED
   - All MUST story TCs are PASS or have an accepted CONDITIONAL-GO waiver
   - Zero CRITICAL defects open
   - Zero HIGH defects open (or each has an owner + resolution timeline)
   - Regression suite pass

5. DOCUMENTATION GATE
   - Changelog updated
   - API docs updated (if applicable)
   - User-facing content reviewed (if applicable)

6. SIGN-OFF GATE
   - PM sign-off: [name / PENDING]
   - QA sign-off: [name / PENDING]
   - Tech lead sign-off: [name / PENDING]

OVERALL RECOMMENDATION (choose ONE):
- GO: all gates PASS or N/A; required sign-offs obtained
- CONDITIONAL-GO: list open items with named owners and deadlines
- NO-GO: list blocking gates; list what must be fixed

RULES:
- Do not mark GO if any MUST story TC is FAIL or NOT-RUN
- Do not mark GO if any CRITICAL defect is open
- Conditional waivers must be named and owned by a human
- Mark output STATUS: DRAFT

OUTPUT FORMAT:
File: features/[FEAT-ID]/release-readiness-[YYYY-MM-DD].md
First line: STATUS: DRAFT
Last line: Next handoff: PM + QA lead final sign-off via PR → release
```
