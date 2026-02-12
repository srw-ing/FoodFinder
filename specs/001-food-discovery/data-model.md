# Data Model: FoodFinder - Food Discovery

**Branch**: `001-food-discovery` | **Date**: 2026-02-12

## Entities

### User

Represents a registered user of the application.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Unique identifier |
| email | string | unique, not null | User email (from Supabase Auth) |
| display_name | string | nullable | Optional display name |
| default_latitude | decimal(10,8) | nullable | Saved default location lat |
| default_longitude | decimal(11,8) | nullable | Saved default location lng |
| default_radius_km | decimal(4,2) | default: 2.0 | Default search radius |
| created_at | timestamp | not null, default: now | Account creation time |
| updated_at | timestamp | not null, auto-update | Last modification time |

### Restaurant

Represents a food establishment. Populated from Google Places API and cached locally.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Internal unique identifier |
| google_place_id | string | unique, not null | Google Places API reference |
| name | string | not null | Restaurant name |
| location | geometry(Point, 4326) | not null, spatial index | PostGIS point (lng, lat) |
| address | string | not null | Formatted street address |
| price_level | integer | 1-4, nullable | Price indicator ($-$$$$) |
| rating | decimal(2,1) | 0.0-5.0, nullable | Average rating |
| photo_url | string | nullable | Primary photo URL |
| is_active | boolean | default: true | Whether listing is visible |
| last_synced_at | timestamp | not null | Last Google Places sync |
| created_at | timestamp | not null, default: now | Record creation time |
| updated_at | timestamp | not null, auto-update | Last modification time |

### OperatingHours

Stores weekly operating hours for each restaurant.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Unique identifier |
| restaurant_id | UUID | FK -> Restaurant, not null | Parent restaurant |
| day_of_week | integer | 0-6 (Sun-Sat), not null | Day of week |
| open_time | time | not null | Opening time |
| close_time | time | not null | Closing time |
| is_closed | boolean | default: false | Closed on this day |

**Composite unique**: (restaurant_id, day_of_week)

### FoodCategory

Represents a cuisine or food type classification.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Unique identifier |
| name | string | unique, not null | Category name (e.g., "Thai") |
| slug | string | unique, not null | URL-safe identifier |
| icon | string | nullable | Icon identifier or emoji |
| display_order | integer | default: 0 | Sort order for UI display |

### RestaurantCategory (Join Table)

Many-to-many relationship between restaurants and food categories.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| restaurant_id | UUID | FK -> Restaurant, not null | Restaurant reference |
| category_id | UUID | FK -> FoodCategory, not null | Category reference |

**Composite PK**: (restaurant_id, category_id)

### DeliveryPlatform

Represents a third-party delivery service.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Unique identifier |
| name | string | unique, not null | Platform name (e.g., "Grab Food") |
| slug | string | unique, not null | URL-safe identifier |
| icon_url | string | nullable | Platform logo URL |
| base_url | string | not null | Base URL for restaurant links |
| is_active | boolean | default: true | Whether platform is available |

### RestaurantDelivery (Join Table)

Links restaurants to their available delivery platforms with platform-specific URLs.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| restaurant_id | UUID | FK -> Restaurant, not null | Restaurant reference |
| platform_id | UUID | FK -> DeliveryPlatform, not null | Delivery platform reference |
| external_url | string | not null | Direct URL to restaurant on platform |

**Composite PK**: (restaurant_id, platform_id)

### UserPreference

Stores user-specific food preferences for recommendations.

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, auto-generated | Unique identifier |
| user_id | UUID | FK -> User, unique, not null | One preference set per user |
| preferred_category_ids | UUID[] | nullable | Array of preferred FoodCategory IDs |
| default_budget_min | integer | 1-4, nullable | Minimum price level filter |
| default_budget_max | integer | 1-4, nullable | Maximum price level filter |
| default_distance_km | decimal(4,2) | nullable | Default max distance filter |
| updated_at | timestamp | not null, auto-update | Last modification time |

## Relationships

```text
User 1──1 UserPreference
User 1──* (session history, future consideration)

Restaurant 1──* OperatingHours
Restaurant *──* FoodCategory (via RestaurantCategory)
Restaurant *──* DeliveryPlatform (via RestaurantDelivery)
```

## Indexes

| Table | Index | Type | Purpose |
|-------|-------|------|---------|
| Restaurant | location | GIST (spatial) | PostGIS nearby queries with ST_DWithin |
| Restaurant | google_place_id | B-tree (unique) | Deduplication during sync |
| Restaurant | is_active | B-tree | Filter inactive listings |
| OperatingHours | (restaurant_id, day_of_week) | B-tree (unique) | Lookup hours by day |
| RestaurantCategory | restaurant_id | B-tree | Join queries |
| RestaurantCategory | category_id | B-tree | Filter by category |
| FoodCategory | slug | B-tree (unique) | URL lookups |
| RestaurantDelivery | restaurant_id | B-tree | Join queries |

## Validation Rules

- **Location coordinates**: Latitude must be between -90 and 90; longitude between -180 and 180
- **Price level**: Must be integer 1-4 (maps to $, $$, $$$, $$$$)
- **Rating**: Must be decimal between 0.0 and 5.0
- **Operating hours**: close_time must be after open_time (or handle overnight spans)
- **Search radius**: Must be between 0.1 km and 50 km
- **Budget range**: budget_min must be <= budget_max when both are set

## Seed Data (MVP)

- **FoodCategory**: Thai, Japanese, Chinese, Korean, Italian, Pizza, Burgers, Coffee, Dessert, Seafood, Vegetarian, Street Food
- **DeliveryPlatform**: Grab Food, Foodpanda, LINE MAN
- **Restaurant**: Populated via Google Places API sync job for initial metropolitan area
