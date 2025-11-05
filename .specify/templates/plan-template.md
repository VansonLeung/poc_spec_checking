# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
  
  NOTE: Default tech stack from constitution: Node.js/Express (backend), Vite/React/shadcn (frontend).
  Use these unless project requirements specify different technologies.
-->

**Language/Version**: [e.g., JavaScript ES6+, Node.js 18+ LTS (backend), or specify if different]  
**Primary Dependencies**: 
  - Backend: [e.g., Express.js, middleware libraries, or NEEDS CLARIFICATION]
  - Frontend: [e.g., React.js, Vite, shadcn/ui, or NEEDS CLARIFICATION]  
**Storage**: [if applicable, e.g., PostgreSQL, MongoDB, Redis, files or N/A]  
**Testing**: [e.g., Jest/Vitest (unit), Supertest (API), React Testing Library (UI), or NEEDS CLARIFICATION]  
**Target Platform**: [e.g., Node.js server + modern browsers (Chrome/Firefox/Safari), or NEEDS CLARIFICATION]
**Project Type**: [single/web/mobile - determines source structure]  
**Performance Goals**: [domain-specific, e.g., 1000 req/s, <200ms UI response, 60 fps or NEEDS CLARIFICATION]  
**Constraints**: [domain-specific, e.g., <200ms p95, <512MB memory, offline-capable or NEEDS CLARIFICATION]  
**Scale/Scope**: [domain-specific, e.g., 10k users, 100 API endpoints, 50 components or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

### I. Modular Architecture & Separation of Concerns
- [ ] Module boundaries clearly defined with single responsibilities
- [ ] Inter-module communication via callbacks/events/DI (no direct coupling)
- [ ] Dependencies explicit and invertible
- [ ] Each module independently testable

### II. Code Quality & Readability
- [ ] Naming conventions established and documented
- [ ] Complexity limits defined (functions <50 lines, <3 nesting levels)
- [ ] Linting/formatting tools configured
- [ ] Code review checklist includes clarity checks

### III. Test-Driven Development & Testing Standards
- [ ] TDD workflow defined (Red-Green-Refactor)
- [ ] Test hierarchy planned (unit/contract/integration)
- [ ] Coverage target set (≥80%)
- [ ] Test independence verified (no external service dependencies without mocks)

### IV. User Experience Consistency
- [ ] Interface patterns documented (CLI/API/UI conventions)
- [ ] Error message format standardized (actionable, clear)
- [ ] Output formats defined (human-readable + machine-parseable)
- [ ] User journey scenarios validated

### V. Performance & Observability
- [ ] Performance budgets defined for critical paths
- [ ] Structured logging framework configured
- [ ] Resource limits established for long-running processes
- [ ] Observability strategy defined (logs/metrics/traces)

**Violations requiring justification**: [List any principle violations with rationale, or "None"]

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., backend/src/routes, frontend/src/components/auth). 
  The delivered plan must not include Option labels.
  
  NOTE: Constitution defaults to Node.js/Express + Vite/React stack (web app structure).
-->

```text
# [REMOVE IF UNUSED] Option 1: Web application (DEFAULT for Node.js/Express + React/Vite)
backend/
├── src/
│   ├── routes/           # Express route handlers (modular per feature)
│   ├── middleware/       # Express middleware (auth, logging, error handling)
│   ├── services/         # Business logic (callbacks for inter-service communication)
│   ├── models/           # Data models
│   └── config/           # Configuration and environment
├── tests/
│   ├── unit/            # Unit tests for services/models
│   ├── integration/     # API integration tests
│   └── contract/        # API contract tests
└── package.json

frontend/
├── src/
│   ├── components/       # React components (shadcn/ui + custom)
│   ├── hooks/           # Custom React hooks (reusable logic)
│   ├── services/        # API client layer (no direct fetch in components)
│   ├── pages/           # Page-level components
│   ├── lib/             # Utilities and helpers
│   └── styles/          # Global styles and theme
├── tests/
│   ├── unit/            # Component unit tests
│   └── integration/     # E2E or integration tests
└── package.json

# [REMOVE IF UNUSED] Option 2: Single project (when no frontend or very simple CLI)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above. For web apps, explain backend/frontend separation and
how they communicate (REST API, contracts, etc.)]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
