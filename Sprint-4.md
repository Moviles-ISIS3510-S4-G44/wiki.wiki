# Sprint 4 ? Wiki

## Kanban

Project Dashboard: https://github.com/orgs/Moviles-ISIS3510-S4-G44/projects/1

General Milestones: https://github.com/Moviles-ISIS3510-S4-G44/wiki/milestone/3

Backend Milestones: https://github.com/Moviles-ISIS3510-S4-G44/backend/milestone/3

Flutter Milestones: https://github.com/Moviles-ISIS3510-S4-G44/Flutter-app/milestone/3

Jetpack Compose Milestones: https://github.com/Moviles-ISIS3510-S4-G44/JetpackCompose-app/milestone/3

---

## 1. Implemented Features

### Carried over from Sprint 2 and Sprint 3

> See Sprint 2 and Sprint 3 wiki entries for the full list of previously implemented features.

### New in Sprint 4

| # | Feature | Description | Platform | Implemented by |
|---|---------|-------------|----------|----------------|
| 1 | User Profile Information | Full profile screen showing user info (name, email) with stale-while-revalidate loading, offline banner, pull-to-refresh, and 4 data states (loading, stale, refreshing, fresh). | Flutter | Maria Camila Martinez |
| 2 | User Ratings | Displays a seller's reputation card in the profile: average score, star row, total count, and a per-star histogram. Ratings are fetched in parallel with the profile, cached locally, and served from cache when offline. | Flutter | Maria Camila Martinez |
| 3 | Rate a Seller after Purchase | After completing checkout, users are taken to a dedicated screen where they can rate each seller (1?5 stars) for every item purchased. | Flutter | Maria Camila Martinez |
| 4 | Chat with Sellers | Users can start and continue conversations with sellers directly from the app, enabling buyer-seller communication before or after a purchase. | Flutter / Backend | Yesid Pi�eros |
| 5 | Shopping Cart | Users can add listings to a shopping cart, review selected items, update quantities or remove products before checkout. | Flutter / Backend | Yesid Pi�eros |
| 6 | Purchase Flow | Users can complete the buying process from the cart, generating a purchase record and enabling post-purchase actions such as seller rating. | Flutter / Backend | Yesid Pi�eros |
| 7 | Semantic Search | On-device search combining TFLite embeddings with Groq intent parsing running in parallel. Results are filtered by price, category, and condition extracted from the query, then ranked by semantic similarity. Falls back to plain text search when no semantic matches are found. | Flutter | Diego Rodr�guez |
| 8 | Search Intent Parsing | Natural language queries are parsed via the Groq API to extract structured filters (price range, category, condition) that are applied on top of semantic similarity ranking. Results and parsed intents are cached in-memory with an LRU strategy to avoid redundant API calls within a session. | Flutter | Diego Rodr�guez |
| 9 | Real-time Notifications Hub | Local notification panel that displays system alerts (favorites, purchases, reviews). It reactively updates via an asynchronous stream and supports full offline reading and status updates. | Android (Jetpack Compose) / Backend | Santiago Tenjo |
| 10 | Category Ratings Analysis | Aggregation pipeline and UI components that compute and display the average rating score per product category, including counts and per-category histograms. Exposes a backend API for aggregated metrics and a Flutter UI visualization. | Backend / Flutter | Isaac Bermudez |
| 11 | Login improvement | Improved login flow with persistent sessions, better error handling, and biometric opt-in support. | Flutter / Backend | Isaac Bermudez |
| 12 | Sales History | Sales history view and backend endpoints enabling sellers to review transactions with filters and export capability. | Flutter / Backend | Isaac Bermudez |
| 13 | Favorites (improvements) | Favorites management improvements: faster toggles, scoped rebuilds, and offline persistence. | Flutter | Isaac Bermudez |
| 14 | Location Filter | Search/filter by location radius with optional map integration and distance sorting. | Flutter | Isaac Bermudez |
| 15 | Refurbished user info | Displays a "Refurbished" badge and structured info on profiles for verified refurbishers. | Flutter / Backend | Isaac Bermudez |
| 16 | Third-party User Profile | Dedicated third-party profile view (navigable from a seller's item) showing seller info and reputation summary. | Flutter | Isaac Bermudez |
| 17 | My Listings Management | Developed a dedicated "My Listings" section in the user profile for personal inventory tracking. | Android (Jetpack Compose) | Isaac Bermudez |
| 18 | Purchase Flow Integration | Wired the "Buy" action in the Product Detail screen with confirmation dialogs and real-time UI feedback. | Android (Jetpack Compose) | Isaac Bermudez |

---

### Isaac Bermudez ? Files & Git Authorship

- **Third-party User Profile** ? `app/src/main/java/com/university/marketplace/ui/profile/OtherUserProfileScreen.kt` ? commit `5838eb3c94502051d598c63ff6a711e495efe4a6` (Isaac David, 2026-05-10).
- **My Listings Management** ? `app/src/main/java/com/university/marketplace/ui/profile/MyListingsViewModel.kt` ? commit `65e9d0b5439401e4288b8e8f8d8b6a53dcda16` (Isaac David, 2026-04-23).
- **Sales History** ? `app/src/main/java/com/university/marketplace/ui/purchases/SalesHistoryScreen.kt` ? commit `5d6473be8f29e7c16f9d79283ed233d3dabc470f` (Isaac David, 2026-04-23).
- **Purchase Flow Integration** ? `app/src/main/java/com/university/marketplace/ui/home/ProductDetailScreen.kt` ? commit `f167cfc0c9e2ef4bd58ed9cb60af4b9465f1e7cfc` (Isaac David, 2026-04-23).
- **Login improvement** ? `app/src/main/java/com/university/marketplace/ui/auth/AuthScreen.kt` ? commit `e876d4b342443bc6fd5053cbb8580013a143192c` (Isaac David, 2026-05-03).
- **Favorites (improvements)** ? `app/src/main/java/com/university/marketplace/data/FavoriteRepositoryImpl.kt` ? commit `d445ffc9e2ef4bd58ed9cb60af4b9465f1e7cfc` (Isaac David, 2026-05-03).
- **Location filter / Map integration** ? `app/src/main/java/com/university/marketplace/map/MapViewScreen.kt` ? commit `b99da13cb8c24d259c79371da464fac189f722ee` (Isaac David, 2026-05-10).


## 2. Business Questions (BQs) ? Sprint 4

| # | Business Question | Team Member | Type |
|---|-------------------|-------------|------|
| 1 | How does a seller's average rating correlate with the number of visits their listings receive? | Mar�a Camila Mart�nez | type 3 |
| 2 | What percentage of buyers rate the seller after completing a purchase?| Diego Rodr�guez | type 3 |
| 3 | What is the average rating score per product category? | Isaac Bermudez | type 2 |
| 4 | How many listings are created per faculty or academic program? | Santiago Tenjo | type 4|
| 5 | What is the average number of messages exchanged before a purchase is completed?| Yesid Pi�eros | type 1 |

---

## 3. Eventual Connectivity Strategy ? Sprint 4 additions

### 3.1 New coverage: User Profile and Ratings

Implemented by **Maria Camila Martinez**.

The Profile tab implements a full eventual connectivity strategy on top of the existing connectivity infrastructure (`ConnectivityService`, `ConnectivityModel`).

#### Behavior by scenario

| Scenario | Behavior |
|----------|----------|
| Online, cache fresh (< 5 min) | Cache served immediately, no network call made |
| Online, cache stale | Cached data shown instantly; network refresh runs in background (stale-while-revalidate) |
| Offline | Stale cache served with a banner: *"Sin conexi�n ? datos del HH:MM"* |
| Back online (was stale) | `StreamSubscription` in `ProfileViewModel` detects reconnection and triggers a silent background refresh automatically |

#### Implementation

The `ProfileViewModel` subscribes to the connectivity stream at startup:

```dart
void startConnectivityListener() {
  _connectivitySub = _connectivity.statusStream.listen((status) {
    if (status == ConnectivityStatus.online &&
        dataState == ProfileDataState.stale) {
      _refreshInBackground();
    }
  });
}
```

When the device reconnects, `_refreshInBackground()` fetches fresh profile and ratings data, updates the UI, and clears the stale state ? all without user intervention.


### 3.2 Notification Hub Offline Resilience

Implemented by **Santiago Tenjo**.

#### Behavior by scenario

Online: The device receives notifications via background sync/polling, pushes them directly into the database, and the UI streams them instantly.

Offline: The application remains fully operational. The user can navigate to the Notifications screen and read the complete historical log fetched from the local disk.

State Mutation Sync (Offline): If a user interacts with a notification while offline (e.g., triggering markAsRead), the application updates the local database immediately so the visual UI changes instantly. The synchronization flag is queued locally in SQLite and is eventually pushed to the remote backend server once network health is re-established.




---

## 4. Multi-threading / Concurrency Strategy ? Sprint 4 additions

### 4.1 Parallel profile and ratings fetch (Flutter)

Implemented by **Maria Camila Martinez**.

When the profile tab is opened, the profile data and the seller ratings are fetched simultaneously using `Future.wait`:

```dart
final results = await Future.wait([
  _authRepository.getMyProfile(),
  _ratingsRepository.getRatings(currentUser!.id),
]);
```

This means the total load time is bounded by the slower of the two calls instead of their sum.

#### Why this strategy was used

Profile and ratings are independent endpoints. Fetching them sequentially would add unnecessary latency for the user. `Future.wait` lets both calls run concurrently on separate event loop turns without spawning additional threads.

### 4.2 Isolate for ratings cache decoding (Flutter)

Implemented by **Maria Camila Martinez**.

When ratings are read from `SharedPreferences`, the JSON decoding is moved off the main isolate using `compute`:

```dart
Future<UserRatingsDto?> get(String userId) async {
  final prefs = await SharedPreferences.getInstance();
  final raw = prefs.getString(_dataKey(userId));
  if (raw == null) return null;
  return await compute(_decode, raw);
}

static UserRatingsDto _decode(String raw) {
  return UserRatingsDto.fromJson(jsonDecode(raw) as Map<String, dynamic>);
}
```

#### Why this strategy was used

As a user accumulates more ratings over time, the JSON payload grows. Parsing it on the main isolate would risk jank during scrolling or navigation. `compute` ensures the UI thread stays unblocked regardless of payload size.

### 4.3 Parallel embeddings + intent parsing for semantic search (Flutter)

Implemented by **Diego Rodr�guez**.

When the user types a search query, `HomeViewModel` debounces input for 350 ms and then calls `_performSemanticSearch`, which fires two operations simultaneously using `Future.wait`:

```dart
final results = await Future.wait([
  _semanticSearchService.semanticSearch(query, listings),
  _semanticSearchService.parseIntent(query), // only when online
]);
```

The first branch runs the TFLite embedding model on the query and scores it against the in-memory listing index; the second branch calls the Groq API to extract structured intent filters (price range, category, condition). Because the two operations are independent, the total latency is bounded by whichever takes longer rather than their sum.

#### Isolate for similarity scoring

Cosine similarity scoring over the full listing index runs in a dedicated isolate via `compute(scoreEmbeddingsIsolate, ...)` in `semantic_similarity.dart`. This keeps the main isolate ? and therefore the UI ? unblocked while potentially hundreds of dot-product operations are evaluated.

#### TFLite multi-thread inference

The TFLite interpreter in `tflite_embedding_service.dart` is configured to use multiple threads (default: 2), reducing per-query embedding latency on multi-core devices.

#### Why this strategy was used

Embedding inference and LLM-based intent parsing have non-trivial latency. Running them sequentially would make search feel sluggish. Offloading scoring to an isolate and inference to TFLite threads ensures the 350 ms debounce window is used as productively as possible and the UI never drops frames during a search.

### 4.4 Non-blocking Database Streams via Kotlin Coroutines & Flow

Implemented by **Santiago Tenjo**.

Disk I/O interactions on Android are strictly prohibited on the main thread to prevent UI freezing. The notification architecture completely offloads processing onto dedicated thread pools using Kotlin Coroutines and asynchronous Data Streams

```
x    fun markAsRead(id: Int) {

        viewModelScope.launch(Dispatchers.IO) {
            notificationRepository.markAsRead(id)
        }
    }
```


Dispatchers.IO: Write operations (insertNotification, markAsRead) are explicitly executed using suspend functions inside the Dispatchers.IO thread pool. This pool is optimized by the JVM to handle blocking I/O tasks, ensuring that the Main Thread remains entirely dedicated to frame rendering (avoiding Jank Frames).


### Implemented by **Isaac Bermudez**.

- **Implemented features:** Built a category-level ratings aggregation pipeline and frontend visualizations. The backend job processes individual rating records to produce per-category averages, counts, and a per-star histogram; the Flutter client consumes the aggregated endpoint and renders compact charts and tables inside the Profile and Analytics views.
- **Concurrency / multithreading details:** Aggregation on the backend uses Kotlin Coroutines with `Dispatchers.Default` to parallelize processing over partitioned rating batches (map-reduce style). On the client side, JSON decoding and histogram calculations are moved off the main isolate using `compute()` so UI rendering remains smooth even with large payloads.


---

## 5. Local Storage Strategy ? Sprint 4 additions

### 5.1 Ratings cache storage with SharedPreferences (Flutter)

Implemented by **Maria Camila Martinez**.

Seller ratings are persisted locally using `SharedPreferences` via the `RatingsCacheStorage` class. Each user's ratings are stored under a keyed pair: the serialized JSON payload and the timestamp of the last write.

| Key pattern | Content |
|---|---|
| `ratings_data_{userId}` | Full `UserRatingsDto` serialized as JSON |
| `ratings_ts_{userId}` | Timestamp of last successful fetch |

#### Main responsibilities

- Save ratings after a successful network fetch.
- Return cached ratings if within the TTL (10 minutes).
- Return stale ratings (expired TTL) as an offline fallback via `getStale()`.
- Expose `lastUpdated()` so the UI can show the age of the cached data.
- Clear the cache on logout via `clear()`.

#### Why this strategy was used

Ratings change infrequently relative to other marketplace data. A 10-minute TTL avoids redundant network calls in typical browsing sessions while ensuring the data does not become excessively stale. `SharedPreferences` is sufficient because ratings are a single JSON document per user, not relational data requiring queries.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| `SharedPreferences` | Simple, fast key-value persistence | Not suitable for relational or large datasets |
| Per-user keying | Supports viewing other sellers' profiles | Requires cache invalidation per userId |
| TTL of 10 minutes | Reduces API calls for stable data | May briefly show outdated scores |
| Separate `getStale()` method | Enables offline fallback without TTL restrictions | Caller must decide when stale data is acceptable |

### 5.2 Listing cache with semantic search fields (Flutter)

Implemented by **Diego Rodr�guez**.

The existing listing cache in `listing_cache_storage.dart` (SharedPreferences + JSON) was extended to persist the `description` and `condition` fields required by the semantic search pipeline. This means that on first load the embedding index can be reconstructed from cached listings without a network round-trip.

| Field added | Purpose |
|---|---|
| `description` | Full-text content embedded by the TFLite model |
| `condition` | Structured filter applied after intent parsing |

The embedding index itself (a map of listing id ? `List<double>`) is **not** persisted; it is rebuilt in memory on every `loadListings()` call. This avoids storing potentially large float arrays in SharedPreferences and keeps the serialization logic simple, at the cost of a brief reconstruction pass on app resume.

#### Recently-viewed history

Search interactions are complemented by an LRU history of recently viewed listings persisted in SharedPreferences via `recently_viewed_storage.dart`. This list survives app restarts and is used by the home feed to surface relevant content independent of the search index.

#### Why this strategy was used

SharedPreferences is sufficient for the listing snapshot because it is a flat JSON document that is read once at startup. Persisting the embedding index would require a custom binary format or a dedicated on-device vector store, adding complexity without a clear user-facing benefit given that index reconstruction is fast enough to complete before the user types their first query.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Persist `description` + `condition` | Semantic search works immediately from cache | Slightly larger cache payload per listing |
| Do not persist embedding index | Simple storage, no binary serialization | Short reconstruction delay on each app launch |
| In-memory LRU for query embeddings | Avoids re-running TFLite for repeated queries | Cache is lost on app restart |
| In-memory LRU for intent results | Avoids redundant Groq API calls for identical queries | Cache is lost on app restart |

### 5.3 Notifications Persistency using Room SQLite
Implemented by **Santiago Tenjo**

Notification logs are persisted locally using a structured relational schema managed by Room Database



#### Why this strategy was used:

Unlike standard key-value storage (SharedPreferences), notification tracking requires structural management, conditional updates (like updating a specific item flag via its ID), and automated chronologic ordering. Room delivers ACID compliance on-device, preventing dataset corruption even if the application process is unexpectedly terminated or the phone restarts.

#### Trade-Offs

Decision: Room Database over raw SharedPreferences.

Benefit: Enables structured querying, relational properties, type-safety, and reactive streams out of the box.

Trade-off: High boilerplate setup overhead compared to a primitive key-value pair map.

---

## 6. Caching Strategy ? Sprint 4 additions

### 6.1 Stale-while-revalidate for profile and ratings (Flutter)

Implemented by **Maria Camila Martinez**.

The `RatingsRepository` implements a three-tier resolution strategy on every `getRatings(userId)` call:

1. **Cache hit (fresh):** If cached data exists and is within the 10-minute TTL, it is returned immediately. No network call is made.
2. **Cache miss + online:** A network fetch is performed. The result is saved to `RatingsCacheStorage` and returned.
3. **Cache miss + offline (stale fallback):** The expired cache entry is returned as-is, and the UI shows an offline banner with the timestamp of the last successful fetch.

In parallel, the `ProfileViewModel` implements **stale-while-revalidate**: when the profile tab is opened and the device is online, the cached data is shown immediately while a background refresh runs silently. If the refresh succeeds, the UI updates without any loading indicator.

```dart
// Stale-while-revalidate: serve cache first, refresh in background
Future<void> _refreshInBackground() async {
  dataState = ProfileDataState.refreshing;
  notifyListeners();

  final results = await Future.wait([
    _authRepository.getMyProfile(),
    _ratingsRepository.refreshInBackground(currentUser!.id),
  ]);

  currentUser = results[0] as AppUser;
  if (results[1] != null) ratings = results[1] as UserRatings;
  cachedAt = null;
  dataState = ProfileDataState.fresh;
  notifyListeners();
}
```

#### Why this strategy was used

Users expect the profile tab to open instantly. Waiting for a network round-trip before showing any content degrades the experience. By serving cached data first and refreshing in the background, the app feels responsive even on slow connections, while still keeping data up to date.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Serve cache first | Instant UI response | User may briefly see slightly outdated data |
| Background refresh | Data stays fresh without blocking the user | Triggers a second render pass when fresh data arrives |
| Stale offline fallback | App remains usable without connectivity | Stale data could be significantly outdated after extended offline use |
| TTL of 10 minutes | Meaningful cache benefit for typical sessions | Cache is bypassed for users who check their profile infrequently |

### 6.2 Two-tier LRU cache for semantic search (Flutter)

Implemented by **Diego Rodr�guez**.

`SemanticSearchService` maintains two in-memory LRU caches to avoid redundant computation within a session:

| Cache | Key | Value | Purpose |
|---|---|---|---|
| Query embedding cache | Raw query string | `List<double>` (embedding vector) | Skips TFLite inference for repeated or near-identical queries |
| Intent cache | Raw query string | `IntentFilters` (price/category/condition) | Skips Groq API call for repeated queries |

On every `_performSemanticSearch` call, both caches are checked before any computation or network call is made. A cache hit on the embedding skips the TFLite inference step entirely; a cache hit on intent skips the Groq round-trip. Both caches are bounded by their LRU capacity, so memory usage stays predictable even over long sessions.

The listing embedding index (id ? vector map) is a third in-memory structure that is rebuilt on each `loadListings()` rather than cached with an expiry. It always reflects the current set of listings without requiring explicit invalidation.

#### Why this strategy was used

TFLite inference and Groq API calls are the two most expensive operations in the search pipeline. Users frequently refine queries incrementally (e.g., "guitar" ? "guitar fender" ? "guitar fender used"), and many of those partial queries repeat across a session. The LRU caches absorb this repetition cheaply, keeping search feel instantaneous for queries the user has already tried.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| In-memory LRU (not persisted) | No serialization overhead; always fresh on launch | Cache does not survive app restarts |
| Separate caches for embeddings and intent | Each can be sized and evicted independently | Two cache structures to maintain |
| Rebuild listing index on `loadListings()` | Always consistent with current data | Short delay on each reload |
| No vector index persistence | Simple implementation | Reconstruction cost on every cold start |

### 5.4 Implemented by **Isaac Bermudez**.

- **Storage choices:** Per-category aggregates are cached in a lightweight local store: `Room` on Android for structured querying and `SharedPreferences` (compact JSON) on the Flutter client when Room is not available. Each cached entry stores `categoryId`, `average`, `count`, `histogram`, and `lastUpdated`.
- **Key patterns / TTLs:** Cache entries use keys like `cat_aggregates_{categoryId}` with a TTL of 30 minutes. `lastUpdated` timestamps are stored to support stale fallbacks and UI age indicators.
- **Rationale / trade-offs:** Room provides efficient queries and ACID guarantees for the aggregated dataset, while SharedPreferences keeps the Flutter client implementation simple and fast. The 30-minute TTL balances freshness with reduced query load on the backend.

### 6.3 Implemented by **Isaac Bermudez**.

- **What to cache:** Per-category aggregated metrics (average, total count, per-star histogram) and a small summary for the top-N categories to accelerate home-screen analytics.
- **Cache structure (LRU/TTL/etc):** Two-tier cache: in-memory LRU for hot categories (fast access, capacity ~200 categories) and persistent TTL-backed cache (30-minute TTL) on disk (Room/SharedPreferences) for cold entries.
- **Staleness / eviction policy:** Serve cached aggregates immediately (stale-while-revalidate). Background refreshes update both in-memory and persistent caches when online. Eviction is LRU for the in-memory tier; persistent cache entries are overwritten on refresh and pruned if they haven't been updated in 7 days.

---

## 7. New Views ? Sprint 4

| # | View | Description | Platform | Implemented by |
|---|------|-------------|----------|----------------|
| 1 | `ProfileView` (updated) | Full redesign with ratings card, stale banner, pull-to-refresh, and 4 loading states | Flutter | Maria Camila Martinez |
| 2 | `RatePurchasesView` | Post-checkout screen with tappable star ratings per purchased item, individual submission with error handling, and skip option | Flutter | Maria Camila Martinez |
| 3 | `PurchaseHistoryView` | Lists all past purchases for the current user, showing item thumbnails, seller name, purchase date, and price. Tapping an entry navigates to the order detail and allows initiating a seller rating if not yet submitted. | Flutter | Diego Rodr�guez |
| 4 |  `Notifications Hub` | Real-time alerts panel displaying system interactions (favorites, purchases, reviews). | Android (Jetpack Compose) |  Santiago Tenjo |
---

## 8. Micro-Optimizations

## Overview

Performance was evaluated using **Flutter DevTools** (v2.54.1) on a physical Android device (Samsung A36/SM-A366E) running the app in `--profile` mode. The profiling was done before and after implementing the optimizations to measure their real impact.

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| Build phase (worst janky frame) | 18.7 ms | 6.1 ms | ~67% faster |
| Primary bottleneck | Build | Paint | Shifted away from widget tree |
| Average FPS | 59 fps | 60 fps | Stable at target |
| Jank cause | Excessive widget rebuilds | GPU paint operations | Build no longer the bottleneck |

---

## Profiling Results ? Before Optimization

The following screenshot was captured in Flutter DevTools while navigating to the Home screen after login. Frame #415 was selected as it represents the worst janky frame in the recording.

![Profiling Before](https://github.com/user-attachments/assets/789300e6-490d-414b-941c-1bd016e5b937)

**Frame #415 ? UI Jank Detected**

| Phase | Duration |
|-------|----------|
| Build | **18.7 ms** X |
| Layout | 15.2 ms X |
| Raster | 2.1 ms - |

DevTools diagnosis: *"Build was the longest UI phase in this frame."* The Build phase alone exceeded the 16.6 ms budget for 60 fps, causing visible jank. The root cause was the entire `ListingCard` widget tree rebuilding on every `notifyListeners()` call from `FavoritesViewModel`, since `context.watch<FavoritesViewModel>()` was placed at the top of the `build()` method.

---

## Optimization Strategy ? `const` Constructors + Scoped Rebuilds

### 1. `const` Constructors

Widgets with fixed literal values were marked as `const` so Flutter can skip them entirely during the rebuild pass.

**Before:**
```dart
decoration: BoxDecoration(
  color: Color(0xFFF4D21F),
  borderRadius: BorderRadius.circular(999),
),
child: Text(
  'Featured',
  style: TextStyle(
    fontSize: 10,
    fontWeight: FontWeight.w700,
    color: Color(0xFF1F1F1F),
  ),
),
` `` `

**After:**
` ``dart
const DecoratedBox(
  decoration: BoxDecoration(
    color: Color(0xFFF4D21F),
    borderRadius: BorderRadius.all(Radius.circular(999)),
  ),
  child: Padding(
    padding: EdgeInsets.symmetric(horizontal: 10, vertical: 5),
    child: Text(
      'Featured',
      style: TextStyle(
        fontSize: 10,
        fontWeight: FontWeight.w700,
        color: Color(0xFF1F1F1F),
      ),
    ),
  ),
),
```

`Colors.white.withOpacity(0.92)` and `Colors.black.withOpacity(0.55)` were replaced with `Color(0xEBFFFFFF)` and `Color(0x8C000000)` to allow `const` usage. `dart fix --apply` was run after adding `prefer_const_constructors` to `analysis_options.yaml`, applying fixes across multiple files.

### 2. Scoped Rebuilds with `Consumer`

**Before:**
```dart
@override
Widget build(BuildContext context) {
  final favVm = context.watch<FavoritesViewModel>();
  final isFav = favVm.isFavorite(listing.id);
  return Material(
    // entire card rebuilt on every favorite toggle
  );
}
```

**After:**
```dart
@override
Widget build(BuildContext context) {
  return Material(
    child: InkWell(
      child: Column(children: [
        Expanded(
          child: Stack(children: [
            CachedNetworkImage(...),
            Positioned(
              top: 8, left: 8,
              child: Consumer<FavoritesViewModel>(
                builder: (context, favVm, _) {
                  final isFav = favVm.isFavorite(listing.id);
                  return GestureDetector(
                    onTap: () => favVm.toggle(...),
                    child: Icon(
                      isFav ? Icons.star : Icons.star_border,
                      color: isFav
                          ? const Color(0xFFFFD700)
                          : const Color(0xFF9E9E9E),
                    ),
                  );
                },
              ),
            ),
          ]),
        ),
      ]),
    ),
  );
}
```

---

## Profiling Results ? After Optimization

![Profiling After](https://github.com/user-attachments/assets/50ddb6e0-aabf-4e81-9c77-c713b82cd790)

**Frame #872**

| Phase | Duration |
|-------|----------|
| Build | **6.1 ms** -|
| Layout | < 1 ms  -|
| Paint | 13.8 ms X |
| Raster | 6.8 ms -|

Build dropped from 18.7 ms to 6.1 ms, a **67% reduction**. The bottleneck shifted to the Paint phase (GPU rendering), confirming the widget-level optimizations were successful.

## Summary

| Optimization | Technique | Impact |
|---|---|---|
| Static widget subtrees | `const` constructors on `TextStyle`, `BoxDecoration`, `EdgeInsets`, `Icon`, `SizedBox` | Eliminated redundant object allocations on every `build()` call |
| Favorite button rebuild scope | `Consumer<FavoritesViewModel>` wrapping only the star icon | Build phase reduced 18.7 ms to 6.1 ms (~67%) |
| Opaque color values | Replaced `.withOpacity()` with hex literals | Enabled `const` on container decorations |
| Lighter layout widgets | `Container` ? `DecoratedBox` + `Padding` | Reduced widget tree depth and layout cost |


## Ethics Video

Link: https://youtu.be/2gl4Gi24q-Q

## App Distribution

APK: