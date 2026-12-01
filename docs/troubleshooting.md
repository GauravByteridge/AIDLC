# Troubleshooting Guide

Common problems and how to resolve them.

---

## AI is producing requirements without reading the brief

**Cause:** The prompt did not specify source files or the brief is missing.  
**Fix:** Always include the brief file path in the SOURCE FILES section of the prompt. Confirm the brief is STATUS: APPROVED before running P03.

## AI is adding scope not in the requirements

**Cause:** The prompt did not explicitly state OUT OF SCOPE, or the story is not STATUS: APPROVED.  
**Fix:** Add an explicit OUT OF SCOPE section to the prompt. Confirm the story is APPROVED before running P09.

## AI is claiming tests passed

**Cause:** The test-analysis prompt was run without actual execution evidence.  
**Fix:** Provide actual test output (logs, CI results) in the INPUT section of P12. AI must not claim PASS without evidence.

## A requirement was silently changed

**Cause:** An artifact was edited directly without a CHG-ID.  
**Fix:** Revert the change. Run P14 Change Intake. Get PM/business-owner approval. Run P16 Artifact Update with the authorized CHG-ID.

## Hook is firing too noisily

**Cause:** The file filter is too broad.  
**Fix:** Edit the `fileFilter` in the hook YAML to narrow the pattern. Test on one file before broadening.

## Traceability links are broken

**Cause:** An ID was renamed, or an artifact was updated without updating the traceability table.  
**Fix:** Run P01 Context Reader to get a current state. Use the traceability-check hook output to find broken links. Run P16 Artifact Update for each affected file.

## Contributor has the wrong role or approval authority

**Cause:** `context/contributor-register.md` is out of date or was not committed.  
**Fix:** Update the contributor register. Submit a PR. Tech Lead approves the update.

## A change was implemented without impact analysis

**Cause:** P14 was skipped.  
**Fix:** Retrospectively run P15 Impact Analysis. Update affected artifacts. Raise a PR for each affected artifact owner.

## AI resolved a conflict between two approved artifacts silently

**Cause:** The prompt did not include a rule against silent conflict resolution.  
**Fix:** Always include in RULES: "Do not resolve conflicts silently — surface them and ask the authorized owner." Revert any silent changes.

## Hooks are not firing

**Cause:** The event type or file filter may not match the installed Kiro version.  
**Fix:** Check hook YAML syntax against the current Kiro docs. Start with the simplest possible filter to verify the hook fires, then narrow it.

## Context file is out of date

**Cause:** A meeting decision was not committed within 24 hours.  
**Fix:** Run P01 to get current state. Identify the gap. Commit the missing decision to the relevant artifact. Raise a PR.
