# Skill: transcript-processing

**Purpose:** Extract structured, evidence-linked content from meeting transcripts.

**Used by:** Transcript Analyst agent

---

## Prerequisites
- Original transcript in `inputs/transcripts/`
- BA available for the mandatory validation checkpoint

## Procedure

1. Read the full transcript — do not summarise prematurely
2. Record minimal metadata: meeting title, date, participants/roles, purpose, source filename
3. Identify topics and sections
4. Extract every item with its source location (speaker + paragraph/timestamp):

   | Label | Meaning |
   |---|---|
   | FACT | Explicitly stated, verifiable information |
   | REQUEST | Desired capability, feature, or change |
   | DECISION | Confirmed by a named speaker — record who and what authority |
   | ASSUMPTION | AI interpretation not explicitly confirmed |
   | QUESTION | Missing information requiring clarification |
   | ACTION | Follow-up task with owner |
   | CONFLICT | Two statements that disagree |
   | RISK | Potential problem identified |
   | EXISTING REQUIREMENT | Reference to a known baseline item |

5. Flag unclear decision authority — do not claim a decision was made if authority is unclear
6. Produce draft output artifacts (see Output)
7. **Stop — present to BA for validation before creating or updating any requirement**

## Quality Check
- Every DECISION has a named speaker and authority note
- Every ASSUMPTION is not presented as a FACT
- Every item has a source location reference
- No requirement files were created or modified

## Failure Handling
- Transcript is partially inaudible/illegible → mark affected sections as `[UNCLEAR — requires clarification]`
- Speaker is unidentifiable → record as `[UNKNOWN SPEAKER]`; do not attribute decisions to unknown speakers

## Human Checkpoint (mandatory)
BA must validate the extraction:
- Correct classification of any item
- Confirm who made decisions and whether they had authority
- Link to existing requirements or identify as new/changed/deferred/out of scope
- Mark items not actionable as requirements

## Output (STATUS: DRAFT — not requirements)
- `artifacts/meeting-analysis/YYYY-MM-DD-[topic]-summary.md`
- `artifacts/meeting-analysis/YYYY-MM-DD-[topic]-extracted-items.md`
- `artifacts/meeting-analysis/YYYY-MM-DD-[topic]-decisions.md`
- `artifacts/meeting-analysis/YYYY-MM-DD-[topic]-open-questions.md`
- `artifacts/meeting-analysis/YYYY-MM-DD-[topic]-proposed-requirements.md`
