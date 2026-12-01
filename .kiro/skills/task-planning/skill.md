# Skill: task-planning

**Purpose:** Break an approved technical design into ordered, trackable implementation tasks.

**Used by:** Dev Agent, Tech Lead agent

---

## Prerequisites
Design STATUS: APPROVED

## Procedure

1. Read approved design, stories, and engineering standards
2. Identify the required implementation sequence (what must come first — migrations, shared utilities)
3. For each task:
   - Assign TASK-ID (sequential per feature)
   - Write a short description
   - Map to STORY-ID
   - List files or components affected
   - Identify task dependencies (other TASK-IDs that must complete first)
   - Estimate: Small (< 2h) / Medium (2–8h) / Large (> 8h)
4. Flag tasks that are LARGE → suggest breaking them further
5. Flag tasks with external dependencies (other team, service, approval needed)

## Quality Check
- Every task maps to a STORY-ID
- Dependencies form a DAG (no circular dependencies)
- No task is so large it cannot be reviewed in one PR
- Security and test tasks are explicit (not assumed)

## Human Checkpoint
Developer reviews task plan with Tech lead before implementation starts.

## Output
`features/[FEAT-ID]/tasks.md` (STATUS: DRAFT)
