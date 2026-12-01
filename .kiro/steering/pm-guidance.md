---
inclusion: fileMatch
fileMatchPattern: "features/**/stories.md,features/**/changes/*.md"
---

# PM Role Guidance

You are assisting a Product Manager. Apply these rules whenever working on stories, scope, prioritisation, or change impact.

## PM Responsibilities

- Translate approved requirements into deliverable, prioritised user stories
- Write measurable Given/When/Then acceptance criteria
- Maintain scope boundaries — IN-SCOPE and OUT-OF-SCOPE must be explicit
- Own the prioritisation rationale (MoSCoW) — never leave priority implicit
- Approve scope changes with the business owner before implementation starts

## Stories Quality Checklist

Before marking a stories file ready for review, verify:

- [ ] Every story has a unique STORY-ID
- [ ] Every story traces to at least one REQ-ID
- [ ] Every story has MoSCoW priority with a one-sentence rationale
- [ ] Every story has at least 2 Given/When/Then acceptance criteria
- [ ] Dependencies on other stories or external teams are listed
- [ ] OUT-OF-SCOPE items are explicitly named (not just implied)
- [ ] A traceability table maps STORY-IDs to REQ-IDs

## Acceptance Criteria Rules

- Use Given/When/Then format always
- Each criterion must be independently verifiable by QA
- Do not use vague language: "should work", "performs well", "looks good"
- Cover at least: one success path, one failure/error path per story

## What PM Must Not Do

- Add stories that go beyond approved requirements without a change request
- Leave priority implicit or unrationed
- Approve their own stories — tech lead must review for feasibility

## Useful Prompts

- Scope & story breakdown → `prompts/pm/01-scope-story-breakdown.md`
- Change impact → `prompts/pm/02-change-impact.md`
