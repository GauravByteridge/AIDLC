# Skill: change-impact

**Purpose:** Classify an incoming change request and analyse its downstream impact across all AIDLC dimensions.

**Used by:** Change Analyst, BA Agent

---

## Prerequisites
- Incoming request captured verbatim
- Approved requirement baseline available

## Procedure

1. Read the approved requirement baseline first
2. Classify the request (one label, justified):
   - **CLARIFICATION** — restates intent; does NOT change behaviour
   - **ADDITIVE** — introduces new behaviour
   - **SCOPE CHANGE** — alters, removes, or replaces approved behaviour
   - **DEFECT** — actual behaviour contradicts an approved requirement
   - **TECHNICAL IMPROVEMENT** — implementation change, no product-behaviour change
   - **INCIDENT / HOTFIX** — urgent production issue
3. If classification is ambiguous, ask BA before proceeding
4. For CLARIFICATION: identify the ambiguous REQ-ID and suggest improved wording only
5. For ADDITIVE / SCOPE CHANGE, analyse impact across:
   - Requirements: REQ-IDs added/changed/retired
   - Business rules: BR-IDs affected
   - Stories: STORY-IDs affected; new stories needed
   - Design: sections, API, data model
   - Code: files and modules likely affected
   - Tests: TC-IDs affected; new TCs needed; regression scope
   - Documentation: stale docs
   - Schedule: delay estimate; sprint/release impact
6. List open questions with owner and decision deadline
7. Recommend: APPROVE / REJECT / DEFER / SPLIT with rationale

## Quality Check
- Classification is justified, not just asserted
- A CLARIFICATION does not change behaviour (if it does, reclassify)
- All affected IDs are listed
- Impact estimate has a basis

## Failure Handling
- Impact reveals unexpected cross-system effects → pause; notify Tech lead
- Stakeholder unavailable → record blocking question with deadline; do not assume approval

## Human Checkpoint
PM and business owner decide: APPROVE / REJECT / DEFER / SPLIT.

## Output
`features/[FEAT-ID]/changes/CHG-NNN.md` (STATUS: DRAFT)
