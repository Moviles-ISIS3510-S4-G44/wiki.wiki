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

The app applies **graceful degradation** instead of hard failures across all major features. The core principle is: when offline, keep the user informed and unblocked; when back online, resume seamlessly without requiring manual intervention.

Across both Flutter and Kotlin implementations, the app avoids breaking the user experience when connectivity is lost. Instead of relying entirely on real-time network access, the system leverages local storage and caching to preserve usability.

---

### 3.2 Coverage per Feature

| Feature | Applied Strategy |
|---------|------------------|
| Authentication | **Online-gated + persistent local session**: login/signup only when connected, but the session is stored locally (Flutter: `flutter_secure_storage`, Kotlin: `SharedPreferences`) so the app can reopen without requiring re-authentication. |
| Camera / Listings | **Graceful UI degradation**: listing creation is allowed from the UI even without connection, with user feedback indicating that the action depends on connectivity. |
| Listings (Browsing) | **Cache-based fallback**: previously loaded listings are stored locally (Flutter: `SharedPreferences`, Kotlin: `Room`) and displayed when offline. |
| Images | **Local image caching**: images are cached and reused, avoiding repeated downloads and allowing previously loaded content to be displayed offline. |
| Search + Ranking | **Offline-capable behavior**: Kotlin uses Room + query cache + hybrid local ranking. Flutter relies on cached listings and avoids blocking navigation when network-dependent features fail. |
| Google Maps | **Controlled offline degradation**: if no internet, map tiles are not rendered and an informative message is shown instead of a blank screen. |
| Activity Tracking | **Best-effort non-blocking**: interactions are recorded without blocking the UI. Failures do not interrupt the user flow. |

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

1. **Authentication** is the app entry point — a failure here prevents any access.
2. **Listings and Search** are the main discovery flows — users expect fast and continuous interaction.
3. **Images and Maps** are critical for user trust — blank or broken views reduce reliability perception.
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
<img width="782" height="1600" alt="mapNoInternet" src="https://github.com/user-attachments/assets/12755c1f-c761-4526-bd56-7373ddee6557" />

---

## 4. Multi-threading / Concurrency Strategy

### 4.1 Overview

The Flutter app uses different concurrency strategies to avoid blocking the UI thread while executing asynchronous operations such as authentication, location retrieval, connectivity monitoring, caching, category loading, image upload, and user interaction tracking.

The main strategies used in the Flutter subteam are:

| Strategy | Responsibility | Implemented by |
|---|---|---|
| `Future` | Represents asynchronous operations that return a value later | Maria Camila Martínez / Yesid Piñeros |
| `async/await` | Handles asynchronous service and repository calls in a readable way | Maria Camila Martínez / Yesid Piñeros |
| `Future handler` | Handles success, error, and completion callbacks without blocking the UI | Yesid Piñeros |
| `Stream` | Listens continuously to connectivity changes | Maria Camila Martínez |
| `Isolate` | Moves JSON decoding work outside the main UI thread | Maria Camila Martínez |

---

### 4.2 Future and async/await in Auth and Location

Implemented by **Maria Camila Martínez**.

The app uses `Future` and `async/await` in authentication and location-related operations. These operations depend on external resources such as secure token storage, backend services, and device location services, so they cannot be executed synchronously.

In the authentication repository, `async/await` is used to retrieve the stored token and then request the current user profile from the backend.

```dart
Future<AppUser> getMyProfile() async {
  final token = await tokenStorage.getToken();
  if (token == null) throw Exception('No hay sesión activa');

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

### 4.3 Future and async/await in Categories, Images, and Listings

Implemented by **Yesid Piñeros**.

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

### 4.4 Future Handler for Interaction Tracking

Implemented by **Yesid Piñeros**.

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

### 4.5 Stream for Connectivity Monitoring

Implemented by **Maria Camila Martínez**.

The app uses a `Stream` in the connectivity service to continuously listen to changes in the device connection status.

This is used as part of the eventual connectivity strategy with:

- `connectivity_plus`
- `internet_connection_checker_plus`

The stream allows the app to react when the user goes online or offline, instead of checking connectivity only once.

#### Why this strategy was used

Connectivity is not a one-time value. It can change while the app is running. A `Stream` is appropriate because it emits multiple values over time.

This allows the app to update UI elements such as offline banners and to prevent network-dependent actions when the device has no real internet access.

---

### 4.6 Isolate for Cache Decoding

Implemented by **Maria Camila Martínez**.

The app uses an isolate through Flutter’s `compute` function when decoding cached listings from JSON.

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

### 4.7 Summary

The Flutter app uses concurrency strategies according to the type of operation being executed.

| Operation | Strategy used |
|---|---|
| Authentication requests | `Future` + `async/await` |
| Location retrieval | `Future` |
| Category loading | `Future` + `async/await` |
| Image upload | `Future` |
| Interaction tracking | `Future handler` |
| Connectivity monitoring | `Stream` |
| Cache decoding | `Isolate` with `compute` |

These strategies improve responsiveness by preventing network calls, storage operations, location access, and data processing from blocking the main UI thread.



---

## 5. Local Storage Strategy

### 5.1 Overview

The Flutter app implements local storage using three different mechanisms, depending on the type of data that needs to be persisted.

The local storage strategies implemented are:

| Strategy | Responsibility | Implemented by |
|---|---|---|
| `sqflite` | Stores favorite listings in a local SQLite database | Maria Camila Martínez |
| `SharedPreferences` | Stores cached listing summaries and last update timestamp | Maria Camila Martínez |
| `flutter_secure_storage` | Stores the authentication access token securely | Maria Camila Martínez |

---

### 5.2 Favorite Listings Storage with sqflite

Implemented by **Maria Camila Martínez**.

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

### 5.3 Token Storage with flutter_secure_storage

Implemented by **Maria Camila Martínez**.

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

### 5.4 Listing Cache Storage with SharedPreferences

Implemented by **Maria Camila Martínez**.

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

### 5.5 Storage Selection Analysis

Each local storage mechanism was selected according to the type of data being persisted.

| Data type | Storage mechanism | Reason |
|---|---|---|
| Favorite listings | `sqflite` | Structured data that requires insert, delete, query, and lookup operations |
| Access token | `flutter_secure_storage` | Sensitive data that requires secure storage |
| Cached listings | `SharedPreferences` | Lightweight key-value cached data |

The app does not use a single storage solution for all cases because each type of data has different requirements.

Favorites need database-like operations, tokens need secure storage, and cached listing summaries only need simple persistent key-value storage.

---

### 5.6 Summary

The Flutter local storage strategy combines:

1. `sqflite` for favorite listings.
2. `flutter_secure_storage` for authentication tokens.
3. `SharedPreferences` for cached listings.

Together, these strategies allow the app to persist user data, maintain authentication state, and reuse previously loaded marketplace data while keeping each storage decision aligned with the type and sensitivity of the stored information.

---

## 6. Caching Strategy

## 6. Caching Strategy

### 6.1 Overview

The Flutter app implements caching strategies to improve performance, reduce unnecessary network usage, and provide a smoother user experience when data has already been loaded before.

The caching strategies implemented in the Flutter subteam are:

| Strategy | Responsibility | Implemented by |
|---|---|---|
| Persistent listings cache with `SharedPreferences` | Stores listing summaries locally as JSON | Maria Camila Martínez |
| Recent listings LRU cache | Keeps recently accessed listings available with bounded memory usage | Maria Camila Martínez |
| Image caching | Reduces repeated image downloads and improves image loading performance | Yesid Piñeros |

---

### 6.2 Persistent Listings Cache with SharedPreferences

Implemented by **Maria Camila Martínez**.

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

The cached fields are all the fields defined in `listings_summary`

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

### 6.3 Recent Listings LRU Cache

Implemented by **Maria Camila Martínez**.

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

### 6.4 Image Caching

Implemented by **Yesid Piñeros**.

This strategy focuses on caching listing images to avoid downloading the same images repeatedly. Since marketplace listings rely heavily on product photos, image caching improves both performance and user experience.

#### Main responsibilities

- Cache product images after they are loaded.
- Reuse previously loaded images.
- Reduce repeated network image requests.
- Improve visual loading time in listing cards and detail views.

#### Why this strategy was used

Images are usually heavier than text-based listing data. Without image caching, the app would repeatedly request the same images when users scroll through listings or reopen product details.

This strategy improves:

- Scroll performance.
- Product card loading.
- Product detail loading.
- Network efficiency.
- User experience in repeated browsing sessions.

#### Implementation details

> To be completed by Yesid Piñeros.

Suggested information to include:

- Library or package used.
- Where the strategy is applied.
- Cache expiration policy.
- Whether images are cached in memory, disk, or both.
- How the app behaves when an image cannot be loaded.

---

### 6.5 Storage and Performance Analysis

The caching strategies were selected according to the type of data being stored.

| Data type | Cache strategy | Reason |
|---|---|---|
| Listing summaries | `SharedPreferences` JSON cache | Lightweight structured data |
| Recently accessed listings | LRU cache | Fast repeated access with bounded memory |
| Listing images | Image cache | Images are heavier and expensive to reload |

The persistent listings cache has a low storage cost because each listing is saved as a compact JSON object. The expected size per listing is small compared to image files, making `SharedPreferences` acceptable for this specific use case.

The LRU cache prioritizes speed and memory control. Since it only stores recently accessed listings, it avoids keeping unnecessary objects in memory.

The image cache has the largest storage impact, but it also provides one of the biggest performance benefits because images are more expensive to download and render than text fields.

---

### 6.6 Summary

The Flutter caching strategy combines three complementary approaches:

1. A persistent listing cache using `SharedPreferences`.
2. An LRU cache for recently accessed listings.
3. Image caching for product photos.

Together, these strategies improve performance, reduce network dependency, and create a smoother marketplace browsing experience.


---

## App Distribution

APK