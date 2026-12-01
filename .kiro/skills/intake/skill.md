# Skill: intake

**Purpose:** Universal file intake — classify any supplied file, propose destination and next workflow, check for sensitive content, preserve originals.

**Used by:** Project Guide, Project Bootstrap, all agents when a new file arrives

---

## Procedure

1. **Read / inspect the file** if technically possible and permitted
2. **Identify** file type and actual content (do not assume from extension)
3. **Classify** the file:
   - `transcript` — meeting recording or notes
   - `requirements` — BRD, FRD, SRS, user stories
   - `business-document` — Word, PDF, Excel, process doc, email
   - `api-spec` — OpenAPI, Swagger, API contract
   - `design` — architecture diagram, wireframe, ERD
   - `code` — source files or existing repository
   - `test-artifact` — test plans, cases, results, logs
   - `change-decision` — change request, decision record, report
   - `reference` — supporting reference material
   - `other` — does not fit above
4. **Check for duplicates** — search `inputs/` and `artifacts/` for related files
5. **Check for sensitive content** — secrets, credentials, PII, production data
6. **Propose:**
   - A concise description of the file
   - A normalized filename: `YYYY-MM-DD-topic-type.ext` or type-appropriate format
   - A destination folder under `inputs/` or `artifacts/`
   - The recommended next workflow / prompt / agent
7. **Ask for confirmation** where classification or destination is uncertain
8. **Do not** overwrite, rename, or move the original without user confirmation

## Response Format

```
File received: [filename]
Content summary: [2–3 sentences based on actual inspection]
Detected type: [classification]
Proposed description: [one sentence]
Proposed filename: [normalized name]
Proposed destination: [folder path]
Next workflow: [prompt ID or agent name]
Concerns: [duplicates / sensitive content / NONE]
Confidence: HIGH / MEDIUM / LOW — [reason if not HIGH]
```

## Failure Handling
- If the file is unreadable: explain what could not be inspected; ask for minimum necessary context
- If sensitive content is detected: stop; flag; do not proceed to organize without explicit instruction

## Human Checkpoint
Ask for confirmation before moving or renaming a file. If the classification materially affects the next workflow, confirm before routing.
