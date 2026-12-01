# AIDLC Workflow Reference

The end-to-end lifecycle with entry conditions, artifacts, and human gates.

---

## Lifecycle Overview

```
Bootstrap → Intake → Analysis → Requirements → Stories → Design → Tasks → Build → Test → PR → Release
              ↑___________________________ change/feedback loop ________________________________↑
```

---

## Step 0 — Project Bootstrap

**Entry:** New project starting  
**Prompt:** P00  
**Agent:** project-bootstrap  
**Output:** context/project-context.md, context/contributor-register.md, context/glossary.md  
**Human gate:** Tech Lead reviews and commits  

---

## Step 1 — Input Intake

**Entry:** Any new file, document, transcript, or idea arrives  
**Prompt:** intake hook auto-runs; then route to P02 or appropriate workflow  
**Agent:** project-guide → intake skill  
**Output:** Classified file in inputs/; intake log  
**Human gate:** File owner confirms classification and destination  

---

## Step 2 — Analysis and Extraction

**Entry:** Classified source material exists  
**Prompt:** P02 (transcripts/ideas) or document-analysis skill (formal docs)  
**Agent:** transcript-analyst or ba-agent  
**Output:** artifacts/meeting-analysis/ or artifacts/discovery/ (STATUS: DRAFT)  
**Human gate:** BA validates extraction  

---

## Step 3 — Discovery Brief

**Entry:** Raw material analysed; BA ready to structure it  
**Prompt:** P02 Discovery Intake  
**Agent:** ba-agent  
**Output:** features/FEAT-NNN/brief.md (STATUS: DRAFT)  
**Human gate:** Business owner approves via PR  

---

## Step 4 — Requirements Baseline

**Entry:** Brief STATUS: APPROVED  
**Prompt:** P03 Requirement Draft + P04 Requirement Review  
**Agent:** ba-agent  
**Output:** features/FEAT-NNN/requirements.md (STATUS: DRAFT)  
**Human gate:** Business owner + BA lead approve via PR  

---

## Step 5 — PM Refinement

**Entry:** Requirements STATUS: APPROVED  
**Prompt:** P05 Scope & Story Breakdown  
**Agent:** pm-agent  
**Output:** features/FEAT-NNN/stories.md (STATUS: DRAFT)  
**Human gate:** PM + Tech lead approve via PR  

---

## Step 6 — Technical Design

**Entry:** Stories STATUS: APPROVED  
**Prompt:** P07 Technical Feasibility  
**Agent:** tech-lead  
**Output:** features/FEAT-NNN/design.md (STATUS: DRAFT)  
**Human gate:** Tech lead + PM approve via PR  

---

## Step 7 — Task Planning

**Entry:** Design STATUS: APPROVED  
**Prompt:** P08 Task Planning  
**Agent:** dev-agent  
**Output:** features/FEAT-NNN/tasks.md (STATUS: DRAFT)  
**Human gate:** Developer reviews with Tech lead  

---

## Step 8 — Implementation

**Entry:** Tasks planned; developer ready  
**Prompt:** P09 Implementation  
**Agent:** dev-agent  
**Output:** Code on branch; tasks updated  
**Human gate:** Developer reviews diff; opens PR  

---

## Step 9 — QA and Validation

**Entry:** Stories APPROVED (QA starts early); code available for testing  
**Prompt:** P11 Test Design → execution → P12 Test Analysis  
**Agent:** qa-agent  
**Output:** features/FEAT-NNN/test-plan.md, test-results-*.md  
**Human gate:** QA lead reviews; PM + QA sign release recommendation  

---

## Step 10 — PR Review and Integration

**Entry:** Code and artifact PRs opened  
**Prompt:** P10 Code Review  
**Agent:** reviewer-agent  
**Output:** Review report  
**Human gate:** Authorized reviewer approves and merges in GitHub  

---

## Step 11 — Release Readiness

**Entry:** All MUST stories merged; QA sign-off in hand  
**Prompt:** P19 Release Readiness  
**Agent:** release-agent  
**Output:** features/FEAT-NNN/release-readiness-*.md  
**Human gate:** PM + QA + Tech lead review; authorized release owner decides  

---

## Step 12 — Change and Feedback

**Entry:** Any new request, defect, or feedback at any point  
**Prompt:** P14 Change Intake → P15 Impact Analysis → P16 Artifact Update  
**Agent:** change-analyst → artifact owner agents  
**Output:** changes/CHG-NNN.md; updated artifacts  
**Human gate:** PM + business owner decide; artifact owners update and commit  
