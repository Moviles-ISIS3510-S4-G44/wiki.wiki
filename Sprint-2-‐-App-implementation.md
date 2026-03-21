# Business questions

1. **What are the students with the best reputation?**  

   **Type:** Type 2  

   **Rationale:** Helps users identify trustworthy peers, improving safety and reliability in day-to-day marketplace interactions.

2. **What are the most viewed products of the week?**  

   **Type:** Type 2, Type 4, Type *  

   **Rationale:** Surfaces trending items quickly, improving discovery and increasing user engagement. In addition, information can be sold to manufacturers

3. **What categories does this user visit the most?**  

   **Type:** Type 2

   **Rationale:** Enables personalized recommendations (e.g., “Based on your interests”), improving relevance of the home feed.

4. **How many listings were created per day in the last week?**  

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

## 5) Type-2 Analytics (Event Logging)

The app automatically logs key user events (e.g., authentication actions, product views, listing creation) with timestamps.  
These logs support usage analysis and business insights such as engagement patterns and feature adoption over time.

---

## 6) External Service Integration (Google Maps)

The app integrates real Google Maps features in Product Detail and Map views.  
It displays approximate product location and calculates distance between the user and the listed item.  
This location context helps users make better purchasing decisions.


# Analytics stack design
Todavia no le se aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa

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

## 7) Final Notes for the Wiki

When publishing these diagrams:
- Keep naming consistent with code artifacts (ViewModel, UseCase, Repository, Mapper).
- Add a short legend (UI, Domain, Data, Infra colors).
- Version each diagram as the architecture evolves.

