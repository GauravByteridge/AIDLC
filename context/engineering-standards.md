# Engineering Standards

> Dev and QA read this before every implementation. AI enforces these in all code-related prompts.

---

## Code Style

- Language: [e.g., TypeScript strict mode]
- Formatter: [e.g., Prettier with project config]
- Linter: [e.g., ESLint with project rules]
- Max file length: [e.g., 300 lines — split if longer]
- Max function length: [e.g., 40 lines — extract if longer]

## Naming Conventions

| Thing | Convention | Example |
|---|---|---|
| Files | kebab-case | `order-service.ts` |
| Components | PascalCase | `OrderSummary.tsx` |
| Functions | camelCase | `calculateTotal()` |
| Constants | UPPER_SNAKE | `MAX_RETRY_COUNT` |
| DB tables | snake_case | `order_items` |

## Security Standards

- No hardcoded secrets, tokens, or credentials anywhere in the codebase
- All secrets via environment variables or secrets manager
- Parameterised queries only — no string interpolation in SQL
- Input validation on every public API endpoint
- Auth check before every data access function
- OWASP Top 10 considered for every new endpoint

## Error Handling

- Use typed errors — no untyped `catch (e: any)`
- Log errors with context (request ID, user ID if available) — never log PII
- Return structured error responses: `{ error: { code, message } }`
- Distinguish: validation errors (4xx) vs application errors (5xx)

## Testing Standards

- Unit tests: required for all new business logic
- Integration tests: required for every new API endpoint
- Test coverage target: [e.g., 80% line coverage for new code]
- Test file location: co-located with source (`.spec.ts` / `.test.ts`)
- Test data: use factories or fixtures — never production data

## Accessibility (UI only)

- All interactive elements must be keyboard-navigable
- All images must have descriptive `alt` text
- Colour contrast minimum: WCAG 2.1 AA
- Form fields must have associated `<label>` elements
- Use semantic HTML elements first; ARIA only when semantic HTML is insufficient

## Performance

- API endpoints: target < 200ms p99 for read, < 500ms p99 for write
- No N+1 queries — use eager loading or dataloaders
- Paginate all list endpoints — max page size: [e.g., 100]
- Cache read-heavy endpoints where data staleness is acceptable

## Git Conventions

- Branch: `feat/STORY-NNN-short-name` | `fix/CHG-NNN-description` | `chore/description`
- Commit message: `[STORY-NNN] Brief description of what changed`
- No merge commits on feature branches — rebase before PR
- Squash merge to main
