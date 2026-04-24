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

For the smart feature (smart search). When the user types a query, two independent operations are launched in parallel using `coroutineScope`:

- `async { parseSearchIntent(query) }` calls the Groq API (Gemma) to extract structured filters from the natural language query.
- `async { semanticSearchEngine.getEmbedding(query) }` runs the on-device TFLite model (all-MiniLM-L6-v2) to generate the query embedding.

Both run on `Dispatchers.IO` and are awaited together before ranking is computed. In the UI layer, the search input uses `debounce(500ms)` + `distinctUntilChanged()` + `collectLatest` to cancel in-flight searches when the user keeps typing.

### 4.2 Justification

Intent parsing (network) and embedding generation (CPU) are independent, so running them sequentially would unnecessarily add their latencies. Parallelizing them bounds total latency to the slower of the two. The debounce + `collectLatest` pattern prevents stale results from overwriting newer ones and avoids redundant API calls while the user is still typing.


---

## 5. Local Storage Strategy

### 5.1 Strategy

In the smart feature, using **Room**, with two tables:

- **`listings` (`ListingEntity`)** — stores each product's data along with its precomputed **embedding vector** (generated when the listing is published). This makes semantic search fully offline.
- **`search_cache` (`SearchCacheEntity`)** — stores results per normalized query string: serialized result IDs, the parsed Groq intent filters, and a timestamp.

### 5.2 Justification

Storing embedding vectors alongside listings in Room means semantic ranking never requires a network call, all cosine similarity comparisons happen locally. A separate cache table keyed by normalized query avoids recomputing embeddings and re-calling Groq for repeated searches, which is especially valuable given the Groq API has rate limits and introduces latency.

---

## 6. Eventual Connectivity – Implementation per Feature

### 6.1 Coverage

| Feature | Applied Strategy |
|---------|------------------|
| Authentication | **Online-gated + sesión persistente local**: login/signup solo cuando hay internet (`runWhenOnline` + `OfflineBanner`), pero la sesión se guarda en `SharedPreferences` para reabrir la app y el token se refresca automáticamente con `TokenAuthenticator` ante 401. **Rationale**: evita flujos de auth inconsistentes offline, pero mantiene continuidad de sesión cuando vuelve la red. |
| Camera / Listings | **Graceful degradation de UI (parcial)**: creación permitida desde UI incluso sin conexión y mensaje de “se sincronizará”, selección de imagen local en memoria. **Rationale**: no bloquear al usuario; **gap actual**: no hay cola persistente ni sync real (no Room/WorkManager para pending listings), así que es eventual connectivity solo a nivel UX por ahora. |
| Search + Ranking | **Offline-first con Room + caché temporal + ranking híbrido local**: listings y embeddings guardados en Room, caché por query (`search_cache`, TTL 10 min), emisión inmediata desde cache/local y recálculo posterior; scoring semántico+léxico+boost de frase; parsing de intención con Groq en paralelo (si falla, sigue búsqueda local). **Rationale**: respuesta rápida y útil sin depender 100% de red. |
| Google Maps | **Degradación controlada offline + datos locales**: si no hay internet, no renderiza tiles y muestra vista informativa en app (“sin conexión”); si hay red, mapa con marker del listing + marker del usuario y ajuste automático de cámara para ver ambos puntos. **Rationale**: evitar pantalla vacía y mantener contexto del usuario. |

### 6.2 Justification

### 6.2 Justification

These scenarios were prioritized because they are the highest-impact user journeys and the most sensitive to connectivity failures:

1. **Authentication** is the app entry point and a hard blocker. If login/signup fails without context, users churn quickly.  
2. **Search + Ranking** is the core discovery flow; users expect immediate results, so this path needs fast fallback behavior.  
3. **Google Maps** is highly visible and previously failed with a blank screen offline, which looks like a crash and damages trust.  
4. **Camera/Listings** and **Activity Tracking** are important, but they can degrade gracefully if the UI stays responsive and informative.

The offline strategy protects UX by applying **graceful degradation** instead of hard failures:

- **Clear in-app communication** (no technical wording) using `OfflineBanner` and screen-level messages, rather than blocking dialogs or unclear errors.
- **Offline-first reads for search** via Room (`ListingEntity`, `SearchCacheEntity`, `ListingDao`) so users can still browse and get ranked results from local data.
- **Session continuity** through local persistence (`AuthSessionStorage`) so returning users are not forced through auth again after transient network loss.
- **Map fallback UI** in `MapViewScreen` when offline, avoiding blank states and explicitly telling users why map tiles are unavailable.
- **Non-blocking background behaviors** (e.g., interaction tracking best-effort), so network failures do not interrupt the main flow.

Overall, the prioritization focused on reducing three UX risks: **(a) app seems broken**, **(b) user loses context**, and **(c) user cannot complete basic navigation/discovery**.  
This keeps the product usable offline-first where possible, and transparent where true online dependency exists.

### 6.3 Evidence (screenshots / GIFs)

> Insert images or GIFs showing offline/online transitions.

---

## 7. Caching Strategy

### 7.1 Strategy

In the smart search using a **cache-first + background refresh** pattern. On every search:

1. The query is normalized.
2. `search_cache` is checked for an entry matching that query.
3. If a valid entry exists (< 10 min old), cached results are emitted to the UI immediately.
4. Ranking is recomputed in the background (fresh embedding + Groq call).
5. The UI is updated with fresh results and the cache entry is overwritten.

Entries older than 10 minutes are evicted automatically on each `refreshListings()` call.

### 7.2 Justification

Since both the Groq API call and the TFLite embedding computation add latency, returning cached results first gives the user an instant response on repeated queries. Recomputing in the background ensures results don't stay stale. The 10-minute TTL is short enough to reflect new listings appearing in the marketplace while still providing a meaningful performance benefit for frequent searches.

> Describe what caching strategy was used and for what resources (e.g., in-memory cache, disk cache, HTTP cache, image caching, etc.).

---

## App distribution

APK


