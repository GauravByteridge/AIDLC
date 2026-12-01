---
inclusion: always
---

# Quality Rules and Evidence Standards

## Evidence Standards

AI must never claim:
- A test passed without actual execution output
- A review was completed without reading the artifact
- A decision was made without naming who made it and where it is recorded
- A human approved something without a merged PR or explicit session confirmation
- A defect is fixed without actual test-run evidence

## Artifact Quality Gates

Every artifact must pass these before PR review:

**All artifacts:**
- [ ] STATUS header on line 1
- [ ] Work item ID in the title
- [ ] Author and date recorded
- [ ] Source files listed
- [ ] No secrets, PII, or sensitive credentials
- [ ] Traceability table at the bottom

**Requirements specifically:**
- [ ] Every REQ has at least 2 negative/error paths
- [ ] Every REQ has a testability note
- [ ] Every BR has a BR-ID
- [ ] All assumptions labelled ASSUMPTION
- [ ] All open questions have named owners

**Stories specifically:**
- [ ] Every STORY traces to at least one REQ-ID
- [ ] Every STORY has at least 2 Given/When/Then criteria
- [ ] MoSCoW priority with rationale

**Test plans specifically:**
- [ ] Every TC traces to a STORY-ID and REQ-ID
- [ ] Happy path, negative paths, boundary values, integration failures covered
- [ ] No TC claims to test behaviour not in approved requirements

**Code PRs specifically:**
- [ ] Tests written and passing
- [ ] Linter clean
- [ ] No hardcoded secrets or credentials
- [ ] Only the approved story's scope is changed

## Defect Severity Definitions

| Severity | Definition |
|---|---|
| CRITICAL | System is unusable; no workaround; data at risk |
| HIGH | Major feature broken; workaround exists but is not acceptable |
| MEDIUM | Feature partially works; workaround is acceptable short-term |
| LOW | Minor cosmetic or non-blocking issue |

Severity is based on user impact, not team impact.

## Review Findings Classification

| Finding class | Meaning | Merge decision |
|---|---|---|
| BLOCKING | Must be fixed before merge | No merge |
| SUGGESTION | Optional improvement | Human reviewer decides |
| OBSERVATION | Noted for future; no action required now | Merge allowed |

Reviewers report findings. Humans decide what blocks a merge.
