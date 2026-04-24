# Business questions

1. **What are the students with the best reputation?**  

   **Type:** Type 2  

   **Rationale:** Helps users identify trustworthy peers, improving safety and reliability in day-to-day marketplace interactions.

2. **What are the most viewed products of the week?**  

   **Type:** Type 2  

   **Rationale:** Surfaces trending items quickly, improving discovery and increasing user engagement. In addition, information can be sold to manufacturers

3. **What categories does this user visit the most?**  

   **Type:** Type 2

   **Rationale:** Enables personalized recommendations (e.g., “Based on your interests”), improving relevance of the home feed.

4. **How has listing creation evolved over time, and how does the trend change by daily, weekly, or monthly aggregation? (Yesid Piñeros)**  

   **Type:** Type 1  

   **Rationale:** Tracks platform activity trends and helps detect growth patterns, peaks, or drops in usage.

5. **What is the average time required for a seller to create and publish a listing?**  

   **Type:** Type 1 and 3 (type *)

   **Rationale:** Measures internal workflow efficiency and helps identify bottlenecks in the listing creation process using that specific feature.

6. **What percentage of listing creation attempts fail due to system errors?**  

   **Type:** Type 1  

   **Rationale:** Monitors platform reliability and internal process quality to detect technical issues early.


# Features

## 1) Authentication (Login / Signup)

Users can create an account and sign in using email and password.  
Each user has a unique identity in the marketplace, so actions (publishing, browsing, interacting with items) are tied to a specific account.  
This enables secure and controlled access to the app.

---

## 2) Sensor Integration (Camera)

Users can use the device camera while creating listings (and related profile flows) to capture product photos.  
Captured images are attached to listings and displayed to other users, improving listing quality and buyer confidence.

---

## 3) Smart Feature (Search + Ranking)

The app includes intelligent product search with relevance ranking.  
Instead of basic filtering, results are ordered by usefulness based on matches in product title and description, including typo-tolerant fuzzy matching (e.g., Levenshtein-based scoring).  
This improves discovery by surfacing the most relevant items first.

---

## 4) Context-Aware Connectivity

The app is aware of network connectivity status globally.  
When the device is offline, it adapts behavior by notifying the user and preventing network-dependent actions (such as sign in, product search, and publishing).  
This avoids unnecessary failures and improves usability.

---

## 5) Type-2 Analytics (User Activity Tracking)

The app records user interactions with listings, specifically tracking which publications each user has visited and how often.
This interaction data is then used to generate a personalized “Based on your activity” section on the Home screen, where the top 4 most visited listings are displayed.

This feature enhances UX by leveraging user behavior to provide more relevant and personalized content.

---

## 6) External Service Integration (Google Maps)

The app integrates real Google Maps features in Product Detail and Map views.  
It displays approximate product location and calculates distance between the user and the listed item.  
This location context helps users make better purchasing decisions.


# Analytics stack design

## Context

- The current backend already defines a minimal `User` model with `id`, `name`, `email`, and `rating`.
- The current app wiring only exposes `users` routes; marketplace domains such as listings and transactions are still missing.
- This model extends the current structure into a university-focused marketplace for students selling physical items and digital materials such as notes.

## Core assumptions

- Each listing has one seller.
- Buyers purchase listings directly; no auction model is included.
- Listings may represent physical goods or digital goods.
- Listing condition is limited to `new`, `used`, and `refurbished`.
- Analytics requirements imply operational tables for messages, searches, reviews, listing lifecycle, and user activity.

## Proposed transactional ER model

```mermaid
erDiagram
    UNIVERSITY {
        int id PK
        string name
        string country
        string city
        datetime created_at
    }

    PROGRAM {
        int id PK
        int university_id FK
        string name
        string faculty
        datetime created_at
    }

    USER {
        int id PK
        int university_id FK
        int program_id FK
        string name
        string email UK
        int rating
        boolean is_verified
        string student_code
        datetime created_at
        datetime last_login_at
    }

    CATEGORY {
        int id PK
        int parent_category_id FK
        string name
        string slug UK
        boolean is_active
        datetime created_at
    }

    LISTING {
        int id PK
        int seller_id FK
        int category_id FK
        string title
        string description
        string product_type
        string condition
        decimal price
        string currency
        string status
        boolean is_negotiable
        boolean is_digital
        int quantity_available
        string campus_pickup_point
        datetime created_at
        datetime published_at
        datetime sold_at
        datetime archived_at
    }

    LISTING_MEDIA {
        int id PK
        int listing_id FK
        string asset_url
        string media_type
        int sort_order
        datetime created_at
    }

    LISTING_STATUS_HISTORY {
        int id PK
        int listing_id FK
        int changed_by_user_id FK
        string from_status
        string to_status
        datetime changed_at
    }

    TRANSACTION {
        int id PK
        int listing_id FK
        int buyer_id FK
        int seller_id FK
        decimal listed_price
        decimal agreed_price
        string currency
        string status
        datetime created_at
        datetime completed_at
        datetime cancelled_at
    }

    MESSAGE_THREAD {
        int id PK
        int listing_id FK
        int buyer_id FK
        int seller_id FK
        datetime created_at
        datetime last_message_at
    }

    MESSAGE {
        int id PK
        int thread_id FK
        int sender_id FK
        string body
        boolean is_read
        datetime created_at
    }

    REVIEW {
        int id PK
        int transaction_id FK
        int reviewer_id FK
        int reviewee_id FK
        int rating
        string comment
        datetime created_at
    }

    SEARCH_EVENT {
        int id PK
        int user_id FK
        int category_id FK
        string query_text
        string sort_mode
        int results_count
        datetime created_at
    }

    USER_ACTIVITY_EVENT {
        int id PK
        int user_id FK
        int listing_id FK
        int transaction_id FK
        string event_type
        datetime created_at
    }

    UNIVERSITY ||--o{ PROGRAM : offers
    UNIVERSITY ||--o{ USER : enrolls
    PROGRAM ||--o{ USER : groups

    CATEGORY ||--o{ CATEGORY : parent_of
    CATEGORY ||--o{ LISTING : classifies
    CATEGORY ||--o{ SEARCH_EVENT : filters

    USER ||--o{ LISTING : sells
    USER ||--o{ TRANSACTION : buys
    USER ||--o{ TRANSACTION : fulfills
    USER ||--o{ MESSAGE_THREAD : starts
    USER ||--o{ MESSAGE : sends
    USER ||--o{ REVIEW : writes
    USER ||--o{ REVIEW : receives
    USER ||--o{ SEARCH_EVENT : searches
    USER ||--o{ USER_ACTIVITY_EVENT : performs
    USER ||--o{ LISTING_STATUS_HISTORY : updates

    LISTING ||--o{ LISTING_MEDIA : has
    LISTING ||--o{ LISTING_STATUS_HISTORY : changes
    LISTING ||--o| TRANSACTION : converts_to
    LISTING ||--o{ MESSAGE_THREAD : discussed_in
    LISTING ||--o{ USER_ACTIVITY_EVENT : triggers

    MESSAGE_THREAD ||--o{ MESSAGE : contains
    TRANSACTION ||--o{ REVIEW : receives
    TRANSACTION ||--o{ USER_ACTIVITY_EVENT : generates
```

## Entity responsibilities

- `USER`
  - Reuses the current backend user concept.
  - Adds university context and verification fields needed for trust and analytics.
- `UNIVERSITY` and `PROGRAM`
  - Support a student-centered marketplace and enable analytical cuts by campus or program.
- `CATEGORY`
  - Supports supply/demand and search analytics, with optional hierarchy.
- `LISTING`
  - Central sellable entity for items, notes, and other student offerings.
  - Stores listing condition, lifecycle timestamps, and commercial attributes.
- `LISTING_MEDIA`
  - Supports multiple photos or digital asset previews per listing.
- `LISTING_STATUS_HISTORY`
  - Preserves lifecycle events required for active listing calculations and operational auditing.
- `TRANSACTION`
  - Represents the conversion of a listing into an order or sale, including cancellation/completion timestamps.
- `MESSAGE_THREAD` and `MESSAGE`
  - Support buyer-seller conversations and the message-to-sale metric.
- `REVIEW`
  - Supports seller trust and quality analytics.
- `SEARCH_EVENT`
  - Required for most searched categories.
- `USER_ACTIVITY_EVENT`
  - Required for DAU/MAU and broader engagement analytics.

## Marketplace Andes Analytics Star Model

## Design approach

The analytical requirements span multiple behaviors:

- marketplace performance
- listing lifecycle
- user activity
- search demand
- messaging and trust

A single fact table would not model these metrics cleanly, so the warehouse should use a small constellation of star schemas that share conformed dimensions.

In this design, `dlt` lands raw and curated analytical tables in `DuckDB`, which then serves as the local analytical warehouse and query engine for the star models below.

## Metric-to-model mapping

| Analytics question | Primary fact table(s) | Key dimensions |
| --- | --- | --- |
| GMV | `fact_transactions` | date, listing, buyer, seller, category, university |
| Conversion rate | `fact_listings`, `fact_transactions` | date, listing, category, seller |
| Average time to sell | `fact_transactions` + listing lifecycle fields | date, listing, category, seller |
| Active listings per day | `fact_listing_daily_snapshot` | date, listing, category, seller |
| DAU / MAU | `fact_user_activity` | date, user, university, activity type |
| Listings per user | `fact_listings` | date, seller, category, university |
| Buyer vs seller ratio | `fact_transactions`, `fact_listings` | date, buyer, seller, university |
| Listings created vs sold per category | `fact_listings`, `fact_transactions` | date, category |
| Most searched categories | `fact_search_events` | date, user, category, university |
| Price distribution | `fact_listings` | date, category, condition |
| Average rating per seller | `fact_reviews` | date, seller, reviewer, university |
| Cancel rate | `fact_transactions` | date, seller, buyer, category |
| Message-to-sale ratio | `fact_messages`, `fact_transactions` | date, listing, buyer, seller |

## Conformed dimensions

```mermaid
erDiagram
    DIM_DATE {
        int date_key PK
        date full_date
        int year
        int quarter
        int month
        int day
        int weekday
        boolean is_weekend
    }

    DIM_UNIVERSITY {
        int university_key PK
        int university_id
        string name
        string country
        string city
    }

    DIM_PROGRAM {
        int program_key PK
        int program_id
        int university_id
        string name
        string faculty
    }

    DIM_USER {
        int user_key PK
        int user_id
        int university_id
        int program_id
        string email_domain
        boolean is_verified
        date user_created_date
        int current_rating
    }

    DIM_CATEGORY {
        int category_key PK
        int category_id
        int parent_category_id
        string category_name
        string parent_category_name
        string category_path
        boolean is_active
    }

    DIM_LISTING {
        int listing_key PK
        int listing_id
        int seller_user_id
        int category_id
        string product_type
        string condition
        boolean is_digital
        boolean is_negotiable
        string campus_pickup_point
        timestamp created_at
        timestamp published_at
    }

    DIM_ACTIVITY_TYPE {
        int activity_type_key PK
        string activity_type
        string activity_group
    }

    DIM_TRANSACTION_STATUS {
        int transaction_status_key PK
        string status
        boolean is_completed
        boolean is_cancelled
    }

    DIM_MESSAGE_CHANNEL {
        int message_channel_key PK
        string channel_name
    }
```

## Star schema 1: marketplace performance and listing lifecycle

```mermaid
erDiagram
    FACT_LISTINGS {
        bigint listing_fact_key PK
        int listing_key FK
        int seller_user_key FK
        int university_key FK
        int category_key FK
        int created_date_key FK
        decimal listed_price
        string listing_status
        int quantity_available
        int created_listing_count
    }

    FACT_TRANSACTIONS {
        bigint transaction_fact_key PK
        int transaction_id
        int listing_key FK
        int buyer_user_key FK
        int seller_user_key FK
        int university_key FK
        int category_key FK
        int transaction_date_key FK
        int transaction_status_key FK
        decimal listed_price
        decimal agreed_price
        int completion_count
        int cancellation_count
        int time_to_sell_hours
    }

    FACT_LISTING_DAILY_SNAPSHOT {
        bigint listing_snapshot_fact_key PK
        int listing_key FK
        int seller_user_key FK
        int university_key FK
        int category_key FK
        int snapshot_date_key FK
        boolean is_active
        boolean is_sold
        boolean is_available
        decimal listed_price
    }

    DIM_DATE ||--o{ FACT_LISTINGS : created_on
    DIM_DATE ||--o{ FACT_TRANSACTIONS : occurred_on
    DIM_DATE ||--o{ FACT_LISTING_DAILY_SNAPSHOT : snapshotted_on
    DIM_USER ||--o{ FACT_LISTINGS : seller
    DIM_USER ||--o{ FACT_TRANSACTIONS : buyer
    DIM_USER ||--o{ FACT_TRANSACTIONS : seller
    DIM_USER ||--o{ FACT_LISTING_DAILY_SNAPSHOT : seller
    DIM_UNIVERSITY ||--o{ FACT_LISTINGS : scoped_to
    DIM_UNIVERSITY ||--o{ FACT_TRANSACTIONS : scoped_to
    DIM_UNIVERSITY ||--o{ FACT_LISTING_DAILY_SNAPSHOT : scoped_to
    DIM_CATEGORY ||--o{ FACT_LISTINGS : grouped_by
    DIM_CATEGORY ||--o{ FACT_TRANSACTIONS : grouped_by
    DIM_CATEGORY ||--o{ FACT_LISTING_DAILY_SNAPSHOT : grouped_by
    DIM_LISTING ||--o{ FACT_LISTINGS : described_by
    DIM_LISTING ||--o{ FACT_TRANSACTIONS : sold_from
    DIM_LISTING ||--o{ FACT_LISTING_DAILY_SNAPSHOT : tracked_as
    DIM_TRANSACTION_STATUS ||--o{ FACT_TRANSACTIONS : typed_by
```

## Star schema 2: engagement, search, and messaging

```mermaid
erDiagram
    FACT_USER_ACTIVITY {
        bigint user_activity_fact_key PK
        int activity_event_id
        int date_key FK
        int user_key FK
        int university_key FK
        int listing_key FK
        int activity_type_key FK
        int activity_count
    }

    FACT_SEARCH_EVENTS {
        bigint search_fact_key PK
        int search_event_id
        int date_key FK
        int user_key FK
        int university_key FK
        int category_key FK
        string query_text
        int results_count
        int search_count
    }

    FACT_MESSAGES {
        bigint message_fact_key PK
        int message_id
        int date_key FK
        int listing_key FK
        int buyer_user_key FK
        int seller_user_key FK
        int message_channel_key FK
        int message_count
    }

    DIM_DATE ||--o{ FACT_USER_ACTIVITY : occurred_on
    DIM_DATE ||--o{ FACT_SEARCH_EVENTS : occurred_on
    DIM_DATE ||--o{ FACT_MESSAGES : occurred_on
    DIM_USER ||--o{ FACT_USER_ACTIVITY : performed_by
    DIM_USER ||--o{ FACT_SEARCH_EVENTS : searched_by
    DIM_USER ||--o{ FACT_MESSAGES : buyer
    DIM_USER ||--o{ FACT_MESSAGES : seller
    DIM_UNIVERSITY ||--o{ FACT_USER_ACTIVITY : scoped_to
    DIM_UNIVERSITY ||--o{ FACT_SEARCH_EVENTS : scoped_to
    DIM_CATEGORY ||--o{ FACT_SEARCH_EVENTS : grouped_by
    DIM_LISTING ||--o{ FACT_USER_ACTIVITY : related_to
    DIM_LISTING ||--o{ FACT_MESSAGES : related_to
    DIM_ACTIVITY_TYPE ||--o{ FACT_USER_ACTIVITY : typed_by
    DIM_MESSAGE_CHANNEL ||--o{ FACT_MESSAGES : typed_by
```

## Star schema 3: trust and quality

```mermaid
erDiagram
    FACT_REVIEWS {
        bigint review_fact_key PK
        int review_id
        int date_key FK
        int transaction_id
        int seller_user_key FK
        int reviewer_user_key FK
        int university_key FK
        int rating_value
        int review_count
    }

    DIM_DATE ||--o{ FACT_REVIEWS : occurred_on
    DIM_USER ||--o{ FACT_REVIEWS : seller
    DIM_USER ||--o{ FACT_REVIEWS : reviewer
    DIM_UNIVERSITY ||--o{ FACT_REVIEWS : scoped_to
```

## Grain by fact table

- `fact_listings`
  - One row per listing creation.
- `fact_transactions`
  - One row per transaction.
- `fact_listing_daily_snapshot`
  - One row per listing per day.
- `fact_user_activity`
  - One row per user activity event, or pre-aggregated one row per user/date/activity type if needed for scale.
- `fact_search_events`
  - One row per search event.
- `fact_messages`
  - One row per message, or pre-aggregated one row per conversation/date.
- `fact_reviews`
  - One row per review.

## `dlt` extraction outline

### Source tables expected from the operational model

- `user`
- `university`
- `program`
- `category`
- `listing`
- `listing_status_history`
- `transaction`
- `message_thread`
- `message`
- `review`
- `search_event`
- `user_activity_event`

### Target analytical engine

- `dlt` destination: `DuckDB`
- Raw landing layer: DuckDB raw tables loaded directly from operational extracts
- Curated layer: DuckDB tables or views implementing staging, dimensions, facts, and daily snapshots
- Consumption layer: DuckDB SQL queries answering the metrics in `docs/ANALYTICS.md`

### Load pattern

1. Extract operational tables from the application database with `dlt`.
2. Land them as raw staging tables in `DuckDB`.
3. Build cleaned staging models in `DuckDB` with standardized keys and timestamps.
4. Populate dimensions first.
5. Populate facts from staged operational events.
6. Build a daily snapshot process in `DuckDB` for active listing metrics.

### `dlt` flow

```mermaid
flowchart TD
    A[Operational PostgreSQL / SQLModel tables] --> B[dlt source extraction]
    B --> C[DuckDB raw staging tables]
    C --> D[DuckDB clean staging models]
    D --> E[DuckDB conformed dimensions]
    D --> F[DuckDB fact tables]
    D --> G[DuckDB daily snapshot builder]
    E --> H[DuckDB marketplace analytics marts]
    F --> H
    G --> H
```

## Transform notes by metric

- `GMV`
  - Sum `fact_transactions.agreed_price` where transaction status is completed.
- `Conversion rate`
  - Divide sold listings from `fact_transactions` by created listings from `fact_listings`.
- `Average time to sell`
  - Compute from `transaction.completed_at` or completed transaction date minus listing created timestamp.
- `Active listings per day`
  - Best served by `fact_listing_daily_snapshot`; avoid recalculating from raw state on every dashboard query.
- `DAU / MAU`
  - Use `fact_user_activity` with deduplication by user/date.
- `Buyer vs seller ratio`
  - Distinct buyers from `fact_transactions` and distinct sellers from `fact_listings`.
- `Most searched categories`
  - Use `fact_search_events`; if category is absent in a search, derive it from filters or map it to an `unknown` bucket.
- `Message-to-sale ratio`
  - Use `fact_messages` joined conceptually with completed transactions for the same listing or buyer-seller thread.


# Solution Architecture and rationale


## 1) Architectural Overview

The solution follows a **layered MVVM architecture** with **use-case orchestration** and **repository abstraction**.

At a high level:

- **Presentation layer**: Jetpack Compose screens + ViewModels + UI state
- **Domain layer**: business entities, use cases, repository contracts
- **Data layer**: Retrofit API clients, DTOs, mappers, repository implementations
- **Infrastructure/Platform layer**: Android sensors, connectivity, location, maps SDK, local session storage
- **Cross-cutting concerns**: analytics event logging, error handling, auth/session, connectivity awareness

This structure keeps UI concerns, business logic, and integration logic clearly separated.

---

## 2) Architectural Patterns

### 2.1 MVVM (Model-View-ViewModel)
- **View**: Compose screens render state and forward user intents.
- **ViewModel**: coordinates use cases, exposes immutable UI state.
- **Model**: domain entities and data contracts.

### 2.2 Repository Pattern
- Domain depends on repository interfaces, not API details.
- Data layer provides concrete repository implementations for remote/local sources.

### 2.3 Use Case Pattern
- Business operations are encapsulated as explicit use cases:
  - authentication actions
  - listing retrieval
  - smart search ranking
  - location-aware calculations

### 2.4 DTO/Mapper Pattern
- DTO ↔ Domain ↔ UI model transformations are isolated.
- Prevents API payload details from leaking into UI.

### 2.5 Dependency Injection (Composition Root)
- Dependencies are created centrally and injected into ViewModels.
- Reduces coupling and improves testability.

---

## 3) Architectural Tactics

- **Separation of concerns**: each layer has one clear responsibility.
- **Resilience and graceful degradation**: offline handling and location fallbacks avoid crashes.
- **Input validation**: location parsing validates malformed/out-of-range coordinates.
- **Observability**: analytics events logged with timestamps for business insights.
- **Security baseline**: authenticated access and session-based identity control.
- **Testability**: core logic (e.g., fuzzy ranking, parsers) isolated for unit testing.

---

## 4) Diagrams 

## Diagram A — System Context

<img width="1242" height="690" alt="Diagrama general App" src="https://github.com/user-attachments/assets/fa2049cf-faaa-41b0-986f-2fa2351475bb" />


---

## Diagram B — Container / Layer Diagram 

<img width="1288" height="1412" alt="Diagrama 2" src="https://github.com/user-attachments/assets/383fd2b2-30e3-4b0b-b0f3-acd457ff81fa" />




---

## Diagram C — Layered MVVM Architecture and Data Flow
This diagram shows the app’s layered MVVM architecture and end-to-end data flow: user actions go from View to ViewModel, business logic is coordinated by Use Cases, data access is abstracted through Repository, API responses are transformed via DTO/Mapper into Domain Entities, and UI is updated through UI State.
<img width="1738" height="1524" alt="Diagrama MVVM" src="https://github.com/user-attachments/assets/25e17302-56d4-47b3-b934-e1e03572d099" />


---

## 5) Rationale for Design Choices

### Why MVVM?
- Keeps UI declarative and simple.
- Makes state transitions explicit and predictable.
- Improves maintainability as features scale.

### Why Use Cases?
- Concentrates business rules in one place.
- Enables independent testing of core logic (search ranking, auth flows, location logic).
- Prevents business logic duplication across screens.

### Why Repository abstraction?
- Decouples domain logic from API format and transport.
- Allows future backend or caching changes with minimal UI impact.

### Why mappers and DTO isolation?
- Protects app layers from payload volatility.
- Supports robust parsing (e.g., flexible location input formats).
- Reduces runtime errors due to malformed external data.

### Why explicit connectivity + graceful fallback tactics?
- Improves UX in unstable network conditions.
- Prevents invalid operations and confusing failures.
- Keeps app behavior predictable and user-friendly.

### Why analytics as a cross-cutting concern?
- Captures usage insights without polluting feature logic.
- Enables product decisions (engagement, funnel analysis, feature adoption).

---

## 6) Quality Attributes Addressed

- **Maintainability**: clear layer boundaries and contracts.
- **Testability**: pure logic in use cases/parsers.
- **Scalability**: feature growth without major structural rewrites.
- **Reliability**: validation, fallback behavior, controlled failure modes.
- **Usability**: context-aware behavior and relevance-ranked search.
---

# Ethics Video

Link of [Sprint 2 ethics video](https://youtu.be/XCaaVICGnwg) here.

You can check the [Backlog](https://github.com/orgs/Moviles-ISIS3510-S4-G44/projects/1/views/1) here.