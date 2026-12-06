# SMART LOCAL SERVICES PLATFORM

**Graduation Project Documentation**

* **University:** The Egyptian E-Learning University (Alex Branch)
* **Faculty:** Faculty of Computer Science & Information Technology
* **Department:** Information Technology Department
* **Academic Year:** 2026/2027

**Prepared By:**
* Amr Khalid Ahmed
* Mohamed Ahmed Abdelfattah
* Abdelrahman Emad Mahmoud
* Muhammed Anwer Elaraby
* Mark Osama Atia
* Martin Mina Adly
* Youssef Refaat Sorial
* Mohamed Ibrahim Abdelfattah
* Ritaj Mohammed Wagdy
* Mohraeel Ezzat Saleb

---

## 1. Project Idea

The project is a smart, location-based platform that connects people who need immediate help or local services with nearby individuals or teams who are capable of providing them.

A user may need help moving furniture, dealing with a broken-down car, buying medicine, carrying heavy items, installing or removing simple objects, delivering an item, or completing another everyday task.

The user creates a request describing the required task, location, preferred time, and relevant details. The request becomes visible to nearby service providers, who can apply to complete it. The requester can compare applicants based on ratings, experience, distance, estimated arrival time, and price, then select the most suitable person or team.

The interactive map is a core part of the platform, turning nearby needs and available service opportunities into a real-time local network.

---

## 2. Problem

People often need simple or urgent services but may struggle to find a suitable, trusted, and nearby person quickly. At the same time, many individuals, freelancers, technicians, and service providers are available and willing to work but lack an efficient way to discover nearby opportunities.

Most existing applications are also specialized in a single category such as transportation, delivery, maintenance, or professional services. This creates a need for one unified platform that can connect different types of local needs with suitable nearby people in a fast, organized, and intelligent way.

---

## 3. Proposed Solution

The proposed solution is a location-based platform where users can create requests for different types of services and connect with nearby people who are capable of completing them.

> **Core Concept:** A unified, hyperlocal on-demand platform featuring a **Single React Native Application** with instantaneous role-switching between Requesters and Providers.

After a request is created, nearby providers can discover it through the interactive map and apply to perform the task. The requester can compare applicants using:
* Ratings and reviews.
* Experience and previous completed tasks.
* Distance from the request location.
* Availability and response speed.
* Estimated arrival time.
* Offered price.

The platform will also provide real-time communication, notifications, request status tracking, account verification, request history, and an administration dashboard. Artificial Intelligence will be integrated into the user experience to understand needs, assist with request creation, recommend suitable providers, and estimate service requirements.

---

## 4. Project Objectives

* Connect users with nearby service providers quickly.
* Provide different types of local services through one unified platform.
* Reduce the time required to find suitable help.
* Create job and additional income opportunities for individuals and freelancers.
* Use GPS and interactive maps to discover nearby requests and providers.
* Allow service providers to discover nearby opportunities in real time.
* Increase trust through ratings, reviews, and account verification.
* Provide real-time communication between requesters and providers.
* Support tasks that require either one person or a complete team.
* Build a scalable platform that can later support professionals, teams, and companies.
* Use Artificial Intelligence to improve request creation, matching, and service estimation.
* Eliminate platform leakage through intelligent NLP chat-guard and geospatial anomaly tracking.

### 4.1 Core Service Matrix

The production scope is strictly partitioned into four high-urgency field sectors handled by authorized provider tiers:

* **Roadside Emergencies:** Battery jump-start, emergency tire swap, fuel delivery, light vehicle extraction, mobile mechanics, and flatbed towing.
* **Home Disaster Control:** Pipe burst & leak stop, electrical panel short-circuit triage, and LPG gas cylinder swap.
* **Physical Assistance:** Stair mobility assistance (non-medical), heavy freight lifting, and muscle helper.
* **Critical Logistics:** Midnight pharmacy runs and urgent document/key dispatch.

---

## 5. Artificial Intelligence Components

Artificial Intelligence is designed as part of the platform's core workflow rather than as a separate or decorative feature.

### 5.1 AI Review Intelligence & Smart Recommendations

*The best balance between implementation and benefit: Analyzing reviews and optimizing provider recommendations.*

After a service is completed, the client provides a rating and a written review. The AI model classifies the review as positive or negative, categorizing specific issues such as delays, poor work quality, inappropriate behavior, or communication problems.

Furthermore, this review intelligence actively powers the platform's recommendation engine. When a user requests a service (e.g., a plumber), the AI evaluates available providers by balancing geographical proximity with the overall quality of their reviews. For example, if a nearby provider has a history of negative comments or poor ratings, the AI will intelligently prioritize and recommend a farther provider with an excellent track record. This ensures that the user is matched with the most trusted and reliable professional, rather than just the closest available option.

### 5.2 AI-Powered Platform Leakage Detection

The platform will include an AI-powered communication monitoring system designed to detect and prevent attempts by customers or service providers to move their agreements and communications outside the platform.

After a customer accepts a service provider's offer, both parties can communicate through the platform's built-in real-time chat. However, either party may attempt to bypass the platform by sharing personal contact information or suggesting an off-platform agreement.

To prevent this, we will develop and train a custom Natural Language Processing (NLP) model to identify messages that indicate potential platform leakage or attempts to establish off-platform communication.

**Examples of Detected Messages:**
* Sharing phone numbers or alternative contact details
* *"Let's continue this conversation on WhatsApp"*
* *"Contact me on Facebook."*
* *"Let's make the agreement outside the platform."*
* *"Come directly to my workshop instead of booking here"*
* *"Give me your social media account."*
* Indirect or disguised attempts to exchange contact information

---

## 6. Main System Features

* User registration and login.
* Requester and service-provider profiles.
* Service request creation and management.
* Interactive map and GPS location.
* Nearby request discovery.
* Multiple service categories.
* Provider applications and offers.
* Smart provider recommendations.
* Real-time chat.
* Ratings and reviews.
* Request status tracking.
* Account verification.
* Request history.
* Administration dashboard.
* Reports and analytics.
* AI-powered service planning and matching.

---

## 7. Main System Actors

* **Requester:** Creates requests, selects providers, follows task progress, and submits ratings and reviews.
* **Service Provider:** Discovers nearby requests, submits offers, communicates with requesters, and completes tasks. Includes Community Helpers and Verified Professionals.
* **Administrator:** Manages users, requests, categories, reports, complaints, and platform analytics.
* **AI Services:** Support request understanding, provider matching and estimation, and fraud prevention.

---

## 8. Main Workflow

1. The user signs in to the application.
2. A service request is created manually or with the help of the AI Service Planner.
3. The user confirms the location, time, and required details.
4. The request becomes visible to nearby providers on the interactive map.
5. One or more providers submit offers to complete the task.
6. The requester compares applicants and selects the most suitable provider or team.
7. Both parties communicate and track the task status through the platform.
8. After completion, the request is closed and the requester can submit a rating and review.

---

## 9. Tools & Technologies

| Component | Technology |
| :--- | :--- |
| **Frontend** | React js |
| **Mobile Application** | React Native |
| **Backend** | ASP.NET Core, Laravel Web API |
| **Database** | SQL Server |
| **Maps & Location** | Google Maps API or Leaflet |
| **Artificial Intelligence** | Python |

---

## 10. Non-Functional Requirements

* Simple and user-friendly request creation.
* Secure authentication, authorization, and protection of user data.
* Scalability to support increasing numbers of users, providers, and requests.
* Reliable real-time updates and notifications.

---

## 11. Future Work

### 11.1 Image-Assisted AI Service Planner
As a future enhancement, users will be able to upload an image together with a written description. The AI can analyze both inputs to better understand the problem and help identify the possible issue, required service category, appropriate technician or provider type, urgency level, required tools or skills, and approximate service duration.

### 11.2 Smart Matching System
AI can rank and recommend the most suitable service providers for each request based on several factors:
* Distance from the requester.
* Rating.
* Previous experience.
* Number of completed tasks.
* Current availability.
* Response rate.
* Estimated arrival time.
* Requested price.
* Experience with similar tasks.

Instead of displaying providers randomly, the platform can rank them according to their suitability for the specific request.

### 11.3 AI Image Understanding
Users may later be able to upload images related to a service request, such as furniture that needs to be moved, an item that requires repair, a maintenance issue, or an object that needs installation. AI can analyze the image together with the user's description to better understand the task and identify the appropriate service category. Future AI technologies may include Computer Vision for image analysis and multimodal AI for combining text and image understanding.

**Additional Platform Enhancements:**
* Official onboarding for professional technicians, businesses, and service companies.
* Team formation for tasks that require multiple workers.
* Electronic payments and an in-app wallet.
* More advanced verification and safety mechanisms.
* Continuous improvement of AI models using real platform data.
* Demand analytics by area, time, and service category.
* Support for volunteer organizations and community initiatives.
* Expansion to additional cities and regions.

### 11.4 AI Service Planner (AI Chatbot)
Instead of requiring the user to know exactly which service or specialist is needed, the user can communicate with an intelligent chatbot and describe the problem in natural language.

> **Example:** A user can write: *"My faucet started leaking today."*

The AI analyzes the user's description and helps identify:
* The possible problem.
* The required service category.
* The appropriate technician or service provider type.
* The urgency level.
* Required tools or skills.
* The approximate service duration.

The AI Service Planner then helps prepare a structured service request that can be published on the platform. Therefore, the chatbot is not only a question-and-answer assistant; it acts as an intelligent service planner that understands the user's need and helps determine the appropriate service.

---

## 12. Expected Result

The final system will be an intelligent, location-based marketplace for local services that connects people who need help with nearby individuals or teams capable of providing it.

The platform combines location services, interactive maps, real-time communication, and Artificial Intelligence to make finding local help faster, easier, safer, and more organized.

The goal is not only to create another service application, but to build a scalable platform where different local needs and opportunities can be connected through one intelligent system.

> **Core Concept:** *"Any need can become a request, and the platform helps connect it with the right nearby person capable of fulfilling it."*

---

## 14. Team Members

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