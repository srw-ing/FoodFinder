# Implementation Plan: FoodFinder - Food Discovery

**Branch**: `001-food-discovery` | **Date**: 2026-02-12 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-food-discovery/spec.md`

## Summary

FoodFinder is a cross-platform application (mobile + web) that helps users discover nearby food options based on their location. The system uses a Turborepo monorepo with React Native (Expo) for mobile, Next.js for web, NestJS + Fastify for the backend API, and Supabase (PostgreSQL + PostGIS) for storage and geospatial queries. Restaurant data is sourced from Google Places API and cached locally. The architecture centralizes business logic in shared packages and a dedicated service layer, enabling code reuse across all platforms.

## Technical Context

**Language/Version**: TypeScript 5.5+, Node.js 22 LTS
**Primary Dependencies**: React Native (Expo SDK 52), Next.js 15, NestJS 11 (Fastify adapter), Solito 5, TanStack Query 5, Zustand 5, Drizzle ORM
**Storage**: Supabase (PostgreSQL 15 + PostGIS), Redis 7 (geospatial caching)
**Testing**: Vitest, React Testing Library, Maestro (mobile E2E)
**Target Platform**: Android 12+, iOS 16+, Web (responsive, mobile-first)
**Project Type**: Monorepo (mobile + web + API + shared packages)
**Performance Goals**: API p95 < 200ms, page load < 3s on 4G, LCP < 2.5s, 10K concurrent users
**Constraints**: Initial JS bundle < 200KB gzipped, query execution < 100ms, Lighthouse 90+
**Scale/Scope**: Single metropolitan area (Thailand), ~5 screens mobile, ~4 pages web

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle | Status | How Addressed |
|-----------|--------|---------------|
| I. Code Quality First | PASS | ESLint + Prettier enforced via Turborepo pipeline; TypeScript strict mode; Husky pre-commit hooks |
| II. TDD (NON-NEGOTIABLE) | PASS | Vitest for unit/integration tests; Maestro for mobile E2E; acceptance tests from Given/When/Then scenarios; tests written before implementation |
| III. Reusable Components | PASS | Shared packages: `packages/shared` (business logic), `packages/ui` (design system components); Solito enables shared navigation |
| IV. Centralized Business Logic | PASS | All domain logic in `packages/shared/services/`; UI components are presentational only; NestJS services mirror shared logic for API |
| V. UX Consistency | PASS | Shared design system in `packages/ui`; consistent loading/error/empty states; WCAG 2.1 AA compliance; responsive layouts |
| VI. Performance First | PASS | Redis geospatial caching for sub-ms lookups; code splitting per route; lazy-loaded images; PostGIS indexed queries; bundle budget enforced |
| VII. Commit Early (NON-NEGOTIABLE) | PASS | Conventional commits via commitlint; Husky pre-commit runs lint + type check + unit tests; one commit per task |
| VIII. Leverage Skills & Tools | PASS | Vercel React Best Practices, React Native Skills, Composition Patterns consulted for component architecture |

## Project Structure

### Documentation (this feature)

```text
specs/001-food-discovery/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
│   └── api.yaml         # OpenAPI 3.1 specification
├── checklists/
│   └── requirements.md  # Spec quality checklist
└── tasks.md             # Phase 2 output (/speckit.tasks)
```

### Source Code (repository root)

```text
apps/
├── mobile/                    # React Native (Expo) app
│   ├── app/                   # Expo Router file-based routing
│   │   ├── (tabs)/            # Tab navigation
│   │   │   ├── index.tsx      # Discovery screen (US1)
│   │   │   ├── search.tsx     # Search screen (US5)
│   │   │   └── profile.tsx    # Preferences screen
│   │   └── restaurant/
│   │       └── [id].tsx       # Restaurant detail (US4 delivery links)
│   ├── components/            # Mobile-specific components
│   ├── app.json
│   └── package.json
├── web/                       # Next.js web app
│   ├── app/                   # App Router
│   │   ├── page.tsx           # Discovery page (US1)
│   │   ├── search/page.tsx    # Search page (US5)
│   │   └── restaurant/
│   │       └── [id]/page.tsx  # Restaurant detail (US4)
│   ├── components/            # Web-specific components
│   └── package.json
└── api/                       # NestJS backend
    ├── src/
    │   ├── modules/
    │   │   ├── restaurant/    # Restaurant CRUD + nearby search
    │   │   ├── category/      # Food categories
    │   │   ├── recommendation/# Random recommendation engine
    │   │   ├── user/          # User preferences
    │   │   └── delivery/      # Delivery platform links
    │   ├── common/            # Guards, interceptors, filters
    │   ├── config/            # Environment config
    │   └── main.ts
    ├── test/
    │   ├── unit/
    │   ├── integration/
    │   └── e2e/
    └── package.json

packages/
├── shared/                    # Shared business logic (framework-agnostic)
│   ├── services/
│   │   ├── restaurant.service.ts    # Restaurant discovery logic
│   │   ├── filter.service.ts        # Filtering logic
│   │   ├── recommendation.service.ts# Recommendation algorithm
│   │   └── location.service.ts      # Distance calculations
│   ├── types/                 # Shared TypeScript types/interfaces
│   ├── constants/             # Shared constants (categories, price ranges)
│   ├── utils/                 # Shared utilities
│   └── package.json
├── ui/                        # Shared UI components (design system)
│   ├── components/
│   │   ├── RestaurantCard.tsx
│   │   ├── FilterBar.tsx
│   │   ├── RecommendationCard.tsx
│   │   ├── SearchInput.tsx
│   │   ├── EmptyState.tsx
│   │   ├── LoadingState.tsx
│   │   └── ErrorState.tsx
│   └── package.json
└── config/                    # Shared config (ESLint, TypeScript, Vitest)
    ├── eslint/
    ├── typescript/
    └── package.json

turbo.json                     # Turborepo pipeline config
package.json                   # Root workspace config
```

**Structure Decision**: Monorepo with Turborepo. Three apps (mobile, web, api) share business logic via `packages/shared` and UI components via `packages/ui`. This structure enforces Constitution Principle IV (centralized business logic) and Principle III (reusable components) by design. NestJS API is separate from Next.js because mobile app requires a standalone API server.

## Complexity Tracking

> No constitution violations. Structure is justified by the multi-platform requirement (mobile + web + API).
