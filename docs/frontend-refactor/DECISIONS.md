# Frontend refactor decisions

## Accepted stack
| Technology | Purpose |
| --- | --- |
| React 19 | Frontend framework |
| TypeScript | Language |
| Vite | Build and development |
| Bun | Package manager |
| Tailwind CSS 4 | Styling |
| Base UI | UI primitives |
| Remix Icon | Icons |
| Zustand | State management |
| Dedicated sync layer | Centralized frontend synchronization |
| Vitest | Unit/component testing |
| Playwright | End-to-end testing |
| Existing Python backend | Unchanged business logic and API |

## Accepted scope and constraints
- Rewrite the frontend, preserve existing functionality and Python backend.
- Keep synchronization simple: use existing APIs and polling mechanisms, centralized in the frontend. SSE only if already supported by the backend; do not add backend SSE or change backend behavior for this refactor.
- Preserve existing Python tests and existing behavioral assertions; no unrelated test edits.
- No unrelated bug fixes or new features during migration; separate PRs.
- No direct modifications to main. Audit PRs are documentation only.
- OpenChamber is inspiration for the stack; further investigation is paused. Do not copy its monorepo or runtime architecture by default.
- Use GitHub Markdown documentation as the shared source of truth across conversations and agents.

## Deferred decisions
Exact component organization, design system, synchronization contracts, API schemas, build integration and detailed migration sequencing remain subject to the audit and review. Do not treat proposals as accepted implementation details.
