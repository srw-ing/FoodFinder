# Research: FoodFinder - Food Discovery

**Branch**: `001-food-discovery` | **Date**: 2026-02-12

## R1: Cross-Platform Framework

**Decision**: React Native with Expo (SDK 52+) for mobile, Next.js 15 for web, Solito 5 for shared navigation

**Rationale**:
- Expo provides managed workflow with `expo-location` for GPS, geofencing, and background location
- Solito 5 removes React Native Web dependency, enabling pure HTML + Next.js on web with Tailwind/ShadCN
- Monorepo structure (`apps/mobile`, `apps/web`, `packages/shared`) enables code sharing for business logic
- Constitution Principle VIII mandates using available React Native and Vercel skills

**Alternatives considered**:
- Flutter: Strong cross-platform but doesn't align with React/Vercel skill set
- Ionic/Capacitor: Weaker native performance for location-heavy apps
- Separate native apps: Too expensive for MVP, no code sharing

## R2: Backend Framework

**Decision**: NestJS with Fastify adapter

**Rationale**:
- NestJS provides modular architecture aligning with Constitution Principle IV (Centralized Business Logic)
- Fastify adapter delivers 50K RPS vs 17K RPS with Express adapter
- Built-in dependency injection, middleware, guards, and interceptors
- TypeScript-first with decorators matches the code quality requirements
- Separate backend (not Next.js API routes) because mobile app needs standalone API

**Alternatives considered**:
- Next.js API Routes: Insufficient for mobile-consumed API, no modular architecture
- Express: No built-in structure, harder to enforce Constitution principles at scale
- Fastify standalone: Less structured than NestJS, no DI

## R3: Database & Geospatial

**Decision**: Supabase (PostgreSQL 15 + PostGIS) with Redis for geospatial caching

**Rationale**:
- Supabase provides PostgreSQL with PostGIS extension pre-configured
- PostGIS `ST_DWithin` and `<->` operator for efficient nearby restaurant queries
- Built-in auth (Supabase Auth) reduces implementation scope
- Real-time subscriptions for live restaurant status updates
- Redis GEOSEARCH for sub-millisecond cached nearby lookups (hot data)
- Constitution Principle VI requires API p95 < 200ms; Redis caching ensures this

**Alternatives considered**:
- MongoDB geospatial: Less powerful than PostGIS for complex spatial queries
- Elasticsearch: Overkill for MVP, additional infrastructure cost
- Firebase: Vendor lock-in, weaker geospatial support

## R4: ORM

**Decision**: Drizzle ORM with drizzle-postgis extension

**Rationale**:
- Lightweight, type-safe SQL builder with zero overhead
- Built-in `point` geometry type; `drizzle-postgis` community extension for broader PostGIS support
- Drizzle Kit for schema migrations
- Better performance than Prisma for geospatial queries (closer to raw SQL)

**Alternatives considered**:
- Prisma: Heavier runtime, limited PostGIS support, query engine overhead
- TypeORM: Aging ecosystem, decorator-heavy, less type-safe
- Raw SQL: No type safety, harder to maintain

## R5: Restaurant Data Source

**Decision**: Google Places API (New) for MVP, with local caching in PostgreSQL

**Rationale**:
- Nearby Search (New) endpoint: `POST https://places.googleapis.com/v1/places:searchNearby`
- Field mask controls billing tier (Essentials/Pro SKUs based on fields requested)
- $200/month free credit covers ~6,600 Nearby Search requests at Pro tier
- Cache results in PostgreSQL to reduce API calls; refresh every 24-48 hours
- Best data quality for Southeast Asian cities (target market)

**Alternatives considered**:
- Foursquare Places API: Good data but weaker coverage in SE Asia
- Yelp Fusion API: Limited outside US/EU markets
- OpenStreetMap/Overpass: Free but inconsistent restaurant data quality

## R6: Geocoding (Manual Location Input)

**Decision**: Google Geocoding API (bundled with Maps Platform)

**Rationale**:
- Already using Google Places; single API key and billing account
- $200/month free credit shared across all Google Maps APIs
- Autocomplete for address suggestions as user types
- Strong coverage in Southeast Asian cities

**Alternatives considered**:
- Mapbox Geocoding: Good but adds separate billing; temporary results can't be stored
- OpenCage: 25K free requests/month but 1 req/s rate limit on free tier
- Nominatim: Free but rate-limited, no SLA

## R7: Delivery Platform Integration

**Decision**: Web URL redirection with platform detection fallback

**Rationale**:
- Deep link schemes (grab://, foodpanda://) are undocumented and unstable
- Web URLs are reliable: `https://food.grab.com/`, `https://www.foodpanda.com/`
- Use Universal Links (iOS) / App Links (Android) which auto-open native app if installed
- Fallback to web version if app not installed
- Store delivery platform URLs per restaurant in database

**Platforms for MVP (Thailand market)**:
- Grab Food: `https://food.grab.com/th/en/restaurant/{slug}`
- Foodpanda: `https://www.foodpanda.co.th/restaurant/{slug}`
- LINE MAN: `https://lineman.line.me/food/restaurant/{slug}`

**Alternatives considered**:
- Native deep links: Undocumented, break across app versions
- Partner API integration: Requires business agreements, out of MVP scope

## R8: Monorepo Tooling

**Decision**: Turborepo

**Rationale**:
- Vercel ecosystem alignment (Constitution Principle VIII)
- Fast incremental builds with remote caching
- Simple configuration vs Nx complexity
- First-class support for Next.js and React Native workspaces

**Alternatives considered**:
- Nx: More powerful but higher complexity, steeper learning curve
- pnpm workspaces alone: No build orchestration or caching
- Lerna: Deprecated/unmaintained

## R9: Testing Strategy

**Decision**: Vitest + React Testing Library + Maestro (mobile E2E)

**Rationale**:
- Vitest: Fast, Vite-compatible, ESM-native, Jest-compatible API
- React Testing Library: User-centric testing for both web and mobile components
- Maestro: YAML-based mobile E2E testing, easier than Detox, works with Expo
- Constitution Principle II requires TDD with Red-Green-Refactor cycle
- Acceptance tests (Given/When/Then) map to integration test suites

**Alternatives considered**:
- Jest: Slower than Vitest, CJS-first
- Detox: Complex setup, flaky, poor Expo support
- Cypress: Web-only, doesn't cover mobile

## R10: State Management

**Decision**: TanStack Query (server state) + Zustand (client state)

**Rationale**:
- TanStack Query handles API caching, pagination, background refetching (core for restaurant lists)
- Zustand for lightweight client state (filters, user preferences, UI state)
- Both work across React Native and Next.js
- No boilerplate vs Redux; aligns with simplicity principle

**Alternatives considered**:
- Redux Toolkit: Too much boilerplate for this app's needs
- Jotai/Recoil: Atomic state less intuitive for this use case
- SWR: Less feature-rich than TanStack Query for pagination/infinite scroll
