# Sprint 3 – Wiki

## Kanban

Project Dashboard: https://github.com/orgs/Moviles-ISIS3510-S4-G44/projects/1

General Milestones: https://github.com/Moviles-ISIS3510-S4-G44/wiki/milestone/3

Backend Milestones: https://github.com/Moviles-ISIS3510-S4-G44/backend/milestone/2

Flutter Milestones: https://github.com/Moviles-ISIS3510-S4-G44/Flutter-app/milestone/2

Jetpack Compose Milestones: https://github.com/Moviles-ISIS3510-S4-G44/JetpackCompose-app/milestone/2

---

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

## 2. Business Questions (BQs) – Sprint 3

> 5 BQs (one per team member), different from Sprint 2 BQs.

| # | Business Question | Team Member | Type |
|---|-------------------|-------------|------|
| 1 | What was the least used feature in the last month? | | Type 3 |
| 2 | What percentage of created listings receive at least 1 visit? | | Type 3 |
| 3 | What is the average time between creating a listing and its first visit? | | Type 3 |
| 4 | What is the average number of visits per listing created in the first 3 days? | | Type 3 |
| 5 | What times of day are listing visits most concentrated? | | Type 3 |

---

## 3. Eventual Connectivity

### 3.1 Strategy

The app applies **graceful degradation** instead of hard failures across all major features. The core principle is: when offline, keep the user informed and unblocked; when back online, resume seamlessly without requiring manual intervention. Some features allow caching strategies to allow being used (ej, opening a listing) when connection drops.

### 3.2 Coverage per Feature

| Feature | Applied Strategy |
|---------|------------------|
| Authentication | **Online-gated + persistent local session**: login/signup only when connected (`runWhenOnline` + `OfflineBanner`), but the session is saved in `SharedPreferences` so the app reopens without re-auth. Token is refreshed automatically via `TokenAuthenticator` on 401. |
| Camera / Listings | **Graceful UI degradation**: listing creation is allowed from the UI even without connection, with a message indicating it will sync. Image is held in memory locally. No persistent queue (WorkManager) yet, so this is currently UX-level eventual connectivity. |
| Search + Ranking | **Offline-first with Room + query cache + hybrid local ranking**: listings and embeddings stored in Room, query results cached in `search_cache` (TTL 10 min), immediate emission from cache/local data and background recomputation. If Groq intent parsing fails, local search continues unaffected. |
| Google Maps | **Controlled offline degradation**: if no internet, map tiles are not rendered and an informative in-app message is shown. When online, the map displays the listing marker, the user's location, and auto-adjusts the camera to frame both points. |
| Activity Tracking | **Best-effort non-blocking**: interaction events are recorded locally and synced when connection is available. Network failures do not interrupt the main browsing flow. |

### 3.3 Justification

These scenarios were prioritized based on their impact on core user journeys:

1. **Authentication** is the app entry point — a hard failure here causes immediate churn.
2. **Search + Ranking** is the primary discovery flow — users expect instant results, so a fast local fallback is critical.
3. **Google Maps** was previously showing a blank screen offline, which reads as a crash and damages trust.
4. **Camera/Listings** and **Activity Tracking** can degrade gracefully as long as the UI stays responsive and informative.

The strategy focuses on reducing three UX risks: **(a) the app appears broken**, **(b) the user loses context**, and **(c) the user cannot complete basic navigation or discovery**. The app is designed to be usable offline-first where possible, and transparent about online dependencies where they truly exist.

### 3.4 Evidence (screenshots / GIFs)

> Insert images or GIFs showing offline/online transitions per feature.

---

## 4. Multi-threading / Concurrency Strategy

### 4.1 Strategy

Implemented in the **smart search feature**. When the user types a query, two independent operations are launched in parallel using `coroutineScope`:

- `async { parseSearchIntent(query) }` — calls the Groq API (Gemma) to extract structured filters from the natural language query.
- `async { semanticSearchEngine.getEmbedding(query) }` — runs the on-device TFLite model (all-MiniLM-L6-v2) to generate the query embedding.

Both run on `Dispatchers.IO` and are awaited together before ranking is computed. In the UI layer, the search input uses `debounce(500ms)` + `distinctUntilChanged()` + `collectLatest` to cancel in-flight searches when the user keeps typing.

### 4.2 Justification

Intent parsing (network) and embedding generation (CPU) are independent, so running them sequentially would unnecessarily add their latencies. Parallelizing them bounds total latency to the slower of the two. The debounce + `collectLatest` pattern prevents stale results from overwriting newer ones and avoids redundant API calls while the user is still typing.



---

## 5. Local Storage Strategy

### 5.1 Strategy

Implemented in the **smart search feature** using **Room**, with two tables:

- **`listings` (`ListingEntity`)** — stores each product's data along with its precomputed **embedding vector** (generated when the listing is published). This makes semantic search fully offline.
- **`search_cache` (`SearchCacheEntity`)** — stores results per normalized query string: serialized result IDs, the parsed Groq intent filters, and a timestamp.

### 5.2 Justification

Storing embedding vectors alongside listings in Room means semantic ranking never requires a network call — all cosine similarity comparisons happen locally. A separate cache table keyed by normalized query avoids recomputing embeddings and re-calling Groq for repeated searches, which is especially valuable given the Groq API has rate limits and introduces latency.

---

## 6. Caching Strategy

### 6.1 Strategy

Implemented in the **AI-powered search feature** using a **cache-first + background refresh** pattern. On every search:

1. The query is normalized.
2. `search_cache` is checked for an entry matching that exact normalized query.
3. If a valid entry exists (< 10 min old), cached results are emitted to the UI immediately.
4. Ranking is recomputed in the background (fresh embedding + Groq call).
5. The UI is updated with fresh results and the cache entry is overwritten.

Entries older than 10 minutes are evicted automatically on each `refreshListings()` call.

### 6.2 Justification

Since both the Groq API call and the TFLite embedding computation add latency, returning cached results first gives the user an instant response on repeated queries. Recomputing in the background ensures results don't go stale. The 10-minute TTL is short enough to reflect new listings appearing in the marketplace while still providing a meaningful performance benefit for frequent searches.


---

## App Distribution

APK