# Project Context

> Fill this in once at the start of every project. AI reads this file before every session.

---

## Project Overview

**Project name:** [Project Name]  
**One-line description:** [What this system does for whom]  
**Status:** [Discovery / In development / Live]

## Business Goals

1. [Primary goal — measurable outcome]
2. [Secondary goal]
3. [Third goal if applicable]

## Actors / Users

| Actor | Role | Key goal in this system |
|---|---|---|
| [Actor 1] | [e.g., End customer] | [e.g., Place and track orders] |
| [Actor 2] | [e.g., Operations team] | [e.g., Manage fulfilment] |

## Technology Stack

| Layer | Technology | Notes |
|---|---|---|
| Frontend | [e.g., React 18] | [e.g., Next.js App Router] |
| Backend | [e.g., Node.js / Express] | |
| Database | [e.g., PostgreSQL 15] | |
| Infra | [e.g., AWS ECS + RDS] | |
| Auth | [e.g., Cognito] | |

## Key Constraints

- [e.g., Must comply with GDPR]
- [e.g., API must respond in < 500ms at p99]
- [e.g., No breaking changes to the public API before v2.0]

## Integrations

| System | Direction | Notes |
|---|---|---|
| [e.g., Stripe] | Inbound payment events | Webhook |
| [e.g., Sendgrid] | Outbound email | Transactional only |

## Working Conventions

- Branch naming: `feat/STORY-NNN-short-name` | `fix/CHG-NNN-description` | `chore/description`
- PR requires: 1 dev reviewer + 1 role reviewer (BA/PM/QA depending on artifact type)
- Merge strategy: Squash merge to main
- Release cadence: [e.g., Every 2 weeks]

## Out of Scope (for this project)

- [List things AI must never suggest or implement]
