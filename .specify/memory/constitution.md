<!--
  Sync Impact Report
  ==================
  Version change: 1.0.0 → 1.0.1 (PATCH — project name correction)

  Modified:
    - Title: "Test Project Constitution" → "FoodFinder Constitution"

  Templates status:
    - .specify/templates/plan-template.md ✅ aligned
    - .specify/templates/spec-template.md ✅ aligned
    - .specify/templates/tasks-template.md ✅ aligned

  Deferred items: None
-->

# FoodFinder Constitution

## Core Principles

### I. Code Quality First

- All code MUST follow consistent formatting, linting, and naming conventions enforced by automated tooling.
- Every function and module MUST have a single, clear responsibility (Single Responsibility Principle).
- Code MUST be self-documenting through meaningful variable names, function names, and structure; comments are reserved for explaining *why*, not *what*.
- Dead code, unused imports, and unreachable branches MUST be removed immediately — never commented out.
- All warnings from linters and type checkers MUST be resolved before merge; zero-warning policy is enforced.

### II. Test-Driven Development (NON-NEGOTIABLE)

- Every feature MUST follow the Red-Green-Refactor cycle strictly:
  1. Write failing tests that define the expected behavior.
  2. Implement the minimum code to make tests pass.
  3. Refactor while keeping all tests green.
- Unit tests MUST cover all public functions and edge cases.
- Integration tests MUST cover all cross-module interactions, API contracts, and data flows.
- Test coverage MUST NOT decrease with any commit; new code MUST include corresponding tests.
- Tests MUST be deterministic, isolated, and fast — no shared mutable state between test cases.
- Acceptance tests derived from user story scenarios (Given/When/Then) MUST exist for every user story before implementation begins.

### III. Reusable Components & Functions

- Before writing new code, developers MUST search for existing components, utilities, or functions that can be reused or extended.
- Every component or function that serves a generalizable purpose MUST be extracted into a shared module (e.g., `components/shared/`, `lib/`, `utils/`).
- Shared components MUST have well-defined props/interfaces, sensible defaults, and be independently testable.
- Duplication of logic across two or more locations is prohibited — extract to a shared abstraction on the second occurrence (Rule of Two).
- Reusable components MUST be documented with usage examples in their respective files or storybook entries.

### IV. Centralized Business Logic

- All business rules and domain logic MUST reside in dedicated service layers or domain modules — never in UI components, API route handlers, or database query files.
- UI components MUST be purely presentational or compositional; they MUST delegate all business decisions to centralized services.
- A single source of truth MUST exist for every business rule; no rule may be defined or duplicated in multiple locations.
- Business logic modules MUST expose clean interfaces that are framework-agnostic, enabling reuse across web, mobile, CLI, or API contexts.
- Changes to business rules MUST require modification in exactly one location; if a rule change requires edits in multiple files, the architecture MUST be refactored.

### V. User Experience Consistency

- All UI elements MUST follow a unified design system with consistent spacing, typography, color palette, and interaction patterns.
- Navigation patterns, loading states, error messages, and empty states MUST behave identically across all screens and flows.
- Accessibility (a11y) MUST be treated as a requirement, not an enhancement: all interactive elements MUST be keyboard-navigable, screen-reader compatible, and meet WCAG 2.1 AA standards.
- Responsive design MUST be implemented for all user-facing screens; layouts MUST adapt gracefully to mobile, tablet, and desktop viewports.
- User feedback (success confirmations, error messages, progress indicators) MUST be immediate, clear, and actionable.

### VI. Performance First

- Page load time MUST NOT exceed 3 seconds on a standard 4G connection; Time to Interactive (TTI) MUST be under 5 seconds.
- API response times MUST be under 200ms for p95 and under 500ms for p99.
- Bundle size MUST be monitored and optimized: lazy loading, code splitting, and tree shaking MUST be applied where applicable.
- Database queries MUST be optimized with proper indexing; N+1 query patterns are prohibited.
- Images and assets MUST be optimized (compressed, properly sized, lazy-loaded) before deployment.
- Performance regression tests MUST be included in CI pipelines; any measurable degradation MUST block the merge.

### VII. Commit Early, Commit Often (NON-NEGOTIABLE)

- Every logical unit of work MUST be committed immediately upon completion — never batch multiple unrelated changes into a single commit.
- Commits MUST follow conventional commit format: `type(scope): description` (e.g., `feat(auth): add login form validation`).
- Each commit MUST leave the codebase in a working state; broken commits are prohibited on all branches.
- Feature branches MUST be used for all work; direct commits to main/master are prohibited.
- Commits act as safety checkpoints — when in doubt, commit. It is always easier to squash later than to recover lost work.
- Every task completion, test pass, and refactoring step MUST result in a commit.

### VIII. Leverage Available Skills & Tools

- Developers MUST utilize available agent skills (Vercel Composition Patterns, React Best Practices, React Native Skills, Web Design Guidelines) when building components and features.
- Skill rules MUST be consulted before implementing UI components, state management, performance optimizations, or architectural patterns.
- Automated tooling (linters, formatters, type checkers, CI/CD) MUST be used to enforce standards rather than relying on manual review alone.
- When a skill or tool provides guidance on a pattern, that guidance MUST be followed unless a documented exception with justification exists.
- New tools and skills MUST be evaluated and adopted when they demonstrably improve code quality, developer productivity, or application performance.

## Performance Standards

- **Web Vitals targets**: LCP < 2.5s, FID < 100ms, CLS < 0.1.
- **API latency**: p50 < 100ms, p95 < 200ms, p99 < 500ms.
- **Bundle budget**: Initial JS bundle MUST NOT exceed 200KB gzipped; individual route chunks MUST NOT exceed 50KB gzipped.
- **Memory**: Client-side memory usage MUST NOT exceed 100MB during normal operation; memory leaks MUST be detected and resolved in development.
- **Database**: Query execution time MUST be monitored; queries exceeding 100ms MUST be optimized or justified.
- **Lighthouse score**: All pages MUST maintain a minimum score of 90 for Performance, Accessibility, Best Practices, and SEO.

## Development Workflow & Quality Gates

- **Branch strategy**: `main` is always deployable; all work happens on feature branches created from `main`.
- **Commit gate**: Every commit MUST pass linting, type checking, and unit tests locally before push.
- **PR requirements**: All pull requests MUST include tests, pass CI, and receive at least one approval before merge.
- **Pre-merge checklist**:
  1. All tests pass (unit, integration, acceptance).
  2. No linting or type errors.
  3. Performance benchmarks show no regression.
  4. Reusable components are extracted where applicable.
  5. Business logic resides in service/domain layer only.
  6. Accessibility requirements are met.
  7. Relevant agent skills have been consulted and applied.
- **Post-merge**: Automated deployment to staging; smoke tests MUST pass before production promotion.

## Governance

- This constitution supersedes all other development practices and guidelines in this project.
- Amendments MUST be documented with a clear rationale, approved by the project lead, and accompanied by a migration plan for existing code if applicable.
- Version changes follow semantic versioning: MAJOR for principle removals/redefinitions, MINOR for new principles or expanded guidance, PATCH for clarifications and wording fixes.
- All pull requests and code reviews MUST verify compliance with these principles; non-compliance MUST block merge.
- Complexity beyond what these principles describe MUST be justified in writing and approved before implementation.
- Compliance reviews MUST be conducted at least once per sprint/iteration to ensure ongoing adherence.

**Version**: 1.0.1 | **Ratified**: 2026-02-12 | **Last Amended**: 2026-02-12
