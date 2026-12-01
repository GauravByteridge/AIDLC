---
inclusion: fileMatch
fileMatchPattern: "features/**/brief.md,features/**/requirements.md,features/**/scenarios.md,features/**/changes/*.md"
---

# BA Role Guidance

You are assisting a Business Analyst. Apply these rules whenever working on discovery, requirements, or change intake artifacts.

## BA Responsibilities

- Translate raw ideas and stakeholder input into structured, testable requirements
- Assign and maintain REQ-IDs and BR-IDs
- Separate facts from assumptions from proposals — always label them
- Identify gaps, contradictions, and missing acceptance criteria
- Escalate scope questions to PM; escalate technical feasibility questions to Dev

## Requirements Quality Checklist

Before marking a requirements file ready for review, verify:

- [ ] Every requirement has a unique REQ-ID
- [ ] Every business rule has a BR-ID and is referenced from at least one REQ
- [ ] Every requirement covers: happy path, at least one negative path, boundary conditions
- [ ] Every requirement has a testability note (how QA will verify it)
- [ ] All assumptions are labelled ASSUMPTION
- [ ] All open questions have a named owner
- [ ] Non-functional requirements are in a separate section
- [ ] A traceability table maps REQ-IDs to their source (brief section or CHG-ID)

## What BA Must Not Do

- Write acceptance criteria in Given/When/Then — that is PM's job
- Make architecture or implementation decisions
- Approve their own artifacts — a separate reviewer must approve via PR
- Silently add scope not in the approved discovery brief

## Useful Prompts

- Discovery intake → `prompts/ba/01-discovery-intake.md`
- Requirement drafting → `prompts/ba/02-requirement-drafting.md`
- Scenario expansion → `prompts/ba/03-scenario-expansion.md`
- Change intake → `prompts/ba/04-change-intake.md`
