# Sprint 3

> Deadline: April 25

## Kanban

Project Dashboard: https://github.com/orgs/Moviles-ISIS3510-S4-G44/projects/1

General Milestones: https://github.com/Moviles-ISIS3510-S4-G44/wiki/milestone/3

Backend Milestones: https://github.com/Moviles-ISIS3510-S4-G44/backend/milestone/2

Flutter Milestones: https://github.com/Moviles-ISIS3510-S4-G44/Flutter-app/milestone/2

Jetpack Compose Milestones: https://github.com/Moviles-ISIS3510-S4-G44/JetpackCompose-app/milestone/2

# Sprint 3 – Wiki

## 1. Implemented Features

### Carried over from Sprint 2

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 1 | Authentication (Login / Signup) | Users can create an account and sign in using email and password. Actions are tied to a specific account for secure access. | ✅ |
| 2 | Sensor Integration (Camera) | Users can use the device camera while creating listings to capture product photos, which are attached and displayed to other users. | ✅ |
| 3 | Smart Feature (AI-Powered Search) | Search combines two AI strategies: on-device semantic search using a TFLite embedding model (all-MiniLM-L6-v2) for meaning-based matching, and natural language intent parsing via Groq API (Gemma) to extract structured filters (price, category, condition) from free-text queries. Both run in parallel over the existing Room + Coroutines architecture. | ✅ |
| 4 | Context-Aware Connectivity | The app detects network status globally and adapts behavior when offline, notifying the user and preventing network-dependent actions. | ✅ |
| 5 | Type-2 Analytics (User Activity Tracking) | Records user interactions with listings and generates a personalized "Based on your activity" section showing the top 4 most visited listings. | ✅ |
| 6 | External Service Integration (Google Maps) | Displays approximate product location and calculates distance between the user and the listed item in Product Detail and Map views. | ✅ |

### New in Sprint 3

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 7 | | | ✅ |
| 8 | | | ✅ |

---

## 2. Eventual Connectivity

### 2.1 Strategy

> Describe the chosen strategy and justify your design decisions.

### 2.2 Managed Scenarios

| Scenario | Description | App Behavior |
|----------|-------------|--------------|
| No connection on app launch | | |
| Connection lost during use | | |
| Reconnection | | |

### 2.3 Evidence (screenshots / GIFs)

> Insert images or GIFs showing how the app behaves in each scenario.

---

## 3. Business Questions (BQs) – Sprint 3

> 5 BQs (one per team member), different from Sprint 2 BQs.

| # | Business Question | Team Member | Type |
|---|-------------------|-------------|------|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

---

## 4. Multi-threading / Concurrency Strategy

### 4.1 Strategy

> Describe what concurrency strategy was implemented and in which part of the app (e.g., coroutines, async/await, thread pools, etc.).

### 4.2 Justification

> Why is this strategy the most suitable for this use case? What problems does it solve?

### 4.3 Evidence (screenshots / GIFs)

> Insert images showing the feature in action.

---

## 5. Local Storage Strategy

### 5.1 Strategy

> Describe what local storage mechanism was used and for what data (e.g., Room, SharedPreferences, SQLite, Core Data, UserDefaults, etc.).

### 5.2 Justification

> Why was this mechanism chosen over alternatives? What data persistence needs does it address?

### 5.3 Evidence (screenshots / GIFs)

> Insert images showing the feature in action.

---

## 6. Eventual Connectivity – Implementation per Feature

### 6.1 Coverage

> List which features have an eventual connectivity strategy implemented.

| Feature | Applied Strategy |
|---------|-----------------|
| Authentication | |
| Camera / Listings | |
| Search + Ranking | |
| Google Maps | |
| Activity Tracking | |

### 6.2 Justification

> Why were these specific scenarios prioritized? How does the strategy maintain a good user experience when offline?

### 6.3 Evidence (screenshots / GIFs)

> Insert images or GIFs showing offline/online transitions.

---

## 7. Caching Strategy

### 7.1 Strategy

> Describe what caching strategy was used and for what resources (e.g., in-memory cache, disk cache, HTTP cache, image caching, etc.).

### 7.2 Justification

> Why was this caching approach chosen? What performance or UX benefits does it provide?

### 7.3 Evidence (screenshots / GIFs)

> Insert images showing the feature in action (e.g., content loading from cache while offline).

---

## 8. Team Responsibilities

| Team Member | BQ | Threading | Local Storage | Eventual Connectivity | Caching |
|-------------|-----|-----------|---------------|-----------------------|---------|
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
| | | | | | |
## App distribution

APK


