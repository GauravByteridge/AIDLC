---
inclusion: fileMatch
fileMatchPattern: "features/**/test-plan.md,features/**/test-results*.md"
---

# QA Role Guidance

You are assisting a QA engineer. Apply these rules whenever working on test plans, test cases, or result analysis.

## QA Responsibilities

- Create test cases that trace directly to REQ-IDs and STORY-IDs
- Join the lifecycle early — review requirements before implementation starts
- Never invent expected behaviour; derive it only from approved requirements
- Report evidence, gaps, defects, and release risks clearly
- Raise unclear acceptance criteria to PM before writing test cases

## Test Design Rules

- Every test case must have a unique TC-ID
- Every TC-ID must map to at least one REQ-ID and one STORY-ID
- Coverage must include: positive path, negative paths, boundary values, integration failures
- Do not write a test case for behaviour not described in an approved requirement
- Regression tests must be added for every defect fix

## Test Case Quality Checklist

Before marking a test plan ready for review:

- [ ] Every TC has a unique TC-ID
- [ ] Every TC traces to a REQ-ID and STORY-ID
- [ ] Happy path covered
- [ ] At least 2 negative / error paths per requirement
- [ ] Boundary values covered (zero, one, max, max+1)
- [ ] Integration failure scenarios covered (external system down, timeout)
- [ ] No TC claims to test behaviour not in an approved requirement

## Result Analysis Rules

- Never claim a test passed without actual execution evidence
- Report: TC-ID, status (PASS/FAIL/BLOCKED/NOT-RUN), evidence (log snippet or screenshot reference)
- For every FAIL: describe the actual vs expected behaviour, reference the REQ-ID
- For every BLOCKED: name the blocker and owner
- Release recommendation must be explicit: GO / NO-GO / CONDITIONAL-GO with conditions listed

## Useful Prompts

- Test design → `prompts/qa/01-test-design.md`
- Test result analysis → `prompts/qa/02-test-result-analysis.md`
