# Skill: document-analysis

**Purpose:** Extract requirements, decisions, and gaps from formal business documents (BRD, FRD, SRS, Word, PDF, Excel, process docs, API specs).

**Used by:** BA Agent, Project Bootstrap

---

## Procedure

1. Inventory all supplied documents with filename, type, version/date if visible
2. For each document:
   a. Read/inspect content
   b. Classify: BRD / FRD / SRS / process doc / API spec / email / reference / other
   c. Extract: requirements, business rules, decisions, constraints, assumptions, open questions
   d. Map each extracted item to its source location (section, page, paragraph)
   e. Identify: duplicates with other documents, contradictions, gaps, missing acceptance criteria
3. Produce a source inventory log
4. Propose a standardized requirement set (STATUS: DRAFT — not yet the baseline)
5. BA reviews the extraction and mapping
6. Business stakeholders resolve business ambiguity
7. BA finalises drafts; approved via PR

## For Existing-Baseline Projects

Do NOT replace the existing approved baseline with a newly generated structure.  
Instead:
- Read the existing baseline first
- Compare new document against baseline
- Classify differences using the change management classification
- Raise conflicts and gaps; do not resolve them silently

## Quality Check
- Every extracted item cites its source
- Contradictions between documents are surfaced, not silently resolved
- Original source files remain unchanged

## Human Checkpoint
BA validates extraction and mapping before any requirement file is created or updated.

## Output
- `inputs/[type]/[normalized-filename]` — original preserved
- `artifacts/discovery/[FEAT-ID]-source-inventory.md` — inventory log
- `features/[FEAT-ID]/requirements.md` (STATUS: DRAFT) — after BA validation
