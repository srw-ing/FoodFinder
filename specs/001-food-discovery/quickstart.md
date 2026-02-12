# Quickstart: FoodFinder - Food Discovery

**Branch**: `001-food-discovery` | **Date**: 2026-02-12

## Prerequisites

- Node.js 22 LTS
- pnpm 9+
- Docker (for local Redis)
- Expo CLI (`npm install -g expo-cli`)
- Supabase account (free tier)
- Google Cloud account with Places API enabled

## 1. Clone and Install

```bash
git clone https://github.com/srw-ing/FoodFinder.git
cd FoodFinder
pnpm install
```

## 2. Environment Setup

Copy environment template and fill in values:

```bash
cp .env.example .env.local
```

Required environment variables:

```env
# Supabase
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
DATABASE_URL=postgresql://postgres:password@db.your-project.supabase.co:5432/postgres

# Google APIs
GOOGLE_PLACES_API_KEY=your-google-api-key

# Redis (local Docker)
REDIS_URL=redis://localhost:6379

# App
API_PORT=3001
WEB_PORT=3000
```

## 3. Start Local Services

```bash
# Start Redis
docker run -d --name foodfinder-redis -p 6379:6379 redis:7-alpine

# Run database migrations
pnpm --filter api db:migrate

# Seed categories and delivery platforms
pnpm --filter api db:seed
```

## 4. Start Development

```bash
# Start all apps (API + Web + Mobile)
pnpm dev

# Or start individually:
pnpm --filter api dev        # NestJS API on http://localhost:3001
pnpm --filter web dev        # Next.js on http://localhost:3000
pnpm --filter mobile dev     # Expo DevTools
```

## 5. Verify Setup

### API Health Check

```bash
curl http://localhost:3001/api/v1/categories
# Should return list of food categories
```

### Nearby Search Test

```bash
curl "http://localhost:3001/api/v1/restaurants/nearby?latitude=13.7563&longitude=100.5018&radius_km=2"
# Should return nearby restaurants (empty until sync runs)
```

### Sync Restaurant Data

```bash
# Run initial Google Places sync for target area
pnpm --filter api sync:restaurants -- --lat=13.7563 --lng=100.5018 --radius=5
```

## 6. Run Tests

```bash
# All tests
pnpm test

# Specific workspace
pnpm --filter api test
pnpm --filter shared test
pnpm --filter web test

# Watch mode
pnpm --filter api test:watch

# Mobile E2E (requires running Expo app)
pnpm --filter mobile test:e2e
```

## 7. Common Development Tasks

### Add a new food category

1. Add to seed data in `apps/api/src/modules/category/category.seed.ts`
2. Run `pnpm --filter api db:seed`

### Add a new delivery platform

1. Add platform to `apps/api/src/modules/delivery/delivery.seed.ts`
2. Define URL template pattern
3. Run `pnpm --filter api db:seed`

### Create a shared UI component

1. Create component in `packages/ui/components/`
2. Export from `packages/ui/index.ts`
3. Import in mobile or web app: `import { Component } from '@foodfinder/ui'`

### Create shared business logic

1. Create service in `packages/shared/services/`
2. Export from `packages/shared/index.ts`
3. Import in API or frontend: `import { service } from '@foodfinder/shared'`

## Project Scripts

| Command | Description |
|---------|-------------|
| `pnpm dev` | Start all apps in development mode |
| `pnpm build` | Build all apps for production |
| `pnpm test` | Run all tests |
| `pnpm lint` | Lint all workspaces |
| `pnpm typecheck` | TypeScript type checking |
| `pnpm format` | Format code with Prettier |
| `pnpm --filter <app> dev` | Start specific app |
| `pnpm --filter api db:migrate` | Run database migrations |
| `pnpm --filter api db:seed` | Seed database |
| `pnpm --filter api sync:restaurants` | Sync from Google Places |
