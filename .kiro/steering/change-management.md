---
inclusion: fileMatch
fileMatchPattern: "features/**/changes/**,artifacts/changes/**"
---

# Change Management Rules

## Classification (required before action)

Every incoming request must be classified before any artifact is changed.

| Class | Definition | Example |
|---|---|---|
| **CLARIFICATION** | Explains or restates approved intent; does NOT change behaviour | "What does 'active card' mean in REQ-003?" |
| **ADDITIVE** | Introduces new behaviour not in the baseline | "Add ability to freeze a lost card" |
| **SCOPE CHANGE** | Alters, removes, or replaces approved behaviour | "Change freeze to only block new transactions, not pending ones" |
| **DEFECT** | Actual behaviour contradicts approved requirement | "Card shows as frozen but transactions still go through" |
| **TECHNICAL IMPROVEMENT** | Implementation change, no product-behaviour change | "Refactor freeze service to reduce coupling" |
| **INCIDENT / HOTFIX** | Urgent production issue requiring immediate action | "Card freeze endpoint returning 500 in production" |

**A CLARIFICATION that changes behaviour must be reclassified as SCOPE CHANGE.**

## Change Workflow

1. Capture the request verbatim — do not paraphrase
2. Classify using the table above
3. If classification is unclear, ask BA before proceeding
4. For SCOPE CHANGE or ADDITIVE: perform full impact analysis (see `team/01-impact-analysis.md`)
5. Present classification + impact to PM and business owner
6. Human decides: APPROVE / REJECT / DEFER / SPLIT
7. Only after human decision: update affected artifacts (each by its owner)
8. All updates go through PRs

## Impact Dimensions (for SCOPE CHANGE and ADDITIVE)

| Dimension | What to check |
|---|---|
| Requirements | Which REQ-IDs are affected or added? |
| Business rules | Which BR-IDs are affected? |
| Stories | Which STORY-IDs are affected? New stories needed? |
| Design | Which design sections change? API, data model? |
| Code | Which files and modules are likely affected? |
| Tests | Which TC-IDs are affected? New TCs needed? Regression scope? |
| Documentation | Which docs become stale? |
| Schedule | Delay estimate? Sprint/release impact? |
| Dependencies | Other features or external systems affected? |

## Rules

- Do not let AI quietly rewrite the approved baseline — every change to an APPROVED artifact needs a CHG-ID and PR
- Record the original request verbatim in the change record
- Label every statement in the change analysis: FACT, ASSUMPTION, PROPOSAL, or QUESTION
- Rejected and deferred changes are recorded — do not erase them
- For INCIDENT / HOTFIX: a human incident owner must be named; document emergency decisions for post-incident review
