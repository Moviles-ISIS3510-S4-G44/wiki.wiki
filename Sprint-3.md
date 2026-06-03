# Sprint 3 ? Wiki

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
| 1 | Authentication (Login / Signup) | Users can create an account and sign in using email and password. Actions are tied to a specific account for secure access. | ? |
| 2 | Sensor Integration (Camera) | Users can use the device camera while creating listings to capture product photos, which are attached and displayed to other users. | ? |
| 3 | Smart Feature (AI-Powered Search) | Search combines two AI strategies: on-device semantic search using a TFLite embedding model (all-MiniLM-L6-v2) for meaning-based matching, and natural language intent parsing via Groq API (Gemma) to extract structured filters (price, category, condition) from free-text queries. Both run in parallel over the existing Room + Coroutines architecture. | ? |
| 4 | Context-Aware Connectivity | The app detects network status globally and adapts behavior when offline, notifying the user and preventing network-dependent actions. | ? |
| 5 | Type-2 Analytics (User Activity Tracking) | Records user interactions with listings and generates a personalized "Based on your activity" section showing the top 4 most visited listings. | ? |
| 6 | External Service Integration (Google Maps) | Displays approximate product location and calculates distance between the user and the listed item in Product Detail and Map views. | ? |

### New in Sprint 3

| # | Feature | Description | Status |
|---|---------|-------------|--------|
| 7 | Context Awareness (Proximity) | The app uses the device GPS to compute real-time distances from the user to every listing. On the home screen, a dedicated "Near You" section surfaces listings within a 10 km radius, sorted closest-first, with zero extra GPS calls ? distances are calculated once and reused across all home sections (Featured, Top Interactions, Near You, listing cards). In listing detail, the exact distance is shown inline. The map view renders the listing pin alongside the user's live position. | ? |
| 8 | Recently Viewed Listings (LRU Cache) | Displays last viewed listings using LRU strategy stored locally | ? |
| 9 | Favorites (Local Storage) | Allows users to save listings locally using SQLite | ? |
 
---

## 2. Business Questions (BQs) ? Sprint 3

> 5 BQs (one per team member), different from Sprint 2 BQs.

| # | Business Question | Team Member | Type |
|---|-------------------|-------------|------|
| 1 | How has the relationship between listing price and the number of visits it receives evolved over the past months? | Mar�a Camila Mart�nez | Type 3 |
| 2 | What percentage of created listings receive at least 1 visit? | Diego Rodr�guez | Type 3 |
| 3 | What is the average time between creating a listing and its first visit? | Isaac Bermudez | Type 3 |
| 4 | What is the average number of visits per listing created in the first 3 days? | Santiago Tenjo | Type 3 |
| 5 | What times of day are listing visits most concentrated? | Yesid Pi�eros | Type 3 |
 
---

## 3. Eventual Connectivity

### 3.1 Strategy

The app applies **graceful degradation** instead of hard failures across all major features. The core principle is: when offline, keep the user informed and unblocked; when back online, resume seamlessly without requiring manual intervention.

Across both Flutter and Kotlin implementations, the app avoids breaking the user experience when connectivity is lost. Instead of relying entirely on real-time network access, the system leverages local storage and caching to preserve usability.
 
---

### 3.2 Coverage per Feature

| Feature | Applied Strategy |
|---------|------------------|
| Authentication | **Online-gated + persistent local session**: login/signup only when connected, but the session is stored locally (Flutter: `flutter_secure_storage`, Kotlin: `AuthSessionStorage`) so the app can reopen without requiring re-authentication. Implemented in Kotlin by **Isaac Bermudez**. |
| Camera / Listings | **Graceful UI degradation**: listing creation is allowed from the UI even without connection, with user feedback indicating that the action depends on connectivity. |
| Listings (Browsing) | **Cache-based fallback**: previously loaded listings are stored locally (Flutter: `SharedPreferences`, Kotlin: `Room`) and displayed when offline. |
| Images | **Local image caching**: images are cached and reused, avoiding repeated downloads and allowing previously loaded content to be displayed offline. |
| Favorites | **Background synchronization**: favorite actions (ADD/REMOVE) performed offline are queued in a local SQLite table and synchronized automatically when the connection is restored using `WorkManager`. Implemented in Kotlin by **Isaac Bermudez**. |
| Search + Ranking | **Offline-capable behavior**: Kotlin uses Room + query cache + hybrid local ranking. Flutter relies on cached listings and avoids blocking navigation when network-dependent features fail. |
| Google Maps | **Controlled offline degradation**: if no internet, map tiles are not rendered and an informative message is shown instead of a blank screen. |
| Activity Tracking | **Best-effort non-blocking**: interactions are recorded in the background without blocking the UI. Failures do not interrupt the user flow. Implemented in Kotlin using background Coroutines by **Isaac Bermudez**. |
 
---

### 3.3 Connectivity Detection and Monitoring (Flutter)

The Flutter app actively monitors connectivity using:

- `connectivity_plus` to detect network type.
- `internet_connection_checker_plus` to verify real internet access.
- A `Stream` to listen to connectivity changes in real time.
  This allows the app to:

- Detect when the user goes offline or comes back online.
- Update the UI accordingly (e.g., showing an offline banner).
- Prevent network-dependent actions when there is no connection.
---

### 3.4 Behavior by Scenario

#### Scenario 1: User opens the app without internet

- The app shows an offline indicator.
- Network requests are not executed.
- Cached listings and images are displayed (if available).
- The user can still navigate previously loaded content.
#### Scenario 2: User loses connection during usage

- The app detects the change through connectivity monitoring.
- The UI updates to reflect the offline state.
- Ongoing or future network calls fail gracefully or are prevented.
- The user can continue interacting with already loaded data.
#### Scenario 3: User regains connection

- The app detects reconnection automatically.
- Network operations are enabled again.
- Fresh data is fetched from the backend.
- Local caches are updated.
---

### 3.5 Integration with Caching and Local Storage

The connectivity strategy is tightly integrated with caching and local storage mechanisms.

When the device is offline:

- Cached listings stored locally (Flutter: `SharedPreferences`, Kotlin: `Room`) are used to display data.
- Cached images are reused instead of being downloaded again.
- The user can still view listing cards and previously visited content.
  When the device reconnects:

- The app resumes network requests.
- Fresh listings are fetched.
- The local cache is updated.
  This integration ensures that the app does not depend entirely on real-time connectivity and maintains partial functionality in offline scenarios.

---

### 3.6 Justification

These scenarios were prioritized based on their impact on core user journeys:

1. **Authentication** is the app entry point ? a failure here prevents any access.
2. **Listings and Search** are the main discovery flows ? users expect fast and continuous interaction.
3. **Images and Maps** are critical for user trust ? blank or broken views reduce reliability perception.
4. **Activity Tracking and Listing Creation** can degrade gracefully without affecting navigation.
   The strategy focuses on reducing three UX risks:

- The app appears broken.
- The user loses context.
- The user cannot navigate or explore content.
  By combining connectivity detection, caching, and local storage, the app remains usable and predictable even under unstable network conditions.

---

### 3.7 Summary

The app implements a unified eventual connectivity strategy across Flutter and Kotlin based on:

- Graceful degradation of features.
- Real-time connectivity monitoring.
- Use of local storage and caching as fallback.
- Automatic recovery when connection is restored.
  This approach ensures that the app maintains usability, reduces perceived failures, and provides a consistent experience across platforms.

### 3.8 Evidence (screenshots / GIFs)

Offline Map Response:

Flutter:

<img width="20%" alt="mapNoInternet" src="https://github.com/user-attachments/assets/12755c1f-c761-4526-bd56-7373ddee6557" />


Kotlin:

<img width="20%" alt="image" src="https://github.com/user-attachments/assets/8781e969-d1ad-48aa-8736-fa03e3cdd0d4" />


Profile Tab response:

<img width="20%" alt="image" src="https://github.com/user-attachments/assets/13d10ea5-c7b3-4eb1-9ac8-bd527f72785a" />


Create Listing response:

<img width="20%" alt="image" src="https://github.com/user-attachments/assets/fbcfc0c9-2eef-4bd5-8ed9-cb60af4b9465" />



---

## 4. Multi-threading / Concurrency Strategy

### 4.1 Overview

Both platforms avoid blocking the UI thread by using platform-appropriate concurrency mechanisms.

| Platform | Strategy | Responsibility | Implemented by |
|----------|----------|----------------|----------------|
| Flutter | `Future` + `async/await` | Asynchronous auth, location, category, and image operations | Maria Camila Mart�nez / Yesid Pi�eros |
| Flutter | `Future handler` | Background interaction tracking without blocking navigation | Yesid Pi�eros |
| Flutter | `Stream` | Real-time connectivity monitoring | Maria Camila Mart�nez |
| Flutter | `Isolate` (`compute`) | JSON decoding outside the main thread | Maria Camila Mart�nez |
| Jetpack Compose | Parallel Coroutines (`async/await` + `Dispatchers.IO`) | Concurrent Groq API call and TFLite embedding generation in smart search | Diego Rodriguez |
| Jetpack Compose | `debounce` + `collectLatest` | Search input backpressure and cancellation of stale jobs | Diego Rodriguez |
| Jetpack Compose | `WebSocket` (OkHttp) | Real-time bidirectional communication for 1-on-1 messaging | Isaac Bermudez |
| Jetpack Compose | Background Coroutines | Non-blocking interaction tracking and GPS distance updates | Isaac Bermudez |
| Jetpack Compose | `WorkManager` | Automatic synchronization of offline favorite actions | Isaac Bermudez |
 
---

### 4.2 Future and async/await in Auth and Location (Flutter)

Implemented by **Maria Camila Mart�nez**.

The app uses `Future` and `async/await` in authentication and location-related operations. These operations depend on external resources such as secure token storage, backend services, and device location services, so they cannot be executed synchronously.

In the authentication repository, `async/await` is used to retrieve the stored token and then request the current user profile from the backend.

```dart
Future<AppUser> getMyProfile() async {
  final token = await tokenStorage.getToken();
  if (token == null) throw Exception('No hay sesi�n activa');
 
  final userDto = await authService.getCurrentUser(token);
  return AppUser(
    id: userDto.id,
    name: userDto.name,
    email: userDto.email,
    rating: userDto.rating,
  );
}
```

In the location repository, a `Future` is returned because the current position is obtained asynchronously from the device location service.

```dart
Future<Position?> getCurrentPosition() {
  return _locationService.getCurrentPosition();
}
```

#### Why this strategy was used

This strategy was used because authentication and location operations may take time and should not block the UI. Using `Future` and `async/await` allows the app to wait for the result while keeping the interface responsive.

It also keeps the code readable, especially when multiple asynchronous steps depend on each other, such as reading a token and then calling the backend.
 
---

### 4.3 Future and async/await in Categories, Images, and Listings (Flutter)

Implemented by **Yesid Pi�eros**.

The app also uses `Future` and `async/await` in category, image, and listing-related repositories and services.

For example, categories are requested from the category API service and then mapped from DTOs into domain objects.

```dart
Future<List<Category>> getCategories() async {
  final categoryDtos = await _categoryApiService.getCategories();
  return categoryDtos.map(_toCategory).toList();
}
```

Image uploads also return a `Future`, because uploading files is an asynchronous operation that depends on network availability and backend response time.

```dart
Future<List<String>> uploadListingImages(List<XFile> images) {
  return _imageUploadService.uploadListingImages(images);
}
```

#### Why this strategy was used

These operations depend on external services and may take time to complete. Using `Future` allows the app to continue running while waiting for the backend response.

This prevents blocking the main thread during API requests, image uploads, or category loading.
 
---

### 4.4 Future Handler for Interaction Tracking (Flutter)

Implemented by **Yesid Pi�eros**.

The app uses a `Future handler` in the listing detail flow to register user interactions without interrupting navigation.

```dart
void _registerInteraction(String listingId) {
  _interactionRepository
      .registerInteraction(listingId: listingId)
      .then((_) {
        debugPrint('Interaction registered for listing $listingId');
      })
      .catchError((error) {
        debugPrint('Failed to register interaction: $error');
      })
      .whenComplete(() {
        debugPrint('_registerInteraction complete');
      });
}
```

This implementation uses:

- `.then()` to handle the successful completion of the operation.
- `.catchError()` to handle failures.
- `.whenComplete()` to execute logic after the operation finishes, regardless of success or failure.
#### Why this strategy was used

This strategy was used because interaction tracking should not block the user flow. When a user opens a listing, the app can register the interaction in the background while the user continues browsing.

If the registration fails, the error is logged, but the main functionality of viewing the listing is not affected.
 
---

### 4.5 Stream for Connectivity Monitoring (Flutter)

Implemented by **Maria Camila Mart�nez**.

The app uses a `Stream` in the connectivity service to continuously listen to changes in the device connection status.

This is used as part of the eventual connectivity strategy with:

- `connectivity_plus`
- `internet_connection_checker_plus`
  The stream allows the app to react when the user goes online or offline, instead of checking connectivity only once.

#### Why this strategy was used

Connectivity is not a one-time value. It can change while the app is running. A `Stream` is appropriate because it emits multiple values over time.

This allows the app to update UI elements such as offline banners and to prevent network-dependent actions when the device has no real internet access.
 
---

### 4.6 Isolate for Cache Decoding (Flutter)

Implemented by **Maria Camila Mart�nez**.

The app uses an isolate through Flutter's `compute` function when decoding cached listings from JSON.

```dart
Future<List<ListingSummary>> getListings() async {
  try {
    final prefs = await SharedPreferences.getInstance();
    final raw = prefs.getString(_keyListings);
    if (raw == null || raw.isEmpty) return [];
    return await compute(_decodeListings, raw);
  } catch (e) {
    debugPrint('ListingCacheStorage.getListings error: $e');
    return [];
  }
}
```

The decoding function is separated so it can be executed outside the main isolate.

```dart
static List<ListingSummary> _decodeListings(String raw) {
  final decoded = jsonDecode(raw) as List<dynamic>;
  return decoded
      .map((item) => _summaryFromJson(item as Map<String, dynamic>))
      .toList();
}
```

#### Why this strategy was used

JSON decoding can become expensive when the cached list of products grows. If this work is done directly on the main isolate, it could affect UI responsiveness.

Using `compute` moves the parsing work to a background isolate, allowing the UI to remain smooth while cached data is being processed.
 
---

### 4.7 Parallel Coroutines for Smart Search (Jetpack Compose)

Implemented by **Diego Rodriguez**.

In the smart search feature, when the user types a query, two independent operations are launched in parallel using `coroutineScope`:

- `async { parseSearchIntent(query) }` ? calls the Groq API (Gemma) to extract structured filters from the natural language query.
- `async { semanticSearchEngine.getEmbedding(query) }` ? runs the on-device TFLite model (all-MiniLM-L6-v2) to generate the query embedding.
  Both run on `Dispatchers.IO` and are awaited together before ranking is computed. In the UI layer (`HomeViewModel`), the search input uses `debounce(500ms)` + `distinctUntilChanged()` + `collectLatest` to cancel in-flight searches when the user keeps typing.

#### Why this strategy was used

Intent parsing (network) and embedding generation (CPU) are independent, so running them sequentially would unnecessarily add their latencies. Parallelizing them bounds total latency to the slower of the two. The debounce + `collectLatest` pattern prevents stale results from overwriting newer ones and avoids redundant API calls while the user is still typing.
 
---

###  4.8 Parallel execution strategy during the authentication process

Implemented by **Santiago Tenjo**

In the AuthViewModel, we use async with Dispatchers.IO to trigger both tasks. The total waiting time for the user is reduced to the duration of the slowest task, rather than the sum of both.



#### Why this strategy was used

Authentication and location retrieval involve external hardware (GPS) and network latency. Executing them sequentially would create a poor user experience. By using async/await, the app remains responsive, and the "Login" process feels significantly faster

### 4.9 Real-time Concurrency for Chat and Location (Jetpack Compose)

Implemented by **Isaac Bermudez**.

The app handles real-time data streams using a combination of WebSockets and Kotlin Flow:

- **Chat Messaging:** Uses OkHttp's `WebSocket` implementation to maintain a persistent connection. Incoming events are funneled into a `Channel` and exposed as a `Flow<WsEvent>`, allowing the UI to react instantly to new messages without polling.
- **Location Updates:** The `AndroidLocationRepository` uses `callbackFlow` to wrap the FusedLocationProviderClient's listener. This provides a continuous stream of `UserLocation` objects that the `HomeViewModel` and `MapViewModel` consume to update the UI and recalculate distances in real-time.

#### Why this strategy was used

WebSockets minimize latency and overhead for messaging compared to HTTP polling. Using `callbackFlow` for GPS ensures that the app always has the most fresh location data available for context-aware sorting and UI symbols (blue location dot).

### 4.10 Summary

| Platform | Operation | Strategy |
|----------|-----------|----------|
| Flutter | Authentication requests | `Future` + `async/await` |
| Flutter | Location retrieval | `Future` |
| Flutter | Category loading | `Future` + `async/await` |
| Flutter | Image upload | `Future` |
| Flutter | Interaction tracking | `Future handler` |
| Flutter | Connectivity monitoring | `Stream` |
| Flutter | Cache decoding | `Isolate` with `compute` |
| Jetpack Compose | Smart search (Groq + TFLite) | Parallel `async` Coroutines + `Dispatchers.IO` |
| Jetpack Compose | Search input handling | `debounce` + `collectLatest` |
 
---

## 5. Local Storage Strategy

### 5.1 Overview

Both platforms use local storage mechanisms suited to the type of data being persisted.

| Platform | Strategy | Responsibility | Implemented by |
|----------|----------|----------------|----------------|
| Flutter | `sqflite` | Stores favorite listings in a local SQLite database | Maria Camila Mart�nez |
| Flutter | `SharedPreferences` | Stores cached listing summaries and last update timestamp | Maria Camila Mart�nez |
| Flutter | `flutter_secure_storage` | Stores the authentication access token securely | Maria Camila Mart�nez |
| Jetpack Compose | `Room` (`ListingEntity`) | Stores listings + precomputed embedding vectors for offline semantic search | Diego Rodriguez |
| Jetpack Compose | `Room` (`SearchCacheEntity`) | Stores query results and parsed intent filters per normalized query | Diego Rodriguez |
| Jetpack Compose | `Room` (`FavoriteActionEntity`) | Queues offline favorite/unfavorite actions for later sync | Isaac Bermudez |
| Jetpack Compose | `Room` (`PurchaseEntity`) | Persists purchase history and transactional data | Isaac Bermudez |
| Jetpack Compose | `SharedPreferences` | Securely stores the JWT session token and user metadata | Isaac Bermudez |
 
---

### 5.2 Favorite Listings Storage with sqflite (Flutter)

Implemented by **Maria Camila Mart�nez**.

This strategy stores the user's favorite listings locally using `sqflite`. A local SQLite database is created with a `favorites` table, where each row represents one favorite listing.

This allows the app to persist favorite listings on the device and retrieve them even after the app is closed.

#### Main responsibilities

- Create and open the local favorites database.
- Store favorite listings.
- Retrieve all favorite listings.
- Check whether a listing is already marked as favorite.
- Delete listings from favorites.
#### Technical decisions

The database is called `favorites.db` and contains a table named `favorites`.

Each favorite listing stores the main information required to display it again:

| Field | Purpose |
|---|---|
| `id` | Identifies the listing and works as the primary key |
| `title` | Displays the listing name |
| `price` | Displays the listing price |
| `imageUrl` | Allows the listing image to be loaded |
| `category` | Displays the listing category |
| `location` | Stores the listing location when available |

The listing `id` is defined as the primary key to avoid duplicated favorite listings.

The insert operation uses:

```dart
conflictAlgorithm: ConflictAlgorithm.replace
```

This means that if the same listing is inserted again, the existing record is replaced instead of creating a duplicate.

#### Why this strategy was used

This strategy was selected because favorite listings are structured data and need to be queried, inserted, checked, and deleted individually.

`sqflite` is appropriate for this case because it provides a real local database and supports operations such as filtering by listing id.

It improves the app by allowing users to keep their favorite listings locally, making the feature persistent across app sessions.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| `sqflite` | Supports structured local data | Requires database schema management |
| Local SQLite table | Allows querying favorites by id | More setup than simple key-value storage |
| `id` as primary key | Prevents duplicated favorites | Requires each listing to have a stable id |
| `ConflictAlgorithm.replace` | Simplifies repeated inserts | Overwrites previous stored values |
 
---

### 5.3 Token Storage with flutter_secure_storage (Flutter)

Implemented by **Maria Camila Mart�nez**.

This strategy stores the authentication access token using `flutter_secure_storage`.

The token is saved under a fixed key and can be retrieved later to restore the user session or authenticate requests.

#### Main responsibilities

- Save the access token after login.
- Retrieve the stored token when the app needs authentication.
- Clear the token when the user logs out or the session is removed.
#### Technical decisions

The access token is stored using:

```dart
static const _keyAccessToken = 'access_token';
```

The `TokenStorage` class wraps the secure storage dependency, keeping token persistence separated from the authentication repository and services.

#### Why this strategy was used

This strategy was selected because authentication tokens are sensitive data and should not be stored in plain local storage.

`flutter_secure_storage` is more appropriate than `SharedPreferences` for this case because it uses secure platform storage mechanisms.

It improves the app by allowing persistent login while keeping the access token protected.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| `flutter_secure_storage` | More secure for sensitive data | Slightly more complex than `SharedPreferences` |
| Fixed token key | Simple token retrieval | Only stores one active token |
| Storage wrapper class | Separates persistence from auth logic | Adds an extra abstraction layer |
 
---

### 5.4 Listing Cache Storage with SharedPreferences (Flutter)

Implemented by **Maria Camila Mart�nez**.

This strategy stores cached marketplace listing summaries using `SharedPreferences`. Listings are serialized as JSON and saved locally with a timestamp of the last update.

This local storage mechanism is used to support the caching strategy described in the caching section.

#### Main responsibilities

- Save cached listing summaries.
- Retrieve cached listings.
- Store the last cache update timestamp.
- Clear cached listings when necessary.
- Decode cached JSON using `compute`.
#### Technical decisions

The cache stores the listings under a fixed key and stores the last update timestamp under a separate key.

The cached fields are all the fields defined in `ListingSummary`.

Manual JSON serialization is used to control how listing summaries are stored and reconstructed.

#### Why this strategy was used

This strategy was selected because listing summaries are lightweight and do not require complex queries.

`SharedPreferences` is appropriate for this case because the data is stored as a simple key-value pair and can be quickly retrieved when the app needs cached listing data.

It improves the app by supporting faster access to previously loaded listings and partial offline behavior.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| `SharedPreferences` | Simple persistent key-value storage | Not ideal for large datasets |
| JSON serialization | Lightweight and portable | Requires manual mapping |
| Timestamp storage | Enables freshness validation | Requires defining expiration rules |
| `compute` for decoding | Avoids blocking the UI | Adds isolate creation overhead |
 
---

### 5.5 Room Database for Smart Search (Jetpack Compose)

Implemented by **Diego Rodriguez**.

The smart search feature uses **Room** as its local storage layer, with two tables:

- **`listings` (`ListingEntity`)** ? stores each product's data along with its precomputed **embedding vector** (generated when the listing is published). This makes semantic search fully offline since all cosine similarity comparisons happen locally against stored vectors.
- **`search_cache` (`SearchCacheEntity`)** ? stores results per normalized query string: serialized result IDs, the parsed Groq intent filters, and a timestamp for TTL evaluation.
  A centralized `ListingDao` handles all reads, writes, and cleanup of expired entries for both tables.

#### Why this strategy was used

Storing embedding vectors alongside listings in Room means semantic ranking never requires a network call. A separate cache table keyed by normalized query avoids recomputing embeddings and re-calling Groq for repeated searches, which is especially valuable given the Groq API has rate limits and introduces latency.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Room over raw SQLite | Type-safe queries, Flow integration | Requires entity and DAO boilerplate |
| Embeddings stored in `listings` | Offline semantic search without extra joins | Increases row size per listing |
| Separate `search_cache` table | Clean separation, easy TTL eviction | Requires manual cache invalidation logic |
 
---

### 5.6 Local Persistence for Transactions and Favorites (Jetpack Compose)

Implemented by **Isaac Bermudez**.

The Jetpack Compose app uses **Room** to manage transactional integrity and eventual connectivity:

- **Favorites Sync:** When a user toggles a favorite, the action is immediately applied to the local `favorites` table for instant UI feedback. Simultaneously, a `FavoriteActionEntity` is stored in a sync queue table.
- **Purchases & My Listings:** Transactional data is cached locally to ensure the user can review their purchase history and manage their own listings even when the backend is unreachable.

#### Why this strategy was used

Using a local queue for favorite actions ensures that no user intent is lost during network drops. `WorkManager` picks up these queued entities and retries the API calls with exponential backoff.

### 5.7 Storage Selection Analysis

Each local storage mechanism was selected according to the type of data being persisted.

| Platform | Data type | Storage mechanism | Reason |
|----------|-----------|-------------------|--------|
| Flutter | Favorite listings | `sqflite` | Structured data requiring insert, delete, and query |
| Flutter | Access token | `flutter_secure_storage` | Sensitive data requiring secure storage |
| Flutter | Cached listings | `SharedPreferences` | Lightweight key-value cached data |
| Jetpack Compose | Listings + embeddings | `Room` (`ListingEntity`) | Enables offline semantic ranking |
| Jetpack Compose | Query results + intent filters | `Room` (`SearchCacheEntity`) | Avoids redundant embedding + API calls |
 
---

## 6. Caching Strategy

### 6.1 Overview

Both platforms implement caching strategies to improve performance, reduce unnecessary network usage, and provide a smoother user experience when data has already been loaded before.

| Platform | Strategy | Responsibility | Implemented by |
|----------|----------|----------------|----------------|
| Flutter | Persistent listings cache (`SharedPreferences`) | Stores listing summaries locally as JSON | Maria Camila Mart�nez |
| Flutter | Recent listings LRU cache | Keeps recently accessed listings with bounded memory | Maria Camila Mart�nez |
| Flutter | Image caching | Reduces repeated image downloads | Yesid Pi�eros |
| Jetpack Compose | Cache-first + background refresh (Room) | Instant results from Room cache, recomputed in background | Diego Rodriguez |
| Jetpack Compose | Context-Aware Map Caching | Real-time Haversine distance calculations and user position persistence | Isaac Bermudez |
 
---

### 6.2 Persistent Listings Cache with SharedPreferences (Flutter)

Implemented by **Maria Camila Mart�nez**.

This strategy stores marketplace listing summaries locally using `SharedPreferences`. Listings are serialized as JSON and saved under a fixed cache key. The cache also stores the timestamp of the last update, which allows the app to know when the cached data was last refreshed.

This cache is used to keep a local copy of listing data that has already been loaded from the backend. As a result, the app can reuse previously fetched listings instead of depending only on a new network request every time.

#### Main responsibilities

- Save listing summaries locally.
- Retrieve cached listings when needed.
- Store the last cache update timestamp.
- Clear cached listings when necessary.
- Decode cached JSON in a background isolate using `compute`.
#### Technical decisions

The cache uses manual JSON serialization instead of storing full model objects directly. This gives more control over which fields are persisted and keeps the cached data lightweight.

The cached fields are all the fields defined in `listings_summary`.

#### Why this strategy was used

This strategy was selected because listing summaries are small, structured, and frequently reused. `SharedPreferences` is enough for this use case because the cached data is lightweight and does not require complex relational queries.

It improves the app by reducing repeated backend calls, allowing previously loaded listings to be shown faster, and supporting offline behavior.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| `SharedPreferences` | Simple persistent storage | Not ideal for very large datasets |
| JSON serialization | Lightweight and portable | Requires manual mapping |
| Timestamp storage | Enables future freshness validation | Requires defining expiration rules |
| `compute` for decoding | Avoids blocking the UI | Adds isolate creation overhead |
 
---

### 6.3 Recent Listings LRU Cache (Flutter)

Implemented by **Maria Camila Mart�nez**.

This strategy stores the most recently viewed listings using a **Least Recently Used (LRU)** approach. The list is persisted with `SharedPreferences` and has a maximum size of 8 listings.

When a user opens a listing detail, that listing is added to the front of the recently viewed list. If the listing was already stored, it is removed from its previous position and moved to the front. If the list exceeds the maximum size, the oldest listing is removed.

#### Main responsibilities

- Store recently viewed listings locally.
- Keep the most recent listing at the front of the list.
- Avoid duplicated listings.
- Limit the list to a maximum of 8 items.
- Display the recently viewed listings in the Home screen.
#### Technical decisions

The LRU cache is implemented across the following files:

| File | Responsibility |
|---|---|
| `recently_viewed_storage.dart` | Persists the LRU list in `SharedPreferences` |
| `recently_viewed_repository.dart` | Provides a repository layer for recently viewed listings |
| `listing_detail_viewmodel.dart` | Adds a listing to the LRU list when it is opened |
| `home_viewmodel.dart` | Exposes the `recentlyViewed` list to the UI |
| `recently_viewed_section.dart` | Displays the section in the Home screen |
| `home_view.dart` | Inserts the section and refreshes it after returning from detail |
| `main.dart` | Registers the required providers |

The storage class defines a fixed maximum size:

```dart
static const int maxSize = 8;
```

When adding a listing, the implementation first removes any previous occurrence of the same listing id. This avoids duplicates.

```dart
current.removeWhere((l) => l.id == listing.id);
```

Then, the listing is inserted at the beginning of the list.

```dart
current.insert(0, listing);
```

Finally, the list is trimmed to keep only the most recent 8 listings.

```dart
final trimmed = current.take(maxSize).toList();
```

#### Why this strategy was used

This strategy was selected because users often revisit listings they recently opened. In a marketplace app, users commonly compare products, go back to previous items, and reopen listings before making a decision.

The LRU cache improves the app by making recently viewed listings easy to access from the Home screen.

It also keeps storage controlled because the list has a fixed maximum size instead of growing indefinitely.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| LRU strategy | Prioritizes listings the user recently viewed | Older listings are removed automatically |
| Maximum size of 8 | Keeps storage small and controlled | Only a limited browsing history is kept |
| `SharedPreferences` | Simple persistence for a small list | Not suitable for large browsing histories |
| Remove duplicates by id | Keeps the list clean | Requires stable listing ids |
| Home section integration | Improves navigation and discovery | Adds one more UI section to maintain |

#### Current behavior

The LRU flow works as follows:

1. The user opens a listing detail.
2. `listing_detail_viewmodel.dart` adds the listing to the recently viewed cache.
3. `recently_viewed_storage.dart` stores the updated list.
4. `home_viewmodel.dart` loads the recently viewed listings.
5. `recently_viewed_section.dart` displays them in the Home screen.
6. When the user returns from a listing detail, `home_view.dart` refreshes the section.
   This creates a persistent recently viewed section that remains available even after closing and reopening the app.

---

### 6.4 Image Caching (Flutter)

Implemented by **Yesid Pi�eros**.

This strategy focuses on caching listing images to avoid downloading the same images repeatedly. Since marketplace listings rely heavily on product photos, image caching improves both performance and user experience.

#### Main responsibilities

- Cache product images after they are loaded.
- Reuse previously loaded images.
- Reduce repeated network image requests.
- Improve visual loading time in listing cards and detail views.
#### Why this strategy was used

Images are usually heavier than text-based listing data. Without image caching, the app would repeatedly request the same images when users scroll through listings or reopen product details.

This strategy improves scroll performance, product card loading, product detail loading, network efficiency, and user experience in repeated browsing sessions.

#### Implementation details

> To be completed by Yesid Pi�eros (library used, expiration policy, memory vs. disk behavior, offline fallback).
 
---

### 6.5 Cache-first + Background Refresh for Smart Search (Jetpack Compose)

Implemented by **Diego Rodriguez**.

The smart search feature uses a **cache-first + background refresh** pattern on every search:

1. The query is normalized.
2. `search_cache` is checked for an entry matching that exact normalized query.
3. If a valid entry exists (< 10 min old), cached results are emitted to the UI immediately.
4. Ranking is recomputed in the background (fresh TFLite embedding + Groq call).
5. The UI is updated with fresh results and the cache entry is overwritten.
   Entries older than 10 minutes are evicted automatically on each `refreshListings()` call.

#### Why this strategy was used

Since both the Groq API call and the TFLite embedding computation add latency, returning cached results first gives the user an instant response on repeated queries. Recomputing in the background ensures results never stay stale. The 10-minute TTL reflects new listings appearing in the marketplace while still providing a meaningful performance benefit for frequent searches.

#### Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Cache-first emission | Instant UI response on repeated queries | User may briefly see slightly stale results |
| Background recomputation | Results stay fresh without blocking the user | Adds a second render pass per cached search |
| 10-minute TTL | Reflects marketplace changes frequently | Cache benefit is limited for infrequent searches |
| Normalized query key | Maximizes cache reuse across similar inputs | Exact-match only; slight variations still miss |
 
---

### 6.6 Context-Aware Location and Distance (Jetpack Compose)

Implemented by **Isaac Bermudez**.

The map feature and listing details use real-time GPS data to enhance the user context:

- **User Location:** The map displays a blueAzure marker (`BitmapDescriptorFactory.HUE_AZURE`) representing the user's live position.
- **Distance Calculation:** Distances between the user and listings are calculated on-the-fly using the **Haversine formula** (`DistanceUtils.calculateDistance`). This ensures precise measurements (meters or kilometers) are shown in both the list and detail views.

#### Why this strategy was used

Providing real-time distance context helps users make better purchasing decisions based on proximity. The blue marker on the map builds trust by showing exactly where the user is in relation to the product.

### 6.7 Summary

| Platform | Data type | Cache strategy | Reason |
|----------|-----------|----------------|--------|
| Flutter | Listing summaries | `SharedPreferences` JSON cache | Lightweight structured data |
| Flutter | Recently accessed listings | LRU cache | Fast repeated access with bounded memory |
| Flutter | Listing images | Image cache | Images are expensive to reload |
| Jetpack Compose | Smart search results | Cache-first + background refresh (Room) | Low latency + freshness for smart search |
 
---

## Ethics Video

Link: https://youtu.be/2gl4Gi24q-Q

## App Distribution

APK: 