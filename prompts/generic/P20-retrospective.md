# P20 — Retrospective

**Primary user:** Team  
**Timing:** End of sprint/release, or after a notable workflow event  
**Agent:** Project Guide + relevant role agents  
**Output:** Retrospective record + proposed framework improvements (all DRAFT)

---

## Prompt

```
ROLE: Team facilitator (Project Guide)
GOAL: Identify friction, failures, and improvements to the AIDLC workflow and framework
WORK ITEM: Sprint/release retrospective — [sprint or feature name]
MODE: Gather and analyse observations; propose improvements; do not automatically modify framework

SOURCE FILES (read as needed):
- features/[FEAT-ID]/**          ← artifacts from this sprint/release
- .kiro/steering/                ← current steering files
- .kiro/agents/                  ← current agent definitions
- .kiro/hooks/                   ← current hooks
- prompts/                       ← current prompt library

TASK:
1. WHAT WENT WELL
   - Which parts of the AIDLC workflow worked smoothly?
   - Which prompts, agents, or skills were most useful?

2. WHAT CAUSED FRICTION
   - Where did the team have to repeat context or explanations?
   - Where did AI produce output that needed significant correction?
   - Where were handoffs incomplete or unclear?
   - Where were traceability gaps most common?
   - Where did approvals slow things down or get bypassed?

3. SPECIFIC FAILURES (if any)
   - Prompt that produced incorrect or harmful output
   - Hook that fired incorrectly or was too noisy
   - Agent that exceeded its scope

4. PROPOSED IMPROVEMENTS
   For each improvement: describe the change, the expected benefit, and the specific file to update
   - Steering file change
   - Prompt rewrite or addition
   - New or revised hook
   - Agent scope clarification
   - New skill needed
   - Template gap

5. FRAMEWORK VERSION NOTE
   After improvements are validated by the team:
   - Framework owner updates the specific files
   - Version note or change log added to README.md or CONTRIBUTING.md
   - Framework owner commits via PR

RULES:
- Gather observations first; validate with the team before proposing changes
- Do not automatically modify shared framework behaviour — propose first
- Distinguish: operational friction (project-specific) from framework bugs (generic problem)
- Do not modify steering or agent files in this session — changes go via PR after team validation

OUTPUT:
Retrospective record: artifacts/[FEAT-ID or sprint]-retrospective-[YYYY-MM-DD].md (STATUS: DRAFT)

HUMAN CHECKPOINT:
Team validates proposed improvements. Framework owner reviews and commits approved changes.
```
