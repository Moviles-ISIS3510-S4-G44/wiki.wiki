# 📦 Micro Sprint 4 (MS4)

---

## 🤖 Use of AI Support

To improve clarity, structure, and visual presentation of the content, we used AI tools as support during the writing process. The AI helped format sections in Markdown, organize ideas more clearly, and enhance overall readability. All core ideas, decisions, and definitions were created and validated by the team.

---

# 🧠 1. Problem Description (MUST)

Buying and selling products within the university campus is fragmented, informal, and unreliable. Students lack a centralized and trusted platform exclusively for the campus community. As a result, transactions are often conducted through scattered channels (WhatsApp groups, Instagram, informal networks), creating limited visibility, low trust, inefficiencies in search, and safety concerns.

---

# 💡 2. Solution Description (MUST)

The **University Marketplace** is a mobile application designed exclusively for verified university students. It enables students to list products or services, browse available items by category or course, and directly contact other users.  

Key features include:
- Verified university login (SSO integration)
- Product listings with category filters
- Search and sorting mechanisms
- Seller profiles and reputation system
- Messaging between buyers and sellers
- Optional predefined pickup locations

The solution centralizes buying and selling within the campus community, increasing visibility, trust, and efficiency.

---

# 🧍 3. Personas

## 👤 3.1 Main User Persona – Budget-Conscious Student Buyer

**Name:** Laura Gómez  
**Age:** 20  
**Program:** Industrial Engineering  
**Year:** 3rd semester  

### Goals
- Find affordable course materials.
- Locate the correct edition quickly.
- Buy safely from trusted students.
- Minimize time spent searching.

### Frustrations
- New books are expensive.
- Hard to verify if sellers are trustworthy.
- Difficult to find specific editions.
- Time wasted navigating different informal groups.

### Behaviors
- Uses mobile apps daily.
- Prefers quick search and filtering.
- Values peer reviews before buying.
- Often searches at semester start.

---

## 📊 3.2 Analytics Persona – Product & Growth Analyst

**Name:** Daniel Martínez  
**Age:** 26  
**Role:** Product Analyst  
**Objective:** Optimize marketplace performance and growth.

### Responsibilities
- Monitor user engagement and feature adoption.
- Analyze friction points in listing and checkout flows.
- Identify high-demand categories.
- Detect technical stability issues.

### Key Metrics
- Conversion rate (view → purchase)
- Average time to publish listing
- Search success rate
- Monthly active users
- Crash rate & API errors
- Reputation distribution

### Decisions He Supports
- Feature redesign or removal
- Prioritization of product improvements
- Scaling infrastructure at semester start
- Monetization opportunities

---

# 🔁 4. PAS – Problems, Alternatives & Solutions

## PAS 1 – Fragmented Selling Channels

**Problem:** Students use scattered and unreliable channels to buy/sell.

**Alternatives:**
- Improve WhatsApp group organization.
- Use Facebook Marketplace.
- Create a university-only digital marketplace.

**Selected Solution:**
Develop a verified university-only mobile marketplace app.

---

## PAS 2 – Lack of Trust Between Students

**Problem:** Buyers cannot verify seller credibility.

**Alternatives:**
- Manual verification through admin.
- Public seller ratings.
- SSO login + rating system.

**Selected Solution:**
University SSO authentication + peer rating mechanism.

---

## PAS 3 – Difficulty Finding Correct Materials

**Problem:** Students struggle to locate correct editions or relevant products.

**Alternatives:**
- Simple keyword search.
- Course-based filters.
- Category + edition + course-based filtering.

**Selected Solution:**
Advanced filtering by course, category, and edition.

---

## PAS 4 – Slow Transaction Coordination

**Problem:** Transactions take too long due to unclear pickup logistics.

**Alternatives:**
- In-app payments.
- Messaging only.
- Predefined pickup locations.

**Selected Solution:**
Messaging + optional predefined pickup locations.

---

📸 **PAS Diagram Evidence**

*(Insert PAS diagram image here)*

---

# 🌍 5. Context Canvas

## Users
- Student Buyers
- Student Sellers
- Product & Analytics Team

## Environment
- High activity at semester start
- Mobile-first usage
- Campus Wi-Fi usage
- Time-sensitive purchases

## Constraints
- Must work on iOS and Android
- Must integrate university authentication
- Must handle peak semester loads
- Limited student time
- Privacy and data protection requirements

## Opportunities
- Centralized trusted marketplace
- High recurring semester demand
- Data-driven feature optimization
- Potential future monetization

## Risks
- Low adoption
- Fake or inactive listings
- Technical failures during peak
- Privacy breaches

## Assumptions
- Students prefer verified-only environments
- Search efficiency impacts retention
- Reputation systems increase trust
- Semester cycles influence demand spikes

---

📸 **Context Canvas Evidence**

*(Insert Context Canvas image here)*

---

# ❓ 6. Business Questions

---

## 🔹 Type 1 (Technical Monitoring)

**Q1:** Is there an abnormal increase in API error rates or app crashes when users upload listing photos?  

**Why Type 1:**  
Monitors technical stability and backend performance issues.

---

## 🔹 Type 2 (User Experience Optimization)

**Q2:** What are the students with the best reputation?  
→ Helps surface trusted sellers.

**Q3:** How many steps and how much time do users need to complete checkout?  
→ Measures friction in buying flow.

**Q4:** What are the most viewed products of the week?  
→ Improves product visibility and discovery.

**Q5:** How many search attempts does a user make before finding a product?  
→ Measures search efficiency.

---

## 🔹 Type 3 (Feature & Product Decisions)

**Q6:** In which material categories do users spend the most time in the app?  
→ Helps prioritize feature improvements.

**Q7:** Is transaction completion faster when predefined pickup locations are used?  
→ Evaluates effectiveness of a feature.

**Q8:** What was the least used feature in the last month?  
→ Identifies removal or redesign opportunities.

---

## 🔹 Type 4 (Business Growth & Strategy)

**Q9:** What are the most purchased product categories each month?  
→ Enables strategic partnerships or monetization.

---

## 🔹 Type 5 (Cross-Impact Question)

**Q10:** What is the average time required for a seller to create and publish a listing?  

→ Impacts UX (Type 2) and Feature efficiency (Type 3).

---

# 📊 7. VD Map (Value–Data Map)

The VD Map connects each business question with:

- Required data
- Data source (Users Data, Products Data, Logs & Crashes, Reviews Data)
- Visualization type (bar chart, numeric alert, rating, etc.)

📸 **VD Map Evidence**

*(Insert your VD Map image here)*

---

# ✅ 8. Current Status & Next Steps

## Defined in MS4
- Problem & Solution statements
- Personas (including analytics persona)
- PAS structure
- Context Canvas
- 10 Business Questions
- VD Map

## Next Steps (MS5)
- Validate personas with real students
- Define metrics tracking events
- Prototype UI flows
- Define backend endpoints
- Conduct usability testing
- Refine feature prioritization based on data

---
