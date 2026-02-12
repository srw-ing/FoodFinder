# Tasks: FoodFinder - Food Discovery

**Input**: Design documents from `/specs/001-food-discovery/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/api.yaml

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (US1-US5, INFRA)
- Include exact file paths in descriptions

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Monorepo initialization, tooling, and project scaffolding

- [ ] T001 [INFRA] Initialize Turborepo monorepo with pnpm workspaces in root `package.json` and `turbo.json`
- [ ] T002 [INFRA] Configure shared TypeScript config in `packages/config/typescript/`
- [ ] T003 [P] [INFRA] Configure shared ESLint config with Prettier in `packages/config/eslint/`
- [ ] T004 [P] [INFRA] Set up Husky pre-commit hooks with commitlint (conventional commits) in root
- [ ] T005 [INFRA] Initialize NestJS app with Fastify adapter in `apps/api/`
- [ ] T006 [P] [INFRA] Initialize Expo (React Native) app with Expo Router in `apps/mobile/`
- [ ] T007 [P] [INFRA] Initialize Next.js 15 app with App Router in `apps/web/`
- [ ] T008 [INFRA] Initialize `packages/shared/` with TypeScript types, constants, and service stubs
- [ ] T009 [P] [INFRA] Initialize `packages/ui/` with shared component stubs (EmptyState, LoadingState, ErrorState)
- [ ] T010 [INFRA] Configure Vitest in `packages/config/` and add test scripts to all workspaces

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Database, auth, and core infrastructure that MUST be complete before ANY user story

**CRITICAL**: No user story work can begin until this phase is complete

- [ ] T011 [INFRA] Set up Supabase project and enable PostGIS extension
- [ ] T012 [INFRA] Configure Drizzle ORM with drizzle-postgis in `apps/api/src/config/database.ts`
- [ ] T013 [INFRA] Create database schema migrations for all entities (User, Restaurant, FoodCategory, OperatingHours, RestaurantCategory, DeliveryPlatform, RestaurantDelivery, UserPreference) per `data-model.md`
- [ ] T014 [INFRA] Create seed data for FoodCategory (12 categories) and DeliveryPlatform (Grab Food, Foodpanda, LINE MAN) in `apps/api/src/modules/category/category.seed.ts` and `apps/api/src/modules/delivery/delivery.seed.ts`
- [ ] T015 [P] [INFRA] Set up Redis connection and geospatial caching service in `apps/api/src/common/redis.service.ts`
- [ ] T016 [P] [INFRA] Configure Supabase Auth integration in `apps/api/src/common/auth.guard.ts`
- [ ] T017 [INFRA] Create shared TypeScript types/interfaces for all entities in `packages/shared/types/`
- [ ] T018 [P] [INFRA] Set up global exception filter and error response format in `apps/api/src/common/filters/`
- [ ] T019 [P] [INFRA] Configure CORS, helmet, rate limiting middleware in `apps/api/src/main.ts`
- [ ] T020 [INFRA] Create Google Places API sync service in `apps/api/src/modules/restaurant/places-sync.service.ts`

**Checkpoint**: Foundation ready — user story implementation can now begin

---

## Phase 3: User Story 1 — Discover Nearby Food (Priority: P1) MVP

**Goal**: Users see food options near their current location sorted by distance
**Independent Test**: Open app, grant location, verify nearby food options appear within 3 seconds

### Tests for User Story 1

> **Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T021 [P] [US1] Unit test for nearby restaurant query service in `apps/api/test/unit/restaurant.service.spec.ts`
- [ ] T022 [P] [US1] Integration test for GET /restaurants/nearby endpoint in `apps/api/test/integration/restaurants-nearby.spec.ts`
- [ ] T023 [P] [US1] Unit test for distance calculation utility in `packages/shared/services/__tests__/location.service.spec.ts`

### Implementation for User Story 1

- [ ] T024 [US1] Implement location.service.ts (distance calc, coordinate validation) in `packages/shared/services/location.service.ts`
- [ ] T025 [US1] Implement restaurant.service.ts (nearby query with PostGIS ST_DWithin) in `apps/api/src/modules/restaurant/restaurant.service.ts`
- [ ] T026 [US1] Implement restaurant.controller.ts (GET /restaurants/nearby with query params) in `apps/api/src/modules/restaurant/restaurant.controller.ts`
- [ ] T027 [US1] Implement RestaurantCard shared component in `packages/ui/components/RestaurantCard.tsx`
- [ ] T028 [P] [US1] Implement EmptyState component (no results messaging) in `packages/ui/components/EmptyState.tsx`
- [ ] T029 [US1] Implement Discovery screen (mobile) with location permission, restaurant list in `apps/mobile/app/(tabs)/index.tsx`
- [ ] T030 [P] [US1] Implement Discovery page (web) with geolocation API, restaurant list in `apps/web/app/page.tsx`
- [ ] T031 [US1] Implement manual location input with geocoding (GET /geocode) in `apps/api/src/modules/restaurant/geocode.controller.ts`
- [ ] T032 [US1] Add Redis geospatial caching for nearby queries in `apps/api/src/modules/restaurant/restaurant.service.ts`

**Checkpoint**: User Story 1 fully functional — users can discover nearby food

---

## Phase 4: User Story 2 — Filter Food Options (Priority: P2)

**Goal**: Users filter by budget, distance, and food category
**Independent Test**: Apply filter combinations and verify results update correctly

### Tests for User Story 2

- [ ] T033 [P] [US2] Unit test for filter.service.ts in `packages/shared/services/__tests__/filter.service.spec.ts`
- [ ] T034 [P] [US2] Integration test for filtered nearby search in `apps/api/test/integration/restaurants-filter.spec.ts`

### Implementation for User Story 2

- [ ] T035 [US2] Implement filter.service.ts (budget/distance/category filter logic) in `packages/shared/services/filter.service.ts`
- [ ] T036 [US2] Add filter query parameters to restaurant.service.ts nearby query in `apps/api/src/modules/restaurant/restaurant.service.ts`
- [ ] T037 [US2] Implement GET /categories endpoint in `apps/api/src/modules/category/category.controller.ts`
- [ ] T038 [US2] Implement FilterBar shared component in `packages/ui/components/FilterBar.tsx`
- [ ] T039 [US2] Integrate FilterBar into Discovery screen (mobile) in `apps/mobile/app/(tabs)/index.tsx`
- [ ] T040 [P] [US2] Integrate FilterBar into Discovery page (web) in `apps/web/app/page.tsx`
- [ ] T041 [US2] Implement empty state with filter relaxation suggestions

**Checkpoint**: Users can filter food options by budget, distance, and category

---

## Phase 5: User Story 3 — Get a Food Recommendation (Priority: P3)

**Goal**: "What should I eat?" returns a random nearby open restaurant weighted by preferences
**Independent Test**: Tap recommendation button, verify valid food option appears

### Tests for User Story 3

- [ ] T042 [P] [US3] Unit test for recommendation.service.ts in `packages/shared/services/__tests__/recommendation.service.spec.ts`
- [ ] T043 [P] [US3] Integration test for GET /restaurants/recommend in `apps/api/test/integration/restaurants-recommend.spec.ts`

### Implementation for User Story 3

- [ ] T044 [US3] Implement recommendation.service.ts (weighted random selection) in `packages/shared/services/recommendation.service.ts`
- [ ] T045 [US3] Implement GET /restaurants/recommend endpoint in `apps/api/src/modules/recommendation/recommendation.controller.ts`
- [ ] T046 [US3] Implement GET/PUT /users/me/preferences endpoints in `apps/api/src/modules/user/user.controller.ts`
- [ ] T047 [US3] Implement RecommendationCard shared component in `packages/ui/components/RecommendationCard.tsx`
- [ ] T048 [US3] Add "What should I eat?" button and recommendation modal to Discovery screen (mobile) in `apps/mobile/app/(tabs)/index.tsx`
- [ ] T049 [P] [US3] Add recommendation feature to Discovery page (web) in `apps/web/app/page.tsx`
- [ ] T050 [US3] Implement user preferences screen (mobile) in `apps/mobile/app/(tabs)/profile.tsx`

**Checkpoint**: Recommendation feature works with preference weighting

---

## Phase 6: User Story 4 — Access Delivery Options (Priority: P4)

**Goal**: Restaurant detail shows delivery platform links that redirect to external apps
**Independent Test**: View restaurant with delivery options, verify external app/URL opens

### Tests for User Story 4

- [ ] T051 [P] [US4] Integration test for restaurant detail with delivery links in `apps/api/test/integration/restaurant-detail.spec.ts`

### Implementation for User Story 4

- [ ] T052 [US4] Implement GET /restaurants/:id with delivery platform data in `apps/api/src/modules/restaurant/restaurant.controller.ts`
- [ ] T053 [US4] Implement Restaurant detail screen (mobile) with delivery links in `apps/mobile/app/restaurant/[id].tsx`
- [ ] T054 [P] [US4] Implement Restaurant detail page (web) with delivery links in `apps/web/app/restaurant/[id]/page.tsx`
- [ ] T055 [US4] Implement deep link / universal link handler for delivery platform redirection

**Checkpoint**: Users can access delivery options from restaurant details

---

## Phase 7: User Story 5 — Search for Specific Food (Priority: P5)

**Goal**: Users search by food name or restaurant name with results sorted by relevance + distance
**Independent Test**: Type queries, verify relevant results appear

### Tests for User Story 5

- [ ] T056 [P] [US5] Integration test for GET /restaurants/search in `apps/api/test/integration/restaurants-search.spec.ts`

### Implementation for User Story 5

- [ ] T057 [US5] Implement full-text search with PostgreSQL tsvector in `apps/api/src/modules/restaurant/restaurant.service.ts`
- [ ] T058 [US5] Implement GET /restaurants/search endpoint in `apps/api/src/modules/restaurant/restaurant.controller.ts`
- [ ] T059 [US5] Implement SearchInput shared component in `packages/ui/components/SearchInput.tsx`
- [ ] T060 [US5] Implement Search screen (mobile) in `apps/mobile/app/(tabs)/search.tsx`
- [ ] T061 [P] [US5] Implement Search page (web) in `apps/web/app/search/page.tsx`

**Checkpoint**: All user stories independently functional

---

## Phase 8: Polish & Cross-Cutting Concerns

**Purpose**: Quality, performance, and accessibility improvements across all stories

- [ ] T062 [P] Implement loading states (skeleton screens) across all screens/pages
- [ ] T063 [P] Implement error boundary and offline detection across mobile and web
- [ ] T064 Implement cursor-based pagination for restaurant lists (infinite scroll)
- [ ] T065 [P] Add accessibility attributes (ARIA labels, screen reader support) to all shared components
- [ ] T066 Performance optimization: lazy loading images, code splitting per route
- [ ] T067 [P] Add Lighthouse CI configuration and bundle size monitoring
- [ ] T068 Mobile E2E tests with Maestro for critical flows (US1 discovery, US3 recommendation)
- [ ] T069 Run quickstart.md validation — verify all setup steps work end-to-end

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies — start immediately
- **Phase 2 (Foundational)**: Depends on Phase 1 — BLOCKS all user stories
- **Phase 3-7 (User Stories)**: All depend on Phase 2 completion
  - US1 (P1) must complete first (provides restaurant listing infrastructure)
  - US2 (P2) depends on US1 (extends the same listing with filters)
  - US3 (P3) depends on US1 (needs nearby query)
  - US4 (P4) depends on US1 (needs restaurant detail)
  - US5 (P5) depends on US1 (needs listing infrastructure)
- **Phase 8 (Polish)**: After all desired user stories

### Within Each User Story

- Tests MUST be written and FAIL before implementation
- Shared services before API endpoints
- API endpoints before UI screens
- Mobile and web screens can run in parallel (marked [P])
- Commit after each task

### Parallel Opportunities

- T003, T004 (ESLint, Husky) in parallel
- T006, T007 (Expo, Next.js init) in parallel
- T015, T016, T018, T019 (Redis, Auth, Filters, CORS) in parallel
- T021, T022, T023 (US1 tests) in parallel
- T029 mobile, T030 web in parallel for each user story
- All [P]-marked tasks within a phase can run in parallel

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test discovery flow end-to-end
5. Deploy to staging

### Incremental Delivery

1. Setup + Foundational -> Foundation ready
2. US1 (Discover) -> Test -> Deploy (MVP!)
3. US2 (Filter) -> Test -> Deploy
4. US3 (Recommend) -> Test -> Deploy
5. US4 (Delivery) -> Test -> Deploy
6. US5 (Search) -> Test -> Deploy
7. Polish -> Final deploy

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story
- Commit after each task per Constitution Principle VII
- Tests first per Constitution Principle II
- Business logic in `packages/shared/` per Constitution Principle IV
- Reusable components in `packages/ui/` per Constitution Principle III
