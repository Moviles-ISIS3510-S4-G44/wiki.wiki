# Item 1
**1. [Max 0 points] Business questions (BQs).** List all the business questions that you will implement, in this sprint, with their respective type (and rationale if necessary). The implemented BQ should be part of the list you made for the Sprint 1 deliverable. (This is evaluated in the Wiki). Remember it is mandatory that the BQs must be implemented in the analytics system. Note 1: "If you received some feedback about it and you had to change some questions, please leave a comment about it." Note 2: "You have to do this in order to enable the presentation of the Viva-Voce."

| No. | Business Question | Type | Rationale | View Implemented In |
|-----|-------------------|------|-----------|---------------------|
| 1 | How many students haven't logged into the app in the last 30 days, and what majors do they belong to? | Type-2 | Every time a user signs into the app, an event is stored in Firebase with the user ID and timestamp. By analyzing these login events, we can identify users who haven't been active in the last 30 days and group them by their major. This is important because it helps us understand which academic groups are becoming less engaged with the platform, allowing us to design targeted communication or reactivation strategies.<br> **Metric:** Count of users with `now - lastLoginAt > 30 days`, grouped by major.<br> **Window:** Rolling 30 days.<br> **Needs events/data:** login event (or maintain `users.lastLoginAt`), user profile with major. | Analytics Dashboard/ Login Screen |
| 2 | What is the average session length for first-time users versus returning users? | Type-2 | Using login and logout timestamps (stored in Firebase), we can calculate each user's session length and segment them into cohorts (first-time vs returning). This question is important because understanding session duration by cohort helps us evaluate the quality of user experience and engagement. If first-time users have short sessions, it may indicate usability issues or weak onboarding.<br> **Metric:** Mean duration of `(session_end - session_start)` for each cohort.<br> **Window:** Last 14 days.<br> **Needs events:** `session_start`, `session_end` (or app_foreground/app_background), user cohort flag (first-time vs returning). | Analytics Dashboard/ Sign Up |
| 3 | Which views of the mobile app represent 80% or more of the usage time weekly? | Type-3 | By tracking how long users spend on each view (e.g., Home, Profile, Chat, Portfolio), we can determine which parts of the app account for most of the total usage time. This is important because it helps us identify where users derive the most value and which views may need usability or engagement improvements. Understanding the 80/20 distribution of usage supports better product prioritization and design focus.<br> **Metric:** Share (%) of total active session time per view, highlighting those views contributing cumulatively to ≥80% of total usage time.<br> **Window:** Weekly.<br> **Needs events/data:** View enter/exit events (or `screen_view` events with timestamps). | Analytics Dashboard |
| 4 | On average, how many days have passed since students last updated their portfolios in the app? | Type-2 | Each time a user updates their portfolio, Firebase records the update time (`lastPortfolioUpdateAt`). Measuring the average time since the last update allows us to gauge how actively students maintain their professional profiles. This is important because frequent portfolio updates indicate strong engagement and app value perception, while long inactivity may signal disinterest or poor feature visibility.<br> **Metric:** Average of `now - lastPortfolioUpdateAt` per user.<br> **Window:** Last 30 days.<br> **Needs events/data:** `portfolio_update` event (or maintain `users.lastPortfolioUpdateAt`). | Profile / Portfolio View |
| 5 | Which optional profile fields (LinkedIn link, GPA, skills tags) are left unfilled most often by students? | Type-3 | By analyzing user profile data in Firebase, we can detect which optional fields are most frequently left empty. This question is important because it highlights which parts of the user profile may be confusing, undervalued, or not visible enough to users. These insights can guide improvements in onboarding flows, UI design, and user education.<br> **Metric:** % of users with empty fields: `linkedinUrl`, `gpa`, or `skills` (each reported separately).<br> **Window:** Snapshot (updated weekly).<br> **Needs data:** Read from `users/{uid}`; no extra event needed if persisted. | Analytics Dashboard |
| 6 | What proportion of students check their notifications daily versus weekly? | Type-2 | By analyzing notification interaction events (stored in Firebase), we can measure how frequently students engage with app notifications. This is important because it helps us understand notification value, optimize push messaging frequency, and avoid notification fatigue.<br> **Metric:** % of users with daily notification checks vs weekly checks.<br> **Window:** Rolling 30 days.<br> **Needs events/data:** `notification_open` event with timestamp, user cohort classification. | Analytics Dashboard |

# Item 2
**2. [Max 5 points] Analytics pipeline (AP).** Describe and deliver a diagram of your design of your analytics stack/pipeline. (This is evaluated in the Wiki)

## Analytics Pipeline (AP)
During Sprint 2, we designed our **Analytics Pipeline (AP)** to collect, store, and analyze app usage data from both **Flutter** and **Kotlin** apps. This design allows us to answer our selected **Business Questions (BQs)** while relying on external services. In particular, we used Google's Firebase. More specifically, **Firestore** and **Firebase Analytics**.

The pipeline balances **simplicity** (easy to implement within a sprint) and **scalability** (it can grow into BigQuery + dashboards later).

### Goal
The goal of our pipeline is to:

- Capture **reliable user and system events** in a structured way.
- Link these events with the **Firebase Authentication `uid`** so that every metric can be tied back to a user's profile without logging personal information.
- Store events in a **central repository (Firestore)** where they can be queried for metrics.
- Use these events to compute answers to the BQs and present them in **visualizations** (charts, tables) in our deliverables.

This ensures that the data we collect is **actionable, consistent, and privacy-compliant**.

### Identity & Privacy

- Every event includes the **Firebase Auth `uid`** (unique user ID).
- We do **not log PII** like names or emails, ensuring compliance with good privacy practices.
- A separate `users/{uid}` document keeps academic-related fields (major, GPA, skills, etc.) that are necessary to answer some BQs.

(This separation allows us to answer questions like "How many inactive students per major?" without exposing sensitive info)

### Event Taxonomy
We defined a minimal but complete set of events to answer our BQs. Each has:

- A **trigger** (when it fires).
- **Fields** (what data it logs).
- The **BQs** it supports.

| Event | When it fires | Key fields | Used by BQs |
|-------|---------------|------------|-------------|
| `login` | On user log-in | `uid`, `ts` | Inactive 30d, Avg session |
| `signup` | On user sign-up | `uid`, `ts`, `cohort: "first-time"` | Avg session, Profile fields |
| `session_start` | App enters foreground | `uid`, `ts`, `sessionId` | Avg session |
| `session_end` | App enters background or user logs out | `uid`, `ts`, `sessionId`, `duration` | Avg session |
| `view_enter` | User navigates to a view | `uid`, `ts`, `viewName` | 80% usage time |
| `view_exit` | User leaves a view | `uid`, `ts`, `viewName`, `dwell` | 80% usage time |
| `portfolio_update` | User updates portfolio | `uid`, `ts` | Portfolio staleness |
| `notification_open` | User taps notification | `uid`, `ts`, `notificationId` | Notification engagement |
| `screen_view` | Firebase Analytics auto-tracking | `screenName`, `uid`, `ts` | General usage insight |

### Storage Model
We store data in **Firestore**, which acts as our backend service and satisfies the requirement of using an **external service**.

- **`events` collection**:
  - Each document = one event.
  - Example: `{ uid, eventName, timestamp, meta }`.
- **`users/{uid}` documents**:
  - Persistent fields like major, skills, lastLoginAt, lastPortfolioUpdateAt.
  - Updated whenever relevant events occur.

This dual model (raw events + derived fields) allows both **historical analysis** (all raw events) and **fast queries** (read `users/{uid}` directly).

**Event Document Schema:**
```json
{
  "uid": "string",
  "event": "login | signup | session_start | session_end | view_enter | view_exit | portfolio_update | notification_open",
  "ts": "timestamp",
  "meta": {
    "sessionId": "string (optional)",
    "viewName": "string (optional)",
    "dwell": "number (optional, ms)",
    "duration": "number (optional, ms)",
    "cohort": "string (optional)"
  }
}
```

### Visualization
We enabled the use of Firebase Analytics so that previously defined events could be easily seen in Firebase's built-in Dashboards and live visualizations. Apart from this, the information stored in the Firestore allows us to create personalized visualizations.

**Firestore is the canonical analytics store for the implemented BQs**, while Firebase Analytics helps with quick usage visibility and automatic tracking support.

### Data Flow (Pipeline Diagram)

```
┌──────────────────────┐
│  Mobile App (User)   │
│  Flutter / Kotlin    │
└──────────┬───────────┘
           │ User Action
           │ (Login, View, Update)
           ▼
┌──────────────────────┐
│   Event Logger       │
│  logEvent(type, uid, │
│    ts, meta)         │
└──────────┬───────────┘
           │
           │ Write event
           ▼
┌──────────────────────┐
│   Firestore          │
│  ┌────────────────┐  │
│  │ events/{id}    │  │
│  │ { uid, type,   │  │
│  │   ts, meta }   │  │
│  └────────────────┘  │
│                      │
│  ┌────────────────┐  │
│  │ users/{uid}    │  │
│  │ { lastLoginAt, │  │
│  │   major, ...}  │  │
│  └────────────────┘  │
└──────────┬───────────┘
           │
           │ Query & Aggregate
           ▼
┌──────────────────────┐
│  Processing Layer    │
│  Queries per BQ:     │
│  - Count inactive    │
│  - Avg session       │
│  - Usage by view     │
└──────────┬───────────┘
           │
           │ Metrics
           ▼
┌──────────────────────┐
│   Dashboard Output   │
│  Cards, Charts,      │
│  Tables, KPIs        │
└──────────────────────┘
```

### Pipeline Rationale
This design was chosen because:
- **Simplicity**: No ETL infrastructure; Firestore handles storage and simple aggregation.
- **Privacy**: `uid` is used instead of PII; user profile data is kept separate.
- **Scalability**: Can grow into BigQuery for advanced analytics.
- **Testability**: Event schema is standardized, making it easy to validate and debug.
- **Dual storage**: Raw events for deep analysis + derived fields for fast queries.

### Processing Logic Example
**BQ1: Inactive users in last 30 days**
```javascript
const inactiveUsers = await db.collection('users')
  .where('lastLoginAt', '<', now - 30days)
  .get();

const byMajor = groupBy(inactiveUsers, 'major');
```

**BQ2: Average session length**
```javascript
const sessions = await db.collection('events')
  .where('event', 'in', ['session_start', 'session_end'])
  .where('ts', '>', now - 14days)
  .get();

const avgDuration = calculateAvg(sessions, 'meta.duration', 'cohort');
```

**BQ3: 80% usage time by view**
```javascript
const viewEvents = await db.collection('events')
  .where('event', '==', 'view_exit')
  .where('ts', '>', startOfWeek)
  .get();

const totalTime = sum(viewEvents, 'meta.dwell');
const byView = groupBy(viewEvents, 'meta.viewName');
const pareto = cumulativeShare(byView, totalTime);
// Return views with cumulative >= 80%
```

### Firebase Analytics Integration
Firebase Analytics in this app works as a background service that automatically tracks key user interactions and app usage, such as screen views, login attempts, and sign-ups. Each time the user performs an important action—like creating an account or successfully logging in—the app can log custom events to Firebase Analytics using simple function calls. These events are stored and visualized in the Firebase console, allowing developers to analyze user behavior, monitor engagement, and understand how people navigate through the app. This helps improve future versions of the app by identifying which features are most used and where users may encounter friction. This tool is used for the 80% usage and portfolio BQs.

---
# Item 3
**3. [Max 15 points] Architectural design (AD).** You should provide a complete architecture design that shows us the Architecture design, architecture, and design patterns and tactics that you are going to use. To show these architecture design choices use as many diagrams as needed. Remember that all the artifacts should have a rationale that helps the reader understand the diagram. A diagram without rationale will not be valid. (This is evaluated in the Wiki)

Architecture Style
------------------
We follow a **layered clean architecture** with **MVVM** as the main presentation pattern.
Both apps (Flutter & Kotlin) share the **same Firebase backend**, which provides Authentication, Firestore (storage), and Analytics/Performance.

To decouple UI from backend complexity, we use **Façade services** per platform, but both façades implement the **same API contract**.

Design Patterns (Final Catalog)
-------------------------------
We implement **six design patterns** (one per teammate).

| Pattern | Implementation (Flutter) | Implementation (Kotlin) | How we implement | Why it’s necessary |
|---------|--------------------------|-------------------------|------------------|-------------------|
| **Façade (FirebaseService)** | `lib/services/firebase_service.dart` | `core/data/firebase/FirebaseService.kt` | Wrap Firebase Auth + Firestore calls (`signIn`, `signOut`, `logEvent`, `updateLastLogin`, etc.) | Hides SDK complexity; same API across apps; UI/ViewModels never touch SDKs directly. |
| **Use Case (Interactor) (Tactic)** | `lib/domain/usecases/*` | `core/domain/usecases/*` | Each business rule = small class (e.g., `LoginUser`, `LoadProjects`). | Keeps ViewModels thin; makes business logic reusable. |
| **Repository** | `lib/data/repositories/*` | `core/data/repositories/*` | Defines API to access Firestore data (`ProjectRepository`). | Stable boundary; can swap Firestore for mocks or cache later. |
| **DTO / Mapper** | `lib/data/dto/*`, `lib/data/mappers/*` | `core/data/dto/*`, `core/data/mappers/*` | Convert Firestore docs → domain models. | Avoids leaking JSON/SDK types into UI. |
| **Observer / DI** | `lib/services/event_logger.dart`, `lib/di/app_module.dart` | `core/analytics/EventLogger.kt`, `di/AppModule.kt` | Centralized logging of events; DI wires dependencies. | Guarantees telemetry consistency and testability. |
| **Singleton** | `lib/common/session_manager.dart` | `core/common/SessionManager.kt` | Global instance for session and configuration. | Ensures single source of truth for app state and analytics config. |

# Item 4
**4. [Max 0 points] List of implemented features (IF).** List all the features implemented in this sprint. (This is evaluated in the Wiki)

1. **Authentication**: Handled via Firebase Auth for secure sign-in and sign-up.
2. **External Service (Firestore)**: Persistent storage for users, products, and events.
3. **Sensor Feature (Camera)**: Allows users to take profile pictures.
4. **Smart Feature (Semantic Search)**: Search students/products based on skill/category similarities.
5. **Context-Aware Feature (Connectivity)**: UI adapts and notifies the user when offline.
6. **Type 2 Analytics Feature (Event Logging)**: System to record behavior for BQ analysis.

# Item 5
**5. [Max 10 points] Viva Voce – Part 1 (AP and BQ).** Each member justifies one BQ.

1. How many students haven't logged into the app in the last 30 days, and what majors do they belong to? (Type-2)
2. What is the average session length for first-time users versus returning users? (Type-2)
3. Which views of the mobile app represent 80% or more of the usage time weekly? (Type-3)
4. On average, how many days have passed since students last updated their portfolios in the app? (Type-2)
5. Which optional profile fields are left unfilled most often by students? (Type-3)
6. What proportion of students check their notifications daily versus weekly? (Type-2)

# Item 6
**6. [Max 15 points] Viva Voce – Part 2 (AD implementation and Arguments).** Implement architectural and design patterns.

- **Façade**: Centralized Firebase access for both Flutter and Kotlin.
- **Use Cases**: Encapsulated business rules for clean ViewModels.
- **Repository**: Abstracted Firestore data access.
- **DTO/Mapper**: Decoupled domain models from backend JSON schema.
- **Observer/DI**: Real-time context awareness and testable dependency wiring.
- **Singleton**: Single source of truth for session and global config.

# Item 7
**7. [Max 15 points] Viva Voce – Part 3 (GUI).** Implement one view per teammate.

# Item 8
**8. [Max 35 points] Viva Voce – Part 4 (IF).** Justify implemented features.

- **Sensor (Camera)**: Captured image stored as local path in `ProfileStorage` and uploaded to Firebase.
- **Type 2 Feature (Event Logging)**: `logEvent()` function writes to `events` collection with standard schema.
- **Context Aware (Connectivity)**: Uses `ConnectivityObserver` to react to network state changes.
- **Smart Feature (Search)**: Semantic similarity ranking for search results.
- **Authentication**: Firebase Auth integration for identity management.
- **External Service (Firestore)**: NoSQL document storage for all persistent application data.




---

# Individual Reflection – Analytics Pipeline Team Member

**Member:** Yesid Steven Piñeros Piñeros (Flutter / Analytics Pipeline)
**Sprint:** Sprint 2 – App Implementation
**Date:** March 2026

## 🤖 Use of AI Support
To improve clarity, structure, and completeness of the analytics pipeline documentation, AI tools were used as writing support. The AI helped:
- Organize and standardize the event taxonomy table.
- Improve grammar and readability of the pipeline rationale.
- Structure the data flow diagram and processing logic examples.

All core analytical decisions — event schema design, BQ mapping, Firestore storage model, and privacy strategy — were defined, discussed, and validated by me as the analytics pipeline owner.

The AI did not generate the pipeline design, the BQ logic, or the architectural decisions.

## What I did in Sprint 2

My role this sprint was **Analytics Pipeline (AP) owner** for the Flutter team. My specific contributions were:

- **Designed the full event taxonomy**: Defined all events (`login`, `signup`, `session_start`, `session_end`, `view_enter`, `view_exit`, `portfolio_update`, `notification_open`), their trigger conditions, key fields, and which BQs each event supports.
- **Defined the event document schema**: Established the standardized JSON structure for Firestore event documents, including `uid`, `event`, `ts`, and `meta` fields with typed sub-fields (`sessionId`, `viewName`, `dwell`, `duration`, `cohort`).
- **Implemented the `logEvent()` function in Flutter**: Wrote the function that writes events to the Firestore `events` collection with server-side timestamps.
- **Mapped all 6 BQs to measurable metrics**: Linked each business question to required events, aggregation logic, time windows, and visualization types.
- **Documented the dual-storage model**: Explained the design decision to use both raw `events` (for historical analysis) and derived `users/{uid}` fields (for fast queries).
- **Wrote the processing logic examples**: Provided concrete Firestore query logic for BQ1 (inactive users), BQ2 (average session), and BQ3 (80% usage).
- **Coordinated privacy compliance**: Ensured no PII is stored in events — only `uid` is used as the identity reference.

## What went well

- The event schema was designed upfront and adopted consistently across both Flutter and Kotlin apps, which made integration straightforward.
- The dual-storage model (raw events + derived fields) significantly simplified BQ query complexity — fast snapshot reads from `users/{uid}` and historical queries from `events`.
- Having clear BQ-to-event mappings from the start prevented ambiguity during implementation.

## What was challenging

- Defining session boundaries was the hardest part. A "session" has no explicit start/end in a mobile app by default — I had to define session rules (foreground/background events, 30-minute inactivity threshold) and make sure both platforms respected them.
- The 80% usage-time BQ (Type 3) required tracking `dwell` time per view, which meant adding `view_enter` and `view_exit` events that weren't in the original design. This required coordination with the architecture team to instrument all screen transitions.

## What I would improve for Sprint 3

- Add real-time dashboard visualizations directly in the app instead of just the Firebase console.
- Add Firestore composite indexes for the most frequent BQ queries to reduce latency.
- Define a formal event versioning strategy so future schema changes don't break historical queries.
- Implement a data validation layer that rejects malformed events before they are stored.
