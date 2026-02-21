# 📦 Sprint 1 – Solution Context and Design  
# University Marketplace

---

# 🤖 Use of AI Support

To improve clarity, structure, and presentation, AI tools (ChatGPT) were used as writing support. The AI helped:

- Organize sections in Markdown format  
- Improve grammar and readability  
- Structure the report according to the course instructions  

All core ideas, design decisions, personas, business questions, and solution definitions were created, discussed, and validated by the team.

The AI did not generate the product concept, problem definition, or analytical decisions.

---

# 1. Selected Problem, Proposed Solution, Revenue Model and Value Proposition

---

## Business model

<img width="1024" height="768" alt="image" src="https://github.com/user-attachments/assets/88c65a01-ff73-4ec4-9a3f-eb18973d99e7" />

---

# 2. YX PAS – Problems, Alternatives and Solutions

| # | Problem | Current Alternatives | Proposed Solution |
| - | ------- | ------------------- | ----------------- |
| 1 | Buying and selling is fragmented across informal channels (WhatsApp, Instagram, word-of-mouth). | Use scattered groups / Ask friends / Facebook Marketplace | Centralized university-only marketplace app |
| 2 | Students cannot verify if sellers are trustworthy. | Personal judgment / Ask mutual contacts | University SSO authentication + reputation system |
| 3 | Difficulty finding the correct edition or specific product. | Manual browsing / Basic keyword search | Advanced filtering by course, category, and edition |
| 4 | Sellers have low visibility of their listings. | Post repeatedly in groups / Promote via stories | Searchable and categorized listing feed |
| 5 | Students feel unsafe meeting unknown buyers/sellers. | Meet in public spaces / Bring a friend | Reputation system + predefined campus pickup locations |
| 6 | Coordinating pickup logistics takes too long. | External chat apps / Phone calls | Integrated in-app messaging |
| 7 | Listings remain active after items are sold. | Manual deletion by seller | Sold-status tagging + reporting mechanism |
| 8 | Users need multiple search attempts to find desired products. | Scroll through listings / Refine search manually | Optimized search engine + sorting options |
| 9 | Sellers abandon the listing process before publishing. | Long detailed forms / Minimal info listings | Simplified structured multi-step listing flow |
| 10 | Platform engagement decreases after semester peak demand. | No retention strategy | Trending products + personalized recommendations |
| 11 | Buyers cannot easily compare seller reliability. | Read individual comments | Numerical reputation score + review history |
| 12 | System overload during semester start affects performance. | Static infrastructure | Scalable backend architecture + monitoring alerts |

---

# 3. 🌍 Context Canvas

📸 **Context Canvas Evidence**

[Click to see the Context Canvas](https://drive.google.com/file/d/1y4Mporib-G52cwmSZ7ZQga0knJqWwBmp/view?usp=drive_link)

---

# 4. Personas

(Use course template)

The solution includes:

- Prospective Persona 1 – Luisa Suarez  
  [Click to see the persona diagram](https://drive.google.com/file/d/1bc7mNpU7XnNwjnTN9fED3SgKDcsF52uB/view?usp=sharing) 

- Prospective Persona 2 – Mateo Rodriguez  
  [Click to see the persona diagram](https://drive.google.com/file/d/1l9E8jZhEUWWq7U28NaPjB7frWCn0puBU/view?usp=sharing)

- Prospective Persona 3 – Jacobo Murillo  
  [Click to see the persona diagram](https://drive.google.com/file/d/1K9sOZPxozjFn_lx5lg4wFxvjrYKieC0z/view?usp=sharing)

- Analytics Persona – Andrés Molina  
  [Click to see the Persona Map](https://drive.google.com/file/d/1o6RakQ5iKxZ9z6oSsAMioB1vv_ZpiiBC/view?usp=sharing) 

---

# 5. Empathy Maps

The following empathy maps were defined:

- Empathy Map – Budget-Conscious Student Buyer  
  [Click to see the empathy map](https://drive.google.com/file/d/1r3g2eX01Zlk6Bko7sZRik0GuG1mNDQDq/view?usp=sharing)

- Student Seller with Unused Materials  
  [Click to see the empathy map](https://drive.google.com/file/d/114MWTndaFkYn0Pft_t13Xztth5XTwkfp/view?usp=sharing)

- Student Resource Locator  
  [Click to see the empathy map](https://drive.google.com/file/d/1OlsJgwUUX47Kg-mGL5xbG16p54KXPmG1/view?usp=sharing)

- Empathy Map – University Professor  
  [Click to see the empathy map](https://drive.google.com/file/d/1f93ok4IesutnBBJbuwjindqH-lPiH79r/view?usp=sharing)

---

# ❓ 6. Business Questions

---

## 🔹 Type 1 (2 questions)

- **Q1:** Is there an abnormal increase in API error rates or app crashes when users upload listing photos?

**Justification:**  
It is Type 1 because it monitors the technical stability and performance of the backend (API) and frontend (crashes), focusing on identifying system failures rather than analyzing user behavior. It helps ensure platform reliability.

---

- **Q12:** Is there an abnormal increase in authentication failures during university SSO login?

**Justification:**  
It is Type 1 because it monitors system reliability and technical health related to authentication services. It helps detect infrastructure issues, integration failures, or security problems affecting user access.

---

## 🔹 Type 2 (4 questions)

- **Q2:** What are the students with the best reputation?

**Justification:**  
It is Type 2 because it identifies trustworthy peers to improve the safety and reliability of daily interactions between students, directly impacting the user experience.

- **Q3:** How many steps and how much time do users need to complete checkout?

**Justification:**  
It is Type 2 because it measures friction in the core buying process, aiming to optimize the daily interaction and make transactions faster and simpler.

- **Q4:** What are the most viewed products of the week?

**Justification:**  
It is Type 2 because it helps surface popular items to users immediately, improving product discovery and engagement in everyday app usage.

- **Q5:** How many search attempts does a user make before successfully finding the product they want?

**Justification:**  
It is Type 2 because it evaluates the efficiency of the search and navigation tools, ensuring students can locate products with minimal effort and reduced frustration.

---

## 🔹 Type 3 (4 questions)

- **Q6:** In what material categories do users spend the most time in the app?

**Justification:**  
It is Type 3 because it informs strategic product decisions by identifying which categories generate more engagement, allowing prioritization of features and improvements.

- **Q7:** Is the transaction completion time faster for listings with predefined pickup locations compared to those without?

**Justification:**  
It is Type 3 because it analyzes the effectiveness of a specific feature (predefined pickup locations) and provides insight into whether it should be enhanced, standardized, or redesigned.

- **Q8:** What was the least used feature in the last month?

**Justification:**  
It is Type 3 because it signals potential removal, redesign, or repositioning of features that are not delivering value to users.

- **Q9:** What proportion of users use role-switching (buyer ↔ seller) within a semester?

**Justification:**  
This is Type 3 because it evaluates the relevance of a core product functionality: the dual-role interaction model. The answer informs product decisions about whether features supporting role switching should be maintained, expanded, simplified, or redesigned.

---

## 🔹 Type 4 (2 questions)

- **Q10:** What are the most bought product categories each month?

**Justification:**  
It is Type 4 because identifying high-demand categories enables long-term strategic decisions such as partnerships, monetization opportunities, or targeted promotions.

- **Q11:** Which academic departments generate the highest material reuse volume?

**Justification:**  
This is Type 4 because it produces strategic knowledge derived from aggregated user activity that can support external opportunities such as institutional partnerships, targeted outreach, or service positioning.

---

## 🔹 Type 5 (2 questions)

- **Q13:** What is the average time required for a seller to create and publish a listing?

**Justification:**  
It is Type 5 because it evaluates internal operational efficiency of the platform workflow. It helps identify process bottlenecks and optimize system performance and usability.

---

- **Q14:** What percentage of listing creation attempts fail due to system errors?

**Justification:**  
It is Type 5 because it monitors internal process execution quality and system reliability, helping detect operational inefficiencies and technical problems in the listing creation pipeline.

---

# 7. VD Map

The VD Map connects each business question with:

- Required data  
- Data source (Users Data, Products Data, Logs & Crashes, Reviews Data)  
- Visualization type (bar chart, numeric alert, rating, etc.)

[Click to see the VD Map](https://drive.google.com/file/d/1leXZ3n0sHqCD9FbEF61dnYkOFeGO4NpE/view?usp=sharing)

---

# 8. Functional Scenarios (FS)

Provide required number based on team size.

Each scenario includes:

- User Action  
- System Response  
- Execution Context  

## Functional Scenario 1 - Reserve Quantity for Later Pickup

| Field | Description |
|---|---|
| **Name** | Reserve material quantity |
| **User Action** | A buyer reserves a specific quantity of a listed material for later pickup without completing immediate payment. |
| **System Response** | The system temporarily deducts the reserved quantity from available inventory, records the reservation with an expiration time, and prevents other users from purchasing the reserved units during the reservation window. |
| **Execution Context** | The material listing has sufficient available quantity and the reservation request occurs under normal network connectivity. |

---

## Functional Scenario 2 - Material Matching for Demand Satisfaction

| Field | Description |
|---|---|
| **Name** | Material matching for demand satisfaction |
| **User Action** | The user submits a request specifying required material characteristics and quantity. |
| **System Response** | The system evaluates existing listings against the request criteria and identifies compatible materials available for transaction. |
| **Execution Context** | Multiple active listings exist with structured metadata describing material type, condition, and availability. |

---

## Functional Scenario 3 - In-App Negotiation & Offer

| Field | Description |
|---|---|
| **Name** | Negotiate price via Chat |
| **User Action** | A buyer initiates a chat from a listing and sends a "Counter-Offer" for a lower price. |
| **System Response** | The system generates a structured "Offer Card" within the chat UI with "Accept/Decline" buttons for the seller. |
| **Execution Context** | Both users have active accounts and the item is currently "Available" for sale. |

--- 

## Functional Scenario 4 - Price Alert for "Watched" Items

| Field | Description |
|---|---|
| **Name** | Real-time Price Drop Notification |
| **User Action** | A user "watches" a high-value item and the seller lowers the price by at least 10%. |
| **System Response** | The system pushes a high-priority notification to the buyer and highlights the item in their "Watchlist" with a yellow "Sale" badge. |
| **Execution Context** | The app is running in the background or the user is active in a different section of the app. |

--- 

## Functional Scenario 5 - Report Listing and Trigger Moderation

| Field | Description |
|---|---|
| **Name** | Report listing and trigger moderation |
| **User Action** | A user reports an active listing by selecting a reason (e.g., scam, misleading description, prohibited item) and optionally attaching supporting information. |
| **System Response** | The system stores the report, flags the listing for review, and applies automated moderation rules (e.g., temporary visibility restriction if multiple reports are received). Administrators are notified for further evaluation. |
| **Execution Context** | The listing is active, the reporting user is authenticated via university SSO, and the report is submitted under normal network conditions. |

--- 

## Functional Scenario 6 - Coordinate Safe Campus Pickup

| Field | Description |
|---|---|
| **Name** | Coordinate safe campus pickup |
| **User Action** | The buyer selects a predefined campus pickup location and proposes a date and time through the in-app messaging interface. |
| **System Response** | The system records the proposed pickup details, notifies the seller for confirmation, and stores the agreed location and time once both parties approve. |
| **Execution Context** | Both users have an active conversation related to the listing, and predefined campus pickup locations are available in the system. |

---

## Functional Scenario 7 - Seller Performance Dashboard

| Field | Description |
|------|------------|
| **Name** | Seller analytics dashboard |
| **User Action** | A seller opens their profile dashboard to track listing performance and sales activity. |
| **System Response** | The system displays metrics including number of views, number of watchers, active listings, completed sales, and average response time. |
| **Execution Context** | The seller is authenticated and has at least one active or past listing in the system. |

---

## Functional Scenario 8 - Course-Based Listing Filter

| Field | Description |
|------|------------|
| **Name** | Filter listings by course code |
| **User Action** | A buyer selects a specific course (e.g., ENG101) to view only materials relevant to that course. |
| **System Response** | The system retrieves and displays listings tagged with the selected course code, sorted by relevance and availability. |
| **Execution Context** | Listings are structured with course metadata and the system has an indexed database of course tags. |

---

## Functional Scenario 9 – Concurrent Reservation Conflict

| Field | Description |
|---|---|
| **Name** | Handle concurrent reservation request |
| **User Action** | Two buyers attempt to reserve the last available quantity of the same material at nearly the same time. |
| **System Response** | The system processes requests atomically, confirms the reservation for the first successful request, and notifies the second user that the item is no longer available or that insufficient quantity remains. |
| **Execution Context** | The listing has limited remaining stock, both users are authenticated, and the system database supports transaction locking or concurrency control mechanisms. |

---

## Functional Scenario 10 – Verified University Authentication (SSO Login)

| Field | Description |
|---|---|
| **Name** | University SSO authentication |
| **User Action** | A new user attempts to register or log in using their university email through the institution’s Single Sign-On (SSO) system. |
| **System Response** | The system redirects the user to the university authentication portal, verifies credentials, creates (or retrieves) the user account, and grants access with a verified university badge displayed on their profile. |
| **Execution Context** | The university SSO service is available, the user provides valid institutional credentials, and secure HTTPS communication is established. |

---

##  Functional Scenario 11 – Escrow-Based Transaction Protection (NEW)

| Field | Description |
|---|---|
| **Name** | Secure transaction using escrow |
| **User Action** | The buyer confirms purchase and submits payment through the in-app payment system. |
| **System Response** | The system holds the payment in escrow and marks the transaction as "Pending Pickup Confirmation." Once the buyer confirms successful pickup, the system releases the funds to the seller and records the completed transaction. |
| **Execution Context** | Both users are authenticated, payment method is valid, and the listing is marked as available for purchase. |

---

## Functional Scenario 12 – Intelligent Duplicate Listing Detection (NEW)

| Field | Description |
|---|---|
| **Name** | Duplicate listing prevention |
| **User Action** | A seller attempts to publish a listing for a material. |
| **System Response** | The system analyzes the listing title, images, and metadata. If a similar listing from the same user already exists, the system alerts the user and suggests editing the existing listing instead of creating a duplicate. |
| **Execution Context** | The seller is authenticated and submits listing data under normal system operation. |

---

# 9. Quality Scenarios (QS)

Each scenario includes:

- Scenario Name  
- Quality Attribute  
- System State  
- Context Change  
- System Reaction  

## Quality Scenario 1 - Concurrent Listing Updates

| Field | Description |
|---|---|
| **Scenario name** | Concurrent modification of a material listing |
| **Quality attributes** | Consistency, integrity, reliability |
| **App status and context** | Two users interact with the same listing. One initiates a purchase while the seller updates available quantity. |
| **Changes in the context** | The system receives near-simultaneous write operations affecting inventory state. |
| **System reaction** | The system enforces atomic transaction handling. Only one state transition is committed. The final inventory reflects a single consistent outcome and all parties retrieve synchronized data on the next state request. |

---

## Quality Scenario 2 - Deferred Synchronization After Offline Activity

| Field | Description |
|---|---|
| **Scenario name** | Deferred synchronization after offline activity |
| **Quality attributes** | Availability, resilience, data integrity |
| **App status and context** | A user performs operations on material listings while the system has no network connectivity. |
| **Changes in the context** | Connectivity is restored after a period of offline activity. |
| **System reaction** | The system synchronizes locally stored operations with the server using ordered reconciliation, resolves conflicts deterministically, and ensures that remote and local states converge to a consistent result without data loss or duplication. |

---

## Quality Scenario 3 - Secure Payment and Fraud Prevention

| Field | Description |
|------|------------|
| **Scenario name** | Unauthorized payment attempt during transaction |
| **Quality attributes** | Security, integrity, confidentiality, reliability |
| **App status and context** | A buyer initiates a payment for a material through the in-app payment system. |
| **Changes in the context** | An attacker attempts to intercept, replay, or manipulate the payment request, or an unauthorized user tries to access the transaction endpoint. |
| **System reaction** | The system enforces encrypted communication (HTTPS/TLS), validates authentication tokens server-side, verifies transaction integrity, and rejects any tampered or unauthorized request. Suspicious activity is logged and monitored. No payment is processed without full verification. |

---

## Quality Scenario 4 - High Traffic Spike at Semester Start

| Field | Description |
|------|------------|
| **Scenario name** | High traffic spike at semester start |
| **Quality attributes** | Performance, scalability, availability |
| **App status and context** | At the beginning of the semester, a large number of students simultaneously browse listings, upload materials, and initiate purchases. |
| **Changes in the context** | The number of concurrent users increases significantly within a short period of time, creating heavy server and database load. |
| **System reaction** | The system automatically scales horizontally using cloud auto-scaling and load balancing. Caching mechanisms reduce repeated database queries, and optimized queries maintain response times below an acceptable threshold (e.g., under 2 seconds for listing retrieval). |

---

## Quality Scenario 5 - Image Scaling

| Field | Description |
|---|---|
| **Scenario name** | Adaptive Image Rendering for Contrast |
| **Quality attributes** | Usability, Efficiency |
| **App status and context** | A seller uploads a raw 12MB photo of a metal beam from a construction site. |
| **Changes in the context** | The buyer views the listing on a low-bandwidth mobile connection. |
| **System reaction** | The system automatically compresses the image and generates a high-contrast "thumbnail" version that preserves detail even on small screens. |

---

## Quality Scenario 6 - Chat Encryption

| Field | Description |
|---|---|
| **Scenario name** | Secure Peer-to-Peer Communication |
| **Quality attributes** | Security, Privacy |
| **App status and context** | Two users are exchanging contact/pickup details via the in-app chat. |
| **Changes in the context** | A third party attempts to intercept the data packet or access the database directly. |
| **System reaction** | The system applies end-to-end encryption. Only the buyer and seller can decrypt the message content; the database stores only hashed/encrypted strings. |

---

## Quality Scenario 7 - University SSO Service Degradation

| Field | Description |
|---|---|
| **Scenario name** | University SSO latency or partial outage |
| **Quality attributes** | Availability, Reliability |
| **App status and context** | Multiple users attempt to authenticate simultaneously through university Single Sign-On (SSO). |
| **Changes in the context** | The SSO service experiences high latency, intermittent failures, or temporary unavailability. |
| **System reaction** | The system implements controlled retries with exponential backoff, prevents infinite loading states, preserves valid existing sessions, and displays a clear error message if authentication fails. |

---

## Quality Scenario 8 - Data Backup and Recovery After System Failure

| Field | Description |
|---|---|
| **Scenario name** | Data recovery after unexpected system failure |
| **Quality attributes** | Availability, Reliability |
| **App status and context** | The system is operating normally with active listings, ongoing chats, and pending transactions. |
| **Changes in the context** | A critical infrastructure failure occurs, resulting in a temporary service interruption. |
| **System reaction** | The system restores the latest consistent backup, ensures no committed transactions are lost, maintains data integrity, and resumes service within a predefined recovery time objective (RTO). |

---

## Quality Scenario 9 - Audit Logging for Transaction Traceability

| Field | Description |
|---|---|
| **Scenario name** | Post-transaction dispute investigation |
| **Quality attributes** | Auditability, Integrity, Accountability |
| **App status and context** | A completed transaction between buyer and seller is recorded in the system. |
| **Changes in the context** | A dispute is raised claiming incorrect quantity or unauthorized modification of listing details. |
| **System reaction** | The system retrieves immutable audit logs containing timestamps, user IDs, state transitions, and transaction records. Logs cannot be altered by regular users. Administrators can reconstruct the sequence of events to determine accountability. |

---

## Quality Scenario 10 - Session Timeout and Reauthentication

| Field | Description |
|---|---|
| **Scenario name** | Expired session during sensitive action |
| **Quality attributes** | Security, Usability |
| **App status and context** | A logged-in user is preparing to confirm a purchase after a long period of inactivity. |
| **Changes in the context** | The user session expires due to inactivity timeout. |
| **System reaction** | The system invalidates the session token server-side and prompts the user to reauthenticate before completing the transaction. Unsaved non-sensitive form data is preserved locally to improve user experience. |

---

## Quality Scenario 11 – Recommendation System Performance Under Load (NEW)

| Field | Description |
|---|---|
| **Scenario name** | Personalized recommendation generation under high load |
| **Quality attributes** | Performance, Scalability |
| **App status and context** | Multiple users simultaneously access their personalized homepage feed. |
| **Changes in the context** | The recommendation engine must generate personalized suggestions for thousands of users concurrently. |
| **System reaction** | The system uses precomputed recommendation caches and asynchronous processing to ensure feed loading time remains below acceptable threshold (e.g., under 2 seconds). |

---

## Quality Scenario 12 – Protection Against Fraudulent Reputation Manipulation (NEW)

| Field | Description |
|---|---|
| **Scenario name** | Fake review and reputation fraud attempt |
| **Quality attributes** | Security, Integrity, Trustworthiness |
| **App status and context** | Users are allowed to rate each other after transactions. |
| **Changes in the context** | A malicious user attempts to create fake accounts to artificially increase their reputation score. |
| **System reaction** | The system detects suspicious patterns (e.g., abnormal rating behavior and suspicious account clusters), blocks fraudulent reviews, and flags accounts for investigation. |
---

# ⭐ Extra – Final Prototype (Requested by Prof. Mario Linares-Vásquez)

As requested by Prof. Mario Linares-Vásquez, the team developed and refined the final interactive prototype of the University Marketplace.

During the Friday class session, our classmates tested the prototype and provided valuable feedback regarding usability, navigation clarity, and feature discoverability. Based on this feedback, we implemented improvements to:

- Simplify the listing creation flow  
- Improve visual hierarchy and navigation clarity  
- Enhance product discovery and filtering experience  
- Improve overall interaction consistency  

These refinements resulted in the **final validated prototype**, which represents the current intended user experience of the system.

📱 **Final Prototype Evidence**

[Click here to see the Final Prototype](https://www.figma.com/proto/zgH2xdcChZBVJJehqQjUlA/[Untitled](https://www.figma.com/proto/zgH2xdcChZBVJJehqQjUlA/Untitled?node-id=1-2&t=PsNGxGGnM6B06edb-1)?node-id=1-2&t=PsNGxGGnM6B06edb-1)

---