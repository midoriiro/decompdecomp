# Frontend refactor roadmap

Status: Phase 1 in progress; 0/10 phases complete. 8/19 phase 1 subtasks complete.
Source of truth for progress. See [decisions](DECISIONS.md), [target architecture](ARCHITECTURE.md), [migration](MIGRATION.md).

## 1. Audit existing frontend

### Technical preparation
- [x] Identify the technology stack
- [x] Identify OpenChamber's general architecture
- [x] Study the synchronization layer (initial exploration)
- [x] Validate the technology stack

OpenChamber exploration is paused. No further study is required for this audit.

### decompdecomp audit
- [x] Inventory frontend files — [report](audit/FILES.md)
- [x] Exhaustive feature inventory — [report](audit/FEATURES.md)
- [x] Map interfaces (pages, dialogs, panels, menus, forms) — static review complete (9/9 sections reviewed; reverse coverage and regression-test review corrections included in this PR); [interface checklist](audit/interfaces/README.md)
- [x] Analyze JavaScript and its dependencies — [report](audit/JAVASCRIPT.md)
- [ ] Analyze CSS and themes
- [ ] Map backend APIs
- [ ] Analyze state management
- [ ] Analyze synchronization
- [ ] Analyze data persistence
- [ ] Analyze external dependencies
- [ ] Analyze existing tests
- [ ] Analyze Windows packaging
- [ ] Identify technical debt
- [ ] Write audit report
- [ ] Write migration plan

Record evidence in audit/ as work progresses, including source revision and paths. The feature inventory must serve as the functional parity checklist. Do not mark audit tasks complete until reviewed.

## Remaining phases
- [ ] 2. Initialize React, Vite and TypeScript
- [ ] 3. Create design system and general layout
- [ ] 4. Create API client and event handling
- [ ] 5. Migrate projects and functions
- [ ] 6. Migrate agents and sessions
- [ ] 7. Migrate settings
- [ ] 8. Functional parity tests
- [ ] 9. Remove legacy frontend
- [ ] 10. Develop new features

## Working process
Read this roadmap and DECISIONS.md before each task. Use a separate discussion per workstream if helpful. Perform the task, present findings for review, then create a scoped PR. Update progress with reviewed changes; do not mark unmerged work as integrated. Keep main free of direct edits. During the audit, documentation only; no application code changes.
