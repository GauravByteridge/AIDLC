# P21 — Onboarding a New Contributor

**Primary user:** Team Lead / existing team member welcoming a new contributor  
**Timing:** When a new person joins the project  
**Agent:** Project Guide  
**Output:** Onboarding summary (in-session) + contributor-register update (DRAFT)

---

## Prompt

```
ROLE: Project Guide
GOAL: Orient a new contributor to the project, their role, and the AIDLC workflow
WORK ITEM: Onboarding — [new contributor name]
MODE: Read-only orientation — do not make decisions on behalf of the new contributor

SOURCE FILES (read first):
- context/project-context.md
- context/contributor-register.md
- context/working-agreements.md
- README.md
- CONTRIBUTING.md
- .kiro/steering/role-ownership.md
- context/glossary.md

NEW CONTRIBUTOR INFO:
Name / identifier: [name or agreed identifier]
Role(s): [BA / PM / Dev / QA / Tech Lead / Business owner / other]
GitHub handle: [if known]
Start date: [YYYY-MM-DD]

TASK:
1. Explain the project: what it does, who the users are, current phase
2. Explain the AIDLC workflow: lifecycle, artifacts, approval chain
3. Explain the contributor's specific role:
   - What they own and what they don't
   - Which artifacts they should read first
   - Which prompts are most relevant to their role
   - What their first task likely is
4. Explain how to find work: artifacts folder structure, STATUS labels, open questions
5. Explain the GitHub workflow: branch naming, commit format, PR template, required reviewers
6. Explain what AI will and will not do (AI proposes; humans approve/commit/merge)
7. Identify any sensitive access or permissions that need to be granted by an authorized person
   — do not grant access automatically

RULES:
- Do not grant sensitive access automatically — flag it for the team lead
- Do not add the contributor to the contributor-register without confirmation
- Distinguish: project-specific context (what this project does) from generic AIDLC framework

OUTPUT:
In-session onboarding summary (not committed)

DRAFT UPDATE:
Propose an addition to context/contributor-register.md for team lead to review and commit.
```
