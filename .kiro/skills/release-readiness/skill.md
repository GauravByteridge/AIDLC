# Skill: release-readiness

**Purpose:** Compile evidence-based release readiness report. Report findings — never make the release decision.

**Used by:** Release Agent

---

## Prerequisites
- Requirements, stories, test results, and change records all available

## Procedure

Audit each gate and mark: ✅ PASS | ⚠ CONDITIONAL | ❌ FAIL | ➖ N/A

1. **Requirements gate:** All MUST-feature REQs are APPROVED; no open questions without owner
2. **Stories gate:** All MUST stories are APPROVED; all MUST acceptance criteria have PASS status in test results
3. **Code gate:** All MUST story PRs merged to main; build and linter pass; no secrets committed
4. **Test gate:** Test plan APPROVED; all MUST story TCs are PASS or have an accepted conditional waiver; zero CRITICAL defects open; zero HIGH defects open (or each has owner + resolution timeline); regression suite passes
5. **Documentation gate:** Changelog updated; API docs updated if applicable
6. **Sign-off gate:** PM sign-off status; QA sign-off status; Tech lead sign-off status

Distinguish clearly: "evidence available" vs "not verified" vs "blocked" vs "approved by human."

Draft release notes from approved story titles.

Identify: deployment dependencies, rollback plan, monitoring/observability requirements.

## Quality Check
- No GO recommendation if any MUST story TC is FAIL or NOT-RUN
- No GO recommendation if any CRITICAL defect is open
- Conditional waivers are named and owned by a human
- Release notes only include approved stories

## Human Checkpoint
PM + QA lead + Tech lead review. Only the authorized release owner makes the final GO/NO-GO decision.

## Output
`features/[FEAT-ID]/release-readiness-[YYYY-MM-DD].md` (STATUS: DRAFT)
