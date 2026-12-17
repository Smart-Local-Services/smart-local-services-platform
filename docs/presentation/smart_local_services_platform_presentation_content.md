# SMART LOCAL SERVICES PLATFORM
**Graduation Project Presentation Content (Sections 1 – 8)**

* **University:** The Egyptian E-Learning University (Alexandria Branch)
* **Faculty:** Faculty of Computer Science & Information Technology
* **Department:** Information Technology Department
* **Academic Year:** 2026/2027
* **Supervisor:** Dr. Yasser

---

## 1. Introduction

* **Overview:** **Smart Local Services Platform** is a unified, location-based on-demand marketplace that connects people needing immediate, urgent, or everyday local assistance with qualified nearby service providers in real time.
* **How It Works:**
  * A requester creates a service request specifying the service category, task description, GPS/pinned location, and preferred time.
  * Nearby service providers discover open requests through an interactive map and submit competitive offers (price, estimated arrival time, and notes).
  * The requester compares applicants based on ratings, AI-analyzed review insights, experience, distance, ETA, and price to select the most suitable individual provider.
* **Core Vision:** Featuring a **Single React Native Application** with instantaneous role-switching between *Requesters* and *Service Providers*, complemented by a **React.js Web Administration Dashboard**, real-time NLP-guarded chat, live status tracking, and applied Artificial Intelligence.
* **Core Concept:** *"Any need can become a request, and the platform helps connect it with the right nearby person capable of fulfilling it."*

---

## 2. Motivation

* **Urgent Real-World Need:** People frequently encounter sudden, time-sensitive emergencies (e.g., a dead car battery, a burst water pipe, late-night medicine pickup, or heavy lifting) where finding a trusted person nearby within minutes is critical.
* **Market Fragmentation:** Existing platforms are typically siloed into single verticals (ride-hailing, food/parcel delivery, or scheduled home maintenance), forcing users to juggle multiple apps without a unified hyperlocal rapid-response solution.
* **Empowering Local Talent & Income Generation:** Many skilled technicians and capable individuals are ready to work in their neighborhoods but lack a real-time, map-driven mechanism to discover immediate nearby opportunities.
* **Trust & Platform Integrity:** Traditional informal hiring lacks verified credentials, transparent review analytics, and protection against off-platform circumvention—motivating an intelligent, safe, and structured marketplace.

---

## 3. Problem Definition

1. **Difficulty Finding Trusted Nearby Help Quickly:** Users facing urgent or everyday local tasks struggle to locate reliable, available individuals in their immediate vicinity without delays or guesswork.
2. **Lack of Real-Time Opportunity Discovery for Providers:** Individual freelancers, technicians, and helpers lack an organized, geolocation-based channel to view and bid on immediate local tasks near their current position.
3. **Fragmented Service Ecosystems:** Users must rely on separate, single-purpose applications rather than one unified platform covering diverse urgent local needs.
4. **Distance-Only Matching Limitations:** Relying solely on geographical proximity often matches users with unreliable providers, ignoring historical service quality and specific complaint patterns.
5. **Platform Leakage & Safety Risks:** Both clients and providers frequently attempt to bypass platforms by sharing personal phone numbers or social media accounts in chat, undermining platform security, tracking, and dispute resolution.

---

## 4. Objectives

1. **Rapid Hyperlocal Connection:** Connect requesters with nearby qualified service providers quickly using GPS geolocation and interactive maps.
2. **Unified Multi-Sector Platform:** Consolidate four high-urgency service sectors into one single mobile application with instantaneous role-switching (`Requester` $\leftrightarrow$ `Service Provider`):
   * **Roadside Emergencies:** Battery jump-start, emergency tire swap, fuel delivery, light vehicle extraction, mobile mechanics, and flatbed towing.
   * **Home Disaster Control:** Pipe burst & leak stop, electrical panel short-circuit triage, and LPG gas cylinder swap.
   * **Physical Assistance:** Stair mobility assistance (non-medical), heavy freight lifting, and muscle helper.
   * **Critical Logistics:** Midnight pharmacy runs and urgent document/key dispatch.
3. **Economic & Job Creation:** Create flexible income and work opportunities for both *Community Helpers* and *Verified Professionals*.
4. **Trust & Transparency:** Enhance user confidence through two-tier provider verification, star ratings, written reviews, and immutable request status tracking.
5. **AI-Powered Smart Recommendations:** Leverage **AI Review Intelligence** to analyze review sentiment and root-cause complaint categories, balancing review quality against geographical proximity when recommending providers.
6. **Zero Platform Leakage:** Prevent off-platform circumvention through real-time **NLP Chat-Guard** monitoring that detects and blocks unauthorized contact sharing before delivery.
7. **Centralized Administration & Governance:** Provide a web-based administration dashboard for user moderation, provider verification approvals, dispute/complaint resolution, and platform analytics.

---

## 5. Related Work

Existing solutions address parts of the local service ecosystem but leave critical gaps that our platform resolves:

| Platform / Category | Core Strengths | Key Limitations | How Our Platform Improves Upon It |
| :--- | :--- | :--- | :--- |
| **Ride-Hailing & Delivery Apps** *(e.g., Uber, InDrive, Talabat)* | Strong real-time GPS tracking, instant matching, and familiar mobile UX. | Strictly limited to transportation or parcel/food delivery; cannot handle roadside mechanics, home emergencies, or physical assistance. | Expands hyperlocal real-time dispatch across **4 diverse high-urgency sectors** within a single unified app. |
| **Scheduled Home Maintenance Apps** *(e.g., TaskRabbit, Vezeeta/Home-Fix platforms)* | Verified professionals and structured service categories. | Designed primarily for pre-scheduled appointments rather than immediate on-demand emergencies; separate apps for clients and workers. | Supports **immediate on-demand map discovery**, competitive real-time bidding, and **instantaneous role-switching** in one app. |
| **Classifieds & Social Media Groups** *(e.g., Dubizzle/OLX, Facebook Local Groups)* | Broad variety of local services and direct negotiation. | No live GPS proximity filtering, unverified identities, no structured lifecycle tracking, and high fraud/no-show risk. | Enforces **tier-based verification**, live status audit trails (`Open` $\rightarrow$ `Completed`), and **NLP leakage protection**. |
| **Standard Review-Based Marketplaces** | Allow users to rate providers after service completion. | Rely on raw average star ratings and rank primarily by distance, failing to surface specific behavioral or quality issues. | Integrates **AI Review Intelligence** to classify sentiment and extract specific issue tags (*Delays, Quality, Behavior, Communication*) into provider rankings. |

---

## 6. Methodology

To build a reliable, scalable, and well-structured system, the team follows an **Iterative Software Engineering & Agile-Inspired Development Methodology** integrated with a **Layered Client-Server & Service-Oriented AI Architecture**:

1. **Requirement Engineering & System Analysis:**
   * Defining core system actors (*Requester*, *Service Provider*, *Administrator*, *AI Services*, and *Maps & Location Service*).
   * Specifying 51 Functional Requirements (`FR-01`–`FR-51`), 11 Non-Functional Requirements (`NFR-01`–`NFR-11`), strict business rules, and the 4-sector Core Service Matrix.
2. **System Modeling & Behavioral Design:**
   * Modeling data flows and system boundaries using System Context Diagrams, Use Case Diagrams (19 consolidated Use Cases), and Data Flow Diagrams (`DFD Level 0` and `DFD Level 1` across 6 core processes).
3. **Database & Software Architecture Design:**
   * Designing a 3NF-normalized relational schema (16 entities) on Microsoft SQL Server with atomic transaction rules and audit logging (`RequestStatusHistory`).
   * Decoupling core business logic (RESTful Backend API) from the independent Python AI microservice.
4. **Iterative Implementation & AI Pipeline Development:**
   * **Mobile & Web Clients:** Building the cross-platform mobile app (React Native) and admin portal (React.js).
   * **Backend & Real-Time Layer:** Implementing RBAC authentication, geospatial radius queries, offer bidding, WebSocket chat, and push notifications.
   * **AI Models:** Training and integrating the NLP Leakage Detection classifier (fail-closed pre-delivery chat screening) and the AI Review Intelligence & Recommendation engine.
5. **Testing, Validation & Deployment:**
   * Performing unit testing, API integration testing (Backend $\leftrightarrow$ Python AI Service $\leftrightarrow$ SQL Server), end-to-end workflow validation, and security/latency verification.

---

## 7. Techniques

The platform incorporates specialized software engineering, geospatial, and artificial intelligence techniques:

* **Natural Language Processing (NLP) — Platform Leakage Detection:**
  * Synchronous pre-delivery text classification inspecting chat messages for phone numbers, social media handles, messaging app redirects (e.g., WhatsApp/Facebook), and disguised off-platform deal proposals.
  * Enforces a **Fail-Closed Security Policy** where flagged messages (`IsFlaggedLeakage = 1`) are blocked from reaching the recipient and logged for administrative review.
* **AI Sentiment Analysis & Multi-Label Issue Classification:**
  * Post-completion text analysis classifying written reviews into sentiment classes (`Positive`, `Negative`, `Neutral`) and extracting structured root-cause complaint categories (`Delays`, `Poor Work Quality`, `Inappropriate Behavior`, `Communication Problems`).
* **Multi-Criteria Smart Provider Ranking:**
  * Hybrid scoring technique that balances geographical proximity against historical AI-extracted review quality and complaint history—prioritizing reliable, highly rated providers over closer providers with poor track records.
* **Geospatial Radius Filtering & Routing:**
  * Two-stage spatial technique: SQL Server coordinate-based radius filtering (`Latitude`/`Longitude`) to discover nearby `Open` requests, combined with external routing APIs to compute accurate road distances and Estimated Arrival Times (ETA).
* **Role-Based Access Control (RBAC) & Instantaneous Role-Switching:**
  * Many-to-many role mapping (`Users` $\leftrightarrow$ `Roles`) enabling seamless UI/context switching between Requester and Provider modes within a single authenticated session, alongside tier-gated access (`CommunityHelper` vs. `VerifiedProfessional`).
* **Atomic State-Machine & Audit Trail Enforcement:**
  * Strict request lifecycle state machine (`Open` $\rightarrow$ `Assigned` $\rightarrow$ `InProgress` $\rightarrow$ `PendingConfirmation` $\rightarrow$ `Completed` / `Cancelled`) backed by database transactions and filtered unique indexes (`UX_RequestOffers_OneAcceptedPerRequest`) to guarantee single-provider assignment.

---

## 8. Technologies

| Layer / Component | Technology Stack | Role in the System |
| :--- | :--- | :--- |
| **Mobile Application** | **React Native** | Cross-platform iOS/Android app supporting instantaneous role-switching, interactive maps, live status tracking, and real-time chat. |
| **Web Admin Dashboard** | **React.js** | Web-based control panel for user management, provider tier verification, complaint moderation, and AI analytics. |
| **Backend Web API** | **Laravel Web API / ASP.NET Core** | RESTful JSON API enforcing authentication, RBAC, 4-sector business rules, atomic transactions, and AI orchestration. |
| **Relational Database** | **Microsoft SQL Server** | 3NF-normalized database (16 tables) storing users, provider tiers, requests, offers, chat/leakage logs, reviews, and AI insights. |
| **Artificial Intelligence** | **Python** | Independent AI microservice executing NLP Platform Leakage Detection and AI Review Intelligence & Smart Recommendations. |
| **Maps & Geolocation** | **Google Maps API / Leaflet** | Interactive map rendering, GPS/manual pin placement, geocoding, and route distance/ETA calculation. |
| **Real-Time & Notifications** | **WebSockets (Laravel Reverb) & FCM** | Instantaneous bidirectional chat, live status broadcasts, mobile push notifications, and persistent in-app notification history. |

---

### Team Members

| Name | Student ID |
| :--- | :--- |
| Abdelrahman Emad Mahmoud | 2300061 |
| Muhammed Anwer Elaraby | 2302574 |
| Mark Osama Atia | 2302635 |
| Martin Mina Adly | 2302613 |
| Youssef Refaat Sorial | 2300510 |
| Mohamed Ibrahim Abdelfattah | 2300528 |
| Amr Khalid Ahmed | 2300542 |
| Mohamed Ahmed Abdelfattah | 2300535 |
| Ritaj Mohamed Wagdy | 2300219 |
| Mohraeel Ezzat Saleb | 2302562 |